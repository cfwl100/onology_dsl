# OAC 语义字段批量抽取与 MinIO 交付接口设计方案

> 版本：V1.0  
> 日期：2026-12-05  
> 适用范围：SGR/OAG 语义索引创建页面中，按本体对象及其语义属性抽取 `INSTANCE_VALUE`，由 OAC 读取 OMS 绑定和数据源连接信息，抽取业务数据、生成 CSV、上传 MinIO，并调用 OAG 既有 `index-data/notice` 接口交付文件。  
> 关联规范：[OAG 本体锚点语义检索与向量索引设计方案](./OAG本体锚点语义检索与向量索引设计方案.md)，重点遵循 §3.1、§3.2、§3.3.3 的职责边界、MinIO 文件协议及通知接口。

---

## 1. 设计目标与结论

### 1.1 设计目标

1. SGR/OAG 索引创建页面支持“全部对象属性”和“指定对象属性”两种范围。
2. 指定对象属性时，只允许选择 `Property.retrieval.enabled = true` 的属性；不再依据 `identifierRole`、ID/NAME 或标识/名称关系判断是否可选。
3. OAG 一次向 OAC 提交一批对象及其属性列表；一个对象可包含多个属性。
4. OAC 根据对象和属性 ID 批量调用 OMS，解析属性绑定、物理字段及数据源引用，再通过数据源连接服务获取只读连接。
5. OAC 按对象抽取数据。一个对象的多个属性合并写入同一组 CSV 文件；数据量较大时允许按对象拆分多个分片文件。
6. OAC 将不可变 CSV 上传 MinIO 后，按对象分别调用 OAG 既有 `index-data/notice`，通过 `triggerTaskId` 绑定原 OAG 任务。
7. OAG 继续负责 CSV 校验、最终去重、Embedding、GaussVector/OpenSearch 双写、Verify 和 Publish；OAC 不生成向量、不写索引库。

### 1.2 核心结论

采用“一次批量抽取请求、对象级任务与文件、对象级通知”的模式：

- **OAG → OAC：一次请求提交多个对象**，每个对象携带一个 `oagTaskId` 和多个 `propertyIds`。
- **OAC → OMS：批量解析所有对象属性绑定**，并按数据源/物理表分组读取。
- **OAC → MinIO：按对象生成独立 CSV 文件组**，文件组内可以包含多个分片。
- **OAC → OAG：每个对象调用一次 notice**，`triggerTaskId` 指向该对象对应的原 OAG 任务。

这样既能减少 OAG/OAC 的接口调用次数，也符合现有 notice 接口“一个 `triggerTaskId` 绑定一个原任务”的约束。

---

## 2. 系统职责与总体流程

### 2.1 职责边界

| 模块 | 职责 | 不负责 |
|---|---|---|
| SGR 页面 | 展示对象及语义属性；提交索引范围和导入模式 | 不读取 OMS 物理绑定；不连接业务数据库 |
| OAG | 校验索引范围；创建批次及对象级任务；调用 OAC；接收 notice；管理索引生命周期 | 不直接访问业务数据库；不替 OAC 抽取业务数据 |
| OMS | 提供本体版本、ObjectType/Property 定义、`retrieval.enabled`、属性物理绑定、数据源引用 | 不执行大批量业务数据抽取 |
| OAC | 批量解析 OMS 绑定；获取数据源连接；抽取、标准化和源侧去重；生成 CSV；上传 MinIO；调用 notice | 不生成 Embedding；不写 GaussVector/OpenSearch；不发布索引 Generation |
| MinIO | 保存不可变 CSV 文件 | 不负责发现任务或判断业务任务完成 |
| OAG Index Engine | 文件完整性校验、Schema/本体映射校验、最终去重、Embedding、双写、Verify、Publish | 不承担数据源连接管理 |

### 2.2 端到端时序

```mermaid
sequenceDiagram
    participant UI as SGR 页面
    participant OAG as OAG
    participant OMS as OMS
    participant OAC as OAC
    participant DS as 数据源连接服务/业务库
    participant M as MinIO
    participant IDX as OAG Index Engine

    UI->>OAG: 创建索引任务（范围、对象属性、导入模式）
    OAG->>OMS: 校验本体版本及 retrieval.enabled
    OMS-->>OAG: 返回合法对象属性清单
    OAG->>OAG: 创建批次 + 对象级 Task（每对象一个 Task）
    OAG-->>UI: 202 + batchId + taskIds
    OAG->>OAC: 一次提交多个对象及属性列表
    OAC->>OMS: 批量查询属性 binding / dataSourceRef
    OMS-->>OAC: 返回对象属性物理绑定及数据源引用
    OAC->>OMS: 按 dataSourceRef 解析连接配置/凭据引用
    OMS-->>OAC: 返回受控连接信息（不向 OAG 暴露凭据）
    loop 每个对象
        OAC->>DS: 按绑定读取多个语义属性
        DS-->>OAC: 游标/流式返回属性值
        OAC->>OAC: 标准化、去重、按对象生成 CSV 分片
        OAC->>M: putObject（不可变 CSV）
        OAC->>OAG: POST index-data/notice（triggerTaskId）
        OAG-->>OAC: 202 + 原 taskId
    end
    OAC-->>OAG: 更新导出任务状态（NOTICE_ACCEPTED / PARTIAL_FAILED）
    OAG->>M: 流式读取 CSV，校验 size/SHA-256
    OAG->>IDX: Schema 校验、去重、Embedding、双写
    IDX-->>OAG: Verify / Publish / Task 终态
    UI->>OAG: 批量查询对象级 Task
    OAG-->>UI: 各对象任务状态及错误详情
```

**任务状态口径：** OAC 导出任务 `SUCCEEDED` 仅表示所有目标文件已上传且 notice 已被 OAG 接受，不代表 OAG 已完成向量化和索引发布。最终索引结果以 OAG Task 状态为准。

---

## 3. 语义字段选择与校验规则

### 3.1 唯一准入条件

语义字段是否可被索引，唯一依据为：

```text
Property.retrieval.enabled == true
```

以下信息不参与本次选择判断：

- `identifierRole`；
- ID / NAME 类型；
- 标识与名称映射关系；
- 属性是否被配置为标识属性或名称属性。

ID/NAME 仍可作为业务本体的其他语义配置存在，但不属于 SGR 语义字段选择器的筛选维度。

### 3.2 三层校验

| 层级 | 校验内容 | 失败处理 |
|---|---|---|
| SGR 页面 | 仅展示 `retrieval.enabled=true` 的属性；旧选择状态恢复时再次过滤 | 禁止勾选未启用字段 |
| OAG | 基于当前 `ontologyVersion` 校验对象存在、属性归属正确、`retrieval.enabled=true` | 返回 `422 SEMANTIC_PROPERTY_NOT_ENABLED` 或 `422 PROPERTY_OBJECT_MISMATCH`，不静默丢弃 |
| OAC | 再次调用 OMS 校验绑定快照中的 `retrieval.enabled=true`，并确认属性属于指定对象 | 对应对象目标失败，不抽取该属性 |

前端过滤不是安全边界。OAG 和 OAC 必须各自进行服务端校验，避免旧页面、手工请求或过期本体配置绕过限制。

### 3.3 对象属性请求结构

OAG 向 OAC 传递的对象属性必须是显式 ID，不传标识/名称角色：

```json
{
  "objectTypeId": "ot_device",
  "propertyIds": ["p_brand", "p_model", "p_status"]
}
```

`propertyIds` 是对象内的属性集合，一个对象允许多个属性。OAC 不根据属性名称猜测绑定关系，只依据 OMS 返回的权威 binding。

---

## 4. OAG 任务创建与批量任务模型

### 4.1 OAG 构建请求扩展建议

现有 OAG `IndexBuildRequest` 包含 `requestId`、`dataTypes`、`importMode`。为支持指定对象属性，建议增加 `scope`：

```json
{
  "requestId": "sgr-build-20261205-0001",
  "dataTypes": ["INSTANCE_VALUE"],
  "importMode": "INCREMENTAL",
  "scope": {
    "mode": "SPECIFIED",
    "objects": [
      {
        "objectTypeId": "ot_device",
        "propertyIds": ["p_brand", "p_model"]
      },
      {
        "objectTypeId": "ot_site",
        "propertyIds": ["p_supplier", "p_site_name"]
      }
    ]
  },
  "reason": "SGR 语义字段索引更新"
}
```

字段说明：

| 字段 | 必选 | 说明 |
|---|---|---|
| `scope.mode` | 是 | `ALL_SEMANTIC_FIELDS` 或 `SPECIFIED` |
| `scope.objects` | `SPECIFIED` 时必选 | 对象列表；每个对象包含一个或多个 `propertyIds` |
| `objectTypeId` | 是 | OMS ObjectType ID |
| `propertyIds` | 是 | 该对象下需要抽取的语义属性 ID，数组非空且不重复 |

当 `scope.mode=ALL_SEMANTIC_FIELDS` 时，OAG 根据 OMS 当前本体版本展开所有 `retrieval.enabled=true` 的属性，再形成同样的显式对象属性清单。OAC 不接收“全部属性”这样的模糊指令。

### 4.2 OAG 对象级 Task

由于 notice 的 `triggerTaskId` 一次只能绑定一个原 Task，OAG 对本次批次按对象创建 Task：

- 一个对象对应一个 `INSTANCE_VALUE` Task；
- 同一对象选中的多个属性归入该 Task；
- 同一批次的对象 Task 共享 `batchId`；
- OAG 将全部对象 Task 一次性传给 OAC；
- OAC 对每个对象 Task 独立生成 CSV 文件组并独立 notice。

建议 OAG 返回：

```json
{
  "ontologyId": "dtmi.ontology.65313863.1",
  "requestId": "sgr-build-20261205-0001",
  "batchId": "oag-batch-20261205-0001",
  "status": "ACCEPTED",
  "tasks": [
    {
      "taskId": "idx-task-device-0001",
      "dataType": "INSTANCE_VALUE",
      "sourceType": "OAC",
      "objectTypeId": "ot_device",
      "propertyIds": ["p_brand", "p_model"],
      "stage": "WAITING_SOURCE"
    },
    {
      "taskId": "idx-task-site-0001",
      "dataType": "INSTANCE_VALUE",
      "sourceType": "OAC",
      "objectTypeId": "ot_site",
      "propertyIds": ["p_supplier", "p_site_name"],
      "stage": "WAITING_SOURCE"
    }
  ]
}
```

`taskId` 必须在调用 OAC 前持久化到 OAG Task 表。OAC 不自行创建 OAG Task，也不自行生成 `triggerTaskId`。

### 4.3 FULL_REPLACE / INCREMENTAL / CLEAR 范围约束

当前 OAG V6.7 notice 协议中：

- `FULL_REPLACE`：构建并发布本体级 Staging Generation；
- `INCREMENTAL`：对当前索引执行幂等 UPSERT/DELETE；
- `CLEAR`：清理当前本体全量 `INSTANCE_VALUE` 索引，不支持按对象或属性局部清理。

因此当前版本必须遵循：

1. `scope.mode=ALL_SEMANTIC_FIELDS` 可以使用 `FULL_REPLACE`。
2. `scope.mode=SPECIFIED` 的局部更新使用 `INCREMENTAL`。
3. 不允许把局部对象属性任务直接解释成全本体 `FULL_REPLACE`，否则可能覆盖未选择对象的数据。
4. 当前 `CLEAR` 只能清理本体全量实例值索引；局部清理不能通过传入 `propertyIds` 假装实现。
5. 如后续需要“指定对象/属性全量重建”或“指定对象/属性清理”，应单独扩展 OAG 的 `SCOPED_REPLACE` / `SCOPED_CLEAR` 语义，并实现保留未选范围数据的 Generation/copy-forward 机制；不能仅修改 OAC 请求。

### 4.4 在页面按对象属性清理实例值索引

在「指定对象属性」中，「创建所选索引」和「清理所选索引」共用一份对象属性清单。可跨对象勾选多个属性，切换对象或搜索后保留已选项。对象下仅列出 `Property.retrieval.enabled === true` 的属性。未勾选属性时两个操作均禁用。「取消勾选」仅清空页面选择。[打开 SGR 索引任务页面原型](./index-task-management.html)

| 页面入口 | 确认框 | OAG 执行范围 |
|---|---|---|
| 指定对象属性 → 清理所选索引 | 按对象列出属性名称，汇总对象数、属性数和预计清理的属性值索引条数。取消后可继续调整勾选。 | `SCOPED_CLEAR` 按确认时的 `(objectTypeId, propertyId)` 清单清理当前租户、本体的 `INSTANCE_VALUE` 向量与关键词索引。每个对象生成一个任务。 |
| 全部对象属性 → 清理全部实例索引 | 单独提示将清理整个本体的实例值索引，含已关闭语义字段的历史索引。 | `CLEAR` 创建一个本体级任务。 |

例如，只勾选 `Device.brand`、`Device.model` 和 `Site.siteName` 时，确认框显示 2 个对象、3 个属性。确认后，设备任务清理品牌和型号，站点任务清理站点名称。`Device.status`、`Site.supplier`、其他对象的索引及源业务数据均保留。若只勾选同一对象的一个属性，执行范围也只包含这个属性。在「指定对象属性」中点击全选仍按显式清单清理。

**生产对接约定。** `SCOPED_CLEAR` 是页面原型演示的 OAG 范围操作，接入时由 OAG 实现。OAG 固化对象属性清单，并在提交和执行时校验属性归属与语义开关。范围失效时提示重新选择。局部清理直接处理现有索引，无需 OAC 抽取、MinIO 文件或 notice。现有 `notice.importMode=CLEAR` 专用于本体级清理。后端尚未支持局部清理时，页面应禁用该入口并说明原因。

任务详情按属性显示实际清理条数。重复确认同一请求只创建一批任务，重复清理已空的范围成功且影响 0 条。重试沿用首次确认的范围。全量清理与局部操作并发时，OAG 应串行执行存在范围冲突的任务。

---

## 5. OAG → OAC 批量抽取接口

### 5.1 接口定义

| 项目 | 定义 |
|---|---|
| 接口名称 | 创建语义字段批量抽取任务 |
| Method | `POST` |
| URI | `/oac/v1/semantic-index/extraction-jobs` |
| 调用方 | OAG 内部任务编排服务 |
| 被调用方 | OAC 语义数据抽取服务 |
| 返回方式 | 异步 `202 Accepted` |
| 数据类型 | 第一阶段固定 `INSTANCE_VALUE` |

该接口是 OAG 与 OAC 的内部服务接口，不向 SGR 浏览器或业务终端直接开放。

### 5.2 请求 Header

| Header | 必选 | 说明 |
|---|---|---|
| `Authorization` | 是 | 平台服务间认证，建议 mTLS + 服务身份 |
| `x-gde-tenant-id` | 是 | 租户 ID，必须与 OAG Task 一致 |
| `X-Idempotency-Key` | 是 | 本次 OAG→OAC 批量请求幂等键，建议等于 OAG `batchId` |
| `Content-Type` | 是 | `application/json` |
| `Accept` | 否 | `application/json` |

### 5.3 请求 Body

```json
{
  "requestId": "oag-batch-20261205-0001",
  "batchId": "oag-batch-20261205-0001",
  "tenantId": "tenant-a",
  "ontologyId": "dtmi.ontology.65313863.1",
  "ontologyVersion": "2026.12.05.1",
  "dataType": "INSTANCE_VALUE",
  "importMode": "INCREMENTAL",
  "targets": [
    {
      "oagTaskId": "idx-task-device-0001",
      "objectTypeId": "ot_device",
      "propertyIds": ["p_brand", "p_model"]
    },
    {
      "oagTaskId": "idx-task-site-0001",
      "objectTypeId": "ot_site",
      "propertyIds": ["p_supplier", "p_site_name"]
    }
  ],
  "dataWindow": {
    "fromWatermark": "2026-12-04T00:00:00Z",
    "toWatermark": "2026-12-05T00:00:00Z",
    "snapshotAt": null
  },
  "filter": null,
  "fileOptions": {
    "format": "CSV",
    "encoding": "UTF-8",
    "hasHeader": true,
    "maxRowsPerFile": 200000
  }
}
```

#### 字段说明

| 字段 | 必选 | 说明 |
|---|---|---|
| `requestId` | 是 | OAG 批量请求幂等 ID；同一请求重试必须保持不变 |
| `batchId` | 是 | OAG 本次批次 ID，用于关联所有对象 Task、OAC 导出任务和 MinIO 路径 |
| `tenantId` | 是 | 租户隔离标识，应与 Header 一致 |
| `ontologyId` | 是 | 本体 ID |
| `ontologyVersion` | 是 | OAG 创建任务时固化的本体版本，OAC 不得静默切换到新版本 |
| `dataType` | 是 | 当前固定为 `INSTANCE_VALUE` |
| `importMode` | 是 | `FULL_REPLACE` 或 `INCREMENTAL`；必须与每个 `oagTaskId` 对应的 OAG Task 一致 |
| `targets` | 是 | 对象目标数组，至少一个对象 |
| `targets[].oagTaskId` | 是 | OAG 已持久化的对象级 Task ID，供 notice 的 `triggerTaskId` 使用 |
| `targets[].objectTypeId` | 是 | 对象类型 ID |
| `targets[].propertyIds` | 是 | 当前对象下待抽取属性 ID，至少一个且不重复 |
| `dataWindow` | 条件必选 | 增量抽取水位；全量抽取可为空并由 OAC 固化快照时间 |
| `filter` | 否 | OAG 已校验的业务过滤条件；OAC 仅允许映射为参数化过滤，不接受任意 SQL |
| `fileOptions.maxRowsPerFile` | 否 | 单 CSV 分片最大数据行数，默认值由 OAC 配置；超出后按对象生成多个 part 文件 |

`targets[]` 不允许混入其他 `dataType`。如果未来需要动态枚举抽取，应使用独立任务/协议，避免 `INSTANCE_VALUE` 和 `METADATA_ENUM` 文件混装。

### 5.4 响应

HTTP `202 Accepted`：

```json
{
  "exportJobId": "oac-exp-20261205-0001",
  "requestId": "oag-batch-20261205-0001",
  "batchId": "oag-batch-20261205-0001",
  "ontologyId": "dtmi.ontology.65313863.1",
  "status": "ACCEPTED",
  "targetCount": 2,
  "targets": [
    {
      "oagTaskId": "idx-task-device-0001",
      "objectTypeId": "ot_device",
      "status": "QUEUED"
    },
    {
      "oagTaskId": "idx-task-site-0001",
      "objectTypeId": "ot_site",
      "status": "QUEUED"
    }
  ],
  "statusUrl": "/oac/v1/semantic-index/extraction-jobs/oac-exp-20261205-0001"
}
```

`202` 只表示 OAC 已持久化批量抽取任务并进入队列，不表示 OMS 绑定解析、业务数据抽取、文件上传或 notice 已完成。

### 5.5 查询抽取任务

| 项目 | 定义 |
|---|---|
| Method | `GET` |
| URI | `/oac/v1/semantic-index/extraction-jobs/{exportJobId}` |
| 用途 | OAG 补偿查询、问题诊断、通知丢失恢复；正常流程以 OAC 主动 notice 为主 |

响应示例：

```json
{
  "exportJobId": "oac-exp-20261205-0001",
  "batchId": "oag-batch-20261205-0001",
  "ontologyId": "dtmi.ontology.65313863.1",
  "status": "PARTIAL_FAILED",
  "createdAt": "2026-12-05T10:00:00+08:00",
  "updatedAt": "2026-12-05T10:03:12+08:00",
  "targets": [
    {
      "oagTaskId": "idx-task-device-0001",
      "objectTypeId": "ot_device",
      "status": "NOTICE_ACCEPTED",
      "rowCount": 18320,
      "files": [
        {
          "bucket": "oag-retrieval-import",
          "objectKey": "onto-retrieval/tenant-a/dtmi.ontology.65313863.1/INSTANCE_VALUE/oag-batch-20261205-0001/ot_device/idx-task-device-0001/part-00000.csv",
          "rowCount": 18320,
          "size": 1834212,
          "sha256": "7c222fb2927d828af22f592134e8932480637c0d4d7b31a7d7e6c80b7f5506ab"
        }
      ],
      "noticeRequestId": "oac-notice-oag-batch-20261205-0001-idx-task-device-0001",
      "errorCode": null,
      "errorMessage": null
    },
    {
      "oagTaskId": "idx-task-site-0001",
      "objectTypeId": "ot_site",
      "status": "FAILED",
      "rowCount": 0,
      "files": [],
      "noticeRequestId": null,
      "errorCode": "DATASOURCE_CONNECTION_FAILED",
      "errorMessage": "站点对象的数据源连接失败"
    }
  ]
}
```

### 5.6 OAC 任务状态

批量任务状态：

```text
ACCEPTED
  → RESOLVING_BINDINGS
  → EXTRACTING
  → WRITING_CSV
  → UPLOADING
  → NOTIFYING_OAG
  → SUCCEEDED | PARTIAL_FAILED | FAILED
```

对象级状态：

```text
QUEUED
  → RESOLVING_BINDING
  → EXTRACTING
  → CSV_READY
  → UPLOADED
  → NOTICE_ACCEPTED
  → FAILED
```

对象之间相互隔离：某个对象绑定或数据源失败，不阻断其他对象继续抽取和通知。OAG 的批次发布策略仍由 OAG 控制；全量批次必须在全部必需对象 Task 完成后再统一 Publish。

---

## 6. OAC → OMS 绑定与数据源解析

> 本节定义 OAC 对 OMS 的逻辑调用契约。OMS 如已有等价接口，应复用现有接口，不重复建设；下列 URI 为建议命名，最终以 OMS 服务规范为准。

### 6.1 批量解析对象属性绑定

`POST /oms/v1/ontologies/{ontologyId}/semantic-bindings:batchResolve`

请求：

```json
{
  "ontologyVersion": "2026.12.05.1",
  "objects": [
    {"objectTypeId": "ot_device", "propertyIds": ["p_brand", "p_model"]},
    {"objectTypeId": "ot_site", "propertyIds": ["p_supplier", "p_site_name"]}
  ]
}
```

响应示例：

```json
{
  "ontologyId": "dtmi.ontology.65313863.1",
  "ontologyVersion": "2026.12.05.1",
  "objects": [
    {
      "objectTypeId": "ot_device",
      "objectTypeName": "Device",
      "properties": [
        {
          "propertyId": "p_brand",
          "propertyName": "brand",
          "retrieval": {"enabled": true},
          "dataType": "string",
          "binding": {
            "dataSourceId": "ds-device",
            "connectorType": "GAUSSDB",
            "catalog": "asset_db",
            "schema": "public",
            "table": "device_info",
            "column": "brand"
          }
        },
        {
          "propertyId": "p_model",
          "propertyName": "model",
          "retrieval": {"enabled": true},
          "dataType": "string",
          "binding": {
            "dataSourceId": "ds-device",
            "connectorType": "GAUSSDB",
            "catalog": "asset_db",
            "schema": "public",
            "table": "device_info",
            "column": "model"
          }
        }
      ]
    }
  ]
}
```

OMS 返回的 `objectTypeName`、`propertyName` 必须是当前 ontologyVersion 下的规范 `name`，不能用 display、别名或用户输入文本替代。OAC 还需校验：

- 响应本体版本与 OAG 请求中的 `ontologyVersion` 一致；
- 每个请求的对象均存在；
- 每个属性确实属于该对象；
- `retrieval.enabled` 严格为 `true`；
- 属性绑定完整且数据源引用有效；
- 不存在重复或越权的对象/属性 ID。

任一属性不满足约束时，对应对象目标失败并返回具体属性错误，不允许静默跳过后仍报告该对象抽取成功。

### 6.2 解析数据源连接

OAC 根据 binding 中的 `dataSourceId` 调用 OMS 数据源连接服务，或调用平台统一的数据源连接服务：

`POST /oms/v1/data-sources/{dataSourceId}/connection:resolve`

建议返回连接引用而非明文凭据：

```json
{
  "dataSourceId": "ds-device",
  "connectorType": "GAUSSDB",
  "endpointRef": "secret://datasource/ds-device/endpoint",
  "credentialRef": "secret://datasource/ds-device/readonly-credential",
  "readOnly": true,
  "expiresAt": "2026-12-05T10:30:00+08:00"
}
```

约束：

1. 数据库账号只读，权限限制到绑定的 Schema/Table/Column。
2. 凭据通过 Secret/Vault 或连接代理解析，禁止写入 OAG 请求、CSV、MinIO Key、日志或错误信息。
3. OAC 不接受调用方直接传入 JDBC URL、用户名、密码、SQL 或任意物理表名。
4. 物理标识符来自 OMS 绑定；动态过滤值使用 SQL 参数绑定，禁止字符串拼接形成 SQL 注入。

### 6.3 多属性读取策略

同一个对象下的多个属性可能绑定到同一个物理表，也可能分布在多个数据源或表：

- 相同 `dataSourceId + catalog/schema/table` 的属性尽量合并查询，减少连接和扫描次数；
- 不同数据源或物理表分别读取，最终汇总到同一对象的 CSV 文件组；
- 查询只读取请求属性，不执行无关列的全表宽扫描；
- 大结果集使用 JDBC Cursor/FetchSize 或数据源原生流式接口，禁止一次性加载到 JVM 内存；
- 支持源端 `DISTINCT` 下推时优先下推；否则 OAC 使用有界分批去重策略，OAG 仍执行最终权威去重；
- 数据源不支持一致性快照时，使用明确的 `fromWatermark/toWatermark` 或源端版本位点，避免抽取期间数据漂移。

---

## 7. CSV 文件规范与 MinIO 交付

### 7.1 CSV Schema

本接口抽取 `INSTANCE_VALUE`。同一个 OAG 对象任务可按既有 notice 协议采用下列两种 CSV 格式。两种格式的文件组都用同一个 `triggerTaskId` 一次通知 OAG。

| 格式 | notice 文件级参数 | CSV 内容与切分 |
|---|---|---|
| V1 逐行元数据 | 同时省略 `files[].scope` 和 `files[].op` | 一个对象文件可容纳多个属性和操作。每行携带对象、属性和操作。|
| V2 文件级元数据 | 每个文件同时给出 `scope.objectTypeId`、`scope.objectTypeName`、`scope.propertyId`、`scope.propertyName` 和 `op` | 按对象、属性和操作分文件，CSV 表头仅为 `value`。同一属性可分片。|

OAG 按文件判断格式。归属和操作只提供一部分时返回校验错误。`op` 取 `UPSERT` 或 `DELETE`，全量文件使用 `UPSERT`。文件级 `DELETE` 只删除 CSV 中逐条列出的值。按属性清空索引使用 §4.4 的 OAG 范围操作。详细字段与枚举 CSV 规范见[《OAG 本体锚点语义检索与向量索引设计方案》](./OAG本体锚点语义检索与向量索引设计方案.md)。

以下为 V1 七列 CSV 的表头与示例。

```csv
property_id,property_name,object_type_id,object_type_name,value,synonyms,op
```

每一行代表“一个对象属性的一个实例值”，而不是一个业务实体宽表行。因此，一个对象选择多个属性时，多个属性的值以多行形式写入同一个对象文件组。

示例：

```csv
property_id,property_name,object_type_id,object_type_name,value,synonyms,op
p_brand,brand,ot_device,Device,Atlas,,UPSERT
p_brand,brand,ot_device,Device,Nova,,UPSERT
p_model,model,ot_device,Device,R10,,UPSERT
p_model,model,ot_device,Device,R20,,UPSERT
```

### 7.2 字段规则

| 字段 | 规则 |
|---|---|
| `property_id` | OMS 返回的 Property ID |
| `property_name` | OMS 当前本体版本的规范 `Property.name` |
| `object_type_id` | OMS 返回的 ObjectType ID |
| `object_type_name` | OMS 当前本体版本的规范 `ObjectType.name` |
| `value` | 真实业务字段值的规范字符串表示；不得使用 display 文本替代物理值 |
| `synonyms` | 当前实例值无同义词时留空；如业务源明确提供则按 OAG 规范 LF 平铺 |
| `op` | `UPSERT` 或 `DELETE`；全量文件仅允许 `UPSERT` |

值标准化建议：

- `NULL` 和空字符串不生成记录；
- 字符串执行 trim 和 Unicode NFC 规范化，不擅自转小写；
- 数值使用稳定十进制字符串，不受服务器 Locale 影响；
- 日期/时间使用 ISO-8601 表达并保留时区语义；
- CSV 遵循 RFC 4180 转义规则，包含逗号、双引号或换行的字段必须正确加引号；
- 同一对象属性内可按规范化后的 `value` 做源侧去重；OAG 按 `object_type_id + property_id + normalized(value)` 再次执行最终去重。

`INCREMENTAL` 的 `DELETE` 只能来源于 CDC/变更事件明确提供的删除语义；仅通过当前表值扫描无法推断已删除的历史值，不得凭空生成 DELETE。

### 7.3 文件切分

- 每个对象独立生成文件组；
- V1 可在单个文件中混合该对象的多个属性。V2 为每个属性和操作生成独立文件，同一对象的这些文件仍归入一个对象任务。
- 超过 `maxRowsPerFile` 时按 `part-00000.csv`、`part-00001.csv` 等拆分；
- 同一个对象 Task 的全部 part 文件在一次 notice 请求的 `files[]` 中提交；
- 不同对象不得合并到同一个对象级 Task 的文件组；
- 即使抽取结果为 0 行，也生成只有规范 Header 的 CSV，`rowCount=0`，以明确表示该对象范围本次抽取为空。

### 7.4 MinIO ObjectKey

建议路径：

```text
onto-retrieval/{tenantId}/{ontologyId}/INSTANCE_VALUE/{batchId}/{objectTypeId}/{oagTaskId}/part-00000.csv
```

示例：

```text
onto-retrieval/tenant-a/dtmi.ontology.65313863.1/INSTANCE_VALUE/oag-batch-20261205-0001/ot_device/idx-task-device-0001/part-00000.csv
```

MinIO 约束：

1. Bucket 使用部署时约定且在 OAG allowlist 中的 Bucket，不在 API Body 中传递 MinIO endpoint 或密钥。
2. `objectKey` 必须全局唯一且不可变；任务完成前禁止覆盖同一 Key。
3. OAC 上传成功后再计算/确认文件元信息，并在 notice 中提供 `rowCount`、`size`、`sha256`。
4. `sha256` 是 MinIO 对象原始字节流的 SHA-256，64 位十六进制；OAG 下载时重新计算校验。
5. CSV 源文件生命周期由 OAC/MinIO Lifecycle 管理，保留时间必须覆盖 OAG 失败重试和恢复窗口。

---

## 8. OAC → OAG notice 通知接口

### 8.1 复用既有接口

OAC 不新增 OAG 文件通知接口，直接调用现有规范：

```http
POST /v1/onto-retrieval/{ontologyId}/index-data/notice
x-gde-tenant-id: tenant-a
Content-Type: application/json
```

### 8.2 每个对象独立通知

一个 OAC 批量抽取请求包含多个对象，但 notice 的 `triggerTaskId` 只绑定一个 OAG Task。因此 OAC 对每个对象分别调用一次 notice：

```json
{
  "requestId": "oac-notice-oag-batch-20261205-0001-idx-task-device-0001",
  "triggerTaskId": "idx-task-device-0001",
  "dataType": "INSTANCE_VALUE",
  "importMode": "INCREMENTAL",
  "files": [
    {
      "bucket": "oag-retrieval-import",
      "objectKey": "onto-retrieval/tenant-a/dtmi.ontology.65313863.1/INSTANCE_VALUE/oag-batch-20261205-0001/ot_device/idx-task-device-0001/part-00000.csv",
      "fileFormat": "CSV",
      "encoding": "UTF-8",
      "hasHeader": true,
      "rowCount": 18320,
      "size": 1834212,
      "sha256": "7c222fb2927d828af22f592134e8932480637c0d4d7b31a7d7e6c80b7f5506ab"
    }
  ]
}
```

如果同一个对象产生多个分片，全部放入同一个 `files[]`：

```json
{
  "requestId": "oac-notice-oag-batch-20261205-0001-idx-task-device-0001",
  "triggerTaskId": "idx-task-device-0001",
  "dataType": "INSTANCE_VALUE",
  "importMode": "INCREMENTAL",
  "files": [
    {"bucket":"oag-retrieval-import","objectKey":".../part-00000.csv","fileFormat":"CSV","encoding":"UTF-8","hasHeader":true,"rowCount":200000,"size":1834212,"sha256":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"},
    {"bucket":"oag-retrieval-import","objectKey":".../part-00001.csv","fileFormat":"CSV","encoding":"UTF-8","hasHeader":true,"rowCount":12840,"size":183421,"sha256":"bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"}
  ]
}
```

### 8.3 通知响应

按 OAG V6.7 `AsyncTaskAcceptedResponse` 处理，典型 HTTP `202`：

```json
{
  "ontologyId": "dtmi.ontology.65313863.1",
  "taskId": "idx-task-device-0001",
  "requestId": "oac-notice-oag-batch-20261205-0001-idx-task-device-0001",
  "dataType": "INSTANCE_VALUE",
  "sourceType": "OAC",
  "status": 0,
  "stage": "VALIDATING"
}
```

传入 `triggerTaskId` 时，OAG 绑定原任务，不创建第二个 Task；原任务 `sourceType` 保持 `OAC`，阶段从 `WAITING_SOURCE` 推进到 `VALIDATING`。

### 8.4 幂等与重试

OAC 必须持久化每个对象的 notice 请求和文件清单：

```text
tenantId + ontologyId + triggerTaskId
+ requestId
+ files[].objectKey + size + sha256
```

重试规则：

- notice 超时或网络断开：使用完全相同的 `requestId`、`triggerTaskId`、`files[]` 重试；
- 同一 `triggerTaskId` 和相同文件摘要重复通知：OAG 返回原任务，不重复导入；
- 同一 `triggerTaskId` 对应不同文件摘要：OAG 返回 `409 IDEMPOTENCY_CONFLICT`，OAC 停止自动重试并告警；
- `429`：遵循 `Retry-After` 退避；
- `5xx/503`：指数退避并限制最大次数；
- `400/404/409/422`：按错误码处理，不得更换 requestId 绕过幂等校验；
- 不允许上传完成后修改同一 `objectKey` 内容。

### 8.5 抽取失败与通知丢失补偿

notice 只在文件已完整上传后调用。如果 OAC 在 OMS 解析、数据源连接或数据抽取阶段失败，没有可通知的 CSV：

- OAC 将对象级失败原因持久化在 `exportJobId` 下；
- OAG 保存 `exportJobId`，通过 OAC 查询接口进行低频补偿对账；
- OAG 对应 Task 在确认 OAC 目标失败后进入失败状态，并记录稳定错误码；
- 不允许构造空 notice 或伪造文件信息来结束失败任务。

如果 notice 已被 OAG 接受但 OAC 未收到响应，OAC 使用同一请求重放，依赖 OAG 幂等返回原任务。

---

## 9. 错误码建议

| HTTP/错误码 | 场景 | 处理建议 |
|---|---|---|
| `400 INVALID_REQUEST` | 请求结构、范围或水位非法 | 修正请求，不重试原请求 |
| `404 ONTOLOGY_NOT_FOUND` | 本体或版本不存在 | 检查 ontologyId/版本 |
| `422 OBJECT_NOT_FOUND` | 对象 ID 不存在 | 修正对象范围 |
| `422 PROPERTY_OBJECT_MISMATCH` | 属性不属于指定对象 | 修正对象属性关系 |
| `422 SEMANTIC_PROPERTY_NOT_ENABLED` | `retrieval.enabled != true` | 从任务范围移除该属性或先启用语义字段 |
| `422 PROPERTY_BINDING_NOT_FOUND` | 属性没有有效物理绑定 | 完成本体绑定后重新构建 |
| `422 UNSUPPORTED_BINDING_TYPE` | 当前连接器不支持该绑定形态 | 走专项适配，不静默跳过 |
| `409 IDEMPOTENCY_CONFLICT` | 相同幂等键对应不同请求/文件 | 停止自动重试，人工核对批次 |
| `409 ONTOLOGY_VERSION_MISMATCH` | OMS 返回版本与 OAG 固化版本不一致 | 重新创建索引任务 |
| `503 DATASOURCE_CONNECTION_FAILED` | 数据源不可用 | 退避重试，受连接池/并发限制 |
| `500 EXTRACTION_FAILED` | 数据抽取内部异常 | 查询对象级错误详情后重试 |
| `422 CSV_SCHEMA_INVALID` | CSV Header 或行数据不符合规范 | 修正源文件并重新创建任务 |
| `503 MINIO_UNAVAILABLE` | MinIO 上传或读取不可用 | 对同一不可变文件进行受控重试 |
| `503 OAG_NOTICE_UNAVAILABLE` | OAG notice 服务不可用 | 使用相同 notice 请求幂等重试 |

批量请求应返回对象级结果，不用单个对象错误覆盖整批状态。批次可进入 `PARTIAL_FAILED`，成功对象继续通知，失败对象可单独重试。

---

## 10. 性能、并发与资源控制

1. OAG 一次调用 OAC，避免按对象逐个创建 HTTP 请求；OAC 内部按对象和数据源并发调度。
2. `maxConcurrentTargets`、`maxConcurrentQueriesPerDataSource`、`maxRowsPerFile`、`fetchSize` 均配置化。
3. 对同一数据源设置并发上限和连接池隔离，避免一次索引构建耗尽在线业务连接。
4. 使用游标/流式读取、流式 CSV Writer 和 MinIO Multipart Upload，禁止整批数据驻留 JVM Heap。
5. 上传速度慢时对抽取端反压；MinIO 上传失败时保留可恢复的分片状态，不重复读取已确认完成的分片。
6. 一个对象多属性优先合并物理读取；不同对象可并行，但需考虑共享数据源的限流。
7. OAG Index Import 的 Embedding/向量写入资源与 OAC 抽取资源隔离。
8. 指标至少包括：批次/对象耗时、OMS 绑定耗时、连接建立耗时、源端读取 QPS、抽取行数、去重行数、CSV 字节数、MinIO 上传耗时、notice 重试次数、对象失败率和资源峰值。

---

## 11. 安全与数据治理

- OAG→OAC、OAC→OMS、OAC→OAG 使用服务身份认证，租户 ID 必须贯穿全链路。
- OAC 只读取 `retrieval.enabled=true` 且通过 OMS 绑定校验的字段。
- 数据源使用只读最小权限账号；物理表/列来自 OMS，不允许请求方自由指定。
- 数据源凭据只以 Secret 引用方式管理，不进入日志、CSV 或 notice Body。
- MinIO Bucket 必须 allowlist；ObjectKey 按 tenant/ontology/batch/object/task 隔离。
- 业务字段值可能包含敏感数据，日志只记录计数、摘要和脱敏错误，不记录完整原始 value。
- OAG 根据当前 ontologyVersion 校验 `property_id/property_name`、`object_type_id/object_type_name` 一致性；OAC 不得用 display/别名替代规范名称。

---

## 12. 验收与测试方案

### 12.1 功能测试

| 编号 | 测试场景 | 预期结果 |
|---|---|---|
| F01 | 对象下属性 `retrieval.enabled=true` | 页面展示且允许选择 |
| F02 | 对象下属性 `retrieval.enabled=false` | 页面不展示、不能选择；OAG/OAC 直连接口也拒绝 |
| F03 | 属性属于其他对象 | OAG/OAC 返回 `PROPERTY_OBJECT_MISMATCH` |
| F04 | 一个对象选择多个属性 | OAC 一次解析多个绑定，输出同一对象 CSV 文件组 |
| F05 | 一次请求多个对象 | OAC 一个批量任务接收，按对象分别抽取、生成文件并通知 |
| F06 | 同一对象数据量超过分片阈值 | 生成多个 part 文件，在一次该对象 notice 的 `files[]` 中提交 |
| F07 | 抽取结果为 0 行 | 生成 Header-only CSV，`rowCount=0`，notice 正常注册 |
| F08 | 一个对象数据源失败、另一个成功 | 批次 `PARTIAL_FAILED`；成功对象正常 notice，失败对象保留错误码 |
| F09 | notice 请求超时后重试 | 相同请求幂等返回原 OAG Task，不重复建任务 |
| F10 | 相同 triggerTaskId 提交不同 SHA-256 | OAG 返回 `409 IDEMPOTENCY_CONFLICT` |
| F11 | CSV Header 顺序/字段错误 | OAG Task 失败，返回 `CSV_HEADER_MISMATCH` |
| F12 | MinIO 文件被覆盖或 SHA 不一致 | OAG 校验失败，不进入 Embedding |
| F13 | OMS ontologyVersion 变化 | OAC 拒绝混用版本，要求重新创建任务 |
| F14 | 数据源连接失败/超时 | 对象级失败，受控退避，不影响其他对象 |

### 12.2 性能测试

- 单对象 1、5、20、50 个语义属性；
- 单批次 1、10、50、100 个对象；
- 同表多列绑定、跨表绑定、跨数据源绑定；
- 不同数据量：1 万、10 万、100 万、1000 万源数据行；
- 不同 `maxRowsPerFile` 与 Multipart 分片大小；
- 并发批次和单批次多对象并发；
- 观察 OAC Heap/Direct Memory、数据源连接池、MinIO 带宽、CPU、文件上传重试率。

### 12.3 一致性与恢复测试

- OAC 上传 CSV 后进程重启；
- notice 请求发送前/发送中/发送后网络断开；
- OAG 接受 notice 后 OAC 未收到响应；
- 单对象多分片只上传部分成功；
- 一个对象 notice 成功、另一个对象 notice 失败；
- OAG Task 恢复后按 `objectKey + size + sha256` 校验文件身份；
- FULL_REPLACE 批次部分对象失败时不得提前发布 Generation。

---

## 13. 最终方案约束

1. 页面选择器唯一依据为 `Property.retrieval.enabled=true`，不再展示或判断标识/名称角色。
2. OAG 必须先创建并持久化对象级 Task，再调用 OAC；每个对象 Task 对应一个 ObjectType 和一个或多个 Property。
3. OAG 一次调用 OAC，OAC 一次接收多个对象及属性列表。
4. OAC 通过 OMS 批量解析 binding 和数据源引用，独立校验语义字段开关和对象属性归属。
5. OAC 按对象输出 CSV 文件组，一个对象的多个属性以多行记录写入；超大对象可产生多个分片。
6. CSV 遵循 §7.1 与 OAG `INSTANCE_VALUE` 规范。V1 使用七列表头，V2 在每个文件的 notice 参数中传入完整 `scope/op`，CSV 表头为 `value`。
7. OAC 上传文件后按对象分别调用 OAG 既有 `index-data/notice`，每次只绑定一个 `triggerTaskId`。
8. notice 的 `requestId`、文件 Key、size、SHA-256 在重试时保持不变；文件不可覆盖。
9. OAC 抽取成功/通知成功不等于索引成功，最终状态以 OAG Task 为准。
10. 现有 notice 的 `FULL_REPLACE` 和 `CLEAR` 作用于整个本体，指定对象属性的导入采用 `INCREMENTAL`。原型演示的局部全量替换和按属性清理分别使用 OAG 范围操作 `SCOPED_REPLACE`、`SCOPED_CLEAR`，生产对接见 §4.3–4.4。
11. OAC 不负责 Embedding、GaussVector/OpenSearch 写入、Generation 发布；OAG 对最终索引一致性负责。

> **一句话总结：OAG 将已校验的对象属性范围一次性提交给 OAC；OAC 基于 OMS binding 和数据源连接按对象抽取多个语义字段，生成不可变 CSV 并上传 MinIO，再逐对象调用既有 notice 绑定原 OAG Task，最终由 OAG 完成向量化、双写和发布。**