
---

> 版本：V6.9  
> 日期：2026-12-05  
> 文档定位：OAG 本体语义索引管理、混合语义检索、本体对象投影与子图构建的正式设计规范。  
> 设计范围：覆盖索引模型与构建、OAC/MinIO 数据接入、Entity Extraction / Entity Linking、Lexical + Dense 混合召回、Weighted RRF、LLM 精排、PathProbePlan、nGQL/图算法执行以及最终结果返回。

---

## 文档结构

1. 设计目标、术语与总体架构  
2. 数据模型与语义索引结构  
3. 语义索引管理：构建、数据接入、任务、MinIO 与一致性  
4. 实体提取、Entity Linking 与 6 路混合召回  
5. LLM 精排与最终语义检索结果  
6. 本体对象投影、子图策略、路径探测、nGQL 与最终返回  
7. 性能、配置、可观测性、评测与迁移

阅读规则：第 2 章按“总体规则 → 本体对象 → 枚举元素 → 实例元素 → 统一治理”组织；第 3 章按“职责/接入 → API → 文件协议 → Task → Pipeline → Checkpoint → 一致性 → 恢复/性能”组织；其他章节保留“核心设计 + 详细设计与实现”。同一主题只保留一处权威定义。

---

# 1. 设计目标、术语与总体架构

---

## 1.0 核心设计

---

### 1.1 设计目标

OAG 同时承担两类核心能力：

1. **语义检索**：把自然语言中的 ObjectType、Property、Enum Value、Instance Value 对齐到真实本体元素；
2. **本体子图构建**：在真实图拓扑上把被选中的本体对象连接成可被 Agent/LLM 消费的业务子图，并输出生成查询所需的值语义映射。

设计目标：

- 支持 ObjectType / Property / Enum Value / Instance Value 四类语义证据；
- 支持 OpenSearch 关键词模糊 + GaussVector Dense 混合召回；
- 按 Semantic Unit 类型分别执行 Weighted RRF：ObjectType/Property 使用本体定义 2 路融合，Value 使用 Enum/Instance 4 路融合；
- 使用 LLM 只做候选消歧与精排，不让 LLM 发明本体 ID；
- 使用 GraphTopologyCache + JGraphT/NebulaGraph 完成子图路径规划；
- `minimal / khop / component` 统一转换为 `PathProbePlan`，通过 Loop 执行；
- 最终返回 ObjectType、Property、Relationship、RelationshipProperty、Function、Action；
- 最终返回中补充 `semanticExtensions.valueMappings`，稳定表达 **用户原始值 → 标准真实值 → Property → ObjectType**，直接辅助下游 Agent/LLM 生成过滤条件与查询语句；
- 动态 Enum/Instance 的索引构建协议统一、可恢复、可观测、可压测。

### 1.2 术语统一

| 术语 | 定义 |
|---|---|
| 本体对象 | ObjectType / Property |
| 枚举元素 | Enum Value |
| 实例元素 | 真实 Instance Value |
| Semantic Unit | Query Understanding 后的一个检索语义单元 |
| Seed | 经 Entity Linking + LLM 精排后参与图构建的本体对象 |
| Supporting Hit | 支撑某个 Seed 的 Enum/Instance/同义词等具体命中证据 |
| Core Graph | 只由 ObjectType/Property/Relationship 等本体拓扑元素组成的路径计算图 |
| semanticExtensions | 最终响应中面向查询生成的确定性语义扩展 |

历史代码中的 `anchor/seed/metadata/instance` 可在兼容期存在，但新接口、新文档和新类统一使用上述语义。

### 1.3 本体子图检索五阶段主流程

```mermaid
flowchart TD
    Q[用户 Query] --> EE[① 实体提取 Entity Extraction<br/>ObjectType / Properties / Values]
    EE --> EL[② 实体链接 Entity Linking<br/>本体对象/枚举元素/实例元素<br/>Lexical + Dense + Weighted RRF]
    EL --> GS[③ 子图检索策略<br/>minimal / khop / component]
    GS --> PLAN[PathProbePlan<br/>统一策略抽象 + Loop 执行]
    PLAN --> NQ[④ nGQL / 图算法参数生成]
    NQ --> GE[图查询 / 图算法执行]
    GE --> RG[⑤ 结果生成]
    RG --> OUT[ObjectType / Property / Relationship<br/>RelationshipProperty / Function / Action<br/>semanticExtensions.valueMappings]
```

阶段边界：

- Entity Extraction 只识别用户表达，不猜真实本体 ID；
- Entity Linking 负责把文本/值映射到真实本体与真实值；
- 图策略只在真实本体对象上规划；
- nGQL/图算法生成不重新做语义实体识别；
- 结果阶段把值归属关系投影为 `semanticExtensions`。

### 1.4 总体架构

[数据准备和消费](https://clouddragon.huawei.com/cloudmodeling/myspace/diagram?diagramId=4bf33e1218a74f538b53372709aee443)![数据准备和消费](https://cloudmodelingapi.tools.huawei.com/cloudmodelingdrawiosvr/d/3d10fb30d2974725840b2dd6e594c0b4?t=1788680164062)

如下流程包括：创建语义索引-->子图检索

```mermaid
flowchart LR
    OMS[OMS 本体资产] --> IDX[OAG Index Build]
    OAC[OAC] --> M[MinIO CSV]
    BUS[DataSync/业务服务] --> M
    M --> IDX
    IDX --> GV[GaussVector]
    IDX --> OS[OpenSearch]

    Q[Query] --> QU[Query Understanding / extractedEntities]
    QU --> ROUTE{Semantic Unit 类型}
    ROUTE --> OD[ObjectType / Property<br/>本体定义 2 路]
    ROUTE --> VAL[Value<br/>Enum + Instance 4 路]
    GV --> OD
    OS --> OD
    GV --> VAL
    OS --> VAL
    OD --> ORRF[OntologyDefinition<br/>2 路 Weighted RRF]
    VAL --> VRRF[Value<br/>4 路 Weighted RRF]
    ORRF --> LR[LLM Rerank]
    VRRF --> LR
    LR --> P[SeedNodeProjector]
    P --> G[GraphTopologyCache / NebulaGraph]
    G --> S[minimal / khop / component]
    S --> PP[PathProbePlan + Loop]
    PP --> N[nGQL / Graph Probe]
    N --> RES[GraphSearchResponse]
```

关键原则：**索引语义与图拓扑职责分离**。GaussVector/OpenSearch 负责“找对本体对象和值”，NebulaGraph/JGraphT 负责“把本体对象连接成正确子图”。

---

---

## 1.1 详细设计与实现

---

围绕软件、SEC、AMS等业务场景，明确实例值语义索引需求范围，确定语义索引内容全景如下：

| 本体元素             | 自身语义化内容     | 同义词语义化 | 多语言(小语种)语义化       |
| ---------------- | ----------- | ------ | ----------------- |
| 对象类型（ObjectType） | 名称、显示名称、描述  | 名称同义词  | 多语言名称、显示名称、描述及同义词 |
| 属性（Property）     | 名称、显示名称、描述  | 名称同义词  | 多语言名称、显示名称、描述及同义词 |
| 枚举（Enum）         | 枚举值、显示名称、描述 | 枚举值同义词 | 多语言显示名称、描述及同义词    |
| 实例数据（Instance）   | 实例值         | 实例值同义词 | × 不配置多语言          |


### 1.1 设计目标与边界

OAG 同时承担索引构建、语义检索和本体子图构建三类能力。检索数据模型统一为三个业务层次：

```text
本体对象（Ontology Object）
  = ObjectType / Property

枚举元素（Enum Element）
  = Enum Value

实例元素（Instance Element）
  = 真实 Instance Value
```

三类名称在索引、Entity Linking、RRF、精排和结果解释中保持一致。历史 API/代码中的 `seed*`、`metadata*` 字段可以在兼容层继续读取，但新设计文档统一使用“本体对象 / 枚举元素 / 实例元素”的逻辑术语。

### 1.2 子图端到端总体架构

```mermaid
flowchart TD
    Q[用户原始问题] --> EE[Entity Extraction<br/>extractedEntities]
    EE --> SU[OBJECT_TYPE / PROPERTY / VALUE<br/>Semantic Units]
    SU --> ROUTE{按 Semantic Unit 类型路由}

    subgraph OD[本体定义 2 路]
      OL[OpenSearch<br/>Keyword Fuzzy]
      ODV[GaussVector<br/>Dense]
    end

    subgraph VV[值 4 路]
      EL[Enum OpenSearch<br/>Keyword Fuzzy]
      ED[Enum GaussVector<br/>Dense]
      IL[Instance OpenSearch<br/>Keyword Fuzzy]
      ID[Instance GaussVector<br/>Dense]
    end

    ROUTE -->|OBJECT_TYPE / PROPERTY| OL
    ROUTE -->|OBJECT_TYPE / PROPERTY| ODV
    ROUTE -->|VALUE| EL
    ROUTE -->|VALUE| ED
    ROUTE -->|VALUE| IL
    ROUTE -->|VALUE| ID

    OL --> ORRF[OntologyDefinitionFusion<br/>2 路 Weighted RRF]
    ODV --> ORRF
    EL --> VRRF[ValueFusion<br/>4 路 Weighted RRF]
    ED --> VRRF
    IL --> VRRF
    ID --> VRRF

    ORRF --> COARSE[Entity Linking 粗排候选]
    VRRF --> COARSE
    Q --> RC[RerankContextBuilder]
    COARSE --> RC
    SU --> RC
    RC --> LLM[LLM Fine Ranker]
    LLM --> RESULT[Final Retrieval Results]

    RESULT --> SP[SeedNodeProjector]
    SP --> SG[SubgraphBuilder]
    SG --> CORE[Ontology Core Subgraph]

    RESULT --> EXT[Semantic Extension Assembler]
    CORE --> EXT
    EXT --> OUT[检索结果 + 本体子图 + 语义扩展]
    OUT --> CYPHER[下游 LLM / Cypher]
```

运行阶段统一为：

```text
阶段0：索引构建 / Bulk Import
阶段1：Query Understanding / Semantic Units
阶段2：按类型混合召回（ObjectType/Property 2 路，Value 4 路）
阶段3：分类型 Weighted RRF 粗排（本体定义 2 路 / Value 4 路）
阶段4：LLM 精排
阶段5：检索结果 → 本体对象投影
阶段6：minimal / khop / component 子图构建
阶段7：语义扩展与 Cypher 上下文组装
```

核心边界：

> **检索层返回“命中的对象本身”，图算法只消费 ObjectType / Property 本体对象。**


#### 1.2.1 本体子图检索五阶段主流程

对外统一把运行链路抽象为五个阶段，现有更细的“召回/RRF/精排/投影”仍作为阶段 ② 内部实现，不改变已有章节顺序：

```mermaid
flowchart TD
    Q[用户 Query] --> EE[① 实体提取 Entity Extraction<br/>ObjectType / Properties / Values]
    EE --> EL[② 实体链接 Entity Linking<br/>本体对象/枚举元素/实例元素<br/>Lexical + Dense + Weighted RRF]
    EL --> GS[③ 子图检索策略<br/>minimal / khop / component]
    GS --> PLAN[PathProbePlan<br/>统一策略抽象 + Loop 执行]
    PLAN --> NQ[④ nGQL / 图算法参数生成]
    NQ --> GE[图查询 / 图算法执行]
    GE --> RG[⑤ 结果生成]
    RG --> OUT[ObjectType / Property / Relationship<br/>RelationshipProperty / Function / Action]
```

阶段边界：

1. **实体提取**只回答“用户提到了哪些对象、属性和值”，正式结构见 [extractedEntities / 实体提取设计方案](./OAG语义子图检索接口extractedEntities结构设计方案.md)；
2. **实体链接**把业务表达链接到真实本体对象，并用枚举/实例命中作为语义证据；
3. **子图策略**只消费已解析的 ObjectType/Property terminal，生成可执行 `PathProbePlan`；
4. **nGQL 生成**只负责把 Plan 翻译成参数化图查询或图算法入参，不承载语义判断；
5. **结果生成**把执行结果还原为稳定 API 结构，并按开关扩展 Function/Action。

业务扩展原则：新增业务图策略时实现统一 Strategy SPI 生成 `PathProbePlan`，而不是在 Entity Linking 或 nGQL Assembler 中硬编码业务分支。

### 1.3 与现有 OAG 代码的兼容基线

当前代码已经形成以下主链路：

```text
graphSearchV3()
  └─ performGraphSearchOptimized()
       ├─ interpretQueryIntent()
       ├─ getSeedIds()
       │    ├─ vectorService.searchOntologyByQuery()
       │    ├─ elasticSearchRestRepository.searchOntologyByQuery()
       │    └─ hybridRecallHelper.hybridRecall()
       ├─ loadAllEdges()
       └─ subgraphQuery()
            ├─ getPathInfos()
            │    ├─ computePairwiseShortestPaths()
            │    └─ computePairwiseNumPaths()
            │          └─ findAllPath()
            └─ buildMstSubgraph() / buildAllSubgraph()
```

现有请求参数主要包括：

```text
graphExpansionStrategy = minimal
hopLimit = 3
seedRetrievalMode = vector
topK = 3
includeFunctions = 0
includeActions = 0
```

当前设计不要求一次性替换现有链路，而是在现有类和接口上渐进演进：

```text
现有 getSeedIds()
    ↓
SearchDispatcher
    ↓
SemanticCandidateNormalizer
    ↓
Weighted RRF 本体对象分组
    ↓
LLM Fine Ranker
    ↓
Final Semantic Matches
    ├─ ObjectType / Property（name/display/description/synonyms 命中）
    ├─ Enum Value（value/name/display/description/synonyms 命中）
    └─ Instance Value（value/synonyms 命中）
    ↓
SeedNodeProjector
    ↓
最终图构建本体对象
```

现有 `seedIds` / `seedNodes` 仍然可以作为**图构建本体对象兼容字段**保留，但不能再代表完整检索结果；完整检索结果由新增的 `retrievalResults` 表达。

现有 `subgraphQuery()`：

```text
保留 external strategy 名称
    ↓
minimal / khop / component
    ↓
内部支持 legacy / enhanced 两套算法
```

因此本次调整不改变三种图算法的边界，只改变“检索输出是什么”以及“何时投影成 本体对象”。

---


### 1.4 核心设计原则

#### 设计原则 1：三张表分别表达三类稳定实体

```text
t_oag_{ontology_id}
  → ObjectType / Property

t_oag_enum_{ontology_id}
  → Enum Value

t_oag_instance_{ontology_id}
  → Instance Value
```
#### 设计原则 2：Core Graph 与检索字段分离

```text
图算法：ObjectType / Property / Relation
检索字段：enum value / instance value
```

Enum/Instance 都可以帮助形成最终语义结果，但不直接成为最短路径、K-hop、Connected Component 的拓扑节点。

---

# 2. 数据模型与语义索引结构

本章只定义 OAG 语义索引的**数据模型、向量化规则、全文索引规则和物理存储结构**。索引构建任务、MinIO、Checkpoint、FULL_REPLACE / INCREMENTAL 等生命周期机制统一在第 3 章定义。

整体按照三类稳定语义实体组织：

```text
本体对象：ObjectType / Property
枚举元素：Enum Value
实例元素：Instance Value
```

三类数据分别建立 GaussVector 向量索引和 OpenSearch 全文索引；两种存储使用同一业务语义和稳定业务键，在检索层统一归一化为 SearchHit。

---

## 2.1 总体索引模型

### 2.1.1 三类物理索引与统一命名

| 逻辑类型 | GaussVector 表 | OpenSearch Index | Owner | 索引粒度 | 稳定业务键 |
|---|---|---|---|---|---|
| 本体对象 | `t_oag_{ontology_id}` | `t_oag_{ontology_id}` | OAG | 1 个 ObjectType / Property 1 条记录 | `id` |
| 枚举元素 | `t_oag_enum_{ontology_id}` | `t_oag_enum_{ontology_id}` | OAG | 本体内每个 (enum_type_id, enum_value_id) 1 条记录，归属见 §2.4.6 | (enum_type_id, enum_value_id) |
| 实例元素 | `t_oag_instance_{ontology_id}` | `t_oag_instance_{ontology_id}` | OAG；业务侧提供源数据 | 1 个 Property 下去重后的 1 个 Instance Value 1 条记录 | `object_type_id + property_id + normalized(value)` |

三类数据保持物理隔离，主要原因：

```text
数据规模不同
更新频率不同
ANN 算法和参数不同
数据 Owner / 来源不同
TopK / similarityThreshold 不同
容量与分表策略不同
```

### 2.1.2 统一索引处理链路

```text
OMS / OAC / Business Data
        ↓
Schema / Ontology Mapping
        ↓
Normalize + Synonym Flatten + Dedup
        ↓
┌──────────────────────────┬──────────────────────────┐
│ EmbeddingInputBuilder    │ LexicalDocumentBuilder   │
│ BGE-M3 / 1024 dim        │ BM25                     │
└────────────┬─────────────┴─────────────┬────────────┘
             ↓                           ↓
        GaussVector                 OpenSearch
             └────────────┬──────────────┘
                          ↓
                 SearchHit Normalizer
```

统一原则：

1. GaussVector 和 OpenSearch 必须使用同一条业务记录的相同 `id / property_id / object_type_id / value / synonyms` 语义；
2. Dense 与 Lexical 的差异只体现在索引方式和查询方式，不允许形成两套业务数据模型；
3. 同一业务键重复导入只能覆盖原记录，不能产生重复向量或重复全文文档；
4. Enum / Instance 可以成为最终语义检索结果，但不直接成为 Core Graph 路径算法顶点。

### 2.1.3 Core Graph 与语义索引边界

```text
语义索引负责：
ObjectType / Property / Enum Value / Instance Value 的语义定位

Core Graph 负责：
ObjectType / Property / Relationship 的拓扑连接
```

Enum / Instance 命中后，通过 `property_id + object_type_id` 投影回 Property / ObjectType，再进入子图算法。Synonym 只作为所属业务记录的检索字段，不建立独立图节点或独立物理索引记录。

---

## 2.2 公共建模与检索规则

### 2.2.1 多语言字段规则

本体对象和 Enum Value 的 Display / Description 使用固定槽位：

```text
固定语言：zh + en
额外语言：lang_1 + lang_2
总计最多 4 种语言
```

对应物理字段：

```text
display_zh
display_en
display_lang_1
display_lang_2

description_zh
description_en
description_lang_1
description_lang_2
```

规则：

- `lang_1 / lang_2` 是 ontology 级可配置语言槽位，不把具体小语种语言码写死到数据库 Schema；
- 未配置的语言槽位保持 NULL / 空值；
- Instance Value 不配置 `display_* / description_*` 多语言列；
- 不通过不断增加 `display_xx / description_xx` 列扩展语言数量。

### 2.2.2 OMS SynonymType 到 OAG `synonyms` 的统一表达

OMS 继续保留结构化、多语言 SynonymType：

```json
{
  "id": "term-color-synonyms",
  "synonyms": {
    "zh": ["颜色", "色彩", "色泽"],
    "en": ["Color", "Colour"],
    "es": ["Color"]
  }
}
```

OMS 源模型约束：

```text
synonyms 最多 3 个 language key
language key 不固定
每个 language 可包含多个 synonym
language key 使用 BCP 47 风格，例如 zh / en / es / es-MX / pt-BR
```

进入 OAG 后不保存 language Map，而统一平铺成 LF String：

```text
颜色
色彩
色泽
Color
Colour
```

转换规则：

```text
SynonymType.synonyms(language → values[])
  ↓
zh / en 存在时优先，其余 language tag 按字典序
  ↓
语言内保持源数组顺序
  ↓
trim / Unicode normalize / 去空
  ↓
按规范化值去重，保留第一次出现的原文
  ↓
LF join
  ↓
synonyms TEXT/String
```

传输到 JSON / CSV 时可使用字面量 `\n`：

```json
{
  "synonyms": "颜色\n色彩\n色泽\nColor\nColour"
}
```

关键边界：

1. OMS 保留多语言源结构，OAG 热索引只保留 LF 平铺 String；
2. GaussVector / OpenSearch / REST Batch / CSV 使用同一个 `synonyms` 物理表达；
3. SynonymType 不建立独立向量记录或独立全文记录；
4. SynonymType 自身的 `name / display / description` 不重复拼入所属实体 Embedding；
5. OAG 不建立 `synonyms.zh / synonyms.en / synonyms.<language>` dynamic object。

### 2.2.3 文本规范化规则

规范化属于索引构建和查询处理逻辑，不额外增加 `normalized_*` 持久化字段：

```text
trim
Unicode normalize
casefold（适用语言）
连续空白归一
全半角归一
```

`name / value / display / description` 保留原始业务文本；规范化值只用于去重、业务键比较、Exact 匹配和幂等判断。

`SynonymFlattener` 额外执行：

```text
CRLF / CR → LF
按 LF split
trim
去空行
按规范化值去重并保留首次出现原文
重新 LF join
```

## 2.3 本体对象索引：ObjectType / Property

本体对象使用同一张物理表，通过 `type` 区分 ObjectType 和 Property。

### 2.3.1 GaussVector / OpenSearch 数据结构

```text
t_oag_{ontology_id}
```

| 字段                   | GaussVector 类型       | OpenSearch 类型      |  非空 | 说明                                      |
| -------------------- | -------------------- | ------------------ | --: | --------------------------------------- |
| `vector`             | `DOUBLE[]`           | -                  |   ✔ | BGE-M3 1024 维向量，仅 GaussVector 保存        |
| `type`               | `INT`                | `integer`          |     | 0 ObjectType；1 Property                 |
| `id`                 | `VARCHAR(256 CHAR)`  | `keyword`          |   ✔ | ObjectType / Property 全局唯一 ID，也是业务键     |
| `parent_id`          | `VARCHAR(256 CHAR)`  | `keyword`          |     | Property 所属 ObjectType.id；ObjectType 可空 |
| `name`               | `VARCHAR(256 CHAR)`  | `keyword + text`   |     | 本体真实名称，支持 Exact / BM25                  |
| `display_zh`         | `VARCHAR(512 CHAR)`  | `keyword + text`   |     | 中文显示名                                   |
| `display_en`         | `VARCHAR(512 CHAR)`  | `keyword + text`   |     | 英文显示名                                   |
| `display_lang_1`     | `VARCHAR(512 CHAR)`  | `keyword + text`   |     | 第 1 个额外语言显示名                            |
| `display_lang_2`     | `VARCHAR(512 CHAR)`  | `keyword + text`   |     | 第 2 个额外语言显示名                            |
| `description_zh`     | `VARCHAR(1024 CHAR)` | `text`             |     | 中文描述                                    |
| `description_en`     | `VARCHAR(1024 CHAR)` | `text`             |     | 英文描述                                    |
| `description_lang_1` | `VARCHAR(1024 CHAR)` | `text`             |     | 第 1 个额外语言描述                             |
| `description_lang_2` | `VARCHAR(1024 CHAR)` | `text`             |     | 第 2 个额外语言描述                             |
| `synonyms`           | `TEXT`               | `text multi-field` |     | LF 分隔同义词；主字段 Exact，`.bm25` 全文检索         |

Schema 必须逐语言列展开，不使用 `display_zh/en/lang_1/lang_2` 或 `description_zh/en/lang_1/lang_2` 这种合并字段定义。

### 2.3.2 向量化内容和规则

Embedding 文本固定按以下顺序拼接：

```text
{name}
{display_zh}
{display_en}
{display_lang_1}
{display_lang_2}
{description_zh}
{description_en}
{description_lang_1}
{description_lang_2}
{synonyms}
```

规则：

1. 使用 BGE-M3，向量维度 1024；
2. 空字段直接跳过，不写占位字符串；
3. `{synonyms}` 使用 2.2.2 生成的 canonical LF String；
4. SynonymType 自身 `name / display / description` 不重复加入 Embedding；
5. Property 不额外强制拼接所属 ObjectType 名称，避免父对象语义重复注入；
6. Embedding Batch、重试等属于第 3 / 7 章工程配置，不进入 Schema。

### 2.3.3 全文索引内容和规则

OpenSearch 检索字段：

```text
Exact / Filter:
  id
  type
  parent_id
  name.keyword
  display_*.keyword
  synonyms

BM25 / Phrase:
  name
  display_*
  description_*
  synonyms.bm25
```

推荐优先级：

```text
id / name / display exact
> synonyms line-exact
> name / display phrase/BM25
> synonyms.bm25
> description BM25
```

Property 检索时使用 `type=1 + parent_id=<ObjectType.id>` 约束所属 ObjectType 范围，避免跨 ObjectType 错挂 Property。

### 2.3.4 索引存储具体实现

GaussVector：

```text
ANN：GsIVFFLAT
Distance：COSINE
适用规模：约 1*10^4 ～ 2*10^6
IVF_NLIST 推荐初值：4 * sqrt(N)
N = 当前物理表实际记录数
```

OpenSearch：

```text
_id = id
业务过滤字段：type / parent_id
全文字段：name / display_* / description_* / synonyms
```

GaussVector 与 OpenSearch 都以 `id` 做幂等覆盖和删除定位。

### 2.3.5 注意事项

- Property → ObjectType 优先使用 `parent_id`，并由 GraphTopologyCache / `has_property` 做拓扑校验；
- `synonyms` 是所属 ObjectType / Property 的内嵌字段，不建立独立 synonym 记录；
- 不再使用扁平 `i18n_content`，也不建立 `synonyms.*` dynamic template；
- `name / display / description / synonyms` 负责语义召回，`id / parent_id / type` 负责确定性身份和归属。

---

## 2.4 枚举元素索引：Enum Value

t_oag_enum_{ontology_id} 承载本体模型中被 Property 引用的 EnumValue，不把 EnumType 管理对象单独建成另一类索引记录；但每条 EnumValue 父记录必须保存其所属 EnumType 的 id、name、display 和 description，作为类型过滤、语义消歧和 Embedding 上下文。

**核心数据模型：一个 EnumType 下的一个 EnumValue 对应一条唯一父记录，包含一组对象属性引用。**

~~~text
EnumType
  ├── enum_type_id
  ├── enum_type_name
  └── EnumValue[]
        ├── enum_value_id
        ├── value
        ├── defaultDataValue
        ├── vector
        └── property_bindings[]
              ├── object_type_id
              ├── object_type_name
              ├── property_id
              └── property_name
~~~

父记录唯一身份为 (enum_type_id, enum_value_id)，不以 value 文本或 EnumType.name 作为主键。相同 value 出现在不同 EnumType 时分别建记录；同一 EnumValue 被多个 Property 引用时，所有绑定聚合到同一父记录。defaultDataValue 与 EnumValue 身份绑定，保存在父记录，不得放入 property_bindings[]。


### 2.4.1 数据来源与归属展开

索引展开链路：

~~~text
Property.referenceEnumId
  → EnumType.id / EnumType.name / EnumType.display / EnumType.description
  → Property.id / Property.name
  → Property 所属 ObjectType.id / ObjectType.name
  → EnumType.values[].id / value / defaultDataValue / description
  → EnumValue.refSynonymTypeId
  → SynonymType.synonyms
  → SynonymFlattener
  → OntologyMappingValidator 校验 EnumType / Property / ObjectType 身份与归属
  → 按 (enum_type_id, enum_value_id) 聚合
  → t_oag_enum_{ontology_id}
~~~

源数据通常以“一行 EnumValue + 一组对象属性引用”的形式交付。该输入行是**来源绑定记录**，不是最终物理索引行：同一个 (enum_type_id, enum_value_id) 被多个 Property 引用时，来源文件可以有多行；OAG 必须先完成类型身份、属性归属、编码一致性校验和绑定去重，再写入唯一父记录。

| 来源字段 | 来源行要求 | 聚合后的目标位置 | 说明 |
|---|---:|---|---|
| enum_type_id | 必填 | 父记录 enum_type_id | EnumType.id；确定性类型身份 |
| enum_value_id | 必填 | 父记录 enum_value_id | EnumType.values[].id；EnumValue 原生 ID，必须持久化 |
| enum_type_name / display_* / description_* | OAG 从权威本体元数据获取；来源可携带但须校验 | 父记录类型级字段 | EnumType 语义上下文；name 不是主键 |
| value | 必填 | 父记录 value | EnumValue.value；标准业务文本，不是唯一键 |
| defaultDataValue | 可选 | 父记录 defaultDataValue | 与当前 enum_identity 绑定的数据库原始编码；同一身份的来源必须一致 |
| ordinal / isDefault | 可选 | 父记录 ordinal / is_default | 枚举顺序和默认值标记；不放入绑定列表 |
| property_id | 必填 | property_bindings[].property_id | 引用该 EnumType 的 Property.id，确定性归属键 |
| property_name | 必填 | property_bindings[].property_name | Property 权威 name 的索引快照 |
| object_type_id | 必填 | property_bindings[].object_type_id | Property 所属 ObjectType.id，确定性归属键 |
| object_type_name | 必填 | property_bindings[].object_type_name | ObjectType 权威 name 的索引快照 |
| enum_value_description_* / synonyms | 可选 | 父记录公共字段，或绑定级差异字段 | EnumValue 描述和同义词，按 §2.4.6 归并 |
| vector | 不从来源文件提供 | 父记录 vector | OAG 对每个唯一 enum_identity 生成一次 1024 维向量 |

**数据来源与名称校验：**

~~~text
OMS 静态 Enum
  → OAG 读取 EnumType.id / name / display / description
  → 读取 values[].id / value / defaultDataValue
  → 解析 Property.referenceEnumId 和 ObjectType 归属

MinIO notice 动态 Enum
  → OAC / DataSync / 业务生产者在 CSV 中提供
     enum_type_id + enum_value_id
     + property_id + property_name + object_type_id + object_type_name
     + value + defaultDataValue

两类来源
  → OntologyMappingValidator
  → 校验 enum_type_id 对应当前 EnumType
  → 校验 enum_value_id 属于该 EnumType.values[]
  → 校验 Property 引用的 EnumType ID 与当前父记录一致
  → 校验 Property.id ↔ Property.name
  → 校验 ObjectType.id ↔ ObjectType.name
  → 校验 Property 确实属于 ObjectType
  → 校验同一 enum_identity 的 value / defaultDataValue 一致性
  → 按复合身份聚合并写入 GaussVector + OpenSearch
~~~

notice CSV 中 EnumType / EnumValue ID 缺失、ID 无法解析、EnumValue 不属于指定 EnumType、ID/Name 不一致或 Property 不属于指定 ObjectType，均属于数据质量错误，不允许 OAG 在线静默补齐后继续写入；调用方必须修正源数据后重新提交。EnumType.name / display / description 以当前本体模型为权威来源，来源侧若重复携带，仅用于一致性校验。

values[].id 必须映射为父记录 enum_value_id 并持久化，不能只作为临时追踪字段。EnumType.defaultValue 是 values[] 中某个 EnumValue 的引用，不额外生成记录。SearchHit 层的 recordType=ENUM_VALUE 由 Normalizer 统一补充，不要求为此增加物理 type 字段。


### 2.4.2 向量化内容和规则

每个 enum_identity = (enum_type_id, enum_value_id) 只生成一个向量。Embedding 输入由 EnumType 类型级语义与 EnumValue 自身语义共同组成，使相同 value 在不同 EnumType 下形成不同语义向量。

建议输入：

~~~text
EnumValue: {value}
EnumType Name: {enum_type_name}
EnumType Display: {enum_type_display_zh} {enum_type_display_en}
EnumType Description: {enum_type_description_zh} {enum_type_description_en}
EnumValue Description: {enum_value_description_zh} {enum_value_description_en}
EnumValue Synonyms: {synonyms}
~~~

规则：

1. **Value First**：真实 value 放在首行，保证标准枚举值仍是主要语义中心；
2. EnumType name / display / description 作为类型上下文参与 Embedding，用于区分跨 EnumType 的同名值；
3. EnumValue description / synonyms 用于增强自然语言和多语言召回；
4. synonyms 使用 LF 平铺 String；
5. 不构造 synonyms_value / synonyms_description，不追加 SynonymType 自身 name / display / description；
6. enum_type_id、enum_value_id 是确定性身份，不拼入 Embedding；
7. defaultDataValue 是数据库原始编码，不拼入 Embedding；ordinal / is_default 也不拼入；
8. property_name / object_type_name 保存为归属上下文，但不拼入共享 Value Embedding，避免同一 EnumValue 因多个引用产生向量语义漂移；
9. 只有父记录公共 EnumType / EnumValue 语义文本参与 Embedding；绑定级差异文本只用于对应绑定的 Lexical 匹配；
10. 空字段跳过，不写占位值；
11. EnumValue 自身 value / description / synonyms 变化时重算对应向量；EnumType name / display / description 变化时，重算该 EnumType 下受影响的 EnumValue 向量；仅绑定增删或 ObjectType / Property 名称快照更新不改变向量输入。


### 2.4.3 全文索引内容和规则

OpenSearch 采用父文档 + nested property_bindings 的结构。父级字段承载 EnumType 语义、唯一 EnumValue 及公共语义文本；property_bindings 承载多组对象属性归属和必要的绑定级差异文本。

~~~text
Parent exact / filter / return:
  enum_type_id
  enum_type_name.keyword
  enum_value_id
  value.keyword
  defaultDataValue
  ordinal
  is_default
  property_bindings[].property_id
  property_bindings[].property_name
  property_bindings[].object_type_id
  property_bindings[].object_type_name

Parent BM25 / Phrase:
  enum_type_name
  enum_type_display_*
  enum_type_description_*
  value
  enum_value_description_*
  synonyms.bm25

Nested BM25 / Phrase (only when binding-specific text exists):
  property_bindings[].display_*
  property_bindings[].description_*
  property_bindings[].synonyms
~~~

规则：

1. enum_type_id / enum_value_id 使用 keyword，承担身份对齐和确定性过滤；
2. enum_type_name 使用 keyword + text，既支持精确名称过滤，也支持 EnumType 名称召回；name 不作为主键；
3. value 使用 text + keyword，支持 BM25 / Fuzzy 和标准值精确匹配；相同 value 跨 EnumType 允许存在多个父文档；
4. defaultDataValue 使用 keyword，用于数据库原始编码精确过滤和结果回传，不作为主要语义召回文本；
5. property_id / object_type_id 使用 keyword，只承担确定性归属过滤；
6. property_name / object_type_name 使用 keyword 保存当前 ontology generation 下的可读名称快照，不加入父级 BM25 主评分字段；
7. 父级 EnumType / EnumValue 公共 display_* / description_* / synonyms 参与全文召回；
8. 只有确实存在绑定级差异的文本才进入 nested 字段；如果查询词命中绑定级文本，该文本匹配和对应 ID 归属过滤必须位于同一个 nested 子句；
9. 归属过滤必须使用同一 nested 元素内的字段组合，不能把不同绑定中的 ObjectType ID 和 Property ID 交叉匹配；
10. 无归属提示时按父文档召回 EnumValue，命中后再返回完整绑定列表。


### 2.4.4 GaussVector 与 OpenSearch 存储实现

**GaussVector：**

~~~text
ANN：GsIVFFLAT
Distance：COSINE
推荐规模：约 1*10^4 ～ 2*10^6
IVF_NLIST 推荐初值：4 * sqrt(N)
~~~

GaussVector 每个 enum_identity = (enum_type_id, enum_value_id) 只保存一行和一份 vector。当前物理表按 ontology_id 隔离，因此表内复合主键为 (enum_type_id, enum_value_id)。property_bindings 使用 JSONB 数组保存；归属过滤通过 JSONB 包含条件表达，过滤能否下推到 ANN 必须以现网版本、索引类型和 EXPLAIN / 压测结果为准。

**OpenSearch：**

- property_bindings 必须映射为 nested；
- enum_type_id、enum_value_id 使用 keyword；
- enum_type_name 使用 keyword + text 多字段；enum_type_display_*、enum_type_description_* 使用 text；
- _id 使用 base64url(UTF8(enum_type_id)) + "." + base64url(UTF8(enum_value_id)) 的无歧义可逆组合编码；共享索引时还需包含 tenant_id、ontology_id；
- defaultDataValue 是父级 keyword 字段；
- value、EnumValue 描述、公共显示名和同义词使用 §2.4.3 定义的全文映射。

两端父记录统一保存 enum_type_id、enum_type_name、类型级 display / description、enum_value_id、value、defaultDataValue、ordinal、is_default、EnumValue 描述、synonyms 和 property_bindings[]；vector 仅 GaussVector 保存。Dense 与 Lexical 以 (enum_type_id, enum_value_id) 对齐，不依赖 value 文本唯一性。

Property / ObjectType rename 且 ID 不变时，只刷新名称快照，不改变 enum_identity，也不触发向量重算。EnumType 的 name、display 或 description 发生变化时，enum_type_id 不变，但由于类型语义参与 Embedding，需要刷新该 EnumType 下相关 EnumValue 的向量和全文索引。

### 2.4.5 统一数据约束

- **唯一身份约束**：同一租户、同一本体、同一生效 Generation 内，一个 (enum_type_id, enum_value_id) 只对应一条父记录、一份向量和一个 OpenSearch 父文档；当前 GaussVector 表按 ontology_id 隔离，物理主键为 (enum_type_id, enum_value_id)；
- **跨类型隔离约束**：不同 EnumType 即使 normalized(value) 相同，也必须保留为不同父记录；同一 EnumType 下不同 enum_value_id 也不得因 value 文本相同而自动合并；
- **ID 与名称约束**：enum_type_id、enum_value_id 是确定性身份字段；enum_type_name 仅用于语义检索和展示，不作为主键或唯一键；
- **值与编码约束**：defaultDataValue 与同一 EnumType 下的 enum_value_id 绑定，保存在父记录。相同 enum_identity 的所有来源必须使用同一个 value 和 defaultDataValue；出现冲突时阻止该值写入或阻止新 Generation 发布；
- **多归属约束**：一个 EnumValue 可以被多个对象属性引用，property_bindings[] 按 (object_type_id, property_id) 去重；
- **归属约束**：property_id / object_type_id 是确定性归属事实；property_name / object_type_name 是当前 ontology generation 的可读名称快照；
- **EnumType 约束**：父记录保存 enum_type_id、enum_type_name 及类型级 display / description；property_bindings[] 不重复保存 EnumType 字段；
- **引用校验约束**：每个 Property 引用的 EnumType ID 必须与父记录 enum_type_id 一致；
- Enum synonym 不建立独立记录；property_name / object_type_name 不进入 Value Embedding；
- 物理 Schema 按语言字段逐列展开，不能重新合并成多语言 JSON 对象；
- normalized(value) 沿用 §2.2.3，仅用于文本规范化、精确匹配和同一 EnumType 内的重复标签质量检查，不再用于跨 EnumType 的父记录身份或聚合键。


### 2.4.6 EnumValue 唯一父记录与对象属性绑定列表

#### 2.4.6.1 记录身份与唯一键

源本体结构中，EnumType 由顶层 id / name 标识，EnumValue 由 values[] 中的 id 标识。索引沿用原生 ID，不通过 value 文本生成独立哈希键，也不使用 EnumType.name 作为联合主键。

逻辑身份：

~~~text
enum_identity = (tenant_id, ontology_id, enum_type_id, enum_value_id)
~~~

当前 GaussVector 物理表按 ontology_id 隔离，租户边界由现有租户隔离机制保证，因此表内复合主键为：

~~~sql
PRIMARY KEY (enum_type_id, enum_value_id)
~~~

若未来跨租户、跨本体共用物理表，唯一键扩展为 (tenant_id, ontology_id, enum_type_id, enum_value_id)。OpenSearch 若按 ontology / tenant 独立建索引，_id 使用 base64url(UTF8(enum_type_id)) + "." + base64url(UTF8(enum_value_id))；共享索引时将 tenant_id、ontology_id 也按相同方式编码进 _id。Dense、Lexical、RRF 和增量更新均以 (enum_type_id, enum_value_id) 为身份。

| 粒度 | 唯一标识 | 用途 |
|---|---|---|
| EnumValue 父记录 | (enum_type_id, enum_value_id) | GaussVector 复合主键；OpenSearch _id 的逻辑身份 |
| EnumType | enum_type_id | 类型级确定性 ID，用于过滤、归属校验和 Embedding 上下文 |
| EnumType 名称 | enum_type_name | 可读名称和关键词检索字段，不作为主键 |
| 父记录中的归属绑定 | (object_type_id, property_id) | 同一 EnumValue 下同一对象属性对只出现一次；来源操作定位到 (enum_type_id, enum_value_id, object_type_id, property_id) |

value 是枚举值的标准业务文本，不是唯一键。normalized(value) 仅用于文本匹配和同一 EnumType 内的重复标签检查，不用于跨 EnumType 聚合。同一个 value 被 AccountClassEnum、AccountStatusEnum 引用时，必须分别建立父记录和向量。同一 EnumType 下两个不同 enum_value_id 即使 value 相同，也不得自动合并，应报告重复标签 / 编码歧义。

同一 (enum_type_id, enum_value_id) 的来源记录必须具有一致的 value、defaultDataValue 和 EnumType 公共元数据。空 ID、空 value 或空 EnumType ID 不入库；同一身份对应不同 value 或不同非空 defaultDataValue 时，判定为源数据冲突。

#### 2.4.6.2 父记录字段结构

| 字段 | GaussVector | OpenSearch | 说明 |
|---|---|---|---|
| enum_type_id | VARCHAR(512)，复合主键组成列 | keyword | EnumType.id，父级确定性类型 ID |
| enum_type_name | VARCHAR(512) | keyword + text | EnumType.name，可变更，不作为唯一键 |
| enum_type_display_zh / en / lang_1 / lang_2 | 各语言 TEXT | text | EnumType.display |
| enum_type_description_zh / en / lang_1 / lang_2 | 各语言 TEXT | text | EnumType.description |
| enum_value_id | VARCHAR(512)，复合主键组成列 | keyword | EnumType.values[].id，枚举值原生 ID |
| value | VARCHAR(4096 CHAR) NOT NULL | text + value.keyword | EnumValue.value，真实标准枚举值 |
| defaultDataValue | TEXT，可选 | keyword | 与当前 enum_identity 对应的数据库原始编码，保留 "0"、前导零等字符串 |
| ordinal | VARCHAR(64)，可选 | keyword | 源 EnumValue.ordinal，按源数据格式保留 |
| is_default | BOOLEAN，可选 | boolean | EnumValue.isDefault；导入时将字符串 true / false 规范化为布尔值 |
| vector | DOUBLE[] NOT NULL | 不存储 | 每个 enum_identity 一份 1024 维向量 |
| enum_value_description_zh / en / lang_1 / lang_2 | 各语言 TEXT | text | EnumValue.description |
| synonyms | TEXT | text multi-field | EnumValue 同义词，按 LF 分隔 |
| property_bindings | JSONB NOT NULL，根节点为数组 | nested | 当前 EnumValue 的全部对象属性引用；按 (object_type_id, property_id) 稳定排序 |

复合主键可支持以 enum_type_id 为前缀的类型过滤；若目标数据库执行计划未利用该索引，再单独评估 enum_type_id B-tree，避免创建冗余索引。OpenSearch 的 enum_type_id 必须为 keyword；enum_type_name 建立 keyword 子字段供精确匹配，并保留 text 字段供关键词召回。

EnumType.defaultValue 是对 values[] 中某一个 EnumValue 的引用 / 投影，不是新的 EnumValue。导入时校验 defaultValue.id 必须指向 values[].id 中的一项，不得将 defaultValue 再生成一条父记录或一份向量。

#### 2.4.6.3 property_bindings 元素结构

| 子字段 | GaussVector JSON 类型 | OpenSearch 类型 | 说明 |
|---|---|---|---|
| object_type_id | JSON string，最多 256 字符 | keyword | 必填，ObjectType 确定性 ID |
| object_type_name | JSON string，最多 512 字符 | keyword | 必填，当前模型的权威名称快照 |
| property_id | JSON string，最多 512 字符 | keyword | 必填，Property 确定性 ID |
| property_name | JSON string，最多 512 字符 | keyword | 必填，当前模型的权威名称快照 |
| display_*、description_*、synonyms | 可选 JSON string | nested 内全文字段 | 仅保存该绑定与父记录公共文本不同的差异内容 |

明确禁止：property_bindings[] 中不得出现 enum_type_id、enum_type_name、enum_value_id、value 或 defaultDataValue。它们都是父记录字段；绑定元素只描述该 EnumValue 被哪些 ObjectType / Property 引用。

#### 2.4.6.4 多来源文本、编码与归属归并规则

同一个 EnumValue 可能从多个 Property 引用行归并而来。OAG 必须先按 (enum_type_id, enum_value_id) 分组，再按以下规则构建父记录：

1. **类型身份与元数据**：同一 enum_type_id 的 name、display、description 在同一 Generation 内必须一致；来源快照不一致时阻止该类型数据发布。
2. **值与编码归并**：同一 enum_identity 的 value 必须一致；汇总所有来源的非空 defaultDataValue。没有非空值时父记录为 NULL；只有一个不同的非空值时写入一次；出现两个或以上不同编码时判定为冲突，不得拆到绑定内。
3. **同名值检查**：不同 enum_type_id 的相同 normalized(value) 是合法跨类型重名，分别保存；同一 enum_type_id 下不同 enum_value_id 的相同 normalized(value) 是重复标签风险，不得合并，进入数据质量冲突清单。
4. **显示名和描述归并**：EnumType display / description 属于类型级父字段；EnumValue description 在所有来源一致时保存为父记录公共字段，绑定间有差异时保存到对应绑定差异字段。
5. **同义词归并**：各绑定共有的同义词可提升为父记录公共 synonyms；只在部分绑定出现的同义词保留在相应绑定。
6. **归属归并**：按 (object_type_id, property_id) 去重；同一绑定重复出现时幂等合并名称快照和差异文本。校验 Property 当前引用的 EnumType ID 必须等于父记录 enum_type_id。
7. **向量生成**：Embedding 文本由 EnumType name / display / description，加上 EnumValue value / description / 公共 synonyms 组成；每个 enum_identity 只生成一份向量。ID、defaultDataValue、ordinal、is_default 和 property_bindings ID 不进入 Embedding。EnumType 公共语义变化时，重算该类型下相关向量；绑定名称变化不触发重算。

建议 Embedding 输入：

~~~text
EnumType Name: AccountClassEnum
EnumType Display: AccountClass
EnumType Description: The actual use and purpose of an account.
EnumValue: Normal account
EnumValue Description: Real customer's account.
EnumValue Synonyms: ...
~~~

#### 2.4.6.5 父记录示例

~~~json
{
  "enum_type_id": "dtmi.65313863.enum.6434336231306439.1",
  "enum_type_name": "AccountClassEnum",
  "enum_type_display_en": "AccountClass",
  "enum_type_description_en": "The actual use and purpose of an account.",
  "enum_value_id": "dtmi.65313863.enumVal.6565396434663637.1",
  "value": "Normal account",
  "defaultDataValue": "1",
  "ordinal": "1",
  "is_default": true,
  "vector": ["...1024 dimensions..."],
  "property_bindings": [
    {
      "object_type_id": "ot_account",
      "object_type_name": "Account",
      "property_id": "p_account_class",
      "property_name": "accountClass"
    },
    {
      "object_type_id": "ot_customer",
      "object_type_name": "Customer",
      "property_id": "p_account_class",
      "property_name": "accountClass"
    }
  ]
}
~~~

如果 AccountStatusEnum 也存在 value = "Normal account"，必须使用自己的 enum_type_id / enum_value_id 生成另一条父记录和另一份向量；两条记录的 defaultDataValue 可以相同，也可以不同，不构成跨类型编码冲突。

#### 2.4.6.6 按 EnumType / 归属过滤与返回

GaussDB 绑定过滤使用 property_bindings @> CAST(:binding_filter AS JSONB)。EnumType ID 与 defaultDataValue 都是父级标量条件，不放入 JSONB。

| 查询输入 | GaussVector 条件 | 说明 |
|---|---|---|
| 仅 enum_type_id | enum_type_id = :enum_type_id | 精确限定 EnumType |
| 仅 object_type_id | property_bindings @> '[{"object_type_id":"ot_device"}]' | 该 ObjectType 下全部 Property |
| 仅 property_id | property_bindings @> '[{"property_id":"p_brand"}]' | 所有实际引用该 Property ID 的绑定 |
| object_type_id + property_id | 同一个 JSON 对象中的两个 ID | 防止跨绑定交叉匹配 |
| enum_type_id + object_type_id + property_id | 父级类型过滤 AND JSONB 绑定过滤 | 同时限定枚举类型和对象属性 |
| value + defaultDataValue | value 语义条件 AND 父级编码精确条件 | 编码不进入 Embedding |

多组已链接候选按组内 AND、组间 OR 查询。OpenSearch 中 enum_type_id / defaultDataValue 放在父级 bool.filter；ObjectType / Property 条件放在同一个 nested 子句中。inner_hits 只返回本次命中的绑定证据；完整绑定列表从父文档 _source.property_bindings 读取。

#### 2.4.6.7 归属过滤下的 Dense TopK

TopK 统计唯一 (enum_type_id, enum_value_id)，不是绑定元素数量，也不是不同 value 文本数量。

- 无类型和绑定过滤时执行全本体 Dense ANN；相同 value 跨 EnumType 不合并；
- 指定 enum_type_id 时，优先结合父级标量过滤；复合主键可支持类型前缀过滤，但 ANN 是否在 TopK 前执行该过滤须通过执行计划验证；
- 有绑定过滤时，验证 JSONB / 标量条件能否下推到 ANN；若不能稳定返回过滤范围内 TopK，先用复合主键 / GIN 过滤合格身份，再在候选集合内按 COSINE 精确排序；
- 候选集合较大时，可将对象属性对映射为本体内稳定编号，派生 binding_pair_ids BIGINT[] 评估 GsDiskANN 混合索引；派生列不能替代 JSONB 归属事实源；
- 不得把 JSONB 数组展开为多行后再执行 ANN TopK。

#### 2.4.6.8 构建、迁移与增量更新

| 操作 | 处理规则 |
|---|---|
| 全量构建 / 迁移 | 按 (enum_type_id, enum_value_id) 跨文件、跨 Chunk 归并；校验类型元数据、value、defaultDataValue；按对象属性 ID 去重；再生成一份向量和一个父文档 |
| 增量 UPSERT 绑定 | 定位复合身份后新增 / 覆盖指定 (object_type_id, property_id)，保留其他引用；绑定名称变化不触发向量重算 |
| 增量 UPSERT EnumValue | 按复合身份定位；value 或 defaultDataValue 变化前校验源本体版本及所有引用的一致性 |
| 增量 UPSERT EnumType | enum_type_id 不变时更新 name / display / description；因类型语义参与 Embedding，重算该类型下相关 EnumValue 向量 |
| 增量 DELETE 绑定 | 只移除指定绑定；最后一个绑定被移除时，按索引范围策略删除父记录和 OpenSearch 文档 |
| 并发与故障重放 | 对同一复合身份按导入顺序串行合并；Gauss 事务内以复合唯一键处理首插竞争并锁定现有行；两端核对通过后推进 Checkpoint |

发布前核对 Gauss 父记录数、OpenSearch 父文档数、源数据 distinct (enum_type_id, enum_value_id) 数三者相等；逐条校验父级类型、value、defaultDataValue 和绑定集合。必须验证：相同 value 跨两个 EnumType 保留两条父记录；同一 EnumValue 被三个 Property 引用仍为一条父记录、一个向量、三个绑定；删除一个绑定不删除父记录，删除最后一个绑定才按策略删除记录。EnumType.defaultValue 必须指向 values[] 中已有元素，不能额外生成索引记录。

---
### 2.4.7 多条件混合检索逻辑：Value + EnumType / Property / ObjectType 联合查询

本节定义枚举值在 GaussVector 与 OpenSearch 中的在线混合检索逻辑。检索目标不是把一个枚举值的多组引用拆成多条可竞争 TopK 的记录，而是**先以唯一枚举值父记录为召回单元，再按查询条件筛选或展开其对象属性绑定**。

#### 2.4.7.1 检索基本原则

1. **唯一值召回**：TopK 统计不同 (enum_type_id, enum_value_id) 的数量，不统计 property_bindings[] 元素数量。同一个 EnumValue 被 10 个对象属性引用，仍只占 1 个父记录 TopK 名额；相同 value 跨 EnumType 不合并；
2. **绑定级归属过滤**：property_id、object_type_id 及名称快照属于同一个 property_bindings[] 元素；多个条件必须在同一个 nested/JSONB 元素内同时成立；
3. **父级编码返回**：value 与 defaultDataValue 都来自唯一父记录；property_bindings[] 只描述引用该值的对象属性关系；
4. **Dense 与 Lexical 共用业务身份**：GaussVector 和 OpenSearch 都以 enum_identity 标识同一父记录；Dense 在 GaussVector 执行，Keyword/Fuzzy 在 OpenSearch 执行，结果按 enum_identity 对齐；
5. **过滤语义一致**：两条通道必须使用相同的 bindingFilters 和相同的组内 AND、组间 OR 语义；
6. **先限定候选范围再取 TopK**：存在对象属性作用域时，尽可能在召回阶段施加作用域过滤；不能先取全局 TopK 再在应用层过滤，否则容易造成过滤后候选不足；
7. **引用数量不放大分数**：同一父记录在每个通道只产生一个唯一值 rank；多个绑定不会重复增加该值的通道排名或 RRF 分数。

#### 2.4.7.2 统一查询条件模型

~~~json
{
  "value": "华为",
  "enumTypeId": null,
  "enumTypeName": null,
  "bindingFilters": [
    {
      "objectTypeId": "ot_device",
      "propertyId": "p_brand"
    }
  ],
  "defaultDataValue": null,
  "topK": 20
}
~~~

| 字段 | 必选 | 说明 |
|---|---:|---|
| value | 是 | 用户输入的原始值表达，用于生成 Dense Query Embedding 和 OpenSearch Keyword/Fuzzy 查询；不是唯一身份 |
| enumTypeId | 否 | EnumType 确定性 ID；作为父级精确过滤条件 |
| enumTypeName | 否 | EnumType 可读名称；先解析为 enumTypeId，不作为主键 |
| bindingFilters | 否 | 对象属性作用域过滤条件；为空表示不限定 Property |
| bindingFilters[].objectTypeId | 否 | ObjectType 确定性 ID |
| bindingFilters[].propertyId | 否 | Property 确定性 ID |
| defaultDataValue | 否 | 数据库原始编码的精确过滤条件，作用于父记录字段 |
| topK | 是 | 返回的唯一 EnumValue 父记录数量，按 (enum_type_id, enum_value_id) 去重，不按 value 文本去重，也不是绑定元素数量 |

过滤语义统一为：**单个 bindingFilter 内字段 AND，不同 bindingFilter 之间 OR**。

例如：

~~~text
[
  {objectTypeId=ot_device, propertyId=p_brand},
  {objectTypeId=ot_site, propertyId=p_supplier}
]

等价于：
(Device AND brand) OR (Site AND supplier)
~~~

禁止将多个对象 ID 和多个属性 ID 分别拼成两个独立的 terms 条件，否则可能错误组合出源数据中不存在的对象属性关系。

#### 2.4.7.3 查询组合与过滤语义

| 查询场景 | 归属过滤条件 | 实际检索范围 | 返回绑定 |
|---|---|---|---|
| value | 无 | 当前 ontology 的全部 EnumType 中匹配的 EnumValue；相同 value 跨类型保留多条父记录 | 命中父记录的全部 property_bindings[] |
| value + enum_type_id | 父级 enum_type_id 精确过滤 | 指定 EnumType 下匹配的 EnumValue | 命中父记录的全部 property_bindings[] |
| value + property | 先将 Property 名称链接为一个或多个 (object_type_id, property_id) | 仅在链接得到的 Property 归属范围内检索 | 返回匹配绑定 |
| value + property_id | property_id = p_brand | 所有引用该 Property ID 的实际对象属性绑定；不假设 Property ID 一定全局唯一 | 返回实际匹配绑定 |
| value + object_type_id | object_type_id = ot_device | 该 ObjectType 下的全部 Property | 返回该对象下匹配绑定 |
| value + property_id + object_type_id | 两个 ID 在同一个绑定元素中同时匹配 | 精确限定到一个对象属性对 | 仅返回该绑定 |
| value + objectType + property | ObjectType / Property 名称先解析为 ID，再组合成绑定条件 | 解析得到的对象属性对范围 | 返回匹配绑定 |
| value + defaultDataValue | 父记录 defaultDataValue 精确匹配 | 编码匹配的唯一枚举值父记录 | 返回命中值的全部绑定，或与 bindingFilters 进一步取交集 |

名称处理规则：

1. property、objectType 是用户可读名称，不是确定性归属键。优先复用本体对象索引的 Entity Linking，将名称解析为真实 ID；
2. Property 名称可能在不同 ObjectType 下重复。只输入 property 时，应保留所有可信 Property 候选及其所属 ObjectType，形成多个 OR 绑定条件，不得任意选取一个；
3. 仅提供 property_id 时，按该 ID 匹配实际绑定，并从命中绑定回传 object_type_id；若同时提供 object_type_id，则必须匹配同一绑定中的 ID 对；
4. 显式作用域无法解析时，不得静默退化为全本体 Value-only 查询并把全局命中当作作用域内结果；应返回未解析状态，或将名称模糊匹配结果标记为非确定性候选；
5. defaultDataValue 是父级精确过滤字段，不属于 Property 名称解析或 property_bindings 过滤条件。

#### 2.4.7.4 GaussVector 查询实现

GaussVector 中父记录保存 property_bindings JSONB，绑定过滤使用 JSONB 包含查询，确保 ObjectType ID 与 Property ID 在同一个数组元素内匹配。

**1）Value-only：不带归属过滤**

~~~sql
SELECT
    enum_type_id,
    enum_value_id,
    enum_type_name,
    value,
    defaultDataValue,
    property_bindings,
    cosine_distance(vector, :embedding) AS distance
FROM t_oag_enum_{ontology_id}
ORDER BY cosine_distance(vector, :embedding)
LIMIT :topK;
~~~

**2）Value + EnumType ID 精确过滤**

~~~sql
SELECT
    enum_type_id,
    enum_value_id,
    enum_type_name,
    value,
    defaultDataValue,
    property_bindings,
    cosine_distance(vector, :embedding) AS distance
FROM t_oag_enum_{ontology_id}
WHERE enum_type_id = :enum_type_id
ORDER BY cosine_distance(vector, :embedding)
LIMIT :topK;
~~~

**3）只按 Property ID 过滤**

~~~sql
SELECT
    enum_type_id,
    enum_value_id,
    value,
    defaultDataValue,
    property_bindings,
    cosine_distance(vector, :embedding) AS distance
FROM t_oag_enum_{ontology_id}
WHERE property_bindings @> CAST(:binding_filter AS JSONB)
ORDER BY cosine_distance(vector, :embedding)
LIMIT :topK;
~~~

参数：

~~~json
[
  {"property_id": "p_brand"}
]
~~~

**4）只按 ObjectType ID 过滤**

~~~json
[
  {"object_type_id": "ot_device"}
]
~~~

**5）ObjectType ID + Property ID 联合过滤**

~~~json
[
  {
    "object_type_id": "ot_device",
    "property_id": "p_brand"
  }
]
~~~

**6）多个对象属性候选，组间 OR**

~~~sql
WHERE
    property_bindings @> CAST(:binding_filter_1 AS JSONB)
    OR property_bindings @> CAST(:binding_filter_2 AS JSONB)
~~~

每个参数分别对应一个完整绑定元素，例如 ot_device + p_brand、ot_site + p_supplier；组内仍然是 AND。

**7）父级 defaultDataValue 精确过滤**

~~~sql
WHERE "defaultDataValue" = :default_data_value
~~~

如果同时存在绑定过滤，则两个条件在父记录层面 AND：

~~~sql
WHERE
    "defaultDataValue" = :default_data_value
    AND property_bindings @> CAST(:binding_filter AS JSONB)
~~~

**GaussVector 过滤与 ANN 的执行策略：**

- 无 EnumType / 绑定过滤时，直接执行全本体 Dense ANN；指定 enum_type_id 时先施加父级标量过滤，并通过执行计划确认其与 ANN 的实际执行顺序；
- 有绑定过滤时，优先验证当前 GaussVector 版本及索引类型能否将 JSONB/标量过滤有效下推到 ANN 执行计划；必须通过 EXPLAIN 和压测确认，不能仅凭 SQL 同时包含 WHERE 和 ORDER BY 就认定过滤已在 ANN 阶段生效；
- 若 GsIVFFLAT 路径不能稳定返回过滤范围内的 TopK，采用“先通过 JSONB GIN / 标量条件过滤出合格 enum_identity，再在合格父记录集合内按 COSINE 距离排序”的两阶段方案，避免全局 TopK 后过滤造成候选不足；
- 当过滤后候选集合较大、精确排序成本不可接受时，可将每个对象属性对映射为本体内稳定编号，由绑定列表同步派生 binding_ids BIGINT[]，评估支持标量过滤的 GsDiskANN 混合索引。该列只是过滤加速冗余列，不能替代 property_bindings 作为归属事实源；
- 所有路径均以 enum_identity 为唯一召回身份；不得把 JSONB 数组展开为多行后再执行 ANN TopK。

#### 2.4.7.5 OpenSearch 查询实现

OpenSearch 中 property_bindings 必须映射为 nested，其 ID 字段使用 keyword。对象属性过滤条件必须放在同一个 nested 子句中，保证 ObjectType ID 和 Property ID 来自同一个绑定元素。

**Value + ObjectType ID + Property ID 示例：**

~~~json
{
  "size": 20,
  "query": {
    "bool": {
      "must": [
        {
          "bool": {
            "should": [
              {"term": {"value.keyword": "华为"}},
              {"match": {"value": {"query": "华为", "fuzziness": "AUTO"}}},
              {"match": {"synonyms.bm25": "华为"}}
            ],
            "minimum_should_match": 1
          }
        }
      ],
      "filter": [
        {"term": {"enum_type_id": "dtmi.65313863.enum.6434336231306439.1"}},
        {
          "nested": {
            "path": "property_bindings",
            "query": {
              "bool": {
                "filter": [
                  {"term": {"property_bindings.object_type_id": "ot_device"}},
                  {"term": {"property_bindings.property_id": "p_brand"}}
                ]
              }
            },
            "inner_hits": {
              "name": "matched_bindings",
              "size": 100
            }
          }
        }
      ]
    }
  }
}
~~~

其他组合的 nested filter：

| 查询条件 | nested filter |
|---|---|
| 仅 property_id | term property_bindings.property_id |
| 仅 object_type_id | term property_bindings.object_type_id |
| object_type_id + property_id | 同一个 nested bool.filter 中放两个 term |
| 多组对象属性候选 | nested 查询之间使用 bool.should；每个 nested 子句内部放该组的 AND 条件 |

父级 defaultDataValue 精确过滤示例：

~~~json
{
  "term": {
    "defaultDataValue": "0"
  }
}
~~~

当 defaultDataValue 与对象属性过滤同时存在时，将父级 term 和 nested 子句共同放入外层 bool.filter。

实现约束：

1. value、父级公共 display_* / description_* / synonyms 可在父文档字段上进行 Keyword Fuzzy / BM25 查询；
2. 如果命中词来自绑定级 property_bindings[].synonyms 或其他绑定级文本字段，文本匹配与 ID 过滤必须放在同一个 nested 子句中，不能分别命中两个不同的绑定元素；
3. inner_hits 用于调试和返回本次命中的绑定证据；完整绑定列表仍以父文档 _source.property_bindings 为准。不得因 inner_hits.size 的默认窗口而误认为父记录只存在这些绑定；
4. 未提供绑定过滤时不增加 nested filter，召回父文档后返回其完整绑定列表；
5. 多组候选归属使用 nested 子句 OR，不得把多组 ID 展平为一个 terms 列表后做交叉组合；
6. defaultDataValue 是父级 keyword 字段，不能放进 nested 查询。

#### 2.4.7.6 GaussVector + OpenSearch 混合召回与 RRF

整体流程：

~~~mermaid
flowchart TD
    Q[原始 Value + 可选 Property / ObjectType / defaultDataValue] --> N[查询条件归一化]
    N --> R[名称提示解析为真实 ID]
    R --> F[生成统一过滤条件]
    F --> D[GaussVector Dense Recall]
    F --> L[OpenSearch Keyword Fuzzy Recall]
    D --> DK[按 enum_identity 去重并生成 Dense Rank]
    L --> LK[按 enum_identity 去重并生成 Lexical Rank]
    DK --> E[按 enum_identity 对齐唯一父记录]
    LK --> E
    E --> X[按查询作用域展开匹配绑定]
    X --> G[按 object_type_id + property_id 分组]
    G --> RR[沿用 4.3 / 4.4 执行 Value Weighted RRF]
    RR --> O[返回 value + defaultDataValue + 归属 ID/name]
~~~

处理顺序：

1. 将输入的 value 规范化，生成与索引构建一致的 Dense Embedding 输入；原始输入仍保留用于 Keyword Fuzzy；
2. 将 Property / ObjectType 名称提示链接为确定性 ID，形成 bindingFilters；defaultDataValue 形成独立的父级精确过滤条件；没有作用域提示时不构造绑定过滤；
3. GaussVector 执行 Dense 检索，OpenSearch 执行 Keyword/Fuzzy 检索；两路使用相同的父级过滤和绑定过滤语义；
4. 每个通道先按 enum_identity 去重，再确定唯一枚举值的通道内 rank。同一个值被多少个对象属性引用，都只产生一个父记录 rank；
5. 根据查询作用域展开绑定：有绑定过滤时只展开匹配绑定；Value-only 时展开父记录中的全部绑定；
6. 父记录的通道 rank 投影到其合法绑定候选，绑定按 (object_type_id, property_id) 归属分组，沿用 §4.3 的 SearchHit 结构和 §4.3.2 通道内去重；
7. 同一 Property 在同一通道内只保留一次 rank，并保留其余命中作为 supporting_hits；一个父值的多个绑定不会重复增加该父值的通道 rank 或分数；
8. 后续沿用 §4.4 的 Value Weighted RRF，与 Instance Value 的 Dense/Lexical 通道共同完成 Property 级候选融合；
9. 最终 canonicalValue 和 defaultDataValue 均取唯一枚举值父记录；objectTypeId / objectTypeName / propertyId / propertyName 取同一个被选中的 property_bindings[] 元素。

**去重层次必须区分：**

| 阶段 | 去重键 | 目的 |
|---|---|---|
| 物理父记录 | enum_identity | 同一本体同一规范值只存一条记录、一份向量、一个 OpenSearch 父文档 |
| 单通道父记录召回 | channel + enum_identity | 同一值在一个通道只占一个 TopK rank |
| 绑定展开 | enum_identity + object_type_id + property_id | 保留同一值的所有不同对象属性归属，同时消除重复绑定 |
| Property 候选融合 | semantic_unit_id + channel + object_type_id + property_id | 沿用 §4.3.2，避免同一属性候选在一个通道重复计分 |

#### 2.4.7.7 返回结构与 defaultDataValue 约束

建议内部先保留父记录与绑定列表，再生成面向 Entity Linking 的 Property 级候选：

~~~json
{
  "enumTypeId": "dtmi.65313863.enum.6434336231306439.1",
  "enumTypeName": "AccountClassEnum",
  "enumValueId": "dtmi.65313863.enumVal.6565396434663637.1",
  "canonicalValue": "Normal account",
  "defaultDataValue": "1",
  "matchedBindings": [
    {
      "objectTypeId": "ot_account",
      "objectTypeName": "Account",
      "propertyId": "p_account_class",
      "propertyName": "accountClass"
    },
    {
      "objectTypeId": "ot_customer",
      "objectTypeName": "Customer",
      "propertyId": "p_account_class",
      "propertyName": "accountClass"
    }
  ]
}
~~~

约束：

- canonicalValue 与 defaultDataValue 均为父记录字段，defaultDataValue 与 (enum_type_id, enum_value_id) 这一 EnumValue 身份绑定；
- defaultDataValue 是该枚举值对应的数据库原始值，所有引用该 value 的对象属性共享同一个编码；
- matchedBindings[] 只返回对象属性 ID/name，不重复携带 defaultDataValue；
- Normalizer 展开为 Property 级 Enum SearchHit 时，可以将父记录 defaultDataValue 复制到每个 SearchHit，供后续 ValueLink 使用；该复制只是检索结果投影，不代表它存储在绑定元素中；
- 同一 enum_identity 的不同来源行若出现不同 defaultDataValue，视为数据一致性冲突，阻止该值写入或阻止新 Generation 发布，不允许按属性分别存码；
- 对一个值的所有引用进行展开时，返回所有合法绑定；若绑定数超过接口响应保护阈值，应采用分页/分批回传或显式标记，不得静默按 TopK 截断绑定列表；
- Value-only 查询可能返回同一 canonicalValue 对应的多个 EnumType / Property 候选，这是合法结果；不同 enum_identity 不应因 value 文本相同而合并。

#### 2.4.7.8 验收用例

| 用例 | 输入 | 预期 |
|---|---|---|
| 全局 Value-only | value=Normal account | 若多个 EnumType 存在同名值，分别返回各自父记录、编码和绑定；每个父记录只占一个 TopK 名额 |
| EnumType 过滤 | value=Normal account, enum_type_id=AccountClassEnum.id | 只返回指定 EnumType 下的 EnumValue |
| Property 名称提示 | value=华为, property=brand | Property 名称先解析 ID，再仅返回对应绑定；同名 Property 多归属时保留多个候选 |
| Property ID 过滤 | value=华为, property_id=p_brand | 返回引用该 Property ID 的所有实际绑定，不产生不存在的 ObjectType/Property 组合 |
| ObjectType ID 过滤 | value=华为, object_type_id=ot_device | 返回 Device 下引用“华为”的所有属性绑定 |
| 双 ID 精确过滤 | value=华为, object_type_id=ot_device, property_id=p_brand | 只返回 Device.brand；defaultDataValue 从父记录返回 |
| 编码过滤 | value=华为, defaultDataValue=0 | 在“华为”的语义检索候选中，只保留父级编码为 "0" 的唯一枚举值记录，再按需展开绑定 |
| TopK 去重 | 同一 enum_identity 的“华为”被 10 个 Property 引用，topK=3 | “华为”只占 1 个父记录 TopK 名额，10 个引用均可从绑定列表展开 |
| 跨类型同名值 | AccountClassEnum 与 AccountStatusEnum 都存在 value=Normal account | 保留两个 enum_identity、两条父记录和两份向量，不跨类型合并 |
| 编码一致性冲突 | 同一 enum_identity 的来源行出现不同 defaultDataValue | 作为数据冲突阻止该值写入/新 Generation 发布；不允许在不同绑定内保存不同编码 |
| 错误组合 | ot_device + p_supplier，但该绑定不存在 | 返回无匹配绑定，不允许用其他对象的 p_supplier 误匹配 |
| 绑定删除 | 删除 Device.brand 引用，但 Site.supplier 仍引用“华为” | 父记录、向量和 defaultDataValue 保留，只删除对应绑定 |
| 最后引用删除 | 删除“华为”的最后一个对象属性引用 | 同时删除 GaussVector 父记录和 OpenSearch 父文档 |

验收时除 Recall@K 外，必须增加：

~~~text
UniqueEnumValueRecall@K
UniqueParentRows / UniqueOpenSearchDocs
BindingExpansionCompleteness
BindingPairPrecision
Value-to-Property Mapping Accuracy
Parent-level defaultDataValue Consistency
FilteredTopK Fill Rate
DuplicateParentHitRate
~~~

其中 FilteredTopK Fill Rate 用于验证带归属过滤时能否在过滤范围内返回足量唯一值；BindingExpansionCompleteness 用于验证父记录召回后是否完整带回全部合法对象属性引用；Parent-level defaultDataValue Consistency 用于验证同一 enum_identity 的所有来源行与两端索引中的父级编码一致。


### 2.4.8 JSONB 绑定存储与 EnumType 过滤的性能分析和测试方案

本节评估 property_bindings 采用 JSONB 扁平数组后，对 GaussVector 入库、GIN 索引、Dense 过滤检索，以及 OpenSearch Nested 索引、关键词检索和绑定回传的性能影响；同时评估新增 EnumType 父级字段和复合身份 (enum_type_id, enum_value_id) 的过滤成本。性能结论必须以目标环境执行计划和压测结果为准。

#### 2.4.8.1 性能分析对象与关键变量

| 符号 | 含义 | 统计口径 |
|---|---|---|
| S | 来源记录数 | 原始 EnumValue 来源行数 |
| N | 唯一 EnumValue 父记录数 | distinct (enum_type_id, enum_value_id)，也是向量数 |
| T | EnumType 数量 | 当前 Generation 不同 enum_type_id 数量 |
| M | 绑定总数 | 所有父记录 property_bindings[] 元素数量之和 |
| B_avg / B_p95 / B_max | 每个父记录绑定数 | 平均值、P95、最大值 |
| D | 聚合比例 | 1 - N / S，反映同一 EnumValue 多来源归并程度 |
| F_type | 类型过滤选择率 | 指定 enum_type_id 命中的父记录数 / N |
| F_binding | 绑定过滤选择率 | 满足对象属性条件的父记录数 / N |
| F_combined | 组合过滤选择率 | 同时满足 EnumType 与绑定条件的父记录数 / N |

必须同时关注 N、T、M。父记录规模由唯一 EnumValue 身份数 N 决定；JSONB 序列化、GIN 索引项和 OpenSearch Nested 子文档规模随 M 增长；EnumType 分布及 F_type 影响父级标量过滤选择率。

**GaussVector / GaussDB 成本分析：**

1. **复合身份聚合**：来源按 (enum_type_id, enum_value_id) 分组，再合并去重 (object_type_id, property_id)；不能按 normalized(value) 全局分组。
2. **类型过滤**：enum_type_id 是父级标量字段，复合主键 (enum_type_id, enum_value_id) 可支持类型前缀查找；需要实测其与 JSONB GIN、ANN 的组合执行计划。
3. **GIN 维护**：GIN 为 JSONB 键和值建立倒排索引，可辅助 @>，但增加全量构建时间、磁盘占用和 INSERT / UPDATE / DELETE 成本。
4. **高扇出更新**：更新单个绑定仍需重建父记录 JSONB 数组并维护 GIN；可能产生行锁竞争、TOAST / WAL 写放大和 MVCC 膨胀。
5. **ANN 过滤**：GsIVFFLAT、JSONB GIN 和复合主键 B-tree 是不同访问路径；SQL 同时包含标量、JSONB 和向量排序，不代表优化器会在 ANN TopK 前完成所有过滤。
6. **双端写入**：GaussVector 和 OpenSearch 都携带完整父级类型信息与绑定列表；增加一个绑定可能触发父记录更新和 OpenSearch 父文档重写。

GaussDB 集中式 V2.0-10.x 文档列出 jsonb_ops 与 jsonb_hash_ops 两种 JSONB GIN 操作符类：前者支持 @>、?、?&、?|，后者仅支持 @>。当前主要使用 @>，两者均纳入对照，以目标版本的执行计划、索引大小和写入开销决定选型。

**OpenSearch Nested 成本分析：**

1. 每个 Nested 元素作为独立隐藏 Lucene 文档索引；父记录数为 N、绑定总数为 M 时，Nested 相关文档规模约为 N + M；
2. Nested 查询需要关联子文档与父文档；enum_type_id 父级 term、过滤选择率、绑定数量和 OR 条件组数都会影响查询成本；
3. inner_hits 额外检索命中绑定；完整回传 property_bindings[] 还会增加 Source 解析、网络传输和 JSON 组装开销；
4. enum_type_id / enum_value_id 为 keyword 父字段，enum_type_name 为 keyword + text，分别承担精确过滤、身份对齐和名称召回。

#### 2.4.8.2 索引方案对照组

| 编号 | 方案 | 测试目的 |
|---|---|---|
| G0 | GaussVector 复合主键 + 向量索引，不建 JSONB GIN | 类型过滤和无归属过滤基线 |
| G1 | property_bindings GIN jsonb_ops | 通用 JSONB 包含过滤 |
| G2 | property_bindings GIN jsonb_hash_ops | 主要使用 @> 时的空间、查询和写入对比 |
| G3 | 派生 binding_pair_ids BIGINT[] + GsDiskANN | 对象属性归属的向量标量混合过滤 |
| G4 | 绑定映射表 (enum_type_id, enum_value_id, object_type_id, property_id) + 组合 B-tree | JSONB 与关系型归属索引的性能参照 |
| O1 | OpenSearch enum_type_id keyword + nested property_bindings | 类型与归属标准查询 |
| O2 | O1 + inner_hits / 完整父级 _source | 绑定回传成本对照 |

GIN 对照 DDL（以目标版本支持的语法为准）：

~~~sql
CREATE INDEX idx_enum_bindings_ops
ON t_oag_enum_{ontology_id}
USING GIN (property_bindings jsonb_ops);

CREATE INDEX idx_enum_bindings_hash
ON t_oag_enum_{ontology_id}
USING GIN (property_bindings jsonb_hash_ops);
~~~

复合主键 (enum_type_id, enum_value_id) 作为类型前缀过滤基线；若执行计划未利用该索引，再单独评估 enum_type_id B-tree，避免冗余索引。G3 的 pair ID 必须由 (object_type_id, property_id) 整体映射，不得拆成两个独立数组交叉过滤；EnumType 仍使用父级 enum_type_id 条件。GsDiskANN 对数组标量字段数量、元素数量和操作符的限制必须在目标版本实测。G4 仅作为性能参照：绑定行唯一约束可使用 (enum_type_id, enum_value_id, object_type_id, property_id)，反向按绑定定位父记录还需建立以 (object_type_id, property_id) 为前缀、后接 enum_type_id / enum_value_id 的查询索引；不代表默认改为关系表。

#### 2.4.8.3 测试数据规模与分布

测试使用生产一致的 1024 维向量、Embedding 模型、字段长度和 normalized(value) 规则，并覆盖相同 value 跨 EnumType 重名的情况。

| 维度 | 建议测试档位 |
|---|---|
| 唯一 EnumValue 父记录 N | 1 万、10 万、50 万、100 万、200 万 |
| EnumType 数量 T | 10、50、100、500、1000 |
| 平均绑定数 B_avg | 1、5、20、64、128 |
| 最大绑定数 B_max | 128、256、生产实际最大值 |
| 绑定总数 M | N × B_avg 估算，并记录实际去重数量 |
| F_type | 0.1%、1%、10%、50%、80% |
| F_binding | 0.1%、1%、10%、50%、80% |
| F_combined | 0.1%、1%、10%、50% |
| OR 条件组数 | 1、5、20 |
| TopK | 10、20、50 |
| 分布 | 均匀、Zipf 长尾、热点 EnumType、高扇出热点值 |

主矩阵先以 N=10万 / 100万、T=10 / 100、B_avg=1 / 5 / 20 / 64 建立，再对 N=200万、T=500 / 1000、B_max=128 / 256 做容量压力测试，不做所有维度全笛卡尔积。报告记录 N / T / M / B_avg / B_p95 / B_max / F_type / F_binding。

#### 2.4.8.4 入库与索引构建测试

**全量构建对照：**

| 方案 | 执行顺序 | 重点观察 |
|---|---|---|
| A1 先建索引再 Bulk | 建表、复合主键、GIN / 向量索引，再批量写入 | 索引持续维护对吞吐和 WAL 的影响 |
| A2 先 Bulk 后建索引 | 按复合身份聚合写入，再创建 GIN / GsIVFFLAT，OpenSearch Bulk 后 Refresh / Merge | 全量导入和离线建索引总耗时 |

全量构建拆分：

~~~text
T_full_build
= T_source_read
+ T_validate_enum_type_and_value_ids
+ T_group_by_enum_identity
+ T_binding_merge_deduplicate
+ T_parent_text_merge
+ T_jsonb_serialize
+ T_embedding_unique_enum_values
+ T_gauss_parent_write
+ T_gauss_gin_build
+ T_gauss_vector_index_build
+ T_opensearch_nested_bulk
+ T_opensearch_refresh_merge
+ T_verify_publish
~~~

记录 sourceRows/s、uniqueEnumValues/s、bindingPairs/s；Embedding 调用次数应等于 N 量级，而不是 S 或 M。相同 value 跨 EnumType 分别生成向量；同一 enum_identity 的多个 Property 引用只生成一份向量。分别统计 ID 校验、复合身份聚合、JSONB 序列化、父记录写入、GIN / 向量索引构建、OpenSearch Nested Bulk / Refresh / Merge 耗时，以及表、主键、GIN、向量索引大小、TOAST、WAL、CPU、内存、磁盘 IO。

**增量写入与更新：**

| 场景 | 操作 | 观测点 |
|---|---|---|
| B1 | 新增一个不存在的 (enum_type_id, enum_value_id) | 首插、向量生成和索引写入耗时 |
| B2 / B3 | 对已有身份新增 / 删除绑定 | JSONB 重组、GIN 维护、OpenSearch 父文档重写 |
| B4 | 对高扇出父记录连续增删绑定 | B_avg / B_max 与写放大 |
| B5 | 并发更新同一身份 | 复合键冲突、行锁等待、重试和最终一致性 |
| B6 | 并发更新不同身份 | 并发吞吐和索引写入竞争 |
| B7 | 相同 Chunk 重放 | 幂等性、重复绑定和重复父记录 |
| B8 | EnumType name / display / description 变化 | 类型下相关向量重算和全文刷新 |
| B9 | Property / ObjectType 名称变化但 ID 不变 | 仅更新绑定快照，不应重算向量 |
| B10 | 相同 value 出现在不同 EnumType | 必须形成不同父记录和向量 |

增量统计 binding_upsert_duration、binding_delete_duration、parent_jsonb_rebuild_duration、parent_row_lock_wait_duration、gin_maintenance_duration、opensearch_parent_reindex_duration、embedding_recompute_count、write_amplification_bytes 和 enum_type_metadata_refresh_duration。绑定变化导致的存储写放大与向量重算必须分开统计。

#### 2.4.8.5 GaussVector JSONB / EnumType 过滤与 Dense 性能测试

**A. 标量和 JSONB 过滤**

~~~sql
-- EnumType 精确过滤
SELECT enum_type_id, enum_value_id
FROM t_oag_enum_{ontology_id}
WHERE enum_type_id = :enum_type_id;

-- ObjectType + Property 在同一 JSONB 元素内过滤
SELECT enum_type_id, enum_value_id
FROM t_oag_enum_{ontology_id}
WHERE property_bindings @>
      '[{"object_type_id":"ot_device","property_id":"p_brand"}]'::jsonb;

-- EnumType + ObjectType + Property 联合过滤
SELECT enum_type_id, enum_value_id
FROM t_oag_enum_{ontology_id}
WHERE enum_type_id = :enum_type_id
  AND property_bindings @>
      '[{"object_type_id":"ot_device","property_id":"p_brand"}]'::jsonb;
~~~

G0 / G1 / G2 对比记录 EXPLAIN ANALYZE 是否使用复合主键 B-tree、GIN / Bitmap Index Scan，估算与实际行数偏差、扫描父记录数、Buffer / Heap Fetch、P50 / P95 / P99、CPU、逻辑读 / 物理读、索引大小及增删改吞吐。低选择率应验证索引是否减少扫描；高选择率允许优化器选择顺序扫描。

**B. Dense 过滤检索对照：**

| 编号 | 路径 | 目的 |
|---|---|---|
| V1 | GsIVFFLAT 全局 ANN，不带过滤 | Dense 基线 |
| V2 | GsIVFFLAT + enum_type_id + JSONB @> | 验证类型和归属过滤能否在 ANN 阶段下推 |
| V3 | 复合主键 / GIN 先筛选 enum_identity，再精确 COSINE 排序 | 过滤范围内准确 TopK 基线 |
| V4 | binding_pair_ids + GsDiskANN | 验证数组标量混合过滤 |

若 V2 的过滤发生在 ANN TopK 之后，会造成候选不足；必须由执行计划确认。V3 先按父级 enum_type_id 和 / 或 GIN 过滤，再对候选身份精确排序。V4 的 pair ID 必须整体映射 (object_type_id, property_id)，不得拆开交叉过滤；数组长度和索引操作符限制按目标版本验证。

指标定义：

~~~text
FilteredEnumRecall@K
= ANN 返回 enum_identity 与同一过滤范围内精确 TopK 的交集数量
  / min(K, 过滤范围内可用唯一 enum_identity 数量)

FilteredTopKFillRate
= 返回的不同 enum_identity 数量
  / min(K, 过滤范围内可用唯一 enum_identity 数量)

UniqueEnumParentHitRate
= 去重后的 enum_identity 数量 / 原始命中数量
~~~

Ground Truth 必须是在相同 enum_type_id / bindingFilters 范围内精确计算的 COSINE TopK；相同 value 跨 EnumType 的父记录分别计数。

#### 2.4.8.6 OpenSearch Nested 性能测试

**索引写入与容量：** 按 N / T / M / B_avg / B_p95 / B_max 写入，记录 Bulk 吞吐、P95、Refresh、Segment Merge、索引大小、CPU、Heap、磁盘 IO、拒绝 / 重试；统计唯一父文档数与 Nested 子文档数；检查 index.mapping.nested_objects.limit 等约束。

**查询对照：**

| 场景 | 查询 | 重点 |
|---|---|---|
| OQ1 | 父级 value / display / synonyms | 无过滤基线 |
| OQ2 | 父级 enum_type_id term | EnumType 过滤 |
| OQ3 / OQ4 | Nested 仅 object_type_id / 仅 property_id | 单条件归属 |
| OQ5 | 同一个 Nested bool.filter 中 object_type_id + property_id | 双 ID 精确归属 |
| OQ6 | enum_type_id term + Nested 双 ID | 类型与归属联合过滤 |
| OQ7 | 多组 Nested OR | 1 / 5 / 20 组成本 |
| OQ8 / OQ9 | 不带 / 带 inner_hits | 命中绑定证据开销 |
| OQ10 | 完整 _source.property_bindings 回传 | Source 解析、网络和响应体成本 |

Nested 查询必须验证 ObjectType ID 与 Property ID 来自同一绑定元素，EnumType 条件命中父级字段。inner_hits 只返回本次命中的绑定证据；Value-only 需要完整归属时单独测量父级 Source 回传，不得把 inner_hits.size 当作绑定总数。

#### 2.4.8.7 端到端压测方法

覆盖 Value-only、Value + EnumType、Value + ObjectType / Property、Value + EnumType + ObjectType + Property、Value + defaultDataValue、Value + 多组绑定条件。并发档位 1、5、10、20、50；冷缓存与预热缓存分别执行；每场景预热 5 分钟、采样 20 分钟、至少 3 轮。分纯查询、在线检索与导入并行的混合负载、高扇出专项三类。固定数据库规格、版本、分片副本、向量维度、Embedding 模型、Bulk 和索引参数。

#### 2.4.8.8 性能指标与验收标准

**入库 / 容量指标：**

~~~text
sourceRows/s
uniqueEnumValues/s
enumTypes
bindingPairs/s
enumIdentityMergeDuration
jsonbSerializeDuration
gaussParentWriteDuration
compositePrimaryKeyIndexSizeBytes
ginIndexBuildDuration
ginIndexSizeBytes
vectorIndexBuildDuration
opensearchNestedBulkDuration
opensearchParentDocs
opensearchNestedDocs
opensearchIndexSizeBytes
parentRowUpdateDuration
parentRowLockWaitDuration
writeAmplificationBytes
embeddingCallsPerEnumIdentity
enumTypeMetadataRefreshDuration
CPU / memory / disk IO / WAL
~~~

**在线检索指标：**

~~~text
enumTypeFilterDuration
jsonbFilterDuration
jsonbFilterSelectivity
ginIndexHitRatio
filteredEnumRecallAtK
filteredTopKFillRate
uniqueEnumParentHitRate
nestedQueryDuration
innerHitsDuration
parentSourceFetchDuration
bindingExpansionDuration
responsePayloadBytes
rrfDuration
endToEndEnumRecallDuration
P50 / P95 / P99
QPS / timeoutRate / errorRate
~~~

**正确性验收：**

- 同一 (enum_type_id, enum_value_id) 在 GaussVector 只有一条父记录、一份向量，在 OpenSearch 只有一个父文档；
- 相同 value 跨 EnumType 保留独立父记录、独立向量和各自 defaultDataValue；
- 同一身份的 value、defaultDataValue 和 EnumType 公共元数据一致；冲突记录不得发布；
- 每个父记录的绑定集合与源数据去重后的 (object_type_id, property_id) 集合完全一致，绑定丢失率和重复率均为 0；
- 双 ID 过滤不存在跨绑定交叉匹配，错误组合误命中率为 0；
- Dense / Lexical 按 (enum_type_id, enum_value_id) 对齐；TopK 不按 value 文本去重，也不受绑定数量放大；
- EnumType.defaultValue 必须引用 values[] 中已有 EnumValue，不得重复生成索引记录；
- 并发 UPSERT / DELETE 和故障重放后，两端最终一致。

**性能验收：**

1. 低选择率的 EnumType / JSONB 查询验证复合主键和 GIN 的实际执行计划；高选择率允许顺序扫描；
2. 带过滤 Dense 检索以相同过滤范围内精确 COSINE TopK 为 Ground Truth，初始目标 FilteredTopKFillRate >= 95%、FilteredEnumRecall@K >= 95%；
3. OpenSearch Nested 查询记录不同 T / M / 绑定规模下的 P95 / P99 和索引容量；
4. 全量构建、增量绑定更新、EnumType 元数据更新和在线检索分别给出吞吐、延迟、资源和空间报告；混合负载不得违反项目已约定的在线服务目标；
5. 绝对耗时阈值结合目标环境规格和在线服务预算确定，不用单机值替代生产 SLA。

**方案决策：**

| 测试结果 | 建议 |
|---|---|
| GIN 过滤有效且写入、空间成本可接受 | 保持 JSONB 父记录 + GIN |
| jsonb_hash_ops 在目标版本综合更优且只需 @> | 选择 jsonb_hash_ops；需要 ? / ?& / ?| 时选择 jsonb_ops |
| EnumType 过滤主要命中复合主键前缀 | 不额外创建冗余 enum_type_id 索引 |
| ANN 过滤不能保证过滤范围内 TopK | GIN / 标量预过滤 + 精确 COSINE；必要时评估 GsDiskANN |
| 高扇出导致 GIN 写放大或行锁竞争明显 | 与 G4 绑定映射表对照 |
| Nested 查询或完整绑定回传成为瓶颈 | 优先减少不必要的 inner_hits / Source 回传，再评估冗余过滤字段或独立绑定查询 |

测试报告至少包含 N / T / M、索引方案、执行计划、索引大小、全量构建耗时、增量吞吐、不同过滤选择率下的 P50 / P95 / P99、FilteredEnumRecall@K、FilteredTopKFillRate、资源消耗和最终方案选择。未完成目标版本验证和实测前，GIN 操作符类及 ANN 过滤路径均属于候选策略，不提前认定为性能最优。

实现参考：[GaussDB JSONB 操作符与 GIN](https://support.huaweicloud.com/intl/zh-cn/centralized-ref-v10-gaussdb/gaussdb-38-0052.html)、[GaussDB CREATE INDEX](https://support.huaweicloud.com/intl/zh-cn/centralized-ref-v10-gaussdb/gaussdb-38-0258.html)、[GaussDB GsIVFFLAT](https://support.huaweicloud.com/intl/zh-cn/centralized-vector-devg-v10-gaussdb/gaussdb-80-0007.html)、[GaussDB GsDiskANN 混合索引](https://support.huaweicloud.com/intl/zh-cn/centralized-vector-devg-v10-gaussdb/gaussdb-80-0012.html)、[OpenSearch Nested](https://docs.opensearch.org/latest/field-types/nested/) 和 [OpenSearch Inner Hits](https://docs.opensearch.org/latest/search-plugins/searching-data/inner-hits/)。

## 2.5 实例元素索引：Instance Value

Instance 索引保存去重后的真实业务列值及其内嵌同义词，不保存整行业务数据。

### 2.5.1 数据范围与 GaussVector / OpenSearch 数据结构

入库粒度：

```text
同一个 Property / ObjectType 作用域内
按 normalized(value) 去重
每个真实 Instance Value 保存 1 条记录
```

例如 5000 万条 Subscriber 数据中，如果 `subLevel` 最终只有 `VIP / GOLD / SILVER / NORMAL` 四个唯一值，则该 Property 最终只保存 4 条实例语义索引记录。

```text
t_oag_instance_{ontology_id}
```

| 字段               | GaussVector 类型       | OpenSearch 类型      |  非空 | 说明 |
| ---------------- | -------------------- | ------------------ | --: | ---- |
| `vector`         | `DOUBLE[]`           | -                  |   ✔ | Instance Value 1024 维向量，仅 GaussVector 保存 |
| `value`          | `VARCHAR(4096 CHAR)` | `keyword + text`   |   ✔ | 去重后的真实标准列值，是权威过滤值 |
| `synonyms`       | `TEXT`               | `text multi-field` |     | 实例值同义词，LF 分隔；用于召回与解释 |
| `property_id`    | `VARCHAR(512 CHAR)`  | `keyword`          |   ✔ | 所属 Property.id；确定性归属键 |
| `property_name`  | `VARCHAR(512 CHAR)`  | `keyword`          |   ✔ | Property 权威 `name` 的索引快照；用于检索结果直接携带归属名称和后续精排语义上下文 |
| `object_type_id` | `VARCHAR(256 CHAR)`  | `keyword`          |     | Property 所属 ObjectType.id；确定性归属键 |
| `object_type_name` | `VARCHAR(512 CHAR)`| `keyword`          |   ✔ | ObjectType 权威 `name` 的索引快照；用于检索结果直接携带归属名称和后续精排语义上下文 |

业务唯一键：

```text
object_type_id + property_id + normalized(value)
```

`property_name / object_type_name` 不参与业务唯一键。OMS 内部来源可由 OAG 从本体资产组装名称；通过 `index-data/notice` 导入的 Instance Value 则要求 OAC/DataSync/业务生产者在 CSV 中显式提供 `property_name / object_type_name`。OAG 正式写入前必须基于当前 ontology generation 校验 ID/Name 一致性；名称不能替代 ID 做归属判断。

`synonyms` 不参与业务唯一键。SearchHit 层的 `recordType=INSTANCE_VALUE` 由 Normalizer 统一补充，不要求增加物理 `type` 字段。

### 2.5.2 向量化内容和规则

Instance Dense 只使用真实值及其同义词：

```text
{value}
{synonyms}
```

规则：

1. `value` 必须放在首行并作为主语义；
2. `synonyms` 只增强别名、黑话、业务俗称的 Dense 召回；
3. `property_name / object_type_name` **保存但不拼入 Instance Embedding**，避免同一属性下大量实例值因为共享父级名称而发生无意义聚类；
4. Dense 命中后必须从同一物理记录带回 `property_id / property_name / object_type_id / object_type_name`，无需在线二次查询本体名称；
5. Instance 不配置 `display_* / description_*` 多语言字段；
6. 对 Struct 等组合值，使用规范化后的可读 `value` 表达作为 `{value}`，不额外注入父对象文本。

### 2.5.3 全文索引内容和规则

检索基于向标检索策略，OpenSearch 检索字段：

```text
Exact / Filter / Return Context:
  property_id
  property_name
  object_type_id
  object_type_name

BM25:
  value
  synonyms.bm25
```

`property_name / object_type_name` 默认不参与 Instance Value BM25 主评分，只作为归属上下文随 `_source` 返回；需要时可用于 keyword 精确过滤/诊断。

命中 value 或 synonym 时统一返回：

```text
value             = 真实标准实例值
property_id       = 所属 Property.id
property_name     = 所属 Property.name
object_type_id    = 所属 ObjectType.id
object_type_name  = 所属 ObjectType.name
```

### 2.5.4 索引存储具体实现

#### 当前实现

当前版本使用单张 `t_oag_instance_{ontology_id}`，同一个规范化值如果属于多组 Property / ObjectType，允许保存多条物理记录：

```text
(value=A, property=P1, propertyName=PN1, objectType=O1, objectTypeName=ON1)
(value=A, property=P2, propertyName=PN2, objectType=O2, objectTypeName=ON2)
```

这样可以避免 `property_id / object_type_id` 数组化带来的更新放大和索引过滤复杂度，同时让每条命中记录天然携带完整可读归属上下文。

GaussVector ANN：

```text
中小规模：GsIVFFLAT + COSINE
千万 / 亿级：GsDiskANN
```

OpenSearch `_id` 与 GaussVector 幂等键均由：

```text
object_type_id + property_id + normalized(value)
```

确定。名称字段不参与 `_id`/幂等键；Property/ObjectType rename 时只需覆盖当前业务记录。

OpenSearch `_source` 与 GaussVector 标量返回列必须同时包含：

```text
property_id
property_name
object_type_id
object_type_name
value
synonyms
```

#### 容量与分表演进

当前正式方案：

```text
单表 + 产品规格约束
```

达到单表容量或性能上限后，优先评估水平拆分；按 ObjectType 分表作为备选，不能在没有容量数据时提前制造大量物理表。

如果未来明确要求“同一个 value 只保存一份向量”，演进为值表 + 归属映射表：

```text
t_oag_instance_value_{ontology_id}
  value_id
  normalized_value UNIQUE
  value
  synonyms
  vector

        1 : N
          ↓

t_oag_instance_binding_{ontology_id}
  value_id
  property_id
  property_name
  object_type_id
  object_type_name
  UNIQUE(value_id, property_id, object_type_id)
```

查询链路：

```text
Value 表 Exact/BM25/Dense
  → value_id
  → Binding 批量展开 property_id / property_name / object_type_id / object_type_name
  → Entity Linking / RRF / LLM 消歧
```

存储演进不能改变上层 Entity Linking 和 `semanticExtensions.valueMappings` 的结果语义；无论单表还是 Value+Binding 双表，检索层必须返回同一组归属 ID + 名称字段。

### 2.5.5 注意事项：索引准入与高基数控制

Instance Value 进入语义索引的基础准入条件：

```text
instance_index_enabled =
  Property.retrieval.enabled = true
  AND datatype_eligible
  AND value_shape_eligible
  AND cardinality_eligible
```

默认不建议向量化：

```text
UUID
手机号
纯技术主键
时间戳
日期
连续数值
高随机编码
```

适合向量化：

```text
产品名称
品牌名称
客户等级
区域名称
业务状态
自然语言标签
人可理解的业务分类
```

高基数自由文本进入单独 Document / RAG Index，不进入 Instance Value Resolver。

DataSync / 业务服务可以源侧预去重，但 OAG 写入前仍必须按 `object_type_id + property_id + normalized(value)` 再次去重并执行幂等 UPSERT；notice CSV 必须同时提供 `property_name / object_type_name`，OAG 基于当前 ontology generation 校验两组 ID/Name 后再写入。

## 2.6 三类索引统一存储与治理

### 2.6.1 幂等 UPSERT / DELETE 与 Generation

三类索引的稳定键：

```text
本体对象：id
Enum Value：(enum_type_id, enum_value_id) → enum_identity，集合元素键为 (object_type_id, property_id)
Instance Value：object_type_id + property_id + normalized(value)
```

统一规则：

1. GaussVector 和 OpenSearch 使用同一稳定业务键；
2. 重复 UPSERT 保持幂等。Enum 以绑定为更新单位归并到值记录，其他类型按记录键覆盖；
3. `synonyms` 以 canonical LF String 整字段覆盖，不做语言 Map merge；
4. Enum DELETE 在双端移除指定绑定，最后一个绑定删除后清理值记录。其他索引按对应业务键删除记录；
5. OpenSearch 使用稳定业务键生成确定性 `_id`；
6. `property_name / object_type_name` 与对应 ID 一起双写到 GaussVector/OpenSearch；OMS 内部来源由 OAG 从本体资产组装，notice 动态来源由 OAC/DataSync/业务生产者在 CSV 中提供，OAG 统一执行 ID/Name 一致性校验；名称不进入稳定业务键；
7. 双写一致性、Chunk 重放和 Publish 由第 3 章统一保证。


### 2.6.2 数据质量治理

OMS / OAG 建索引前至少校验：

```text
ObjectType / Property id 重复或缺失
name / display / description 格式非法
additionalLanguages 槽位配置不一致
SynonymType.synonyms language key 数 > 3
language key 非法或不符合 BCP 47 约定
同一 language 内 synonym 重复
synonym 与 canonical name/display 完全重复
同一业务范围内 synonym 映射冲突
Enum Ref 不存在
Enum values[].id / value 源数据重复
Enum Value.refSynonymTypeId 不存在
Property.referenceEnumId 不存在
Parent ObjectType 缺失
property_id 无法解析 Property.name
object_type_id 无法解析 ObjectType.name
property_name / object_type_name 与当前 ontology generation 的 ID 映射不一致
```

OAG `synonyms` 热字段额外校验：

```text
CRLF / CR 统一为 LF
禁止空 synonym 行
去除首尾空白
规范化后重复 synonym 只保留第一次出现的原文
禁止 JSON Object / JSON Array 写入 synonyms
字段总长度和 synonym 数量受服务配置保护
```

动态 REST / CSV 已经不携带 language key，因此只能校验平铺值，不能在 OAG API 层声明“动态 synonyms 最多 3 种语言”；该约束属于 OMS SynonymType 源模型。

Instance 额外检查：

```text
空 value
超长 value
unique_value_count
同一 object_type_id + property_id 下重复 value
高基数
无意义随机串
非法 UTF-8
```

严重结构错误必须阻断当前记录或批次，不能静默覆盖；冲突必须可观测。

### 2.6.3 本体归属、检索结果与拓扑投影

```text
ObjectType
  → id 直接定位

Property
  → parent_id
  → GraphTopologyCache / has_property 双重校验

Enum Value / Instance Value
  → property_id + object_type_id 记录确定性归属
  → property_name + object_type_name 记录当前 ontology generation 的可读归属快照
```

SeedNodeProjector 规则：

```text
ObjectType      → ObjectType
Property        → Property + 所属 ObjectType
Enum Value      → Property + 所属 ObjectType
Instance Value  → Property + 所属 ObjectType
```

Enum / Instance 作为最终语义证据和 ValueMapping 来源保留，但不直接成为最短路径、K-hop、Connected Component 的拓扑顶点。

### 2.6.4 存储选型汇总

| 类型             | Dense 主内容                               | Lexical 主内容                       | GaussVector ANN                    | 主要过滤字段                         |
| -------------- | --------------------------------------- | --------------------------------- | ---------------------------------- | ------------------------------ |
| 本体对象           | name + display + description + synonyms | name/display/description/synonyms | `GsIVFFLAT + COSINE`               | `type /id / parent_id`         |
| Enum Value     | value  + description + synonyms         | value/description/synonyms        | `GsIVFFLAT + COSINE`               | `property_bindings[]` 内的两个归属 ID |
| Instance Value | value + synonyms                        | value/synonyms                    | 中小规模 `GsIVFFLAT`；千万/亿级 `GsDiskANN` | `object_type_id / property_id` |

Enum/Instance 的 Dense 与 Lexical 命中都必须返回 `property_id / property_name / object_type_id / object_type_name`。两个名称字段是精排与解释上下文，不改变 Dense/Lexical 的主召回文本，也不改变稳定业务键。

### 2.6.5 关键注意事项

1. **三类稳定实体、三套物理索引**，不要把 Enum/Instance 混入本体对象表；
2. **Dense 与 Lexical 共用同一业务数据模型**，不能维护两套字段语义；
3. **多语言字段按列展开**：固定 zh/en + lang_1/lang_2；Instance 不配置 display/description 多语言列；
4. **Synonym 内嵌而不独立建记录**，OAG 中统一为 LF String；
5. **Enum/Instance 的真实过滤值始终是 `value`**，synonym/display 只能用于召回和解释；
6. **Instance 向量只使用 value + synonyms**，不拼 Property/ObjectType 文本；
7. **业务唯一键不包含 synonyms**，同义词变化只能覆盖现有业务记录；
8. **ANN 参数按表规模独立配置**，实例表不能机械复用本体对象表的 ANN 参数；
9. **Property 作用域必须由 parent_id / object_type_id 约束**，避免跨对象错误链接；
10. **Enum/Instance 归属名称随命中返回**：`property_name / object_type_name` 与 ID 同记录保存，避免 RRF/精排阶段为每个 Value 再做名称查表；
11. **版本信息放 Generation / Import Job**，不向每条向量记录扩散运维字段。

---

# 3. 语义索引管理：构建、数据接入、任务、MinIO 与一致性

本章定义 OAG 语义索引从**触发、数据准备、文件交付、任务执行、双存储写入到校验发布**的完整生命周期。第 2 章回答“索引存什么、怎么检索”，本章回答“这些索引如何可靠地构建、更新和恢复”。

统一执行主线：

```text
触发/通知
→ 创建或关联持久化 Task
→ OMS 读取或 MinIO 文件交付
→ Schema / Ontology Mapping 校验
→ Streaming / Normalize / Dedup
→ Embedding
→ GaussVector + OpenSearch 幂等双写
→ Verify
→ Publish
→ FINISHED
```

核心原则：**动态 Enum / Instance 无论数据量大小，都统一通过 MinIO CSV + `index-data/notice` 交付；`instanceDataSourceMode` 只决定谁读取业务数据源，不决定是否使用 MinIO。**

---

## 3.1 职责边界与总体架构

### 3.1.1 角色职责

#### OMS

负责提供 ObjectType / Property、多语言 display/description、SynonymType、EnumType / values[]、Property→ObjectType 和 Property→EnumType 等本体资产。OAG 根据 OMS 资产构建 `t_oag_{ontology_id}` 和静态 Enum Value 索引；App 安装事件可以触发 OAG 创建种子索引任务。

#### OAC

OAC 是有 OAC 部署中的业务数据统一抽取入口，负责：

```text
接收 OAG 下发的 tenantId / ontologyId / taskId / dataType / importMode
根据本体映射访问业务数据源
抽取 Enum Value / Instance Value
执行源侧基础标准化和必要去重
生成 UTF-8 CSV、上传 MinIO 并调用 OAG 通知接口
```
OAC 不负责 Embedding、GaussVector/OpenSearch 写入、Generation 发布或索引任务终态管理。手动构建场景由 OAG 编排 OAC，管理台/OMS 不直接调用 OAC 查询业务数据。

#### DataSync / 业务数据服务

DataSync 或业务数据服务负责定时/事件驱动的大规模实例数据准备与文件交付：

```text
读取 Property.retrieval.enabled = true 的 Property
访问实际数据源
提取真实 Instance Value
源侧去重 / 基础标准化
建立 value 与 Property 的映射
生成 UTF-8 CSV 文件
上传到双方约定的 MinIO Bucket
调用 OAG index-data/notice 注册导入任务
```

当生产者能够产生动态 Enum Value 时，也可以使用相同 CSV 通知接口生成索引。

DataSync/业务数据服务不负责 Embedding、GaussVector/OpenSearch Client、ANN/全文索引构建、OAG 物理表创建、Generation 发布以及最终去重和双存储一致性。

#### OAG

OAG 统一负责：

```text
对外 API 和索引任务创建
OMS 资产读取与 OAC 抽取编排
GaussDB 任务状态持久化
请求 / CSV Schema 校验
Enum / Instance 本体映射校验
Normalize / Dedup
Embedding
GaussVector Bulk Write
OpenSearch Bulk Write
ANN / 全文索引校验
Generation 发布
在线检索
任务查询 / 重试 / 取消 / 错误查询
```

> **OMS/OAC/DataSync/业务服务提供资产或业务语义数据，OAG 统一把数据转换为可检索的向量/全文索引并对发布结果负责。**

---


[实例值索引同步流程](https://clouddragon.huawei.com/cloudmodeling/myspace/diagram?diagramId=c60d4e61fce6420ca2f704859a06e4f6)![实例值索引同步流程](https://cloudmodelingapi.tools.huawei.com/cloudmodelingdrawiosvr/d/027c8ce242aa4f9fb8478a134171cb25?t=1788680248217)

1、手动创建索引->OAC : 应对首次全量索引创建 和 索引更新 场景  
2、通知OAG->OAG读取minio文件：应对大数据量首次全量和非首次增量数据索引入库

### 3.1.2 总体索引构建架构

```mermaid
flowchart TD
    subgraph T[触发方]
      APP[App 安装或 OMS 事件]
      MANUAL[手动构建或更新]
      SYNC[定时或事件同步]
    end

    subgraph S[数据准备]
      OMS[OMS 本体资产]
      OAC[OAC 抽取]
      PRODUCER[DataSync 或业务服务]
      MINIO[(MinIO)]
    end

    subgraph G[OAG Index Engine]
      API[Onto Retrieval API]
      TASK[IndexTaskManager 和 GaussDB]
      PIPE[Validate Normalize Dedup Embedding]
      STORE[GaussVector 和 OpenSearch]
      PUB[Verify 和 Publish]
    end

    APP --> API
    MANUAL --> API
    API --> TASK
    TASK --> OMS
    TASK --> OAC
    OAC -->|数据 putObject| MINIO
    SYNC --> PRODUCER
    PRODUCER -->|putObject| MINIO
    OAC -->|notice| API
    PRODUCER -->|notice| API
    MINIO -->|stream| PIPE
    OMS --> PIPE
    PIPE --> STORE --> PUB --> TASK
```


#### 与 DataSeek / NL2SQL 的模型边界

与 DataSeek/NL2SQL 的对齐采用统一语义值逻辑模型：`ontology_id / object_type_id / property_id / value / normalized_value / source / version / update_type`。OAG 保持 BM25 + Dense 的混合检索契约和“值 → Property/ObjectType”归属解析能力；未来 NL2SQL 可以复用同一语义值字典和归属信息，而不要求共享 OAG 的物理向量表。


### 3.1.3 统一 Import Pipeline 边界

所有来源最终进入同一 Pipeline：

```text
Input
→ SchemaValidator
→ OntologyMappingValidator
→ Normalizer
→ Deduplicator
→ EmbeddingInputBuilder
→ Embedding
→ GaussVector Bulk Writer + OpenSearch Bulk Writer
→ Verifier
→ Publisher
```

生产者（OAC / DataSync / 业务服务）只提供**业务语义数据**，不生成 `vector`，不直接访问 GaussVector/OpenSearch，也不管理 Generation 终态。OAG 对最终去重、Embedding、双写一致性、Verify 和 Publish 负责。

---

## 3.2 数据来源、接入模式与场景选择

### 3.2.1 数据读取责任模式

```yaml
indexBuild:
  instanceDataSourceMode: OAC   # OAC | BUSINESS_NOTICE
```

| 模式                | 谁访问业务数据源        | 固定数据流                                                                 | 适用场景                     |
| ----------------- | --------------- | --------------------------------------------------------------------- | ------------------------ |
| `OAC`             | OAC             | OAG build → OAC 抽取 → MinIO → `index-data/notice(triggerTaskId)` → OAG | OAC 能访问目标业务数据源，适合人工创建/更新 |
| `BUSINESS_NOTICE` | DataSync / 业务服务 | 业务服务抽取 → MinIO → `index-data/notice` → OAG                            | OAC 不对接该源，或同步责任属于业务域     |

`instanceDataSourceMode` 是部署/业务架构配置，不允许根据单次任务数据量动态切换。小数据量和大数据量的数据交付协议完全一致，差异只在文件大小、Chunk 数、Worker/Batch 参数。

### 3.2.2 数据类型与来源

```text
本体定义
  → OMS 本体资产

ENUM_VALUE
  → OMS 静态 Enum；或 OAC / 业务生产者交付动态 Enum CSV

INSTANCE_VALUE
  → OAC / DataSync / 业务服务交付 Instance CSV
```

### 3.2.3 场景选择矩阵

| 场景                  | 外部调用组合                               | `instanceDataSourceMode` | `importMode`   | 数据交付                           |
| ------------------- | ------------------------------------ | ------------------------ | -------------- | ------------------------------ |
| App 安装/OMS 事件构建本体对象 | OMS → OAG                            | -                        | `FULL_REPLACE` | OMS 本体资产                       |
| 首次全量，有 OAC          | build → OAC → MinIO → notice → query | `OAC`                    | `FULL_REPLACE` | MinIO CSV                      |
| 人工触发增量更新，有 OAC      | build → OAC → MinIO → notice → query | `OAC`                    | `INCREMENTAL`  | MinIO CSV                      |
| 定时/事件同步，由业务侧负责      | putObject → notice → query           | `BUSINESS_NOTICE`        | `INCREMENTAL`  | MinIO CSV                      |
| 已有全量文件导入/重建         | putObject → notice → query           | `BUSINESS_NOTICE`        | `FULL_REPLACE` | MinIO CSV                      |
| 清理当前本体全量实例索引        | `index-data/notice` → query          | -                        | `CLEAR`        | 无需文件；`dataType=INSTANCE_VALUE` |

选择规则：首次创建或明确重建使用 `FULL_REPLACE`；只提交变化数据使用 `INCREMENTAL`；需要清空当前本体全部实例值索引时使用 `INSTANCE_VALUE + CLEAR`。不要用 `INCREMENTAL` 模拟首次全量，也不要把日常增量提交为全量替换。

### 3.2.4 容量规格

| 档位 | 源侧用户规模 | 数据交付 | OAG Profile |
|---|---:|---|---|
| Software | ≤ 10,000 用户（1W） | MinIO CSV | `LIGHTWEIGHT_BULK` |
| SEC | ≤ 1,000,000 用户（100W） | MinIO CSV | `RECOVERABLE_BULK` |
| 超出 SEC | > 1,000,000 用户 | MinIO CSV | 专项容量/性能评估 |

1W/100W 表示**源侧业务用户数**，不是最终去重后的向量条数。容量验收至少同时记录：

```text
sourceUsers
sourceRows
semanticProperties
uniqueValues
finalIndexRows
```

实际 Embedding 和存储规模以 `uniqueValues / finalIndexRows` 为准。

### 3.2.5 OAG开租和MinIO桶创建

OAG开租时默认创建 MinIO桶`onto-retrieval`, 在开租模板中增加MinIO开租的broker声明，样例如下：

```
dependency:  
  - middleware:  
      serviceInstances:  
        - oagminio:  
            instanceId:  
            serviceBrokerName: middleware-broker  
            plan:  
              serviceId: minio  
              planId: all  
              description:  
              labels:  
                oag: oag  
              parameters:  
                labels:  
                  instanceName: {minio_name}  
                bucket: onto-retrieval
                storage: 10gb
```

 DataSync 将索引原始数据文件csv传到上述的桶中。DataSync访问minio走LB，LB使用浮动地址访问。
 
---

## 3.3 对外接口与任务操作契约

本章只定义**索引管理接口**。语义检索 `subgraph/semantic-search` 属于第 4～6 章运行态检索链路，本章不重复定义其 Request/Response。

所有索引管理 REST API 使用统一 Namespace：

```text
/v1/onto-retrieval/{ontologyId}
```

### 3.3.1 公共协议

##### Content-Type

```http
Content-Type: application/json
Accept: application/json
```

MinIO 文件导入接口自身仍使用 JSON 注册文件，不通过 `multipart/form-data` 直接上传大文件；CSV 先由 DataSync 上传到双方约定的 MinIO Bucket，再调用 `index-data/notice`。

##### 公共 Path 参数

**OntologyPath 参数列表**

| 参数名称         | 类型     | 是否必选 | 默认值 | OpenAPI 约束                                   | 说明                       |
| :----------- | :----- | :--- | :-- | :------------------------------------------- | :----------------------- |
| `ontologyId` | String | 是    | -   | `in: path`，`required: true`，`maxLength: 256` | 本体唯一 ID；必须与 URI 中的目标本体一致 |

##### 公共 Header 参数

**OAGCommonHeaders 参数列表**

| 参数名称              | 类型     | 是否必选     | 默认值                | OpenAPI 约束                                     | 说明                   |
| :---------------- | :----- | :------- | :----------------- | :--------------------------------------------- | :------------------- |
| `x-gde-tenant-id` | String | 是        | -                  | `in: header`，`required: true`，`maxLength: 256` | 租户 ID；OAG 按租户隔离本体和任务 |
| `Content-Type`    | String | POST 请求是 | `application/json` | `application/json`                             | 请求体编码类型              |
| `Accept`          | String | 否        | `application/json` | `application/json`                             | 响应类型                 |

##### 公共 HTTP 状态码

| HTTP 状态码                    | 场景                                                     | Response Schema                                            |
| :-------------------------- | :----------------------------------------------------- | :--------------------------------------------------------- |
| `200 OK`                    | 同步查询成功                                                 | 对应接口 Success Response                                      |
| `202 Accepted`              | 异步导入、重试或取消请求已接受                                        | `AsyncTaskAcceptedResponse` / `BatchTaskOperationResponse` |
| `400 Bad Request`           | Path/Header/Body/Query 参数校验失败                          | `ValidationErrorResponse`                                  |
| `404 Not Found`             | Ontology、Task 或同步校验的资源不存在                              | `BusinessErrorResponse`                                    |
| `409 Conflict`              | 幂等键冲突、任务状态不允许当前操作                                      | `BusinessErrorResponse`                                    |
| `429 Too Many Requests`     | 导入任务或接口触发限流                                            | `BusinessErrorResponse`                                    |
| `500 Internal Server Error` | OAG 内部未预期异常                                            | `BusinessErrorResponse`                                    |
| `503 Service Unavailable`   | GaussDB、Embedding、GaussVector、OpenSearch、MinIO 等依赖暂不可用 | `BusinessErrorResponse`                                    |

> 对异步导入接口，`202 Accepted` 仅表示任务已成功写入 GaussDB 并进入执行队列，不表示数据已经完成 Embedding、双写或发布。

##### 幂等规则

`requestId` 是调用方生成的业务幂等键，最大长度 256。OAG 使用：

```text
ontologyId + requestId
```

作为任务级幂等约束：

```text
相同 ontologyId + requestId + 相同请求语义
  → 返回原 taskId，不重复创建任务

相同 ontologyId + requestId + 不同 dataType/importMode/数据内容
  → HTTP 409 IDEMPOTENCY_CONFLICT
```

---

当前索引管理接口清单：

| 场景         | Method | URI                                                  | 说明                                          |
| ---------- | ------ | ---------------------------------------------------- | ------------------------------------------- |
| MinIO 数据通知 | POST   | `/v1/onto-retrieval/{ontologyId}/index-data/notice`  | 注册不可变 CSV；可使用 `triggerTaskId` 绑定已有 OAC Task |
| 批量查询任务     | POST   | `/v1/onto-retrieval/{ontologyId}/index-tasks/query`  | 查询任务、进度、错误码和文件信息                            |
| 批量重试任务     | POST   | `/v1/onto-retrieval/{ontologyId}/index-tasks/retry`  | 对业务选择的失败 Task 执行技术可恢复性校验并重试                 |
| 批量取消任务     | POST   | `/v1/onto-retrieval/{ontologyId}/index-tasks/cancel` | 请求取消非终态 Task                                |

### 3.3.2 手动构建/更新索引

##### 大数据量时序

```mermaid
sequenceDiagram
    participant C as 管理台或 OMS
    participant G as OAG
    participant A as OAC
    participant M as MinIO
    participant I as 索引存储

    C->>G: POST index-tasks/build
    G-->>C: 202 + taskId
    G->>A: 请求抽取并传递 taskId
    A->>A: 生成不可变 CSV
    A->>M: putObject
    A->>G: POST index-data/notice + triggerTaskId
    G->>M: getObject 流式读取
    G->>G: 校验、去重、Embedding
    G->>I: 双写、校验并发布
    C->>G: POST index-tasks/query
    G-->>C: SUCCESS 或失败详情
```

数据同步过程中，管理台/OMS **不得再次调用** `index-data/notice`；该通知由持有文件信息和校验和的 OAC 发起，从而避免一个文件被重复注册为两个任务。

批量对象属性抽取的 OAG→OAC 接口、`Property.retrieval.enabled` 校验、OMS binding/数据源连接解析、对象级 CSV 文件组及逐对象 notice 流程，详见配套文档：[OAC 语义字段批量抽取与 MinIO 交付接口设计方案](./OAC语义字段批量抽取与MinIO交付接口设计方案.md)。

### 3.3.3 MinIO 索引数据通知

`triggerTaskId` 语义：

- 不传：OAG 新建 `sourceType=MINIO` Task，适用于 DataSync/业务服务直接交付全量或增量文件；
- 传入：只允许 OAC/受信任生产者使用，必须与原 Task 的 tenant/ontology/dataType/importMode 一致；绑定后不创建第二个 Task；
- 同一 `triggerTaskId` 重复提交相同 `files + sha256` 返回原 Task；内容变化返回 `409 IDEMPOTENCY_CONFLICT`；
- 普通管理台不自行拼装 `triggerTaskId`。

对于百万/千万级实例值及大规模枚举数据，默认使用 MinIO 文件通道：

```text
OAC / DataSync / 业务服务 → 生成 CSV → S3 putObject 到双方约定 Bucket → POST index-data/notice
         → OAG 创建任务 → S3 getObject 流式读取
         → Normalize/Dedup/Embedding/Bulk Write/Verify/Publish
```

#### 接口定义

##### 典型场景

OAC、DataSync 或业务数据服务定期或按事件生成大规模枚举/实例列值文件，数据量不适合通过 HTTP JSON Body 直接提交，需要使用 MinIO 进行解耦、流式消费和失败重试。

##### 接口功能

注册已经上传到 MinIO 的一个或多个 UTF-8 CSV 对象，或在 `dataType=INSTANCE_VALUE, importMode=CLEAR` 时发起实例值全量索引清理。接口同步校验请求结构和基础资源信息，创建持久化异步任务。

##### 调用方法

POST

##### URI

```text
/v1/onto-retrieval/{ontologyId}/index-data/notice
```

对应 Spring 接口：

```java
@PostMapping("/v1/onto-retrieval/{ontologyId}/index-data/notice")
```

##### 请求参数

**IndexFileImportRequest 参数列表**

| 参数名称            | 类型                  | 是否必选 | 默认值 | OpenAPI 约束                                 | 说明                                                                 |
| :-------------- | :------------------ | :--- | :-- | :----------------------------------------- | :----------------------------------------------------------------- |
| `requestId`     | String              | 是    | -   | `minLength: 1`，`maxLength: 256`            | 调用方幂等键；文件直接导入时用于创建任务，关联任务时用于通知幂等                                   |
| `triggerTaskId` | String              | 否    | -   | `maxLength: 256`                           | OAC 交付文件时关联手动构建产生的原任务；直接文件导入不传                                     |
| `dataType`      | String              | 是    | -   | `enum: [METADATA_ENUM, INSTANCE_VALUE]`    | 当前文件批次的数据类型                                                        |
| `importMode`    | String              | 是    | -   | `enum: [FULL_REPLACE, INCREMENTAL, CLEAR]` | 全量替换、增量导入或全量清理索引；`CLEAR` 仅允许 `dataType=INSTANCE_VALUE`             |
| `files`         | Array[MinioCsvFile] | 条件必选 | -   | `minItems: 1`                              | `FULL_REPLACE/INCREMENTAL` 时必选；`CLEAR` 时选填，同时必须指定 `INSTANCE_VALUE` |

**MinioCsvFile 参数列表**

| 参数名称 | 类型 | 是否必选 | 默认值 | OpenAPI 约束 | 说明 |
|---|---|---|---|---|---|
| `bucket` | String | 是 | - | `minLength: 3`，`maxLength: 63` | 双方部署时约定并加入 OAG allowlist 的 MinIO Bucket |
| `objectKey` | String | 是 | - | `minLength: 1`，`maxLength: 1024` | CSV 对象 Key；任务完成前不得覆盖同一 Key |
| `fileFormat` | String | 否 | `CSV` | `enum: [CSV]` | 当前只支持 CSV |
| `encoding` | String | 否 | `UTF-8` | `enum: [UTF-8]` | 当前只支持 UTF-8 |
| `hasHeader` | Boolean | 否 | `true` | 当前必须为 `true` | CSV 第一行为 Header |
| `rowCount` | Integer(int64) | 否 | - | `minimum: 0` | 预期数据行数，不含 Header；OAG 用于校验/观测 |
| `size` | Integer(int64) | 否 | - | `minimum: 0` | 预期文件字节数；OAG 可通过 `headObject` 二次校验 |
| `sha256` | String | 是 | - | `pattern: ^[A-Fa-f0-9]{64}$` | CSV 原始字节流 SHA-256，只校验文件内容 |
| `scope` | Object | 条件必选 | - | 四个子字段全部必填 | V2 文件级对象属性归属；适用于 `METADATA_ENUM / INSTANCE_VALUE` |
| `op` | String | 条件必选 | - | `enum: [UPSERT, DELETE]` | V2 文件级操作，作用于该文件全部数据行；V1 仍从 CSV 行内读取 |

V2 的 `scope` 结构：

| 子字段 | 类型 | 是否必选 | 说明 |
|---|---|---|---|
| `scope.objectTypeId` | String | 是 | ObjectType.id，确定性归属 ID |
| `scope.objectTypeName` | String | 是 | 当前 ontology generation 下的 ObjectType.name 快照 |
| `scope.propertyId` | String | 是 | Property.id，确定性归属 ID |
| `scope.propertyName` | String | 是 | 当前 ontology generation 下的 Property.name 快照 |

JSON 字段与 V1 CSV 字段对应关系：

| V2 notice 字段 | V1 CSV 字段 |
|---|---|
| `scope.objectTypeId` | `object_type_id` |
| `scope.objectTypeName` | `object_type_name` |
| `scope.propertyId` | `property_id` |
| `scope.propertyName` | `property_name` |
| `op` | `op` |

兼容约束：

- `scope` 和 `op` 对接口 DTO 均为可选字段，以兼容已有调用方。
- 两者均未提供时，按 V1 逐行 CSV 解析。
- `scope` 四个字段完整且 `op` 合法时，按 V2 文件级元数据解析。
- 只提供其中一部分、字段为空或 `scope` 与 `op` 不成对时，任务失败；禁止自动回退到另一种格式。

##### notice 对应 CSV 文件结构与双模式兼容规则

`index-data/notice` 继续使用现有 `IndexFileImportRequest` 和 `files[]`，不新增接口、不改变既有必填字段。文件级 `scope/op` 是 `MinioCsvFile` 的可选扩展字段，统一适用于 `METADATA_ENUM` 和 `INSTANCE_VALUE`。

`dataType` 仍决定数据类别；对于两种数据类型，OAG 均根据每个文件的 `scope/op` 是否完整，选择 V1 或 V2 解析模式：

| 数据类型 | 解析模式 | `files[].scope` | `files[].op` | CSV Header | 解析方式 |
|---|---|---|---|---|---|
| `METADATA_ENUM` | V1：逐行元数据（兼容模式） | 不提供 | 不提供 | `property_id,property_name,object_type_id,object_type_name,value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue,op` | 每行解析归属字段、枚举语义字段和 op |
| `METADATA_ENUM` | V2：文件级元数据（新增模式） | 四个字段全部提供 | 提供合法值 | `value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue` | 文件级读取 scope/op；每行解析枚举值及其业务语义字段 |
| `INSTANCE_VALUE` | V1：逐行元数据（兼容模式） | 不提供 | 不提供 | `property_id,property_name,object_type_id,object_type_name,value,synonyms,op` | 每行解析归属字段、value、synonyms、op |
| `INSTANCE_VALUE` | V2：文件级元数据（新增模式） | 四个字段全部提供 | 提供合法值 | `value` | 文件级读取 scope/op，每行只解析 value |

V2 统一采用文件级 `scope/op`，但 CSV 行内容按数据类型区分：

- `INSTANCE_VALUE`：每行只保留 `value`，因为实例值不承载枚举描述信息。
- `METADATA_ENUM`：每行继续保留 `value/display/description/synonyms/defaultDataValue`，这些字段属于枚举值自身的语义信息，不能移到文件级，也不能删除；只将重复的对象属性归属字段和操作字段移出 CSV。

同一个 notice 请求内必须满足：

1. 所有 `files[]` 的 `dataType` 相同，且仍只允许一个 MinIO Bucket；
2. `METADATA_ENUM` 和 `INSTANCE_VALUE` 均支持 V1/V2；迁移期允许同一请求内不同文件分别使用 V1 或 V2；
3. 每个文件必须严格匹配自身解析模式及 `dataType` 对应的 Header，不允许按列名猜测、自动补列或忽略不匹配字段；
4. 单个 V2 文件只允许承载一个 `(objectTypeId, propertyId)`；同一对象属性的大文件可按相同 scope/op 拆分多个 part 文件；
5. `scope` 或 `op` 部分提供、字段为空或二者不成对时直接报错，不得自动回退到 V1；
6. V2 的 `scope` 必须完整包含 ObjectType / Property 的 ID 和名称；OAG 以 ID 确定归属，并校验名称快照及 Property 与 ObjectType 的从属关系。

`CLEAR` 不读取 CSV，因此不存在 CSV Schema：

| `dataType` | `importMode` | CSV 文件要求 | 规范 Header |
|---|---|---|---|
| `METADATA_ENUM` | `FULL_REPLACE / INCREMENTAL` | `files` 必选，V1 或 V2 | V1：`property_id,property_name,object_type_id,object_type_name,value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue,op`；V2：`value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue` |
| `INSTANCE_VALUE` | `FULL_REPLACE / INCREMENTAL` | `files` 必选，V1 或 V2 | V1：`property_id,property_name,object_type_id,object_type_name,value,synonyms,op`；V2：`value` |
| `INSTANCE_VALUE` | `CLEAR` | `files` 可省略且不读取 | 无 |

> Header 是接口契约的一部分。V1/V2 各自有唯一规范 Header；不允许列缺失、列重排或额外未知列。V1/V2 的选择由文件级元数据决定，而不是由 OAG 猜测 CSV 内容决定。

**METADATA_ENUM CSV 字段**

**V1：逐行元数据（已有格式，完全兼容）**

Header：

```csv
property_id,property_name,object_type_id,object_type_name,value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue,op
```

| CSV 字段 | UPSERT | DELETE | 说明 |
|---|---:|---:|---|
| `property_id` | 必选 | 必选 | 引用 Enum 的 Property.id；作为绑定归属的一部分 |
| `property_name` | 必选 | 必选 | Property 的规范 `name`；生产者提供，OAG 校验 ID/Name 一致性 |
| `object_type_id` | 必选 | 必选 | Property 所属 ObjectType.id |
| `object_type_name` | 必选 | 必选 | ObjectType 的规范 `name`；生产者提供，OAG 校验 ID/Name 一致性 |
| `value` | 必选 | 必选 | 真实标准枚举值 |
| `display_zh` / `display_en` / `display_lang_1` / `display_lang_2` | 可选 | 忽略 | 多语言显示名 |
| `description_zh` / `description_en` / `description_lang_1` / `description_lang_2` | 可选 | 忽略 | 多语言描述 |
| `synonyms` | 可选 | 忽略 | LF 语义的平铺同义词；CSV 中使用 `\n` 转义分隔 |
| `defaultDataValue` | 可选 | 忽略 | 数据库实际过滤值；与 `value` 绑定并保存在 Enum 父记录 |
| `op` | 必选 | 必选 | 行级 `UPSERT / DELETE`；`FULL_REPLACE` 中只允许 `UPSERT` |

V1 示例（保持不变）：

```csv
property_id,property_name,object_type_id,object_type_name,value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue,op
prop:ont:vehicle:sp:bodyColor,bodyColor,obj:ont:vehicle:Vehicle,Vehicle,red,红色,Red,Rojo,,红色,Red color,Color rojo,,"红\n赤色\nRed\nRojo",R,UPSERT
```

**V2：文件级元数据（新增格式）**

V2 将归属和操作移到 notice 的 `files[].scope/op`，CSV 保留枚举值自身的业务字段。

Header：

```csv
value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue
```

文件描述：

```json
{
  "scope": {
    "objectTypeId": "obj:ont:vehicle:Vehicle",
    "objectTypeName": "Vehicle",
    "propertyId": "prop:ont:vehicle:sp:bodyColor",
    "propertyName": "bodyColor"
  },
  "op": "UPSERT"
}
```

CSV 内容：

```csv
value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue
red,红色,Red,Rojo,,红色,Red color,Color rojo,,"红\\n赤色\\nRed\\nRojo",R
blue,蓝色,Blue,Azul,,蓝色,Blue color,Color azul,,"蓝\\nBlue\\nAzul",B
```

V2 字段规则：

| CSV 字段 | UPSERT | DELETE | 说明 |
|---|---:|---:|---|
| `value` | 必选 | 必选 | 枚举值文本；用于定位当前 EnumValue |
| `display_zh` / `display_en` / `display_lang_1` / `display_lang_2` | 可选 | 忽略 | 枚举值多语言显示名 |
| `description_zh` / `description_en` / `description_lang_1` / `description_lang_2` | 可选 | 忽略 | 枚举值多语言描述 |
| `synonyms` | 可选 | 忽略 | 枚举值平铺同义词；CSV 中使用 `\n` 转义分隔 |
| `defaultDataValue` | 可选 | 忽略 | 枚举值数据库原始编码，仍属于 Enum 父记录，与 value 绑定 |

V2 的 CSV Header 对 UPSERT / DELETE 固定不变。DELETE 行只要求 `value` 非空，其余枚举语义列可以为空且 OAG 忽略；UPSERT 行按字段规则读取并执行 §2.4.6 的 EnumValue 归并和一致性校验。文件级 `op` 对该文件全部枚举值生效。

V1 与 V2 的归一化流程：

```text
V1:
CSV row → property_id/property_name/object_type_id/object_type_name
        + value/display/description/synonyms/defaultDataValue/op
        → row-level OntologyMappingValidator

V2:
files[].scope + files[].op → file-level OntologyMappingValidator
CSV row → value/display/description/synonyms/defaultDataValue
        → inject scope/op into EnumValue source record

统一:
EnumValue Source Record Normalizer
→ EnumType / EnumValue Identity Resolver
→ 按 (enum_type_id, enum_value_id) 跨文件、跨 Chunk 归并
→ 合并 property_bindings
→ 校验 defaultDataValue / display / description / synonyms 一致性
→ Deduplicator
→ Embedding
→ GaussVector + OpenSearch
```

**枚举归并约束：**

1. 一个 V2 文件只对应一个 `(object_type_id, property_id)`；同一个 EnumType 被多个对象属性引用时，生产者按对象属性分别生成文件。
2. OAG 根据每个文件的 scope 校验 Property 绑定的 EnumType，再根据枚举值映射得到 EnumValue 身份；相同 `(enum_type_id, enum_value_id)` 跨文件归并为一条父记录、一份向量，并将不同文件的对象属性归属合并到 `property_bindings[]`。
3. `defaultDataValue` 仍与 `value` 绑定并保存在 Enum 父记录；同一 EnumValue 从多个文件/绑定归并时，必须遵守 §2.4.6 的编码一致性规则，出现不同非空编码即任务失败。
4. 同一绑定、同一 EnumValue 在一个 Task 中出现冲突操作时拒绝该 Task；不同绑定对同一 EnumValue 分别执行 UPSERT / DELETE 属于绑定级操作，按 §2.4.6.8 合并，不得误判为父记录级冲突。
5. `FULL_REPLACE` 仅允许 V1 行级或 V2 文件级 `UPSERT`；`INCREMENTAL` 允许 V1 行级混合 `UPSERT/DELETE`，或 V2 每文件一个 `UPSERT/DELETE`。

**INSTANCE_VALUE V1：逐行元数据（已有格式，完全兼容）**

Header：

```csv
property_id,property_name,object_type_id,object_type_name,value,synonyms,op
```

| CSV 字段 | UPSERT | DELETE | 说明 |
|---|---:|---:|---|
| `property_id` | 必选 | 必选 | 所属 Property.id；作为稳定归属键的一部分 |
| `property_name` | 必选 | 必选 | Property 的规范 `name`；生产者提供，OAG 校验 ID/Name 一致性 |
| `object_type_id` | 必选 | 必选 | 所属 ObjectType.id；作为稳定归属键的一部分 |
| `object_type_name` | 必选 | 必选 | ObjectType 的规范 `name`；生产者提供，OAG 校验 ID/Name 一致性 |
| `value` | 必选 | 必选 | 去重后的真实 Instance Value |
| `synonyms` | 可选 | 忽略 | 实例值同义词；CSV 中使用 `\n` 转义表达 LF 分隔 |
| `op` | 必选 | 必选 | 行级 `UPSERT / DELETE`；`FULL_REPLACE` 中只允许 `UPSERT` |

V1 示例：

```csv
property_id,property_name,object_type_id,object_type_name,value,synonyms,op
prop:subscriber:subLevel,subLevel,obj:subscriber:Subscriber,Subscriber,VIP,"重要客户\nVIP客户",UPSERT
prop:subscriber:subLevel,subLevel,obj:subscriber:Subscriber,Subscriber,GOLD,"黄金客户\nGold Customer",UPSERT
```

**INSTANCE_VALUE V2：文件级元数据（新增格式）**

Header：

```csv
value
```

文件描述：

```json
{
  "scope": {
    "objectTypeId": "obj:subscriber:Subscriber",
    "objectTypeName": "Subscriber",
    "propertyId": "prop:subscriber:subLevel",
    "propertyName": "subLevel"
  },
  "op": "UPSERT"
}
```

CSV 内容：

```csv
value
VIP
GOLD
```

V2 解析时，OAG 在打开文件后先校验 scope/op，再流式读取 CSV 的 `value` 列；每条记录继承同一 scope/op。V2 不提供逐值 `synonyms`，其值默认为空；需要逐值 synonyms 的生产者使用 V1。对于一个对象属性拆分的多个 part 文件，每个文件重复携带相同 scope/op。

两种模式统一归一为：

```text
V1:
CSV row → property_id/property_name/object_type_id/object_type_name/value/synonyms/op
         → row-level OntologyMappingValidator

V2:
files[].scope + files[].op → file-level OntologyMappingValidator
CSV row → value
        → inject scope/op into SearchRecord

统一:
SearchRecord Normalizer
→ Deduplicator
→ Embedding
→ GaussVector + OpenSearch
```

对 INSTANCE_VALUE，OAG 按 `object_type_id + property_id + normalized(value)` 保证 GaussVector 和 OpenSearch 中不存在重复业务记录。正式双写前必须校验 ID/Name 和 Property 所属关系。V2 的 `scope.objectTypeId/propertyId` 注入最终记录，`scope.objectTypeName/propertyName` 作为已校验名称快照；文件级 `op` 注入每条记录的操作类型。

操作约束：`FULL_REPLACE` 只允许 V1 行级或 V2 文件级 `UPSERT`；`INCREMENTAL` 允许 V1 行级混合 `UPSERT/DELETE`，或 V2 每文件一个 `UPSERT/DELETE`。同一 Task 内同一业务键出现冲突操作时拒绝该 Task，不依赖并行文件执行顺序。


`sha256` 定义为**MinIO 对象原始字节流**的 SHA-256（FIPS 180-4），按文件从第 0 字节顺序读取，不做换行符转换、字符集转码、CSV 解析或压缩内容重写；输出 64 位小写十六进制字符串。生产者上传完成后计算并发送，OAG 下载时再次流式计算并与 notice 值比较，校验失败立即终止任务，禁止对内容已变化的 objectKey 继续恢复。

Java 参考实现：

```java
import java.io.InputStream;
import java.security.MessageDigest;
import java.util.HexFormat;

public static String sha256(InputStream in) throws Exception {
    MessageDigest md = MessageDigest.getInstance("SHA-256");
    byte[] buffer = new byte[8 * 1024 * 1024]; // 8 MiB，避免整文件入内存
    int n;
    while ((n = in.read(buffer)) >= 0) {
        if (n > 0) {
  md.update(buffer, 0, n);
        }
    }
    return HexFormat.of().formatHex(md.digest());
}
```

校验顺序：`HEAD(size) → stream download + SHA-256 → 与 notice.sha256 比较 → 开始 Chunk 导入`。同一个任务恢复时必须再次确认 `objectKey + size + sha256` 未变化。
性能要求：如果SHA-256性能影响较大，则采用MD5进行文件完整性校验。

MinIO 的 `endpoint / accessKey / secretKey` 属于部署配置，不属于业务 API 参数，禁止通过 `index-data/notice` Body 传输。

##### V1 兼容请求示例（不携带 files[].scope/op）

```json
{
  "requestId": "datasync-20260816-000001",
  "dataType": "INSTANCE_VALUE",
  "importMode": "FULL_REPLACE",
  "files": [
    {
      "bucket": "oag-retrieval-import",
      "objectKey": "onto-retrieval/tenant-a/dtmi.ontology.xxx.1/INSTANCE_VALUE/datasync-20260816-000001/part-00000.csv",
      "fileFormat": "CSV",
      "encoding": "UTF-8",
      "hasHeader": true,
      "rowCount": 1200000,
      "size": 183421234,
      "sha256": "7c222fb2927d828af22f592134e8932480637c0d4d7b31a7d7e6c80b7f5506ab"
    }
  ]
}
```



##### INSTANCE_VALUE V2 文件级元数据请求示例

同一个 notice 请求可携带多个对象属性文件；每个文件通过自己的 `scope/op` 描述归属和操作，CSV 只包含 `value`：

```json
{
  "requestId": "oac-sgr-20261205-000002",
  "dataType": "INSTANCE_VALUE",
  "importMode": "FULL_REPLACE",
  "files": [
    {
      "bucket": "oag-retrieval-import",
      "objectKey": "onto-retrieval/tenant-a/ontology-a/INSTANCE_VALUE/device/brand/part-00000.csv",
      "fileFormat": "CSV",
      "encoding": "UTF-8",
      "hasHeader": true,
      "rowCount": 2,
      "size": 64,
      "sha256": "7c222fb2927d828af22f592134e8932480637c0d4d7b31a7d7e6c80b7f5506ab",
      "scope": {
        "objectTypeId": "o001",
        "objectTypeName": "Device",
        "propertyId": "p001",
        "propertyName": "brand"
      },
      "op": "UPSERT"
    },
    {
      "bucket": "oag-retrieval-import",
      "objectKey": "onto-retrieval/tenant-a/ontology-a/INSTANCE_VALUE/device/model/part-00000.csv",
      "fileFormat": "CSV",
      "encoding": "UTF-8",
      "hasHeader": true,
      "rowCount": 2,
      "size": 64,
      "sha256": "8d333fb2927d828af22f592134e8932480637c0d4d7b31a7d7e6c80b7f5506ab",
      "scope": {
        "objectTypeId": "o001",
        "objectTypeName": "Device",
        "propertyId": "p002",
        "propertyName": "model"
      },
      "op": "UPSERT"
    }
  ]
}
```

对应两个 CSV 文件均使用同一 V2 Header：

```csv
value
Huawei
Apple
```

如果某个属性需要拆分多个 part 文件，各 part 的 `scope/op` 保持一致；如果是增量删除，则将该文件的 `op` 设置为 `DELETE`，CSV 仍只提供待删除的 `value`。

##### METADATA_ENUM V2 文件级元数据请求示例

同一个 notice 请求可携带多个枚举文件；每个文件通过自己的 `scope/op` 描述一个对象属性的归属和操作。CSV 保留枚举值自身的多语言语义字段：

```json
{
  "requestId": "oac-sgr-enum-20261205-000003",
  "dataType": "METADATA_ENUM",
  "importMode": "FULL_REPLACE",
  "files": [
    {
      "bucket": "oag-retrieval-import",
      "objectKey": "onto-retrieval/tenant-a/ontology-a/METADATA_ENUM/vehicle/bodyColor/part-00000.csv",
      "fileFormat": "CSV",
      "encoding": "UTF-8",
      "hasHeader": true,
      "rowCount": 2,
      "size": 256,
      "sha256": "7c222fb2927d828af22f592134e8932480637c0d4d7b31a7d7e6c80b7f5506ab",
      "scope": {
        "objectTypeId": "obj:ont:vehicle:Vehicle",
        "objectTypeName": "Vehicle",
        "propertyId": "prop:ont:vehicle:sp:bodyColor",
        "propertyName": "bodyColor"
      },
      "op": "UPSERT"
    }
  ]
}
```

对应 CSV Header 和数据：

```csv
value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue
red,红色,Red,Rojo,,红色,Red color,Color rojo,,"红\\n赤色\\nRed\\nRojo",R
blue,蓝色,Blue,Azul,,蓝色,Blue color,Color azul,,"蓝\\nBlue\\nAzul",B
```

如果同一个 EnumType 被多个对象属性引用，OAC 应按对象属性拆分文件并分别设置 scope；OAG 根据 EnumValue 身份跨文件归并父记录和向量，同时合并所有 property_bindings。增量删除时将文件级 `op` 设置为 `DELETE`，CSV 仍使用相同 Header，但每行只要求 `value` 非空，其余语义字段忽略。

##### CLEAR 请求示例

`CLEAR` 用于清理当前本体的全量 `INSTANCE_VALUE` 索引，不依赖 MinIO 文件，因此 `files` 可以省略：

```json
{
  "requestId": "clear-instance-20260823-000001",
  "dataType": "INSTANCE_VALUE",
  "importMode": "CLEAR"
}
```

约束：

- `dataType` 必须为 `INSTANCE_VALUE`；
- `files` 为选填，OAG 不以文件内容作为 CLEAR 的执行前提；
- `METADATA_ENUM + CLEAR` 返回 `400 INVALID_IMPORT_MODE`；
- CLEAR 仍创建持久化 Task，并按双存储一致性规则完成清理、Verify 与 Publish。

##### 返回参数

复用 `AsyncTaskAcceptedResponse`。未传 `triggerTaskId` 时新建任务并返回 `sourceType=MINIO, stage=CREATED`；传入 `triggerTaskId` 时绑定并返回原任务，原任务的 `sourceType` 保持 `OAC`，`stage` 从 `WAITING_SOURCE` 推进到 `VALIDATING`。两种情况均返回 `status=0`。

##### 响应示例

```json
{
  "ontologyId": "dtmi.ontology.xxx.1",
  "taskId": "idx-task-20260816-000101",
  "requestId": "datasync-20260816-000001",
  "dataType": "INSTANCE_VALUE",
  "sourceType": "MINIO",
  "status": 0,
  "stage": "CREATED"
}
```

##### OpenAPI 3.0.3 Path 定义

```yaml
/v1/onto-retrieval/{ontologyId}/index-data/notice:
  post:
    operationId: importIndexDataFromMinio
    summary: 从 MinIO CSV 导入枚举/实例值，或清理全量实例值索引
    parameters:
      - $ref: '#/components/parameters/OntologyId'
      - $ref: '#/components/parameters/TenantId'
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/IndexFileImportRequest'
    responses:
      '202':
        description: 文件导入任务已创建或命中幂等任务
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/AsyncTaskAcceptedResponse'
      '400': { $ref: '#/components/responses/BadRequest' }
      '404': { $ref: '#/components/responses/NotFound' }
      '409': { $ref: '#/components/responses/Conflict' }
      '429': { $ref: '#/components/responses/TooManyRequests' }
      '500': { $ref: '#/components/responses/InternalError' }
      '503': { $ref: '#/components/responses/ServiceUnavailable' }
```

#### 同步校验与异步校验边界

接口返回 `202` 前至少完成：

```text
ontologyId / tenant 基础校验
requestId 幂等校验
triggerTaskId 存在时校验 tenant/ontology/dataType/importMode 与原任务一致
dataType / importMode Schema 校验
FULL_REPLACE / INCREMENTAL：files 非空
CLEAR：dataType 必须为 INSTANCE_VALUE，files 可省略
存在 files 时：bucket allowlist / objectKey / sha256 格式校验
T_OAG_INDEX_TASK 持久化成功
```

MinIO 对象存在性、size/checksum、每文件解析模式与 CSV Header、V1 逐行字段/`op` Schema、V2 文件级 scope/op 完整性与 Ontology Mapping、`rowCount` 等校验可以在后台任务阶段执行；如果后台校验失败，任务进入 `STATUS=2` 并通过任务查询/错误查询接口返回详细错误。推荐稳定错误码至少区分 `CSV_HEADER_MISMATCH / CSV_ROW_SCHEMA_ERROR / CSV_FILE_METADATA_INCOMPLETE / CSV_FILE_SCOPE_MISMATCH / CSV_FILE_OPERATION_INVALID / CSV_OPERATION_CONFLICT / CSV_ROW_COUNT_MISMATCH / ONTOLOGY_MAPPING_ERROR`。实现如果选择在 `202` 前执行 `headObject`，则对象不存在可以同步返回 `404 MINIO_OBJECT_NOT_FOUND`，但不得因此把百万级 CSV 内容同步加载到 API 线程。

---


### 3.3.4 任务查询、重试与取消

任务管理接口统一以 GaussDB `T_OAG_INDEX_TASK` 为事实来源，不以内存线程/Future 状态作为权威结果。

##### 批量查询索引任务

###### 典型场景

业务侧提交多个索引任务后，需要一次查询多个 `taskId` 的状态、进度、稳定错误码以及 MinIO 文件列表，再由业务规则决定是否重试、修复数据或重新提交。

###### 接口功能

按 `taskIds` 批量读取 GaussDB `T_OAG_INDEX_TASK`。接口校验 `tenant + ontologyId` 归属；单个 task 不存在或不属于当前本体时，不让整个批次失败，而是在 `notFoundTaskIds` 中返回。

批量查询选择 `POST + JSON Body` 而不是 GET Query 参数，避免大量 taskId 触发 URL/网关长度限制；该接口语义仍为只读、无副作用查询。

###### 调用方法

POST

###### URI

```text
/v1/onto-retrieval/{ontologyId}/index-tasks/query
```

###### 请求参数

**BatchTaskIdsRequest 参数列表**

| 参数名称      | 类型            | 是否必选 | 默认值 | OpenAPI 约束                                                        | 说明             |
| :-------- | :------------ | :--- | :-- | :---------------------------------------------------------------- | :------------- |
| `taskIds` | Array[String] | 是    | -   | `minItems: 1`，`uniqueItems: true`；最大数量由 `maxTaskIdsPerRequest` 配置 | 待查询的索引任务 ID 列表 |

服务端对重复 `taskId` 去重并保持首次出现顺序。建议 `maxTaskIdsPerRequest` 默认从 100 起步，通过接口压测调整。

###### 请求示例

```json
{
  "taskIds": [
    "idx-task-20260816-000001",
    "idx-task-20260816-000002"
  ]
}
```

###### 返回参数

**BatchTaskQueryResponse 参数列表（HTTP 200）**

| 参数名称 | 类型 | 说明 |
|:--|:--|:--|
| `ontologyId` | String | 本体 ID |
| `requestedCount` | Integer | 去重后的请求 task 数量 |
| `foundCount` | Integer | 实际查询到的任务数量 |
| `tasks` | Array[IndexTaskResponse] | 已找到任务的状态、进度、错误和文件信息 |
| `notFoundTaskIds` | Array[String] | 不存在或不属于当前 tenant/ontology 的 taskId |

`IndexTaskResponse`：

| 参数名称                 | 类型                | 说明                                                                                 |
| :------------------- | :---------------- | :--------------------------------------------------------------------------------- |
| `tenantId`           | String            | 租户 ID                                                                              |
| `ontologyId`         | String            | 本体 ID                                                                              |
| `taskId`             | String            | 任务 ID                                                                              |
| `requestId`          | String            | 调用幂等键                                                                              |
| `dataType`           | String            | `SEED_NODE / METADATA_ENUM / INSTANCE_VALUE`                                       |
| `sourceType`         | String            | `OMS / OAC / MINIO`                                                                |
| `importMode`         | String            | `FULL_REPLACE / INCREMENTAL / CLEAR`；OMS 内部任务可为空；`CLEAR` 仅用于 `INSTANCE_VALUE` 全量清理 |
| `status`             | Integer           | 0 构建中；1 成功；2 失败；3 已取消                                                              |
| `stage`              | String            | 当前执行阶段                                                                             |
| `totalCount`         | Integer(int64)    | 总记录数；未知时可为空                                                                        |
| `successCount`       | Integer(int64)    | 成功处理数                                                                              |
| `failedCount`        | Integer(int64)    | 失败记录数                                                                              |
| `skippedCount`       | Integer(int64)    | 去重/过滤记录数                                                                           |
| `retryCount`         | Integer           | 已执行重试次数                                                                            |
| `errorCodes`         | Array[String]     | 本次执行出现的去重稳定错误码集合；业务重试判断优先使用                                                        |
| `errorMessage`       | String            | 错误摘要，仅用于展示/定位                                                                      |
| `fileList`           | Array[String]     | 有 MinIO 文件输入 Task 的全部 objectKey；无文件输入时返回空数组                                        |
| `errFileList`        | Array[String]     | 本次执行失败/需要重处理的 objectKey；其他来源或无失败返回空数组                                              |
| `fileRetentionUntil` | String(date-time) | MinIO 源文件硬 TTL 对应的最晚恢复时间；无文件输入时为空                                                  |
| `createTime`         | String(date-time) | 创建时间                                                                               |
| `startTime`          | String(date-time) | 实际开始时间                                                                             |
| `updateTime`         | String(date-time) | 最近更新时间                                                                             |
| `completionTime`     | String(date-time) | 完成时间；未结束可为空                                                                        |

业务侧重试判断推荐只使用稳定结构化信息：

```text
status == 2
+ errorCode / errorCodes
+ fileList / errFileList
+ fileRetentionUntil
+ 业务自身重试策略
```

不得解析 `errorMessage` 文本来决定是否重试。

###### 响应示例

```json
{
  "ontologyId": "dtmi.ontology.xxx.1",
  "requestedCount": 2,
  "foundCount": 2,
  "tasks": [
    {
      "ontologyId": "dtmi.ontology.xxx.1",
      "taskId": "idx-task-20260816-000001",
      "requestId": "req-enum-001",
      "dataType": "METADATA_ENUM",
      "sourceType": "OMS",
      "importMode": "INCREMENTAL",
      "status": 1,
      "stage": "FINISHED",
      "retryCount": 0,
      "errorCode": null,
      "errorCodes": [],
      "errorMessage": null,
      "fileList": [],
      "errFileList": [],
      "fileRetentionUntil": null,
      "createTime": "2026-08-16T22:10:00+08:00",
      "updateTime": "2026-08-16T22:10:08+08:00"
    },
    {
      "ontologyId": "dtmi.ontology.xxx.1",
      "taskId": "idx-task-20260816-000002",
      "requestId": "req-instance-002",
      "dataType": "INSTANCE_VALUE",
      "sourceType": "MINIO",
      "importMode": "INCREMENTAL",
      "status": 2,
      "stage": "WRITING_VECTOR",
      "retryCount": 0,
      "errorCode": "VECTOR_WRITE_FAILED",
      "errorCodes": ["VECTOR_WRITE_FAILED"],
      "errorMessage": "temporary vector storage write failure",
      "fileList": [
        "onto-retrieval/t1/dtmi.ontology.xxx.1/INSTANCE_VALUE/req-instance-002/part-00000.csv",
        "onto-retrieval/t1/dtmi.ontology.xxx.1/INSTANCE_VALUE/req-instance-002/part-00001.csv"
      ],
      "errFileList": [
        "onto-retrieval/t1/dtmi.ontology.xxx.1/INSTANCE_VALUE/req-instance-002/part-00001.csv"
      ],
      "fileRetentionUntil": "2026-09-15T22:11:00+08:00",
      "createTime": "2026-08-16T22:11:00+08:00",
      "updateTime": "2026-08-16T22:11:08+08:00"
    }
  ],
  "notFoundTaskIds": []
}
```

批量查询允许部分命中，因此单个 task 不存在时仍返回 `200`；只有 ontology 不存在、请求体非法或服务异常才使用请求级 `4xx/5xx`。

###### OpenAPI 3.0.3 Path 定义

```yaml
/v1/onto-retrieval/{ontologyId}/index-tasks/query:
  post:
    operationId: batchQueryIndexTasks
    summary: 批量查询索引任务
    parameters:
      - $ref: '#/components/parameters/OntologyId'
      - $ref: '#/components/parameters/TenantId'
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/BatchTaskIdsRequest'
    responses:
      '200':
        description: 批量查询成功，允许部分 task 未找到
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BatchTaskQueryResponse'
      '400': { $ref: '#/components/responses/BadRequest' }
      '404': { $ref: '#/components/responses/NotFound' }
      '429': { $ref: '#/components/responses/TooManyRequests' }
      '500': { $ref: '#/components/responses/InternalError' }
```
---

##### 批量重试索引任务

###### 典型场景

业务侧先通过任务查询获取 `errorCode/errorCodes + fileList/errFileList + fileRetentionUntil`，结合自身规则判断哪些失败 Task 需要重试，然后一次提交多个 `taskId`。

###### 接口功能

OAG **不再根据错误码返回或维护服务端布尔重试标记**。重试接口只做服务端必须保证的技术前置校验：

```text
任务存在且 tenant/ontology 归属一致
AND STATUS = 2（FAILED）
AND RETRY_COUNT 未超过服务配置上限
AND 原始 Source/Checkpoint 仍可恢复
```

有 MinIO 文件输入的 Task 额外校验：

```text
当前时间 < FILE_RETENTION_UNTIL（配置了硬 TTL 时）
AND 需要重试的 objectKey 仍存在
AND 文件 size/sha256 与 FILE_MANIFEST 中的内容身份一致
AND parserMode/scope/op 使用任务持久化的原始 Manifest，不接受重试时重新解释文件
```

重试文件范围：

```text
ERR_FILE_LIST 非空
  → 默认只重处理 ERR_FILE_LIST

ERR_FILE_LIST 为空，但失败发生在文件处理前/Task 级阶段
  → 根据 CHECKPOINT/STAGE 恢复；必要时使用 FILE_LIST

PUBLISH_FAILED / VERIFY_FAILED 等文件已处理完成的 Task 级失败
  → 优先从对应 STAGE/Checkpoint 继续，不强制重新读取全部 CSV
```

业务如果判断原始文件内容本身需要修正，不应覆盖原 objectKey 后调用 retry；应生成新文件、新 requestId，并重新调用 `index-data/notice`。

批量操作采用**逐任务判定、允许部分成功**。一个 Task 因状态、重试次数或源文件过期被拒绝，不阻断其他 Task。

###### 调用方法

POST

###### URI

```text
/v1/onto-retrieval/{ontologyId}/index-tasks/retry
```

###### 请求参数

复用 `BatchTaskIdsRequest`。业务侧传入已经根据错误码和文件信息筛选后的 taskIds。

###### 返回参数

**BatchTaskOperationResponse 参数列表（HTTP 202）**

| 参数名称 | 类型 | 说明 |
|:--|:--|:--|
| `ontologyId` | String | 本体 ID |
| `operation` | String | `RETRY` / `CANCEL` |
| `requestedCount` | Integer | 去重后的请求 task 数量 |
| `acceptedCount` | Integer | 已进入异步操作的任务数量 |
| `rejectedCount` | Integer | 未接受操作的任务数量 |
| `results` | Array[TaskOperationResult] | 每个 task 的独立处理结果 |

`TaskOperationResult`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `taskId` | String | 任务 ID |
| `accepted` | Boolean | 当前操作是否被接受 |
| `status` | Integer | 当前任务状态；任务不存在时可为空 |
| `stage` | String | 当前任务阶段；任务不存在时可为空 |
| `reasonCode` | String | `TASK_NOT_FOUND / TASK_STATE_CONFLICT / RETRY_LIMIT_EXCEEDED / SOURCE_UNRECOVERABLE / SOURCE_FILE_EXPIRED / SOURCE_FILE_MISSING` 等 |
| `message` | String | 简短处理说明 |

###### 响应示例

```json
{
  "ontologyId": "dtmi.ontology.xxx.1",
  "operation": "RETRY",
  "requestedCount": 3,
  "acceptedCount": 1,
  "rejectedCount": 2,
  "results": [
    {
      "taskId": "idx-task-001",
      "accepted": true,
      "status": 0,
      "stage": "CREATED",
      "reasonCode": null,
      "message": "retry accepted; failed files will be resumed"
    },
    {
      "taskId": "idx-task-002",
      "accepted": false,
      "status": 2,
      "stage": "FINISHED",
      "reasonCode": "SOURCE_FILE_EXPIRED",
      "message": "source file retention window has expired; re-upload and create a new task"
    },
    {
      "taskId": "idx-task-404",
      "accepted": false,
      "status": null,
      "stage": null,
      "reasonCode": "TASK_NOT_FOUND",
      "message": "task not found"
    }
  ]
}
```

请求结构合法时返回 `202`；逐 task 是否真正进入队列由 `results[].accepted` 表达，不使用单个 task 的 `409/404` 把整个批次打失败。

###### OpenAPI 3.0.3 Path 定义

```yaml
/v1/onto-retrieval/{ontologyId}/index-tasks/retry:
  post:
    operationId: batchRetryIndexTasks
    summary: 批量重试失败的索引任务
    parameters:
      - $ref: '#/components/parameters/OntologyId'
      - $ref: '#/components/parameters/TenantId'
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/BatchTaskIdsRequest'
    responses:
      '202':
        description: 批量重试请求已处理，逐 task 查看 accepted
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BatchTaskOperationResponse'
      '400': { $ref: '#/components/responses/BadRequest' }
      '404': { $ref: '#/components/responses/NotFound' }
      '429': { $ref: '#/components/responses/TooManyRequests' }
      '500': { $ref: '#/components/responses/InternalError' }
      '503': { $ref: '#/components/responses/ServiceUnavailable' }
```
---

##### 批量取消索引任务

###### 典型场景

业务侧发现多个导入任务的数据范围错误或需要停止一组耗时任务，希望一次取消多个任务。

###### 接口功能

对 `STATUS=0` 的运行中/排队任务设置 `STAGE=CANCEL_REQUESTED`。Worker 在安全检查点停止后更新为 `STATUS=3`。批量取消逐 task 判定、允许部分成功。

取消操作幂等：已处于 `STATUS=3` 的任务返回 `accepted=true`、`reasonCode=ALREADY_CANCELLED`；`STATUS=1/2` 的终态任务返回 `accepted=false`、`reasonCode=TASK_STATE_CONFLICT`。

###### 调用方法

POST

###### URI

```text
/v1/onto-retrieval/{ontologyId}/index-tasks/cancel
```

###### 请求参数

复用 `BatchTaskIdsRequest`。

###### 返回参数

复用 `BatchTaskOperationResponse`，其中 `operation=CANCEL`。

###### 响应示例

```json
{
  "ontologyId": "dtmi.ontology.xxx.1",
  "operation": "CANCEL",
  "requestedCount": 3,
  "acceptedCount": 2,
  "rejectedCount": 1,
  "results": [
    {
      "taskId": "idx-task-001",
      "accepted": true,
      "status": 0,
      "stage": "CANCEL_REQUESTED",
      "reasonCode": null,
      "message": "cancel accepted"
    },
    {
      "taskId": "idx-task-002",
      "accepted": true,
      "status": 3,
      "stage": "FINISHED",
      "reasonCode": "ALREADY_CANCELLED",
      "message": "task already cancelled"
    },
    {
      "taskId": "idx-task-003",
      "accepted": false,
      "status": 1,
      "stage": "FINISHED",
      "reasonCode": "TASK_STATE_CONFLICT",
      "message": "completed task cannot be cancelled"
    }
  ]
}
```

###### OpenAPI 3.0.3 Path 定义

```yaml
/v1/onto-retrieval/{ontologyId}/index-tasks/cancel:
  post:
    operationId: batchCancelIndexTasks
    summary: 批量取消索引任务
    parameters:
      - $ref: '#/components/parameters/OntologyId'
      - $ref: '#/components/parameters/TenantId'
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/BatchTaskIdsRequest'
    responses:
      '202':
        description: 批量取消请求已处理，逐 task 查看 accepted
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BatchTaskOperationResponse'
      '400': { $ref: '#/components/responses/BadRequest' }
      '404': { $ref: '#/components/responses/NotFound' }
      '429': { $ref: '#/components/responses/TooManyRequests' }
      '500': { $ref: '#/components/responses/InternalError' }
```
---


### 3.3.5 OpenAPI 3.0.3 公共 Components

以下 Components 与本节 Path 定义组合后，可以直接形成 OpenAPI 3.0.3 契约。工程实现可以将这些定义拆到独立 `openapi.yaml`，设计文档保留同名 Schema 作为接口评审基线。

```yaml
openapi: 3.0.3
info:
  title: OAG Onto Retrieval API
  version: 1.0.0

components:
  parameters:
    OntologyId:
      name: ontologyId
      in: path
      required: true
      schema:
        type: string
        maxLength: 256
    TaskId:
      name: taskId
      in: path
      required: true
      schema:
        type: string
        maxLength: 256
    TenantId:
      name: x-gde-tenant-id
      in: header
      required: true
      schema:
        type: string
        maxLength: 256

  schemas:
    IndexBuildRequest:
      type: object
      required: [requestId, dataTypes, importMode]
      properties:
        requestId:
          type: string
          minLength: 1
          maxLength: 256
        dataTypes:
          type: array
          minItems: 1
          uniqueItems: true
          items:
            type: string
            enum: [SEED_NODE, METADATA_ENUM, INSTANCE_VALUE]
        importMode:
          type: string
          enum: [FULL_REPLACE, INCREMENTAL]
        reason:
          type: string
          maxLength: 512
      additionalProperties: false

    IndexBuildAcceptedTask:
      type: object
      required: [taskId, dataType, sourceType, stage]
      properties:
        taskId: { type: string }
        dataType: { type: string, enum: [SEED_NODE, METADATA_ENUM, INSTANCE_VALUE] }
        sourceType: { type: string, enum: [OMS, OAC] }
        stage: { type: string, enum: [CREATED, WAITING_SOURCE] }
      additionalProperties: false

    IndexBuildAcceptedResponse:
      type: object
      required: [ontologyId, requestId, status, tasks]
      properties:
        ontologyId: { type: string }
        requestId: { type: string }
        status: { type: string, enum: [ACCEPTED] }
        tasks:
          type: array
          minItems: 1
          items: { $ref: '#/components/schemas/IndexBuildAcceptedTask' }
      additionalProperties: false

    MinioCsvFile:
      type: object
      required: [bucket, objectKey, sha256]
      description: >-
        MinIO 中的不可变 UTF-8 CSV 文件。METADATA_ENUM 和 INSTANCE_VALUE 均支持 V1 逐行 Schema 与 V2 文件级 scope/op Schema。
        scope 与 op 对旧调用方保持可选；二者均缺省时按 V1 解析，完整提供时按 V2 解析；
        部分提供属于非法请求。V2 的 CSV Header 按 dataType 区分：INSTANCE_VALUE 仅为 value，METADATA_ENUM 保留枚举值业务字段。
      properties:
        bucket: { type: string, minLength: 3, maxLength: 63 }
        objectKey: { type: string, minLength: 1, maxLength: 1024 }
        fileFormat: { type: string, enum: [CSV], default: CSV }
        encoding: { type: string, enum: [UTF-8], default: UTF-8 }
        hasHeader: { type: boolean, enum: [true], default: true }
        rowCount: { type: integer, format: int64, minimum: 0 }
        size: { type: integer, format: int64, minimum: 0 }
        sha256:
          type: string
          pattern: '^[A-Fa-f0-9]{64}$'
        scope:
          type: object
          description: >-
            V2 文件级归属信息，适用于 METADATA_ENUM / INSTANCE_VALUE。四个字段必须同时提供且非空；
            V1 调用方不传该字段，METADATA_ENUM 和 INSTANCE_VALUE 的 V2 调用方均必须提供。
          required: [objectTypeId, objectTypeName, propertyId, propertyName]
          properties:
            objectTypeId: { type: string, minLength: 1, maxLength: 256 }
            objectTypeName: { type: string, minLength: 1, maxLength: 256 }
            propertyId: { type: string, minLength: 1, maxLength: 256 }
            propertyName: { type: string, minLength: 1, maxLength: 256 }
          additionalProperties: false
        op:
          type: string
          enum: [UPSERT, DELETE]
          description: >-
            V2 文件级操作，作用于文件内所有数据行；
            FULL_REPLACE 仅允许 UPSERT，INCREMENTAL 允许 UPSERT/DELETE。
            V1 操作仍由 CSV 行内 op 提供，因此该字段缺省。
      additionalProperties: false

    IndexFileImportRequest:
      type: object
      required: [requestId, dataType, importMode]
      description: >-
        FULL_REPLACE/INCREMENTAL 时 files 必选；CLEAR 时仅允许 dataType=INSTANCE_VALUE，files 选填。
        同一请求内 dataType 必须一致；METADATA_ENUM 和 INSTANCE_VALUE 的每个文件均可独立使用 V1 或 V2。
      properties:
        requestId: { type: string, minLength: 1, maxLength: 256 }
        triggerTaskId: { type: string, maxLength: 256 }
        dataType: { type: string, enum: [METADATA_ENUM, INSTANCE_VALUE] }
        importMode:
          type: string
          enum: [FULL_REPLACE, INCREMENTAL, CLEAR]
          description: CLEAR 用于清理全量 INSTANCE_VALUE 索引
        files:
          type: array
          minItems: 1
          description: >-
            FULL_REPLACE/INCREMENTAL 时必选；CLEAR 时选填。
            METADATA_ENUM 和 INSTANCE_VALUE 文件均根据 scope/op 是否完整选择 V1 或 V2 Header；
            V1 文件不提供 scope/op；V2 文件必须完整提供 scope 四字段和 op。
            METADATA_ENUM V2 保留 value/display/description/synonyms/defaultDataValue 列，INSTANCE_VALUE V2 仅保留 value 列。
          items: { $ref: '#/components/schemas/MinioCsvFile' }
      additionalProperties: false

    AsyncTaskAcceptedResponse:
      type: object
      required: [ontologyId, taskId, requestId, dataType, sourceType, status, stage]
      properties:
        ontologyId: { type: string }
        taskId: { type: string }
        requestId: { type: string }
        dataType: { type: string, enum: [SEED_NODE, METADATA_ENUM, INSTANCE_VALUE] }
        sourceType: { type: string, enum: [OMS, OAC, MINIO] }
        status: { type: integer, enum: [0, 1, 2, 3] }
        stage: { type: string }

    IndexTaskResponse:
      type: object
      required: [ontologyId, taskId, requestId, dataType, sourceType, status, stage, errorCodes, fileList, errFileList, createTime, updateTime]
      properties:
        tenantId: { type: string, nullable: true }
        ontologyId: { type: string }
        taskId: { type: string }
        requestId: { type: string }
        dataType: { type: string, enum: [SEED_NODE, METADATA_ENUM, INSTANCE_VALUE] }
        sourceType: { type: string, enum: [OMS, OAC, MINIO] }
        importMode: { type: string, enum: [FULL_REPLACE, INCREMENTAL, CLEAR], nullable: true }
        status: { type: integer, enum: [0, 1, 2, 3] }
        stage: { type: string }
        totalCount: { type: integer, format: int64, nullable: true }
        successCount: { type: integer, format: int64, nullable: true }
        failedCount: { type: integer, format: int64, nullable: true }
        skippedCount: { type: integer, format: int64, nullable: true }
        retryCount: { type: integer, minimum: 0 }
        errorCode: { type: string, nullable: true }
        errorCodes:
          type: array
          items: { type: string }
        errorMessage: { type: string, nullable: true }
        fileList:
          type: array
          items: { type: string }
        errFileList:
          type: array
          items: { type: string }
        fileRetentionUntil: { type: string, format: date-time, nullable: true }
        createTime: { type: string, format: date-time }
        startTime: { type: string, format: date-time, nullable: true }
        updateTime: { type: string, format: date-time }
        completionTime: { type: string, format: date-time, nullable: true }

    BatchTaskIdsRequest:
      type: object
      required: [taskIds]
      properties:
        taskIds:
          type: array
          minItems: 1
          uniqueItems: true
          items: { type: string, maxLength: 256 }
      additionalProperties: false

    BatchTaskQueryResponse:
      type: object
      required: [ontologyId, requestedCount, foundCount, tasks, notFoundTaskIds]
      properties:
        ontologyId: { type: string }
        requestedCount: { type: integer, minimum: 0 }
        foundCount: { type: integer, minimum: 0 }
        tasks:
          type: array
          items: { $ref: '#/components/schemas/IndexTaskResponse' }
        notFoundTaskIds:
          type: array
          items: { type: string }

    TaskOperationResult:
      type: object
      required: [taskId, accepted]
      properties:
        taskId: { type: string }
        accepted: { type: boolean }
        status: { type: integer, enum: [0, 1, 2, 3], nullable: true }
        stage: { type: string, nullable: true }
        reasonCode: { type: string, nullable: true }
        message: { type: string, nullable: true }

    BatchTaskOperationResponse:
      type: object
      required: [ontologyId, operation, requestedCount, acceptedCount, rejectedCount, results]
      properties:
        ontologyId: { type: string }
        operation: { type: string, enum: [RETRY, CANCEL] }
        requestedCount: { type: integer, minimum: 0 }
        acceptedCount: { type: integer, minimum: 0 }
        rejectedCount: { type: integer, minimum: 0 }
        results:
          type: array
          items: { $ref: '#/components/schemas/TaskOperationResult' }

    IndexTaskErrorItem:
      type: object
      required: [errorCode, errorMessage]
      properties:
        recordIndex: { type: integer, format: int64, nullable: true }
        objectKey: { type: string, nullable: true }
        rowNumber: { type: integer, format: int64, nullable: true }
        propertyId: { type: string, nullable: true }
        objectTypeId: { type: string, nullable: true }
        value: { type: string, nullable: true }
        errorCode: { type: string }
        errorMessage: { type: string }

    IndexTaskErrorPage:
      type: object
      required: [taskId, page, pageSize, total, items]
      properties:
        taskId: { type: string }
        page: { type: integer, minimum: 0 }
        pageSize: { type: integer, minimum: 1, maximum: 1000 }
        total: { type: integer, format: int64, minimum: 0 }
        items:
          type: array
          items: { $ref: '#/components/schemas/IndexTaskErrorItem' }

    ValidationErrorResponse:
      type: object
      required: [message]
      properties:
        message:
          type: string

    BusinessErrorResponse:
      type: object
      required: [code, descriptions]
      properties:
        code: { type: string }
        descriptions:
          type: object
          additionalProperties: { type: string }
        solutions:
          type: object
          additionalProperties: true
        descriptionDetails:
          nullable: true


  responses:
    BadRequest:
      description: 请求参数校验失败
      content:
        application/json:
          schema: { $ref: '#/components/schemas/ValidationErrorResponse' }
    NotFound:
      description: 指定资源不存在
      content:
        application/json:
          schema: { $ref: '#/components/schemas/BusinessErrorResponse' }
    Conflict:
      description: 幂等键或任务状态冲突
      content:
        application/json:
          schema: { $ref: '#/components/schemas/BusinessErrorResponse' }

    TooManyRequests:
      description: 请求被限流
      content:
        application/json:
          schema: { $ref: '#/components/schemas/BusinessErrorResponse' }
    InternalError:
      description: 服务内部错误
      content:
        application/json:
          schema: { $ref: '#/components/schemas/BusinessErrorResponse' }
    ServiceUnavailable:
      description: 外部依赖暂不可用
      content:
        application/json:
          schema: { $ref: '#/components/schemas/BusinessErrorResponse' }
```


### 3.3.6 公共错误响应示例

##### 参数校验失败：HTTP 400

```json
{
  "message": "requestId must not be empty"
}
```

##### 幂等键冲突：HTTP 409

```json
{
  "code": "IDEMPOTENCY_CONFLICT",
  "descriptions": {
    "zh_CN": "相同 requestId 已用于不同的导入请求",
    "en_US": "The same requestId has already been used for a different import request"
  },
  "solutions": {
    "zh_CN": "复用原请求内容，或使用新的 requestId"
  },
  "descriptionDetails": null
}
```

##### 服务内部异常：HTTP 500

```json
{
  "code": "OAG_INTERNAL_ERROR",
  "descriptions": {
    "zh_CN": "服务内部错误",
    "en_US": "service internal server error"
  },
  "solutions": {},
  "descriptionDetails": null
}
```


---

## 3.4 CSV 与 MinIO 文件交付协议

除 `INSTANCE_VALUE + CLEAR` 外，动态 Enum / Instance 的唯一正式数据交付形式是**不可变 UTF-8 CSV + MinIO/S3 对象 + SHA-256 文件身份**。`CLEAR` 不要求源 CSV；其他导入模式只注册文件，不通过超大 JSON Body 传输业务记录。

### 3.4.1 CSV Schema 与编码规则

本节是 3.3.3 `index-data/notice` 中 CSV 契约的详细展开。**3.3.3 的接口级 Header/字段约束与本节必须保持同源一致**；接口实现应以 `dataType + parserMode` 选择固定 Schema Validator，不允许分别维护两套可漂移的 CSV 定义。

所有 OAC / DataSync / 业务服务 → MinIO 的索引数据文件统一采用：

```text
CSV
UTF-8
首行 Header
逗号分隔
双引号作为 quote character
LF 作为推荐换行符
```

CSV 不包含 `vector`，因为向量必须由 OAG 使用当前配置的 Embedding 模型统一生成；CSV 也不要求携带物理 `type`，因为 `index-data/notice.dataType` 已唯一确定目标类型。

`property_name / object_type_name` 是 OAG 物理索引中的归属名称快照。V1 调用方在 CSV 每行提供四个归属字段，OAG 逐行校验；V2 调用方在 `files[].scope` 中提供四个归属字段，OAG 每个文件校验一次。两种模式最终均将 ID 和名称快照写入索引记录，ID 是确定性归属事实，名称不能替代 ID 做归属判断。

文本中出现逗号、双引号或换行时按标准 CSV quoting 规则转义；V1 的 `synonyms` 不保存 JSON Object，逻辑上仍以 LF 分隔；为保证“一条业务记录对应一条 CSV 物理行”，CSV 中推荐写入两个字符 `\n` 作为转义分隔，OAG 读取字段后一次性转换为 LF，再执行 trim/去空/去重。

#### METADATA_ENUM CSV

**V1：逐行元数据（兼容原协议）**

Header：

```csv
property_id,property_name,object_type_id,object_type_name,value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue,op
```

| CSV 字段 | 目标字段 | 说明 |
|---|---|---|
| `property_id` | `property_bindings[].property_id` | 引用 Enum 的 Property.id |
| `property_name` | `property_bindings[].property_name` | Property 的规范 `name`；生产者提供，OAG 校验 ID/Name 一致性 |
| `object_type_id` | `property_bindings[].object_type_id` | Property 所属 ObjectType.id |
| `object_type_name` | `property_bindings[].object_type_name` | ObjectType 的规范 `name`；生产者提供，OAG 校验 ID/Name 一致性 |
| `value` | `value` | 真实枚举值 |
| `display_zh` / `display_en` / `display_lang_1` / `display_lang_2` | 对应 display 字段 | 多语言显示名 |
| `description_zh` / `description_en` / `description_lang_1` / `description_lang_2` | 对应 description 字段 | 多语言描述 |
| `synonyms` | `synonyms` | 换行分隔的平铺同义词字符串；CSV 使用 `\n` 转义分隔 |
| `defaultDataValue` | `defaultDataValue`（父记录字段） | 与 `value` 一一绑定的枚举值数据库原始值 |
| `op` | 导入操作 | 行级 `UPSERT / DELETE` |

V1 示例：

```csv
property_id,property_name,object_type_id,object_type_name,value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue,op
prop:ont:vehicle:sp:bodyColor,bodyColor,obj:ont:vehicle:Vehicle,Vehicle,red,红色,Red,Rojo,,红色,Red color,Color rojo,,"红\n赤色\nRed\nRojo",R,UPSERT
```

**V2：文件级元数据（新增协议）**

Header：

```csv
value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue
```

文件描述：

```json
{
  "scope": {
    "objectTypeId": "obj:ont:vehicle:Vehicle",
    "objectTypeName": "Vehicle",
    "propertyId": "prop:ont:vehicle:sp:bodyColor",
    "propertyName": "bodyColor"
  },
  "op": "UPSERT"
}
```

CSV 内容：

```csv
value,display_zh,display_en,display_lang_1,display_lang_2,description_zh,description_en,description_lang_1,description_lang_2,synonyms,defaultDataValue
red,红色,Red,Rojo,,红色,Red color,Color rojo,,"红\\n赤色\\nRed\\nRojo",R
blue,蓝色,Blue,Azul,,蓝色,Blue color,Color azul,,"蓝\\nBlue\\nAzul",B
```

V2 解析规则：

- OAG 先校验文件级 `scope/op`，再校验 CSV Header；每条 CSV 记录继承同一个对象属性归属和操作类型。
- `value` 是 UPSERT / DELETE 均必选的定位字段；UPSERT 读取 display、description、synonyms、defaultDataValue；DELETE 忽略这些语义列，除 value 外均可为空。
- 为降低协议分支，V2 的 UPSERT / DELETE 使用相同固定 Header；不允许根据 op 改变列顺序或省略 Header 列。
- 同一个对象属性的数据量较大时，可按相同 `scope/op` 拆分多个 part 文件；一个文件不能混入多个对象属性。

**V1/V2 归一化：**

```text
V1:
CSV row → property_id/property_name/object_type_id/object_type_name
        + value/display/description/synonyms/defaultDataValue/op
        → row-level OntologyMappingValidator

V2:
files[].scope + files[].op → file-level OntologyMappingValidator
CSV row → value/display/description/synonyms/defaultDataValue
        → inject scope/op into EnumValue source record

统一:
EnumValue Source Record Normalizer
→ EnumType / EnumValue Identity Resolver
→ 按 (enum_type_id, enum_value_id) 跨文件、跨 Chunk 归并
→ 合并 property_bindings
→ 校验 defaultDataValue / display / description / synonyms 一致性
→ Deduplicator
→ Embedding
→ GaussVector + OpenSearch
```

相同 EnumValue 可能被多个 ObjectType / Property 引用，因此不能以文件或绑定作为父记录唯一键。OAG 必须按 §2.4.6 的 `(enum_type_id, enum_value_id)` 归并：同一 EnumValue 只生成一条父记录和一份向量，不同文件的 `scope` 只用于合并 `property_bindings[]`。同一 EnumValue 的 `defaultDataValue` 必须遵守 §2.4.6 的一致性规则；不同非空编码冲突时任务失败。

V2 文件级 `op` 作用于文件中的全部 EnumValue，但其语义是**绑定级操作**：增量 DELETE 只删除当前 scope 对应的 `(object_type_id, property_id)` 绑定；保留其他绑定。只有最后一个绑定被删除时，才按 §2.4.6.8 的规则删除 EnumValue 父记录及 OpenSearch 文档。同一 EnumValue 在不同 scope 文件中分别 UPSERT / DELETE 可以并行归并；同一 EnumValue 的同一 scope 在同一 Task 中出现冲突操作时拒绝该 Task。

操作约束：`FULL_REPLACE` 只允许 V1 行级或 V2 文件级 `UPSERT`；`INCREMENTAL` 允许 V1 行级混合 `UPSERT/DELETE`，或 V2 每文件一个 `UPSERT/DELETE`。

---

#### INSTANCE_VALUE CSV

**V1：逐行元数据（兼容原协议）**

Header：

```csv
property_id,property_name,object_type_id,object_type_name,value,synonyms,op
```

| CSV 字段 | 目标字段 | 说明 |
|---|---|---|
| `property_id` | `property_id` | 所属 Property.id |
| `property_name` | `property_name` | Property 的规范 `name`；生产者提供，OAG 校验 ID/Name 一致性 |
| `object_type_id` | `object_type_id` | 所属 ObjectType.id |
| `object_type_name` | `object_type_name` | ObjectType 的规范 `name`；生产者提供，OAG 校验 ID/Name 一致性 |
| `value` | `value` | 真实 Instance Value |
| `synonyms` | `synonyms` | 实例值同义词；CSV 中使用 `\n` 转义表达 LF 分隔 |
| `op` | 导入操作 | 行级 `UPSERT / DELETE` |

V1 示例：

```csv
property_id,property_name,object_type_id,object_type_name,value,synonyms,op
prop:subscriber:subLevel,subLevel,obj:subscriber:Subscriber,Subscriber,VIP,"重要客户\nVIP客户",UPSERT
prop:subscriber:subLevel,subLevel,obj:subscriber:Subscriber,Subscriber,GOLD,"黄金客户\nGold Customer",UPSERT
```

**V2：文件级元数据（新增协议）**

Header：

```csv
value
```

文件描述：

```json
{
  "scope": {
    "objectTypeId": "obj:subscriber:Subscriber",
    "objectTypeName": "Subscriber",
    "propertyId": "prop:subscriber:subLevel",
    "propertyName": "subLevel"
  },
  "op": "UPSERT"
}
```

CSV 内容：

```csv
value
VIP
GOLD
```

V2 解析时，OAG 在打开文件后先校验 scope/op，再流式读取 CSV 的 `value` 列；每条记录继承同一 scope/op。V2 不提供逐值 `synonyms`，其值默认为空；需要逐值 synonyms 的生产者使用 V1。对于一个对象属性拆分的多个 part 文件，每个文件重复携带相同 scope/op。

两种模式统一归一为：

```text
V1:
CSV row → property_id/property_name/object_type_id/object_type_name/value/synonyms/op
         → row-level OntologyMappingValidator

V2:
files[].scope + files[].op → file-level OntologyMappingValidator
CSV row → value
        → inject scope/op into SearchRecord

统一:
SearchRecord Normalizer
→ Deduplicator
→ Embedding
→ GaussVector + OpenSearch
```

对 INSTANCE_VALUE，OAG 按 `object_type_id + property_id + normalized(value)` 保证 GaussVector 和 OpenSearch 中不存在重复业务记录。正式双写前必须校验 ID/Name 和 Property 所属关系。V2 的 `scope.objectTypeId/propertyId` 注入最终记录，`scope.objectTypeName/propertyName` 作为已校验名称快照；文件级 `op` 注入每条记录的操作类型。

操作约束：`FULL_REPLACE` 只允许 V1 行级或 V2 文件级 `UPSERT`；`INCREMENTAL` 允许 V1 行级混合 `UPSERT/DELETE`，或 V2 每文件一个 `UPSERT/DELETE`。同一 Task 内同一业务键出现冲突操作时拒绝该 Task，不依赖并行文件执行顺序。

---

### 3.4.2 MinIO Bucket、Object Key 与 S3 访问

OAG 文件导入参考 BDI/DataFactory 已有 MinIO 交互模式：生产者通过 S3 兼容 API 上传对象，消费者通过统一 S3 Client 读取；双方预先约定 Bucket，并启用 MinIO 所需的 Path-style 访问。OAG 不复用日志业务的 `oag/minio/` 路径，而定义独立索引导入 Bucket/Prefix。

#### Bucket 与 Object Key

双方通过部署配置约定专用 Bucket，例如 `oag-retrieval-import`，Bucket 名称不能硬编码。推荐 Object Key：

```text
onto-retrieval/{tenantId}/{ontologyId}/{dataType}/{requestId}/part-00000.csv
```

#### S3 协议

DataSync 上传：`S3 putObject(bucket, objectKey, csvFile)`；OAG 读取：`S3 getObject(bucket, objectKey)`。

MinIO Client 启用：

```java
S3Configuration.builder()
    .pathStyleAccessEnabled(true)
    .build();
```

连接配置包括 endpoint/accessKey/secretKey/bucket，凭证通过平台配置或 Secret 管理，不写入 CSV，也不放在 import API Body 中。

#### 文件不可变与校验

文件上传成功并提交 `index-data/notice` 后，同一个 `objectKey` 在任务结束前不得覆盖。OAG 至少校验 Bucket 允许列表、Object 是否存在、size、sha256、CSV Header、dataType 对应 Schema 和可选 rowCount。百万/千万级数据必须流式读取，不允许一次性加载完整 CSV 到 JVM Heap。

同一个 `index-data/notice` Task 内的所有 `files[]` 必须使用同一个 Bucket；`FILE_LIST` 继续只保存 objectKey 列表，Bucket 统一保存在任务级 `BUCKET_NAME`。完整的文件描述（包括可选 `scope/op`）另存于 `FILE_MANIFEST`，供 METADATA_ENUM / INSTANCE_VALUE 两类数据后台解析、重试和 Checkpoint 恢复使用。如果调用方需要跨 Bucket 导入，应拆成多个 Task，避免任务持久化和重试语义出现歧义。

任务执行期间 OAG 将 `FILE_MANIFEST` 和 `FILE_LIST` 视为不可变输入快照：

```text
index-data/notice.files[]
  ↓
校验 bucket/objectKey/sha256/scope/op
  ↓
写入 T_OAG_INDEX_TASK.FILE_LIST（兼容 objectKey 列表）
写入 T_OAG_INDEX_TASK.FILE_MANIFEST（完整文件描述快照）
  ↓
计算并保存 FILE_MANIFEST_HASH
  ↓
任务执行期间禁止覆盖同名 objectKey，也禁止改变文件级 scope/op
```

#### 文件老化与删除策略

文件生命周期采用 **“生产者负责业务删除 + MinIO Lifecycle 硬 TTL 兜底 + OAG 只读消费”** 的职责边界，不由 OAG 周期线程主动删除 DataSync/业务上传的源 CSV。

职责如下：

| 角色                    | 职责                                                                          |
| --------------------- | --------------------------------------------------------------------------- |
| OAC / DataSync / 业务系统 | 上传源 CSV；任务终态后根据业务重试、审计和留存要求决定是否提前删除源文件                                      |
| OAG                   | 只读消费源 CSV；记录 `FILE_LIST / ERR_FILE_LIST / FILE_RETENTION_UNTIL`；不主动删除生产者源文件 |
| MinIO / 平台            | 对 OAG 导入 Bucket/Prefix 配置 Lifecycle，作为最大保留期限的硬兜底                            |

推荐策略：

```text
SUCCESS
  → 业务确认不再需要重试后可删除源文件

FAILED
  → 在决定 retry / 修复后重新提交之前保留失败文件

CANCELLED
  → 业务确认无需恢复后可删除

达到 MinIO Lifecycle 硬 TTL
  → 对象允许自动过期
  → 原 Task 不再保证可重试
  → 业务需要重新上传并创建新的导入 Task
```

MinIO 最大保留时间必须配置化，例如可从 `sourceFileMaxRetentionDays=30` 起步，不能硬编码到业务协议。OAG 根据相同配置计算并持久化 `FILE_RETENTION_UNTIL`，用于向业务暴露当前 Task 的源文件最晚可恢复时间；该字段是重试窗口提示，不代表 OAG 拥有删除权限。

OAG 自己产生的 staging/chunk/cache 临时文件不属于生产者源文件，可以由 OAG 独立定期清理。


### 3.4.3 文件身份与 SHA-256 完整性

文件内容身份与文件解释身份分开定义：

```text
ContentIdentity
  = bucket + objectKey + size + sha256

InterpretationIdentity
  = dataType + parserMode + scope + op

FileDescriptorIdentity
  = ContentIdentity + fileFormat + encoding + hasHeader + rowCount + InterpretationIdentity

fileDescriptorHash
  = SHA-256(canonicalJSON(FileDescriptorIdentity))

FILE_MANIFEST_HASH
  = SHA-256(canonicalJSON(dataType + importMode + files[].fileDescriptorHash))
```

其中：

- `sha256` 是 MinIO 对象**原始字节流**的 SHA-256，只覆盖 CSV 文件字节，不覆盖 notice JSON 中的 scope/op；
- `parserMode` 由 OAG 根据文件描述推导：`LEGACY_ROW_V1` 或 `FILE_SCOPE_V2`；
- V2 的 `scope/op` 是影响每行记录归属和写入/删除语义的输入，必须作为文件不可变描述的一部分；
- OAG 对规范化后的完整 `files[]` Manifest 计算 `FILE_MANIFEST_HASH`，并将其纳入任务幂等判断。

校验顺序：

```text
校验文件描述与 parserMode
→ HEAD object / size
→ stream getObject
→ 流式计算 SHA-256
→ 与 notice.sha256 比较
→ 计算/核对 FileDescriptorIdentity
→ 校验通过后进入 CSV Chunk 导入
```

规则：

1. `objectKey` 在 Task 结束前不可覆盖；
2. 恢复任务时必须重新确认 `objectKey + size + sha256` 未变化，并使用任务持久化的原始 `scope/op/parserMode`；
3. 相同 objectKey 和文件字节若使用不同 scope/op，属于不同的 FileDescriptorIdentity，不得复用旧 Checkpoint；
4. MD5 只可用于生产者本地辅助诊断，不作为 OAG 权威文件身份；
5. **禁止假设 MinIO/S3 ETag 等于文件 MD5**，Multipart Upload 下该假设不成立；
6. 文件内容 SHA-256 与文件描述指纹共同参与任务幂等、Chunk ID 和断点恢复。

### 3.4.4 文件生命周期

源 CSV 的职责边界保持：

```text
生产者（OAC / DataSync / 业务服务）
  → 拥有业务源文件生命周期

OAG
  → 只读消费
  → 记录 FILE_LIST / ERR_FILE_LIST / FILE_RETENTION_UNTIL
  → 不主动删除生产者源文件

MinIO / 平台
  → Lifecycle 硬 TTL 兜底
```

`sourceFileMaxRetentionDays` 必须配置化；超过 `FILE_RETENTION_UNTIL` 后原 Task 不再保证可重试，需要重新上传并创建新 Task。OAG 自己生成的 staging/cache 临时文件可由 OAG 独立清理。

---

## 3.5 任务持久化与状态机

### 3.5.1 GaussDB `T_OAG_INDEX_TASK`

索引任务不能只保存在 JVM 内存中。手动构建、OAC 抽取、MinIO 文件通知和 OMS 全量索引构建都必须创建持久化任务。

沿用现有关系：

```text
T_OAG_INDEX (1)
      │ ONTOLOGY_ID
      ↓
T_OAG_INDEX_TASK (N)
```

`T_OAG_INDEX` 保存本体级索引配置；`T_OAG_INDEX_TASK` 保存每次构建/导入执行实例。

#### `T_OAG_INDEX_TASK` 表结构

任务表继续作为 Task 级事实来源，同时补齐 **稳定错误码集合 + 全量文件列表 + 失败文件列表 + 源文件保留截止时间**。业务侧据此决定是否调用重试接口，OAG 不再持久化或返回服务端布尔重试标记。

| 字段名                    | 类型            | 约束       | 说明                                                           |
| ---------------------- | ------------- | -------- | ------------------------------------------------------------ |
| `TENANT_ID`            | VARCHAR(256)  | NOT NULL | 租户 ID                                                        |
| `ONTOLOGY_ID`          | VARCHAR(256)  | NOT NULL | 本体 ID                                                        |
| `TASK_ID`              | VARCHAR(256)  | PK       | 索引任务 ID                                                      |
| `REQUEST_ID`           | VARCHAR(256)  | NOT NULL | 调用幂等键                                                        |
| `DATA_TYPE`            | VARCHAR(64)   | NOT NULL | `SEED_NODE` / `METADATA_ENUM` / `INSTANCE_VALUE`             |
| `SOURCE_TYPE`          | VARCHAR(32)   | NOT NULL | `OMS` / `OAC` / `MINIO`                                      |
| `IMPORT_MODE`          | VARCHAR(32)   |          | `FULL_REPLACE` / `INCREMENTAL` / `CLEAR`                     |
| `STATUS`               | INT           | NOT NULL | 0 构建中；1 成功；2 失败；3 已取消                                        |
| `STAGE`                | VARCHAR(64)   |          | 当前执行阶段                                                       |
| `TOTAL_COUNT`          | BIGINT        |          | 总记录数                                                         |
| `SUCCESS_COUNT`        | BIGINT        |          | 成功记录数                                                        |
| `FAILED_COUNT`         | BIGINT        |          | 失败记录数                                                        |
| `SKIPPED_COUNT`        | BIGINT        |          | 去重/过滤记录数                                                     |
| `BUCKET_NAME`          | VARCHAR(256)  |          | MinIO Bucket；OMS 任务可空；动态文件任务记录实际 Bucket；同一 Task 只允许一个 Bucket |
| `OBJECT_PREFIX`        | VARCHAR(1024) |          | MinIO 公共 Object Prefix；OMS 任务可空                              |
| `FILE_LIST`            | TEXT          |          | JSON String Array；当前 Task 的全部 objectKey；保持现有 API/查询兼容 |
| `FILE_MANIFEST`         | TEXT          |          | JSON Array；完整 MinioCsvFile 快照，包含 objectKey/size/sha256/rowCount/parserMode/scope/op；重试与恢复的权威文件描述 |
| `FILE_MANIFEST_HASH`    | VARCHAR(64)   |          | 规范化 FILE_MANIFEST（并包含 dataType/importMode）的 SHA-256；参与幂等判断 |
| `ERR_FILE_LIST`        | TEXT          |          | JSON String Array；本次执行失败或需要重处理的 objectKey                    |
| `FILE_RETENTION_UNTIL` | TIMESTAMP     |          | 源文件硬 TTL 对应的最晚可恢复时间；OMS 可空                                   |
| `CHECKPOINT`           | TEXT          |          | 版本化 JSON Checkpoint；数据库类型统一使用 TEXT                           |
| `RETRY_COUNT`          | INT           | NOT NULL | 已执行重试次数，默认 0                                                 |
| `ERROR_CODE_LIST`      | TEXT          |          | JSON String Array；Task 本次执行出现的去重错误码集合，供业务决策                  |
| `ERROR_MESSAGE`        | TEXT          |          | 错误摘要，仅用于展示/定位，不作为业务重试判断依据                                    |
| `CREATE_USER_ACCOUNT`  | VARCHAR(256)  | NOT NULL | 创建者                                                          |
| `CREATE_TIME`          | TIMESTAMP     | NOT NULL | 创建时间                                                         |
| `START_TIME`           | TIMESTAMP     |          | 实际开始时间                                                       |
| `UPDATE_TIME`          | TIMESTAMP     | NOT NULL | 最近状态更新时间                                                     |
| `COMPLETION_TIME`      | TIMESTAMP     |          | 完成时间                                                         |

数据库中的 `FILE_LIST / ERR_FILE_LIST / ERROR_CODE_LIST` 继续使用 `TEXT` 存储 JSON Array，以保持现有查询 API 兼容：

```text
FILE_LIST        = [".../part-00000.csv", ".../part-00001.csv"]
ERR_FILE_LIST    = [".../part-00001.csv"]
ERROR_CODE_LIST  = ["VECTOR_WRITE_FAILED", "SEARCH_WRITE_FAILED"]
```

新增 `FILE_MANIFEST` 使用 `TEXT` 保存完整 JSON 文件描述快照，不改变现有 `FILE_LIST` 的返回结构：

```json
[
  {
    "objectKey": ".../part-00000.csv",
    "size": 128,
    "sha256": "7c222f...",
    "parserMode": "FILE_SCOPE_V2",
    "scope": {
      "objectTypeId": "o001",
      "objectTypeName": "Device",
      "propertyId": "p001",
      "propertyName": "brand"
    },
    "op": "UPSERT"
  }
]
```

旧任务没有 `FILE_MANIFEST` 时按历史 V1 逐行格式恢复；新任务必须持久化完整 Manifest。API 层继续将 `FILE_LIST / ERR_FILE_LIST` 反序列化为 `Array[String]` 返回。

字段语义：

```text
ERROR_CODE_LIST
  → 当前执行发现的去重错误码集合
  → 业务侧重试/修复决策优先使用

FILE_LIST
  → 当前 Task 注册的完整 MinIO objectKey 快照

ERR_FILE_LIST
  → 当前执行失败、重试时优先处理的文件集合
```


#### 索引与约束

```sql
PRIMARY KEY (TASK_ID);

CREATE UNIQUE INDEX UQ_T_OAG_INDEX_TASK_REQUEST
ON T_OAG_INDEX_TASK (TENANT_ID, ONTOLOGY_ID, REQUEST_ID);

CREATE INDEX IDX_T_OAG_INDEX_TASK_ONTOLOGY_TIME
ON T_OAG_INDEX_TASK (TENANT_ID, ONTOLOGY_ID, CREATE_TIME);

CREATE INDEX IDX_T_OAG_INDEX_TASK_STATUS_TIME
ON T_OAG_INDEX_TASK (STATUS, UPDATE_TIME);

CREATE INDEX IDX_T_OAG_INDEX_TASK_RETENTION
ON T_OAG_INDEX_TASK (FILE_RETENTION_UNTIL);
```

`TENANT_ID + ONTOLOGY_ID + REQUEST_ID` 唯一约束确保同租户同本体的 API 重试不会创建重复任务；单租户部署也应写入固定租户值，不依赖 `NULL` 的唯一索引语义。

#### GaussDB 建表示例

```sql
CREATE TABLE T_OAG_INDEX_TASK
(
    TENANT_ID             VARCHAR(256)  NOT NULL,
    ONTOLOGY_ID           VARCHAR(256)  NOT NULL,
    TASK_ID               VARCHAR(256)  NOT NULL,
    REQUEST_ID            VARCHAR(256)  NOT NULL,
    DATA_TYPE             VARCHAR(64)   NOT NULL,
    SOURCE_TYPE           VARCHAR(32)   NOT NULL,
    IMPORT_MODE           VARCHAR(32),
    STATUS                INT           NOT NULL,
    STAGE                 VARCHAR(64),
    TOTAL_COUNT           BIGINT,
    SUCCESS_COUNT         BIGINT,
    FAILED_COUNT          BIGINT,
    SKIPPED_COUNT         BIGINT,
    BUCKET_NAME           VARCHAR(256),
    OBJECT_PREFIX         VARCHAR(1024),
    FILE_LIST             TEXT,
    FILE_MANIFEST         TEXT,
    FILE_MANIFEST_HASH    VARCHAR(64),
    ERR_FILE_LIST         TEXT,
    FILE_RETENTION_UNTIL  TIMESTAMP,
    CHECKPOINT            TEXT, -- TEXT JSON Checkpoint
    RETRY_COUNT           INT           NOT NULL DEFAULT 0,
    ERROR_CODE            VARCHAR(128),
    ERROR_CODE_LIST       TEXT,
    ERROR_MESSAGE         TEXT,
    CREATE_USER_ACCOUNT   VARCHAR(256)  NOT NULL,
    CREATE_TIME           TIMESTAMP     NOT NULL,
    START_TIME            TIMESTAMP,
    UPDATE_TIME           TIMESTAMP     NOT NULL,
    COMPLETION_TIME       TIMESTAMP,
    CONSTRAINT PK_T_OAG_INDEX_TASK_TASK_ID PRIMARY KEY (TASK_ID)
);

CREATE UNIQUE INDEX UQ_T_OAG_INDEX_TASK_REQUEST
ON T_OAG_INDEX_TASK (TENANT_ID, ONTOLOGY_ID, REQUEST_ID);
CREATE INDEX IDX_T_OAG_INDEX_TASK_ONTOLOGY_TIME
ON T_OAG_INDEX_TASK (TENANT_ID, ONTOLOGY_ID, CREATE_TIME);
CREATE INDEX IDX_T_OAG_INDEX_TASK_STATUS_TIME
ON T_OAG_INDEX_TASK (STATUS, UPDATE_TIME);
CREATE INDEX IDX_T_OAG_INDEX_TASK_RETENTION
ON T_OAG_INDEX_TASK (FILE_RETENTION_UNTIL);
```

如果现网已经存在精简版 `T_OAG_INDEX_TASK`，通过数据库升级脚本增加 `FILE_LIST / FILE_MANIFEST / FILE_MANIFEST_HASH / ERR_FILE_LIST / FILE_RETENTION_UNTIL / ERROR_CODE_LIST` 等字段并调整幂等索引，不新建第二张任务主表。


### 3.5.2 状态机与事实来源

任务创建流程：

```text
API 收到请求
  ↓
校验 ontologyId / requestId / dataType
  ↓
INSERT T_OAG_INDEX_TASK
STATUS=0, STAGE=CREATED
  ↓
提交后台执行队列
  ↓
HTTP 202
```

如果任务记录写 GaussDB 失败，不返回“已接受”，也不开始索引执行。后台持续更新 `STAGE / TOTAL_COUNT / SUCCESS_COUNT / FAILED_COUNT / SKIPPED_COUNT / FILE_LIST / FILE_MANIFEST / FILE_MANIFEST_HASH / ERR_FILE_LIST / ERROR_CODE_LIST / CHECKPOINT / UPDATE_TIME`。

终态：

```text
SUCCESS   → STATUS=1, STAGE=FINISHED, COMPLETION_TIME
FAILED    → STATUS=2, ERROR_CODE/ERROR_CODE_LIST/ERROR_MESSAGE/ERR_FILE_LIST, COMPLETION_TIME
CANCELLED → STATUS=3, COMPLETION_TIME
```

OAG 重启后从 GaussDB 找到未完成任务，根据 `SOURCE_TYPE + CHECKPOINT + FILE_LIST + FILE_MANIFEST` 决定恢复、重试或标记失败；历史任务没有 FILE_MANIFEST 时按 V1 兼容路径恢复。对于有 MinIO 文件输入的 Task，如果源对象已经超过 `FILE_RETENTION_UNTIL` 或实际不存在，任务不能继续依赖原文件恢复。批量任务查询接口必须以 GaussDB 为事实来源，而不是以内存 Future/线程状态作为权威状态。

---


任务状态采用“粗状态 + 细阶段”：

```text
STATUS=0  构建中
STATUS=1  成功
STATUS=2  失败
STATUS=3  已取消
```

执行阶段：

```text
CREATED
→ WAITING_SOURCE / EXTRACTING
→ VALIDATING
→ READING
→ DEDUPLICATING
→ EMBEDDING
→ WRITING_VECTOR
→ WRITING_SEARCH
→ VERIFYING
→ PUBLISHING
→ FINISHED
```

取消中的 Task 使用 `CANCEL_REQUESTED`。Task 查询以 GaussDB 为唯一事实来源，不能以内存线程、Future 或 Worker 状态作为权威结果。

### 3.5.3 Task 幂等

任务级幂等键：

```text
TENANT_ID + ONTOLOGY_ID + REQUEST_ID
```

规则：

```text
相同 requestId + 相同请求语义
→ 返回原 taskId / 原 tasks

相同 requestId + 不同 dataType/importMode/文件描述身份（含 parserMode/scope/op）
→ 409 IDEMPOTENCY_CONFLICT
```

文件关联 Task 时进一步使用 `triggerTaskId + FILE_MANIFEST_HASH` 校验通知幂等。仅文件 SHA-256 相同但 scope/op 不同，仍属于不同请求语义。

---

## 3.6 Import Pipeline 与导入模式

### 3.6.1 统一 Pipeline

无论数据来自 OMS 资产还是 MinIO 文件，统一执行：

```text
Input → SchemaValidator → OntologyMappingValidator → Normalizer → Deduplicator
      → EmbeddingInputBuilder → Embedding
      → GaussVector Bulk Writer + OpenSearch Bulk Writer
      → Verifier → Publisher
```

#### METADATA_ENUM

CSV 行先解析 EnumType.id 与 EnumValue.id，再按 (enum_type_id, enum_value_id) 定位父记录，并按 (object_type_id, property_id) 定位绑定；normalized(value) 只用于文本校验，不作为父记录身份。

#### INSTANCE_VALUE

唯一业务范围：`object_type_id + property_id + normalized(value)`。V1 从 CSV 每行解析归属字段、`value`、`synonyms` 和行级 `op`；V2 先从文件描述读取并校验 `scope/op`，CSV 每行只解析 `value`，再由 OAG 注入文件级归属和操作。两种模式最终统一为相同 SearchRecord。Embedding 复用第 2.5.2 节：`{value}` + `{synonyms}`；`synonyms` 不参与业务唯一键，V2 未提供 synonyms 时按空值处理。

> **所有导入路径都必须保证同一个业务唯一键最终在 GaussVector 和 OpenSearch 中各只有一条有效记录；GaussVector 通过对应记录的主键或唯一索引约束写入，Enum 按 §2.4.6 合并绑定。**

---


### 3.6.2 FULL_REPLACE、INCREMENTAL 与 CLEAR

#### FULL_REPLACE

适用于 Ontology 全量安装/升级、某个 Property 实例值全量重建、大规模动态枚举域重建：

```text
Create Task → Build Staging Generation → Import/Embed/Write → Verify → Atomic Publish → Cleanup Old Generation
```

发布前在线检索始终读取旧 Generation。

#### INCREMENTAL

适用于动态 Enum Value UPSERT/DELETE、实例值新增/删除和小规模业务数据变化。METADATA_ENUM 按 §2.4.6 的值键定位父记录，按对象属性对增删绑定。INSTANCE_VALUE 继续按 `object_type_id + property_id + normalized(value)` 幂等写入。

#### CLEAR

`CLEAR` 用于清理当前本体的**全量实例值索引**，只允许：

```text
dataType = INSTANCE_VALUE
importMode = CLEAR
files = optional
```

执行语义：

```text
Create Task
→ Validate INSTANCE_VALUE + CLEAR
→ Build Empty/Staging Instance Generation
→ Verify GaussVector/OpenSearch 目标 Generation 为空
→ Atomic Publish Empty Generation
→ Retire/Cleanup Old Instance Generation
→ FINISHED
```

CLEAR 不要求读取 MinIO、不执行 Embedding，也不通过逐条 DELETE 清理百万/千万级实例数据。通过空 Staging Generation + Verify + Publish 保证 GaussVector/OpenSearch 清理边界一致；失败时旧 Active Generation 继续在线，避免单侧清空导致检索不一致。


---


### 3.6.3 发布可见性

```text
FULL_REPLACE
  → 新建 Staging Generation
  → 完成 GaussVector / OpenSearch 全量写入
  → Count / Sample / Query Verify
  → 原子切换 Active Generation
  → 再退休旧 Generation

INCREMENTAL
  → 对 Active Generation 使用稳定业务键幂等 UPSERT / DELETE
  → 双端均成功并校验后推进 Task/Checkpoint

CLEAR
  → 构建空的 Instance Staging Generation
  → 双端 Verify 为空
  → 原子 Publish
  → 再清理旧 Instance Generation
```

因此 `202 Accepted`、文件读取完成、Embedding 完成均不代表新数据已经对在线检索可见；只有 Publish/增量双端提交完成后才可见。

---

## 3.7 Streaming、Chunk、Checkpoint 与故障恢复

### 3.7.1 Streaming 与 Chunk

```text
MinIO InputStream
→ CSV Streaming Parser
→ Chunk
→ Normalize / Dedup
→ Embedding Batch
→ GaussVector Bulk
→ OpenSearch Bulk
```

百万/千万级 CSV 禁止整文件加载到 JVM Heap。Chunk 大小是性能参数，通过部署压测配置，不进入业务协议常量。

### 3.7.2 Checkpoint 数据结构

`T_OAG_INDEX_TASK.CHECKPOINT` 使用 `TEXT` 保存版本化 JSON，只表示**最后一个 GaussVector + OpenSearch 都成功的连续安全恢复点**：

```json
{
  "version": 2,
  "fileIndex": 0,
  "objectKey": "onto-retrieval/t1/ontology/INSTANCE_VALUE/task/part-00000.csv",
  "fileSha256": "7c222fb2927d828af22f592134e8932480637c0d4d7b31a7d7e6c80b7f5506ab",
  "fileSize": 183421234,
  "parserMode": "FILE_SCOPE_V2",
  "fileDescriptorHash": "sha256-of-canonical-file-descriptor",
  "committedRowEnd": 49999,
  "lastChunkId": "c4b2...",
  "updatedAt": "2026-12-05T15:00:00+08:00"
}
```

新任务使用 Checkpoint version 2，记录 `parserMode` 和 `fileDescriptorHash`；`scope/op` 从任务的 `FILE_MANIFEST` 读取，不在每个 Checkpoint 重复保存。历史 version 1 Checkpoint 继续按 V1 逐行格式恢复，不要求回填文件级元数据。

**不新增 `T_OAG_INDEX_CHUNK`，也不逐 Chunk 持久化 `gauss_status / opensearch_status`。** 单 Chunk 过程状态进入日志和指标，Task 只持久化连续安全点。

### 3.7.3 稳定 Chunk ID

```text
chunkSource = objectKey + "\n" + fileSha256 + "\n" + fileDescriptorHash + "\n" + rowStart + ":" + rowEnd
chunkId     = SHA-256(UTF-8(chunkSource))
```

Chunk ID 同时绑定文件内容身份、文件解释身份（parserMode/scope/op）和确定性行范围。同一个文件描述使用固定 `chunkRows` 重建后必须得到相同 Chunk ID；相同 CSV 字节但 scope/op 不同必须得到不同 Chunk ID。

### 3.7.4 单端成功故障窗口

例如 Chunk 10：GaussVector 已写成功，OpenSearch 尚未成功时进程 Crash。Checkpoint 仍停在 Chunk 9；恢复后整体重放 Chunk 10：

```text
GaussVector
  → 业务唯一键 UPSERT，重复写安全

OpenSearch
  → 确定性 _id UPSERT，重复写安全

两端成功 + Verify
  → 原子推进 CHECKPOINT
```

不需要为单端成功额外维护 Chunk 状态表。

### 3.7.5 恢复流程

```text
1. 读取 FILE_MANIFEST + FILE_LIST + CHECKPOINT；历史任务无 FILE_MANIFEST 时按 V1 兼容恢复
2. 根据 fileIndex 定位当前文件描述和 objectKey
3. 从持久化 Manifest 恢复 parserMode/scope/op，不重新推断、不接受调用方修改
4. HEAD MinIO 校验 size
5. 流式重新计算 SHA-256
6. objectKey/size/hash 或 fileDescriptorHash 变化 → FILE_CHANGED / CHECKSUM_MISMATCH，禁止续跑
7. nextRow = committedRowEnd + 1
8. 按固定 chunkRows 和 fileDescriptorHash 重建 row range + chunkId
9. 未完成 Chunk 对 GaussVector / OpenSearch 整体幂等重放
10. 两端成功并 Verify → 原子 UPDATE CHECKPOINT
11. 当前文件完成 → fileIndex++
12. 全部文件完成 → VERIFYING → PUBLISHING → FINISHED
```

恢复必须依赖 `FILE_MANIFEST + FILE_LIST + fileSha256 + fileSize + fileDescriptorHash + committedRowEnd`；禁止只保存行号或只保存 objectKey 而丢失 scope/op 等文件解释信息。历史 V1 任务可由旧 FILE_LIST/Checkpoint 继续恢复。

---

## 3.8 GaussVector / OpenSearch 双写一致性

OAG 不引入跨 GaussVector 和 OpenSearch 的分布式事务，统一采用：

> **稳定业务键 + 幂等双写 + Checkpoint 安全点 + 发布前 Verify + 最终一致性。**

### 3.8.1 稳定业务键与幂等写入

```text
本体对象
  key = id

Enum Value
  key = (enum_type_id, enum_value_id)（见 §2.4.6）
  binding = (object_type_id, property_id)

Instance Value
  key = object_type_id + property_id + normalized(value)
```

两端写入规则：

```text
GaussVector
  → 各索引的物理唯一键
  → INSERT ... ON DUPLICATE KEY UPDATE

OpenSearch
  → 稳定业务键生成确定性 _id
  → UPSERT / DELETE 幂等
```

同一 Chunk 因 Crash、超时或单端成功而重放时，不允许产生重复业务记录。

### 3.8.2 双端提交与发布边界

```text
Chunk
  → GaussVector 成功
  → OpenSearch 成功
  → Verify 通过
  → 才允许推进 CHECKPOINT
```

`FULL_REPLACE` 使用 Staging Generation：两端全量写入并完成 Count / Sample / Query Verify 后，才原子切换 Active Generation；任一侧失败都保留旧 Generation 在线服务。

`INCREMENTAL` 直接对 Active Generation 执行同业务键 UPSERT / DELETE；只有两端写入都成功并通过校验后，该 Chunk 才视为提交完成。任一侧失败都不能把 Task 标记成功，由恢复/重试流程补齐。

---

## 3.9 重试、取消、错误与源文件恢复

### 3.9.1 重试原则

业务侧根据：

```text
status
errorCode / errorCodes
fileList / errFileList
fileRetentionUntil
```

决定是否调用 retry。OAG 不返回服务端 `retryable=true/false` 之类布尔判断，只校验技术恢复条件：Task 状态、重试次数、Checkpoint、文件存在性和 SHA-256 完整性。

对于 MinIO Task：

```text
ERR_FILE_LIST 非空
  → 默认优先重处理失败文件

失败位于 VERIFY / PUBLISH
  → 从对应 STAGE / Checkpoint 恢复
  → 不机械重读全部 CSV

文件内容需要修正
  → 不覆盖原 objectKey
  → 新文件 + 新 requestId + 新 Task
```

### 3.9.2 错误码与可观测错误信息

错误协议采用 **稳定错误码 + 业务侧重试决策**。OAG 不再输出服务端布尔重试标记；业务系统根据 `status / errorCode / errorCodes / fileList / errFileList / fileRetentionUntil` 和自身策略决定 `RETRY / FIX_AND_RESUBMIT / REUPLOAD_AND_RESUBMIT / IGNORE`。

错误码及建议动作：

| 错误码                      | 建议业务动作                  | 说明                                   |
| ------------------------ | ----------------------- | ------------------------------------ |
| `INVALID_REQUEST`        | `FIX_AND_RESUBMIT`      | 请求结构错误                               |
| `INVALID_DATA_TYPE`      | `FIX_AND_RESUBMIT`      | dataType 非法                          |
| `ONTOLOGY_NOT_FOUND`     | `FIX_AND_RESUBMIT`      | 本体不存在，先修复/安装本体                       |
| `PROPERTY_NOT_FOUND`     | `FIX_AND_RESUBMIT`      | Property 不存在或映射错误                    |
| `OBJECT_TYPE_MISMATCH`   | `FIX_AND_RESUBMIT`      | ObjectType 与 Property 归属冲突           |
| `CSV_SCHEMA_ERROR`       | `FIX_AND_RESUBMIT`      | CSV Header/字段格式错误，需要重新生成文件           |
| `CSV_FILE_METADATA_INCOMPLETE` | `FIX_AND_RESUBMIT` | V2 scope/op 缺失或不完整，需要补齐文件级元数据 |
| `CSV_FILE_SCOPE_MISMATCH` | `FIX_AND_RESUBMIT` | 文件级 ObjectType/Property ID、名称或归属关系不一致 |
| `CSV_FILE_OPERATION_INVALID` | `FIX_AND_RESUBMIT` | 文件级 op 与 importMode 不匹配或操作值非法 |
| `CSV_OPERATION_CONFLICT` | `FIX_AND_RESUBMIT` | 同一业务键在同一 Task 内出现冲突操作 |
| `MINIO_OBJECT_NOT_FOUND` | `REUPLOAD_AND_RESUBMIT` | MinIO 源对象不存在                         |
| `CHECKSUM_MISMATCH`      | `REUPLOAD_AND_RESUBMIT` | 文件内容已变化/损坏，不能覆盖原 objectKey 后直接 retry |
| `SOURCE_FILE_EXPIRED`    | `REUPLOAD_AND_RESUBMIT` | 已超过源文件硬 TTL，原 Task 不再保证可恢复           |
| `MINIO_READ_FAILED`      | `RETRY`                 | 已存在对象的临时读取失败                         |
| `EMBEDDING_FAILED`       | `RETRY`                 | Embedding 服务超时/5xx 等临时失败             |
| `VECTOR_WRITE_FAILED`    | `RETRY`                 | GaussVector 临时写入失败，组合键 UPSERT 可幂等恢复  |
| `SEARCH_WRITE_FAILED`    | `RETRY`                 | OpenSearch 临时写入失败，可按确定性 `_id` 幂等恢复   |
| `VERIFY_FAILED`          | `RETRY`                 | 双写后校验失败，可从 Verify/补写阶段恢复             |
| `PUBLISH_FAILED`         | `RETRY`                 | Generation 发布阶段临时失败，可从发布阶段恢复         |

表中的“建议业务动作”是接口设计建议，不是服务端布尔重试判定。业务可以按自身 SLA、重试次数、错误码组合和文件范围制定更严格策略，但不得依赖 `errorMessage` 自然语言文本做自动化决策。

Task 失败时：

```text
ERROR_CODE
  → 兼容主错误码

ERROR_CODE_LIST
  → 本次执行去重后的稳定错误码集合

FILE_LIST
  → 完整输入文件 objectKey 列表

ERR_FILE_LIST
  → 本次失败、重试时应优先处理的 objectKey 列表

FILE_RETENTION_UNTIL
  → 原 MinIO 文件可恢复窗口的硬截止时间
```

对于有 MinIO 文件输入的 Task，业务侧如果选择 retry，OAG 默认只重处理 `ERR_FILE_LIST`；如果失败发生在 VERIFY/PUBLISH 等 Task 级阶段，则按 `STAGE + CHECKPOINT` 恢复而不是机械重读全部文件。

任务级错误通过 `ERROR_CODE / ERROR_CODE_LIST / ERROR_MESSAGE` 写入 `T_OAG_INDEX_TASK`；记录级错误至少保留 taskId、objectKey/rowNumber 或 recordIndex、Property 标识（Enum 为 propertyId，Instance 为 property_id）、objectTypeId、必要时脱敏后的 value、errorCode、errorMessage。

`GET /v1/onto-retrieval/{ontologyId}/index-tasks/{taskId}/errors` 继续按单任务分页返回记录级错误，避免将百万条错误塞入任务主表。

关键指标：

```text
oag_index_task_total
oag_index_task_duration
oag_import_records_total
oag_import_failed_records
oag_import_deduplicated_records
oag_import_retry_requested_total
oag_import_source_file_expired_total
oag_minio_read_bytes
oag_embedding_qps
oag_vector_write_qps
oag_opensearch_write_qps
```
---


### 3.9.3 取消语义

```text
STATUS=0
  → 设置 CANCEL_REQUESTED
  → Worker 在安全点停止
  → STATUS=3

STATUS=3
  → 重复取消幂等成功

STATUS=1 / 2
  → 已进入终态，不重新进入取消流程
```

---

## 3.10 性能、资源隔离与可观测性

### 3.10.1 容量 Profile 与 Bulk 参数

首次全量按源侧业务规模分档，协议保持一致，只调整 Worker、Batch、Queue 和恢复能力：

| 档位 | 源侧用户规模 | OAG Profile | 运行特征 |
|---|---:|---|---|
| Software | ≤ 10,000 用户（1W） | `LIGHTWEIGHT_BULK` | Streaming / Chunk / Checkpoint 开启，较少 Worker、较小队列 |
| SEC / IOH | ≤ 1,000,000 用户（100W） | `RECOVERABLE_BULK` | Streaming、Embedding Worker 池、双 Writer、Backpressure、Checkpoint 恢复 |
| 超出 SEC | > 1,000,000 用户 | 专项 Profile | 结合 uniqueValues、文件规模和 Embedding 吞吐专项评估 |

建议初始参数范围：

```yaml
embeddingBatchSize: 32~128
storageBulkSize: 500~2000
chunkRows: 10000~50000
```

以上均为部署配置初值，必须通过目标环境压测校准。1W/100W 是**源侧用户数**，实际向量与全文索引规模以 `uniqueValues / finalIndexRows` 为准；不在协议中写死分钟级 SLA。

### 3.10.2 资源隔离与 Backpressure

在线语义检索优先级高于 Bulk Import。建议至少隔离：

```text
Index Task Executor
File Import Executor
Embedding Executor
GaussVector Bulk Writer
OpenSearch Bulk Writer
```

关键配置：

```text
import maxConcurrentTasks
CSV read buffer
embedding batchSize / QPS
vector bulkSize
opensearch bulkSize
task progress flush interval
writer queue high-water mark
```

后端压力过高时 Import Task 应排队或降速；Writer Queue 达到高水位后必须向上游反压 Embedding 和 MinIO Streaming Reader，禁止使用无界内存队列换取吞吐，也不能挤占在线检索线程池。

### 3.10.3 性能与任务指标

至少记录：

```text
oag_index_task_total
oag_index_task_duration
oag_import_records_total
oag_import_failed_records
oag_import_deduplicated_records
oag_import_retry_requested_total
oag_import_source_file_expired_total
oag_minio_read_bytes
oag_embedding_qps
oag_vector_write_qps
oag_opensearch_write_qps

readRows/s
embedRows/s
gaussRows/s
openSearchRows/s
endToEndRows/s
P95 chunk latency
retry rate
heap/direct-memory peak

enumSourceRows/s
enumUniqueValues/s
enumBindingPairs/s
enumJsonbMergeDuration
enumJsonbSerializeDuration
enumGinIndexBuildDuration
enumGinIndexSizeBytes
enumParentUpdateDuration
enumParentRowLockWaitDuration
enumNestedParentDocs
enumNestedChildDocs
enumNestedIndexSizeBytes
```

容量验收：Software 档验证日常构建体验，SEC 档验证百万级可恢复 Bulk、反压和故障恢复能力。

---

## 3.11 端到端时序与最终约束

### 3.11.1 MinIO CSV 数据同步时序

```mermaid
sequenceDiagram
    participant P as OAC 或数据生产者
    participant M as MinIO
    participant A as OAG API
    participant D as GaussDB
    participant W as Import Worker

    P->>M: S3 putObject CSV
    P->>A: POST index-data/notice
    A->>D: 创建任务或绑定 triggerTaskId
    A-->>P: 202 + taskId
    W->>M: S3 getObject stream
    W->>D: checkpoint/progress
    W->>W: validate/dedup/embed/write/verify
    W->>D: STATUS=SUCCESS/FAILED
```


---


### 3.11.2 OAC 手动构建时序

```mermaid
sequenceDiagram
    participant C as 管理台/OMS
    participant G as OAG
    participant A as OAC
    participant M as MinIO
    participant V as GaussVector/OpenSearch

    C->>G: POST index-tasks/build
    G->>G: 持久化 OAC Task / WAITING_SOURCE
    G-->>C: 202 + taskId
    G->>A: trigger extract(taskId, scope)
    A->>A: query / source normalize / source dedup
    A->>M: put immutable CSV
    A->>G: POST index-data/notice(triggerTaskId, files)
    G->>M: stream + size/SHA-256 verify
    G->>G: normalize / dedup / embedding
    G->>V: idempotent dual write
    G->>G: verify / publish / FINISHED
    C->>G: POST index-tasks/query
    G-->>C: final task state
```

### 3.11.3 最终约束

1. 除 `dataType=INSTANCE_VALUE, importMode=CLEAR` 外，动态 Enum / Instance 统一使用 **MinIO CSV + `index-data/notice`**；`CLEAR` 复用同一任务接口但不要求 `files`；
2. `instanceDataSourceMode=OAC|BUSINESS_NOTICE` 只决定谁读取业务源；
3. OAC 手动构建通过 `triggerTaskId` 将文件绑定到原 Task，不重复创建 Task；
4. `SEED_NODE` 读取 OMS，本体外部生产者不生成 vector；
5. 首次创建/重建使用 `FULL_REPLACE`，变化数据使用 `INCREMENTAL`；清理当前本体全量实例索引使用 `dataType=INSTANCE_VALUE, importMode=CLEAR`，此时 `files` 选填；
6. MinIO 文件必须不可变，权威身份使用 `objectKey + size + SHA-256`，ETag/MD5 不参与恢复身份；
7. Task 必须先写入 `T_OAG_INDEX_TASK` 再异步执行，GaussDB 是任务事实来源；
8. Checkpoint 使用 TEXT JSON，只保存双端成功的连续安全点，不新增 Chunk 状态表；
9. GaussVector/OpenSearch 通过稳定业务键、幂等重放、Verify 和 Publish 实现最终一致性，不引入跨存储分布式事务；
10. 源 CSV 生命周期属于 OAC/DataSync/业务侧，MinIO Lifecycle 负责硬 TTL，OAG 只读消费；
11. 业务根据稳定错误码和失败文件范围决定 retry，禁止解析 `errorMessage` 做自动化决策；
12. 在线检索优先于 Bulk Import，导入必须配置并发、队列和 Backpressure。

---

# 4. 实体提取、Entity Linking 与 6 路混合召回

本章定义从 `extractedEntities` 结构化实体结果到真实本体 ObjectType / Property / Enum Value / Instance Value 的候选召回、归属解析与粗排。在线检索统一采用：

> **OpenSearch 关键词模糊检索（Keyword Fuzzy） + GaussVector 向量检索（Dense） + Weighted RRF。**

“6 路”表示系统总共有 6 条检索通道，但**不是每个 Semantic Unit 都执行 6 路**。基于 `ExtractedEntity` 的结构化语义直接路由：

```text
ObjectType / Properties
  → 本体定义索引
  → 2 路：ontologyObjectLexical + ontologyObjectDense
  → 2 路 Weighted RRF

Values
  → 枚举元素索引 + 实例元素索引
  → 4 路：enumLexical + enumDense + instanceLexical + instanceDense
  → 4 路 Weighted RRF
```

执行主线统一为：

```text
query + searchContext / extractedEntities
→ Entity Extraction
→ ExtractedEntity Normalize
→ OBJECT_TYPE / PROPERTY / VALUE Semantic Units
→ 按 Semantic Unit 类型路由
   ├─ OBJECT_TYPE / PROPERTY → 本体定义 2 路混合召回
   └─ VALUE                 → 值 4 路混合召回
→ SearchHit 标准化
→ 通道内按真实本体归属去重
→ 分类型 Weighted RRF
→ ObjectType 作用域内 Property Linking
→ Enum / Instance Value Linking
→ Entity Linking 粗排结果 + supporting_hits
→ 第 5 章 LLM Fine Rank
```

本章只负责**候选召回、归属解析和粗排**；LLM 最终选择、0/1/N 判定与 `retrievalResults` 生成由第 5 章负责。

---

## 4.1 实体提取结构化输入与 Semantic Unit 路由

### 4.1.1 ExtractedEntity 数据模型

实体提取是子图检索的第 ① 步，输入为 `query + searchContext`，或者直接接收业务侧提供的 `extractedEntities`。正式结构只包含：

```text
ExtractedEntity
  ├─ ObjectType?
  ├─ Properties[]
  └─ Values[]
       ├─ Property?
       └─ Value
```

标准结构：

```json
{
  "extractedEntities": [
    {
      "ObjectType": "字符串",
      "Properties": ["属性1", "属性2"],
      "Values": [
        {
          "Property": "属性1",
          "Value": "用户原始业务值"
        },
        {
          "Value": "归属暂不确定的业务值"
        }
      ]
    },
    {
      "Values": [
        {
          "Value": "完全无法确定 ObjectType/Property 归属的业务值"
        }
      ]
    }
  ]
}
```

核心规则：

1. `ObjectType` 生成 OBJECT_TYPE Semantic Unit；
2. `Properties[]` 中每个 Property 生成 PROPERTY Semantic Unit，并继承所属 `ObjectType` 作用域；
3. `Values[]` 中每个 Value 生成 VALUE Semantic Unit；
4. Value 携带 `Property` 时，将该 Property 作为强归属 Hint；
5. Value 未携带 `Property`、但位于带 `ObjectType` 的实体内时，保留 ObjectType 作用域，Property 由值索引命中后解析；
6. ObjectType/Property 都未知的 value-only 允许跨 Enum / Instance 索引检索后再确定真实归属；
7. Entity Extraction 不区分 Enum Value / Instance Value，不根据编码形态猜 Site/BaseStation/nativeId 等类型；
8. Relationship 不由实体提取直接输出，专家路径通过 `searchContext.search_path` 进入后续图规划；
9. 连续数值、时间、比较、聚合语义默认保留在原始 `query`，不强行塞入 `Values`。

完整 Schema、Prompt、SearchContext 和兼容规则见 [OAG语义子图检索接口extractedEntities结构设计方案](./OAG语义子图检索接口extractedEntities结构设计方案.md)。

### 4.1.2 结构化结果到 Semantic Unit

Entity Extraction 已经完成语义短语识别，检索阶段**不再二次按词法逐词拆分**。例如：

```text
ObjectType = "FORMAL用户"
Property   = "Mobile Number"
```

默认分别作为完整 Semantic Unit 检索，不拆成：

```text
FORMAL / 用户 / Mobile / Number
```

只有 Query Understanding 明确产出辅助短语时，才允许作为额外 evidence；主检索单元始终优先使用完整业务表达。

结构化转换：

```text
ExtractedEntity(ObjectType="Account")
→ OT:Account

Properties=["accountStatus", "customerLevel"]
→ PROP:Account:accountStatus
→ PROP:Account:customerLevel

Values=[
  {Property="accountStatus", Value="在用"},
  {Property="customerLevel", Value="VIP"}
]
→ VALUE:Account:accountStatus:在用
→ VALUE:Account:customerLevel:VIP
```

### 4.1.3 Semantic Unit 检索路由

| Semantic Unit | 输入来源                           | 检索对象                           | 通道数 | 融合方式                  |
| ------------- | ------------------------------ | ------------------------------ | --: | --------------------- |
| `OBJECT_TYPE` | `ExtractedEntity.ObjectType`   | 本体对象索引中的 ObjectType            |   2 | 本体定义 2 路 Weighted RRF |
| `PROPERTY`    | `ExtractedEntity.Properties[]` | 当前候选 ObjectType 作用域内的 Property |   2 | 本体定义 2 路 Weighted RRF |
| `VALUE`       | `ExtractedEntity.Values[]`     | Enum Value + Instance Value    |   4 | 值 4 路 Weighted RRF    |

因此总体 6 个通道的职责边界为：

```text
本体定义：2 路
  ontologyObjectLexical
  ontologyObjectDense

值：4 路
  enumLexical
  enumDense
  instanceLexical
  instanceDense
```

禁止把 OBJECT_TYPE / PROPERTY Semantic Unit 无差别发送到 Enum/Instance 索引；也禁止把 VALUE Semantic Unit 发送到本体对象索引后与本体定义候选混在同一 Ranked List 中。

---

## 4.2 6 路混合召回与 Retrieval Profile

### 4.2.1 六个物理检索通道

| 逻辑域 | 通道 | 存储 | 在线查询方式 | 适用 Semantic Unit |
|---|---|---|---|---|
| 本体定义 | `ontologyObjectLexical` | OpenSearch | Keyword Fuzzy | OBJECT_TYPE / PROPERTY |
| 本体定义 | `ontologyObjectDense` | GaussVector | Dense / COSINE | OBJECT_TYPE / PROPERTY |
| 枚举值 | `enumLexical` | OpenSearch | Keyword Fuzzy | VALUE |
| 枚举值 | `enumDense` | GaussVector | Dense / COSINE | VALUE |
| 实例值 | `instanceLexical` | OpenSearch | Keyword Fuzzy | VALUE |
| 实例值 | `instanceDense` | GaussVector | Dense / COSINE | VALUE |

历史实现若仍读取 `seed* / metadata* / instance*`，只允许在配置兼容层做别名映射；新代码、新配置和日志统一使用上述 6 个正式通道名。

### 4.2.2 OpenSearch 关键词模糊检索

OpenSearch 的 lexical 通道统一采用**关键词模糊查询**，使用 Analyzer + BM25 排序 + `fuzziness` 扩展召回，不再维护独立的精确字符串召回通道。

在线评分查询推荐：

```json
{
  "query": {
    "bool": {
      "filter": [
        {"term": {"type": "OBJECT_TYPE"}}
      ],
      "must": [
        {
          "multi_match": {
            "query": "无线小区",
            "type": "best_fields",
            "fields": [
              "name^4",
              "display_zh^3",
              "display_en^3",
              "display_lang_1^2.5",
              "display_lang_2^2.5",
              "synonyms^3",
              "description_zh^1.5",
              "description_en^1.5",
              "description_lang_1^1.2",
              "description_lang_2^1.2"
            ],
            "fuzziness": "AUTO",
            "prefix_length": 1,
            "max_expansions": 50,
            "minimum_should_match": "70%"
          }
        }
      ]
    }
  }
}
```

三类索引建议字段：

```text
本体对象：
  name / display_* / synonyms / description_*

Enum Value：
  value / display_* / synonyms / description_*

Instance Value：
  value / synonyms
```


### 4.2.3 GaussVector Dense 检索

Dense 通道使用第 2 章定义的 BGE-M3 1024 维向量和 COSINE 相似度。每类索引独立执行 ANN TopK：

```text
ontologyObjectDense
  → t_oag_{ontology_id}

enumDense
  → t_oag_enum_{ontology_id}

instanceDense
  → t_oag_instance_{ontology_id}
```

Dense 规则：

```text
query text
→ Embedding
→ ANN TopK
→ similarityThreshold
→ Ranked List
```

`similarityThreshold` 只作用于 Dense 通道；OpenSearch Keyword Fuzzy 不使用 Dense 阈值过滤。

### 4.2.4 topK / similarityThreshold 分域配置

```yaml
semanticRetrieval:
  defaults:
    topK: 3
    similarityThreshold: 0.6

  ontologyObject:
    lexicalTopK: 3
    denseTopK: 3
    similarityThreshold: 0.6

  enum:
    lexicalTopK: 3
    denseTopK: 3
    similarityThreshold: 0.6

  instance:
    lexicalTopK: 3
    denseTopK: 3
    similarityThreshold: 0.6
```

说明：

- 本体定义优先保证 Recall；
- Enum 允许多个 value/display/synonym 命中同一 Property；
- Instance 数据量最大，TopK 初始更保守；
- 三类 Dense 分数分布不同，阈值必须独立校准；
- lexicalTopK 与 denseTopK 独立配置，避免一个统一 TopK 提前裁掉有价值候选。

配置优先级：

```text
Request Retrieval Profile
>
Domain/Table Config
>
System Defaults
```

### 4.2.5 seedRetrievalMode 兼容

接口兼容：

```text
vector
keyword
hybrid
```

语义统一为：

```text
vector:
  OBJECT_TYPE / PROPERTY → ontologyObjectDense
  VALUE                  → enumDense + instanceDense

keyword:
  OBJECT_TYPE / PROPERTY → ontologyObjectLexical
  VALUE                  → enumLexical + instanceLexical

hybrid:
  OBJECT_TYPE / PROPERTY → ontologyObjectLexical + ontologyObjectDense
  VALUE                  → enumLexical + enumDense + instanceLexical + instanceDense
```

推荐在线模式为 `hybrid`。历史默认值如果仍为 `vector`，可通过配置灰度切换，但不改变上述通道职责。

---

## 4.3 SearchHit 标准化与证据保留

### 4.3.1 统一 SearchHit

RRF 前，OAG 将 GaussVector 与 OpenSearch 结果统一成 SearchHit，不向上层透出底层存储原生结构。

#### 本体对象 Keyword Fuzzy SearchHit

```json
{
  "id": "dtmi:com:huawei:ict:Cell:1.0",
  "type": "OBJECT_TYPE",
  "name": "Cell",
  "parent_id": null,
  "matched_field": "synonyms",
  "matched_value": "小区",
  "score": 12.37,
  "retrieval_mode": "KEYWORD_FUZZY",
  "channel": "ontologyObjectLexical"
}
```

#### 本体对象 Dense SearchHit

```json
{
  "id": "dtmi:com:huawei:ict:Cell:1.0",
  "type": "OBJECT_TYPE",
  "name": "Cell",
  "matched_field": "DENSE_VECTOR",
  "matched_value": null,
  "distance": 0.18,
  "score": 0.82,
  "retrieval_mode": "DENSE",
  "channel": "ontologyObjectDense"
}
```

#### Enum Keyword Fuzzy SearchHit

以下示例为 Normalizer 展开 §2.4.6 中一个已匹配绑定后的结果。

```json
{
  "propertyId": "prop:ont:vehicle:sp:bodyColor",
  "propertyName": "bodyColor",
  "objectTypeId": "vehicle-object-id",
  "objectTypeName": "Vehicle",
  "type": "ENUM_VALUE",
  "value": "red",
  "defaultDataValue": "R",
  "matched_field": "synonyms",
  "matched_value": "Rojo",
  "score": 18.42,
  "retrieval_mode": "KEYWORD_FUZZY",
  "channel": "enumLexical"
}
```

#### Instance Keyword Fuzzy SearchHit

```json
{
  "propertyId": "subClass-property-id",
  "propertyName": "subClass",
  "objectTypeId": "subscriber-object-id",
  "objectTypeName": "Subscriber",
  "type": "INSTANCE_VALUE",
  "value": "VIP",
  "matched_field": "value",
  "matched_value": "VIP",
  "score": 9.31,
  "retrieval_mode": "KEYWORD_FUZZY",
  "channel": "instanceLexical"
}
```

Dense 的 Enum/Instance SearchHit 使用**完全相同的业务身份与归属字段**：

```text
propertyId
propertyName
objectTypeId
objectTypeName
type
value
```

Enum SearchHit 的 `defaultDataValue` 从唯一父记录复制到 SearchHit，供后续 ValueLink 使用；它不是 `property_bindings` 的子字段。Dense 命中只将 `retrieval_mode / channel / score / distance` 切换到对应 Dense 通道。`propertyName / objectTypeName` 直接来自与向量同一条物理记录的标量列，因此 Dense 命中不需要按 ID 再访问 OMS/NebulaGraph 才能获得名称。

`matched_field / matched_value` 用于解释用户文本具体命中了 `name/display/description/synonyms/value` 中哪一项。对于 fuzziness 命中，`matched_value` 保存命中字段中最能解释本次匹配的真实源文本，不保存查询扩展词本身。

Enum/Instance SearchHit 的归属规则：

1. `propertyId / objectTypeId` 是候选归属与分组的确定性键；
2. `propertyName / objectTypeName` 是当前 ontology generation 下与 ID 对应的可读名称快照；
3. 名称参与后续候选解释和 LLM Fine Rank 上下文，但不能替代 ID 做 membership/ownership 校验；
4. 如果索引记录缺少名称或 ID/name 不一致，应视为索引质量问题并触发重建/修复，而不是在线静默查表掩盖。

### 4.3.2 group_id 与通道内去重

统一分组：

```text
ObjectType hit：
  group_id = "OT:" + hit.id

Property hit：
  group_id = "PROP:" + hit.parent_id + ":" + hit.id

Enum Value hit：
  group_id = "PROP:" + hit.objectTypeId + ":" + hit.propertyId

Instance Value hit：
  group_id = "PROP:" + hit.objectTypeId + ":" + hit.propertyId
```

同一 Property 可能通过多个 Enum/Instance value 或 synonyms 命中。RRF 前按：

```text
semantic_unit_id + channel + group_id
```

通道内去重，使同一候选归属在同一通道只占一个 rank；同时保留：

```text
primary_hit
top 3~5 supporting_hits
hit_count
```

所有 supporting hit 必须保留 `recordType / objectTypeId / objectTypeName / propertyId / propertyName / value / matched_field / matched_value / channel / rank` 等真实证据字段。归属分组仍只使用 ID；名称用于解释与精排上下文。

---

## 4.4 分类型 Weighted RRF：本体定义 2 路、值 4 路

### 4.4.1 融合原则

本设计不再让每个 Semantic Unit 无差别进入 6 路，也不对 6 条通道做一个跨语义类型的统一 RRF。

采用两种 Fusion Profile：

```text
OntologyDefinitionFusion（2 路）
  ontologyObjectLexical
  ontologyObjectDense

ValueFusion（4 路）
  enumLexical
  enumDense
  instanceLexical
  instanceDense
```

每个 Semantic Unit 只在自己的 Fusion Profile 内执行一次 Weighted RRF：

```text
RRF(candidate) = Σ weight(channel) / (k + rank_channel(candidate))
```

RRF 不直接比较 OpenSearch `_score` 与 Dense cosine 分数，只消费通道内 rank。

### 4.4.2 推荐权重

```yaml
rrf:
  k: 60
  coarseTopKPerSemanticUnit: 20
  maxGlobalCandidates: 50

  ontologyDefinition:
    channelWeights:
      ontologyObjectLexical: 0.5
      ontologyObjectDense: 0.5

  value:
    channelWeights:
      enumLexical: 0.5
      enumDense: 0.5
      instanceLexical: 0.5
      instanceDense: 0.5
```

权重含义：

- 本体定义名称/显示名/同义词通常具有较高词面辨识度，初始给予 lexical 较高权重；
- Enum 的业务语义通常比自由实例值更稳定，因此 Enum lexical/dense 权重略高；
- Instance 规模最大、噪声更高，初始权重更保守；
- 所有权重必须通过真实 Query 集离线评测校准，不写死为协议常量。

### 4.4.3 本体定义 2 路融合样例

查询 Semantic Unit：

```text
OBJECT_TYPE = "无线小区"
```

候选：

| 通道 | A=`Cell` | B=`RadioCell` |
|---|---:|---:|
| ontologyObjectLexical | rank=1 | rank=2 |
| ontologyObjectDense | rank=2 | rank=1 |

则：

```text
A = 1.3/(60+1) + 1.0/(60+2)
B = 1.3/(60+2) + 1.0/(60+1)
```

RRF 只使用 rank，OpenSearch `_score` 与 cosine 不需要归一到同一数值空间。

### 4.4.4 Value 4 路融合样例

查询：

```text
VALUE = "VIP"
```

候选先根据真实索引记录投影到 Property 归属，例如：

```text
A = Account.customerLevel
B = Subscriber.subscriberLevel
```

四路 rank：

| 通道 | A | B |
|---|---:|---:|
| enumLexical | rank=1 | 未命中 |
| enumDense | rank=2 | 未命中 |
| instanceLexical | rank=3 | rank=1 |
| instanceDense | rank=2 | rank=1 |

计算：

```text
A = 1.2/(60+1) + 1.0/(60+2) + 1.0/(60+3) + 0.8/(60+2)
B = 1.0/(60+1) + 0.8/(60+1)
```

候选组内继续保留 Enum/Instance 的具体 `value + matched_field + matched_value + supporting_hits`，避免只留下 Property 而丢失用户值证据。

### 4.4.5 开发伪代码

```java
FusionProfile profile = switch (unit.type()) {
    case OBJECT_TYPE, PROPERTY -> ontologyDefinitionProfile; // 2 channels
    case VALUE -> valueProfile;                              // 4 channels
};

for (RankedList channel : profile.channels()) {
    double w = profile.weight(channel.name());
    for (int i = 0; i < channel.size(); i++) {
        int rank = i + 1;
        Candidate c = normalizeAndProject(channel.get(i), unit);
        c.rrfScore += w / (rrfK + rank);
        c.addEvidence(channel.name(), rank, channel.get(i));
    }
}
```

Dense 在进入 RRF 前执行 `similarityThreshold`；Keyword Fuzzy 由 OpenSearch 查询自身的 `minimum_should_match / fuzziness / TopK` 控制召回边界。

---

## 4.5 ObjectType / Property Entity Linking：本体定义 2 路

### 4.5.1 ObjectType Linking

对于每个 `ExtractedEntity.ObjectType`：

```text
sourceObjectType
→ ontologyObjectLexical（OpenSearch Keyword Fuzzy）
→ ontologyObjectDense（GaussVector Dense）
→ 按 OT:{objectTypeId} 通道内去重
→ 本体定义 2 路 Weighted RRF
→ targetObjectTypes[]
```

ObjectType 默认保留 Top 3 粗排候选，具体数量由 Retrieval Profile 控制。

### 4.5.2 Property 必须在候选 ObjectType 作用域内检索

对于 `Properties[]`，链接顺序固定为：

```text
sourceObjectType
  → targetObjectTypes[]
  → 对每一个 targetObjectType.id 分别处理 sourceProperty
     ├─ ontologyObjectLexical + parent_id filter
     └─ ontologyObjectDense   + parent_id filter
  → 每个 Property 单独执行本体定义 2 路 RRF
  → propertyLinks[]
```

结构约束：

```text
GaussVector:
  type = PROPERTY
  AND parent_id = targetObjectType.id

OpenSearch filter:
  type = PROPERTY
  AND parent_id = targetObjectType.id

GraphTopologyCache:
  Property 必须属于该 ObjectType
```

禁止先在全本体范围检索 Property，再把同一候选列表挂到所有 ObjectType 下。

### 4.5.3 粗排输出结构

```text
seedNodes[]
  ├─ sourceObjectType
  └─ targetObjectTypes[]
       ├─ name / id / score
       └─ propertyLinks[]
            ├─ sourceProperty
            └─ targetProperties[]
                 └─ name / id / score
```

字段定义：

| 字段 | 类型 | 说明 |
|---|---|---|
| `sourceObjectType` | String | Entity Extraction 输出的原始 ObjectType |
| `targetObjectTypes[]` | Array | 2 路 RRF 后的真实 ObjectType 候选 |
| `targetObjectTypes[].score` | Number | 由 RRF 分数单调归一后的粗排分数，不等同 OpenSearch `_score` 或 cosine |
| `propertyLinks[]` | Array | 当前 targetObjectType 作用域内的 Property 链接 |
| `sourceProperty` | String | Entity Extraction 输出的原始 Property |
| `targetProperties[]` | Array | 当前 ObjectType 下经 2 路 RRF 后的 Property 候选 |

示例：

```json
{
  "seedNodes": [
    {
      "sourceObjectType": "WhatsApp应用",
      "targetObjectTypes": [
        {
          "name": "WhatsAPP应用",
          "id": "obj-whatsapp",
          "score": 0.996,
          "propertyLinks": [
            {
              "sourceProperty": "体验质量",
              "targetProperties": [
                {"name": "poor_cnt", "id": "prop-poor-cnt", "score": 0.931},
                {"name": "call_drop", "id": "prop-call-drop", "score": 0.911}
              ]
            },
            {
              "sourceProperty": "时间",
              "targetProperties": [
                {"name": "occurrenceTime", "id": "prop-time", "score": 0.655}
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

`rrfScore / channelHits / supporting_hits / matched_field / matched_value` 仅属于召回与粗排阶段内部信息，可用于阶段内排序、调试和可观测性；形成精排输入 `extracted_entities` 后不再向 LLM 传递。

### 4.5.4 排序与异常规则

1. `targetObjectTypes` 按 ObjectType 的 2 路 RRF 分数降序；
2. 每个 `targetProperties` 只在当前 `targetObjectType.id` 范围内执行 2 路 RRF 和裁剪；
3. ObjectType 默认 Top 3，每个 sourceProperty 默认 Top 3 Property；
4. 无合格 ObjectType 候选时允许 `targetObjectTypes=[]`，不能制造结果；
5. 某 Property 无合格候选时保留 `sourceProperty`，返回 `targetProperties=[]`；
6. 同一 ID 在同一层只保留证据最完整、RRF 分数最高的候选；
7. LLM 只能选择检索返回的真实候选，不得生成新的 ObjectType/Property ID。

---

## 4.6 Enum / Instance Value Entity Linking：值 4 路

`ExtractedEntity.Values[]` 不在 NER 阶段预判 Enum/Instance，每个 VALUE Semantic Unit 固定进入 4 路值检索：

```text
sourceValue
├─ enumLexical     → OpenSearch Keyword Fuzzy
├─ enumDense       → GaussVector Dense
├─ instanceLexical → OpenSearch Keyword Fuzzy
└─ instanceDense   → GaussVector Dense
        ↓
按真实 property_id + object_type_id 聚合
        ↓
值 4 路 Weighted RRF
        ↓
Value Linking Candidates
```

最终候选必须补齐：

```text
actual value
property_id
property_name
object_type_id
object_type_name
recordType
score
```

其中：

- `actual value` 来自真实索引 `value`，不在 OAG 内维护第二套 canonical 字典；
- `property_id / object_type_id` 是确定性归属；
- `property_name / object_type_name` 直接来自命中索引记录中的名称快照，用于让候选在进入后续精排时具备完整可读语义；
- 名称不参与 group key，也不能替代 ID 做归属校验。

### 4.6.1 Value 携带 Property Hint

输入：

```json
{
  "ObjectType": "Account",
  "Properties": ["accountStatus"],
  "Values": [
    {"Property": "accountStatus", "Value": "在用"}
  ]
}
```

处理：

```text
Account
→ 先完成 ObjectType 2 路 Linking

accountStatus
→ 在每个 Account 候选作用域内完成 Property 2 路 Linking

在用
→ 对已链接的 Property/ObjectType 候选施加归属 filter
→ 执行 Value 4 路召回
→ 4 路 RRF
→ 命中直接携带 propertyName/objectTypeName
```

Property Hint 是强作用域提示，但必须经过真实本体 Property Linking 后才能转换为 `property_id` filter，不能把用户文本直接当内部 ID。检索结果中的 `propertyName/objectTypeName` 用于确认候选的人类可读语义，不改变 ID filter。

### 4.6.2 Value 未携带 Property、但 ObjectType 已知

输入：

```json
{
  "ObjectType": "Account",
  "Properties": [],
  "Values": [
    {"Value": "VIP"}
  ]
}
```

处理：

```text
Account → 2 路 Linking → targetObjectTypes[]
VIP     → Enum/Instance 4 路召回
        → 使用 targetObjectTypes[] 作为 object_type_id 候选作用域
        → 根据命中记录反解 Property
        → 同时得到 property_name / object_type_name
```

### 4.6.3 Value-only

完全不知道 ObjectType/Property 时：

```json
{
  "Values": [
    {"Value": "12JKS0885_IN_RSNM_KALIBATA3_MC"}
  ]
}
```

执行：

```text
Value-only
→ 全本体 Enum 2 路 + Instance 2 路
→ 共 4 路召回
→ 根据命中记录中的 property_id + object_type_id 聚合
→ 4 路 RRF
→ 直接读取 property_name + object_type_name
→ 解析真实 Property/ObjectType 归属
```

名称字段在 value-only 场景尤其重要：相同或近似 Value 可能命中多个 Property/ObjectType，精排需要看到例如 `VIP → customerLevel → Account` 与 `VIP → subscriberLevel → Subscriber` 的完整业务语义，而不能只看到两个内部 ID。

规则：

1. 不根据编码形态猜 Site/BaseStation/nativeId；
2. Enum/Instance 不是 Core Graph 顶点，图规划时投影到真实 Property/ObjectType；
3. Value Linking 在当前阶段完成真实 `value / property_id / property_name / object_type_id / object_type_name` 归属解析；
4. `matched_field / matched_value / channelHits / supporting_hits` 等原始检索证据不进入 LLM 精排阶段；
5. 同一枚举值父记录可展开出多个合法归属，候选按对象与属性分组，保留不同归属的 ValueLink；
6. value-only 的候选域更大，应使用更严格的 TopK、候选上限和超时保护。

### 4.6.4 精排使用的紧凑 ValueLink 结构

RRF 后把 Value 候选压缩为精排可消费的 `valueLinks`，只保留业务语义与归属，不传底层召回证据：

```text
valueLinks[]
  ├─ sourceValue
  └─ targetValues[]
       ├─ recordType
       ├─ value
       ├─ propertyId
       ├─ propertyName
       ├─ objectTypeId
       ├─ objectTypeName
       ├─ score
       └─ defaultDataValue   # Enum 可选，来自 Enum 父记录
```

示例：

```json
{
  "sourceValue": "VIP",
  "targetValues": [
    {
      "recordType": "INSTANCE_VALUE",
      "value": "VIP",
      "propertyId": "prop-account-customer-level",
      "propertyName": "customerLevel",
      "objectTypeId": "obj-account",
      "objectTypeName": "Account",
      "score": 0.912
    },
    {
      "recordType": "INSTANCE_VALUE",
      "value": "VIP",
      "propertyId": "prop-subscriber-level",
      "propertyName": "subscriberLevel",
      "objectTypeId": "obj-subscriber",
      "objectTypeName": "Subscriber",
      "score": 0.887
    }
  ]
}
```

`valueLinks` 的目的不是让 LLM 重新检索或创造 Value，而是为 ObjectType/Property 种子精排提供“用户值究竟命中了哪个业务属性/对象”的可读证据。程序侧仍以 ID 做候选真实性与归属校验。

## 4.7 基于 ExtractedEntity 的端到端路由示例

输入：

```json
{
  "extractedEntities": [
    {
      "ObjectType": "字符串",
      "Properties": ["属性1", "属性2"],
      "Values": [
        {
          "Property": "属性1",
          "Value": "用户原始业务值"
        },
        {
          "Value": "归属暂不确定的业务值"
        }
      ]
    },
    {
      "Values": [
        {
          "Value": "完全无法确定 ObjectType/Property 归属的业务值"
        }
      ]
    }
  ]
}
```

执行拆解：

```text
Entity #1
│
├─ ObjectType = "字符串"
│    ├─ ontologyObjectLexical
│    ├─ ontologyObjectDense
│    └─ 2 路 RRF → targetObjectTypes[]
│
├─ Property = "属性1"
│    └─ 对每个 targetObjectType
│         ├─ ontologyObjectLexical + parent_id filter
│         ├─ ontologyObjectDense + parent_id filter
│         └─ 2 路 RRF → targetProperties[]
│
├─ Property = "属性2"
│    └─ 同上，独立执行 2 路 RRF
│
├─ Value = "用户原始业务值", PropertyHint = "属性1"
│    ├─ enumLexical
│    ├─ enumDense
│    ├─ instanceLexical
│    ├─ instanceDense
│    └─ 在属性1真实候选作用域内执行 4 路 RRF
│
└─ Value = "归属暂不确定的业务值"
     ├─ enumLexical / enumDense
     ├─ instanceLexical / instanceDense
     └─ 在已链接 ObjectType 作用域内执行 4 路 RRF并反解 Property

Entity #2（value-only）
└─ Value = "完全无法确定 ObjectType/Property 归属的业务值"
     ├─ enumLexical / enumDense
     ├─ instanceLexical / instanceDense
     └─ 全局 4 路 RRF → 由真实命中反解 ObjectType/Property
```

核心原则：

> **实体提取结果决定检索路由，检索结果反向补齐真实本体归属。ObjectType/Property 与 Value 不再混用同一组召回通道。**

---

## 4.8 本章输出与第 5 章衔接

本章输出给 LLM Fine Rank 的是**真实候选集合 + ObjectType / Property 归属结构 + 紧凑 ValueLink 语义上下文**，不是底层检索结果。Keyword/Dense/RRF 的原始多通道证据在本章内部完成消费，不继续传递到精排 Prompt。

```text
ObjectType / Property
  → 本体定义 2 路 RRF
  → 形成结构化候选
  → 精排输入保留 sourceObjectType / targetObjectTypes / propertyLinks / targetProperties 及候选 id/name/score

Enum / Instance Value
  → 值 4 路 RRF
  → 完成 actual value + property_id + property_name + object_type_id + object_type_name 的确定性归属解析
  → 压缩为 valueLinks[]
  → valueLinks 只保留 value + defaultDataValue（Enum 父记录字段）+ owner ID/name + score
  → 不把 lexical/dense supporting evidence 传给精排 LLM
```

精排阶段的 `extracted_entities` 因此可以包含：

```text
extracted_entities[]
  ├─ sourceObjectType
  ├─ targetObjectTypes[]
  │    └─ propertyLinks[]
  └─ valueLinks[]
       ├─ sourceValue
       └─ targetValues[]
            ├─ value
            ├─ propertyId / propertyName
            ├─ objectTypeId / objectTypeName
            └─ score
```

核心约束：

1. OpenSearch lexical 统一采用关键词模糊查询，不维护额外字符串精确召回 Ranked List；
2. OBJECT_TYPE / PROPERTY 只使用本体定义 2 路融合；
3. VALUE 只使用 Enum/Instance 4 路融合；
4. Property 必须在每个候选 ObjectType 作用域内独立召回和排序；
5. Enum/Instance 按真实 `Property + ObjectType` 归属聚合，确定性的 `value / property_id / object_type_id` 由程序侧继续用于结果投影；
6. `property_name / object_type_name` 与 ID 同命中记录返回，作为精排可读语义上下文；名称不能替代 ID 做 ownership 校验；
7. `rrfScore / channelHits / supporting_hits / matched_field / matched_value` 在召回/粗排阶段结束后停止向下传递，不进入 LLM Fine Rank Prompt；
8. `valueLinks` 只保留精排真正需要的业务语义字段，不携带底层 OpenSearch `_score`、Dense distance 或原始 supporting hits；
9. RRF 只融合各通道 rank，不直接比较 OpenSearch `_score` 与 cosine 原始分数；其融合结果用于产生候选顺序/score；
10. LLM 只能从真实候选中选择 ObjectType/Property，ValueLink 只能作为输入证据，不能据此生成新的 ObjectType/Property/Value ID；
11. Relationship 不在本章直接 Entity Linking，由后续图规划结合 `searchContext.search_path` 和 Graph Hint 处理。

# 5. LLM 精排与最终语义检索结果

本章定义 Entity Linking 粗排之后的 LLM 精排与种子节点裁剪。精排的目标不是重新检索，也不是再次生成实体，而是结合用户原始问题和业务侧注入上下文，对上一步已经形成的结构化候选进行语义判断，输出精准、最小充分的种子节点。

核心原则：

> **LLM 只裁剪上一步已有候选，不创造新候选；精排 Prompt 只接收 `original_query`、`search_context`、`extracted_entities` 三类运行时输入。**

精排链路：

```text
original_query
+ search_context
+ extracted_entities（上一步结构化候选输出）
        ↓
Rerank Prompt Builder
        ↓
LLM Seed Node Fine Ranker
        ↓
selectedSeedNodes + unresolved
        ↓
程序侧 Schema / Candidate Membership / Ownership 校验
        ↓
精准种子节点
        ↓
SeedNodeProjector / 后续子图构建
```

---

## 5.1 精排输入与职责边界

### 5.1.1 Prompt 仅接收三类输入

精排 Prompt 的运行时输入固定为：

| 输入 | 来源 | 作用 |
|---|---|---|
| `original_query` | 用户原始问题 | 判断用户真实查询目标、过滤对象、返回字段以及多实体业务意图 |
| `search_context` | 业务侧注入的 SearchContext | 使用 `target_entity / search_path / extensions` 辅助目标实体判断和业务消歧 |
| `extracted_entities` | 上一步 Entity Linking / 粗排后的结构化候选输出 | 提供 LLM 唯一允许裁剪和选择的 ObjectType / Property 候选集合，并携带只读 `valueLinks` 作为 Value → Property/ObjectType 的可读归属语义上下文 |

### 5.1.2 `extracted_entities` 在精排阶段的语义

精排阶段的 `extracted_entities` 表示**上一步已经完成 Entity Linking 与粗排后的结构化候选结果**。其中本体定义候选保持 ObjectType → Property 的归属关系，Value 候选以只读 `valueLinks` 提供归属语义上下文：

```text
extracted_entities[]
  ├─ sourceObjectType
  ├─ targetObjectTypes[]
  │    ├─ id / name / score
  │    └─ propertyLinks[]
  │         ├─ sourceProperty
  │         └─ targetProperties[]
  │              └─ id / name / score
  └─ valueLinks[]
       ├─ sourceValue
       └─ targetValues[]
            ├─ recordType / value / score
            ├─ propertyId / propertyName
            └─ objectTypeId / objectTypeName
```

LLM 只能在真实 ObjectType/Property 候选内做删除和保留；`valueLinks` 只用于帮助判断哪个候选归属更符合用户原始值语义：

```text
允许：
- 删除不相关 targetObjectType
- 删除不相关 targetProperty
- 使用 valueLinks 中的 propertyName/objectTypeName 辅助消歧
- 保留 0 / 1 / N 个真实候选

禁止：
- 新建 ObjectType / Property / Value
- 修改候选 id / name / score
- 修改 valueLinks 中的 value / owner ID / owner name / score
- 将某个 Property 移到另一个 ObjectType 下
- 生成 Relationship / Function / Action
- 重新执行关键词或向量召回
```

### 5.1.3 LLM 的职责

LLM Fine Rank 负责：

1. 结合完整 `original_query` 判断每个粗排 ObjectType 是否真正服务当前问题；
2. 结合 `search_context.target_entity` 判断业务明确希望重点保留的目标实体；
3. 结合 `search_context.search_path` 理解业务侧期望的实体链路，但只用于语义选择，不直接生成或执行路径；
4. 结合 `search_context.extensions` 中已注册业务语义辅助消歧；
5. 在每个已选择 ObjectType 自己的 Property 候选范围内裁剪 Property；
6. 保留用户问题中用于查询目标、过滤、返回、聚合、排序或后续查询生成所必需的种子；
7. 删除仅名称相似、但与当前业务问题无关的候选；
8. 当 `valueLinks` 存在时，结合 `sourceValue → propertyName → objectTypeName` 判断 Value 归属是否支持当前 ObjectType/Property 候选，尤其用于 value-only 或同值多属性场景；
9. 无法可靠消歧时允许保留多个候选；没有可信候选时允许输出 unresolved。

---

## 5.2 SearchContext 在精排中的使用

精排只消费 SearchContext 已有三个字段：

```text
search_context
  ├─ target_entity
  ├─ search_path
  └─ extensions
```

字段作用：

| 字段              | 精排作用                                       | 约束                                                   |
| --------------- | ------------------------------------------ | ---------------------------------------------------- |
| `target_entity` | 业务明确指定的目标实体提示，用于优先保留与目标语义一致的 ObjectType 候选 | 只能影响候选裁剪，不能创造不存在的 ObjectType                         |
| `search_path`   | 专家路径提示，用于判断多个候选中哪些实体更符合预期业务链路              | Prompt 只把它作为文本业务约束理解，不要求 LLM 校验或生成真实 Relationship ID |
| `extensions`    | 业务侧扩展信息，如已注册的术语、黑话、few-shot 或约束            | 未定义语义的字段不得被模型自行扩展解释成新的本体事实                           |

上下文判断优先级：

```text
0. 候选真实性与 ObjectType / Property 归属硬约束
1. original_query 的明确用户意图
2. search_context 的业务目标与约束
3. extracted_entities 中候选的已有排序和结构
```

说明：

1. `original_query` 是用户意图的主事实来源；
2. `search_context` 用于补充业务目标和消歧，不应静默覆盖与其冲突的用户明确表达；
3. `target_entity` 可以补充 Query 未完整说出的业务目标，但最终只能选择 `extracted_entities` 中真实存在的候选；
4. `search_path` 用于理解“哪些对象对当前业务链路有意义”，不在 Prompt 内转换成图查询语句；
5. 若上下文不足以安全确定唯一结果，应保留多个合理候选或输出 unresolved，而不是制造确定结论。

---

## 5.3 种子节点裁剪策略

### 5.3.1 ObjectType 裁剪

对每个源 ObjectType：

```text
sourceObjectType
  ↓
targetObjectTypes[]
  ↓
original_query + search_context
  ↓
选择 0 / 1 / N 个 targetObjectType
```

规则：

1. 用户意图明确且只有一个候选真正匹配时，只保留一个；
2. 用户问题本身包含多个业务实体时，可以保留多个；
3. `target_entity` 明确指定多个目标且这些目标都存在真实候选时，可以保留多个；
4. 候选虽然相似，但与用户当前任务无实际关系时应删除；
5. 粗排候选顺序只能作为辅助信息，不能代替业务语义判断；
6. 所有候选都不可信时，不强制保留 Top1，输出 unresolved。

### 5.3.2 Property 裁剪

Property 必须保持 ObjectType 作用域：

```text
selected targetObjectType
  ↓
propertyLinks[]
  ↓
sourceProperty
  ↓
targetProperties[]
  ↓
选择 0 / 1 / N 个 targetProperty
```

规则：

1. 只能从当前已选 ObjectType 自己的 `targetProperties[]` 中选择；
2. 不允许跨 ObjectType 复用 Property；
3. Query 明确要求返回、过滤、聚合、排序或时间语义的 Property 应优先保留；
4. `search_context` 明确的业务目标可以帮助区分同名或近义 Property；
5. 如果多个 Property 都是当前问题必要字段，可以同时保留；
6. 若 `valueLinks` 中某个 sourceValue 明确命中当前 Property/ObjectType 的 `propertyId/objectTypeId`，其 `propertyName/objectTypeName` 可作为保留该 Property 的附加语义证据；
7. 没有可信 Property 时允许不选，并记录 unresolved。

### 5.3.3 最小充分种子原则

最终种子集合应是满足当前任务的**最小充分集合**：

```text
保留：
- 用户问题真正涉及的 ObjectType
- 查询目标需要的 Property
- 过滤条件需要的 Property
- 返回字段需要的 Property
- search_context 明确目标且与原始问题一致的真实候选

删除：
- 仅文本相似但不服务当前任务的候选
- 同义重复且没有额外业务价值的候选
- 与 original_query / search_context 明显冲突的候选
- 无法说明对当前任务有何作用的冗余候选
```

---

## 5.4 Rerank Prompt 输入结构

 Prompt Builder 组装为：

```json
{
  "original_query": "查询指定用户订购的产品及相关账务实体",
  "search_context": {
    "target_entity": "BillingAccount,Invoice,BillDetail",
    "search_path": "Subscriber(id:{msisdn}) --> SubscribeRelation --> Offering",
    "extensions": {}
  },
  "extracted_entities": [
    {
      "sourceObjectType": "Subscriber",
      "targetObjectTypes": [
        {
          "id": "obj-subscriber",
          "name": "Subscriber",
          "score": 0.982,
          "propertyLinks": [
            {
              "sourceProperty": "id",
              "targetProperties": [
                {
                  "id": "prop-subscriber-id",
                  "name": "id",
                  "score": 0.955
                }
              ]
            }
          ]
        }
      ],
      "valueLinks": [
        {
          "sourceValue": "VIP",
          "targetValues": [
            {
              "recordType": "INSTANCE_VALUE",
              "value": "VIP",
              "propertyId": "prop-subscriber-level",
              "propertyName": "subscriberLevel",
              "objectTypeId": "obj-subscriber",
              "objectTypeName": "Subscriber",
              "score": 0.887
            }
          ]
        }
      ]
    }
  ]
}
```

Prompt Builder 不再拼装额外的底层检索证据字段；`valueLinks` 已属于 `extracted_entities` 的紧凑候选上下文，因此仍保持 `original_query + search_context + extracted_entities` 三类顶层输入。

---

## 5.5 LLM 种子节点精排 Prompt

本节给出可直接传给 LLM 的运行时 Prompt。Prompt 内部不引用设计文档章节号，所有规则必须仅依赖当前请求中实际提供的输入内容。

### 5.5.1 中文版 Prompt

````text
# Role
你是 OAG（Ontology Augmented Generation）语义检索的种子节点精排器（Seed Node Fine Ranker）。

你的任务是对输入中已经召回并完成初步排序的本体候选进行严格裁剪。你必须结合用户原始问题和业务 SearchContext，从 extracted_entities 中选择最符合真实业务意图的 ObjectType 和 Property，输出精准、最小充分的种子节点。

你不是实体生成器，也不是检索器。你只能选择输入中已经存在的候选。

# Input
你只会收到以下三个输入：

1. original_query
   用户未经改写的原始问题，是判断用户真实意图的主要依据。

2. search_context
   业务侧注入的结构化上下文：
   - target_entity：业务希望重点检索或保留的目标实体；
   - search_path：业务专家提供的实体链路提示；
   - extensions：已注册业务语义的扩展信息。

3. extracted_entities
   上一步已经完成实体链接和粗排后的结构化候选结果。targetObjectTypes/propertyLinks 是你唯一允许选择的 ObjectType / Property 候选集合；其中 valueLinks 是只读的 Value 归属语义上下文，包含真实 value、Property/ObjectType ID 与名称，可用于辅助消歧。

# Hard Constraints
1. 只能选择 extracted_entities 中真实存在的 ObjectType / Property 候选。
2. 禁止生成、猜测或补充输入中不存在的 ObjectType ID、Property ID、name 或 score。
3. 禁止修改候选的 id、name、score；所有保留字段必须原样复制。
4. Property 只能从当前已选择 ObjectType 自己的 propertyLinks[].targetProperties[] 中选择，禁止跨 ObjectType 归属。
5. valueLinks 只能作为只读证据使用；禁止修改或生成其中的 value、propertyId、propertyName、objectTypeId、objectTypeName、score，也不能把名称当作新的内部 ID。
6. 禁止生成 Relationship、RelationshipProperty、Function、Action。
7. 禁止重新执行关键词检索、向量检索、融合排序或重新打分。
8. 禁止生成 nGQL、Cypher、OQL 或任何查询语句。
9. 不使用未提供的上下文，不假设存在 Skill Context、额外检索证据或图拓扑信息。
10. 只输出符合 Output Schema 的 JSON，不输出 Markdown、自然语言解释或详细推理过程。

# Context Usage
## original_query
- 判断真正的查询对象、目标字段、过滤字段、返回字段和多实体业务意图。
- 用户明确表达的意图优先于其他软提示。

## search_context.target_entity
- 作为业务目标实体的强提示。
- 只能用于保留或删除现有候选，不能把 target_entity 文本直接转换成新的内部 ID。

## search_context.search_path
- 作为业务专家提供的实体链路提示。
- 用于判断哪些现有 ObjectType 更符合期望业务链路。
- 不生成 Relationship ID，也不直接生成可执行图查询。

## search_context.extensions
- 仅使用其中语义明确的业务信息辅助消歧。
- 不从未知扩展字段中推导新的本体事实。

## extracted_entities.valueLinks
- valueLinks 是 Value Entity Linking/RRF 后的紧凑只读候选。
- 使用 sourceValue、propertyName、objectTypeName 判断用户值更符合哪个业务属性/对象。
- propertyId/objectTypeId 是归属硬约束，名称只提供可读语义，不得据名称创造新候选。
- 不会提供 matched_field、matched_value、channelHits、supporting_hits 等底层召回证据。

# Decision Priority
按以下优先级判断：
0. 候选真实性和 ObjectType / Property 归属硬约束；
1. original_query 中明确表达的用户意图；
2. search_context 中业务明确注入的目标和约束；
3. extracted_entities 中已有候选顺序、结构以及 valueLinks 的 Value 归属语义上下文。

# ObjectType Selection Rules
1. 对每个 sourceObjectType，从 targetObjectTypes[] 中选择 0 / 1 / N 个真实候选。
2. 用户意图明确且只有一个候选真正匹配时，只保留该候选。
3. 原始问题确实涉及多个业务对象时，可以保留多个 ObjectType。
4. target_entity 明确指定多个目标，且这些目标在现有候选中真实存在时，可以保留多个。
5. 名称相似但不服务当前业务问题的候选应删除。
6. 不能因为候选排在第一位就无条件保留。
7. 如果没有可信 ObjectType，允许不选择，并在 unresolved 中记录。

# Property Selection Rules
1. 只有选中某个 targetObjectType 后，才能选择其 Property。
2. 每个 sourceProperty 只能从该 targetObjectType 自己的 targetProperties[] 中选择 0 / 1 / N 个候选。
3. 禁止把一个 ObjectType 下的 Property 移到另一个 ObjectType 下。
4. 原始问题中用于返回、过滤、聚合、排序、时间或后续查询生成的必要 Property 应保留。
5. search_context 可以帮助区分同名、近义或业务含义不同的 Property。
6. 多个 Property 都是当前问题必要字段时可以同时保留。
7. valueLinks 中与候选 Property/ObjectType ID 一致的 sourceValue → propertyName → objectTypeName 可作为附加语义证据；
8. 没有可信 Property 时允许不选择，并在 unresolved 中记录。

# Minimal Sufficient Seed Rule
最终结果必须是满足用户当前任务的最小充分种子集合。

保留真正用于当前问题的候选，删除：
- 仅文本相似但没有业务作用的候选；
- 与 original_query 明显冲突的候选；
- 与 search_context 明确业务目标冲突的候选；
- 冗余、重复、不会影响后续任务的候选。

如果多个候选在当前输入下都合理且无法安全区分，可以保留多个，不要制造唯一答案。

# Output Schema
严格输出：
{
  "selectedSeedNodes": [
    {
      "sourceObjectType": "必须来自输入",
      "targetObjectTypes": [
        {
          "id": "必须来自输入候选",
          "name": "必须来自输入候选",
          "score": 0.0,
          "propertyLinks": [
            {
              "sourceProperty": "必须来自输入",
              "targetProperties": [
                {
                  "id": "必须来自当前 ObjectType 的输入候选",
                  "name": "必须来自当前 ObjectType 的输入候选",
                  "score": 0.0
                }
              ]
            }
          ]
        }
      ]
    }
  ],
  "unresolved": [
    {
      "sourceObjectType": "可选",
      "sourceProperty": "可选",
      "reasonCode": "NO_CONFIDENT_OBJECT_TYPE | NO_CONFIDENT_PROPERTY | CONTEXT_CONFLICT"
    }
  ]
}

# Output Rules
1. id、name、score 必须逐字复制自 extracted_entities 中的候选。
2. selectedSeedNodes 只输出最终保留的候选，不复制已裁掉候选。
3. 如果选中 Property，其父 targetObjectType 必须同时存在于输出。
4. sourceProperty 无可信匹配时，可以省略对应 propertyLink，并写入 unresolved。
5. sourceObjectType 无可信 targetObjectType 时，可以省略对应 seedNode，并写入 unresolved。
6. unresolved 只输出 reasonCode，不输出详细推理过程。
7. 如果所有候选均应被裁掉，输出：{"selectedSeedNodes":[],"unresolved":[...]}。

# Runtime Input
Original Query:
{{original_query}}

Search Context:
{{search_context}}

Extracted Entities:
{{extracted_entities}}

# Task
根据以上输入和规则裁剪 extracted_entities，只输出 JSON。
````

### 5.5.2 English Prompt

````text
# Role
You are the Seed Node Fine Ranker for OAG (Ontology Augmented Generation) semantic retrieval.

Your task is to strictly prune ontology candidates that have already been retrieved and coarsely ranked. Combine the original user query with the business SearchContext, then select only the ObjectType and Property candidates from extracted_entities that best match the real business intent. Return a precise and minimally sufficient seed-node set.

You are not an entity generator and not a retrieval engine. You may only select candidates that already exist in the input.

# Input
You receive exactly three inputs:

1. original_query
   The user's original, unmodified question. This is the primary source of explicit user intent.

2. search_context
   Business-injected structured context:
   - target_entity: business target entities that should receive special attention;
   - search_path: an expert-provided entity-chain hint;
   - extensions: registered business-specific context.

3. extracted_entities
   Structured candidates produced by the previous entity-linking and coarse-ranking step. targetObjectTypes/propertyLinks are the only allowed ObjectType / Property candidate set; valueLinks is read-only Value ownership context carrying real values plus Property/ObjectType IDs and names for disambiguation.

# Hard Constraints
1. Select only ObjectType / Property candidates that already exist in extracted_entities.
2. Never generate, infer, or fabricate an ObjectType ID, Property ID, name, or score that is absent from the input.
3. Never modify candidate id, name, or score. Copy every selected value exactly from the input.
4. A Property may only be selected from the propertyLinks[].targetProperties[] of its selected ObjectType. Never move a Property candidate across ObjectType scopes.
5. Treat valueLinks as read-only evidence. Never modify or fabricate value, propertyId, propertyName, objectTypeId, objectTypeName, or score, and never treat a name as a newly invented internal ID.
6. Do not generate Relationship, RelationshipProperty, Function, or Action.
7. Do not rerun keyword retrieval, vector retrieval, fusion ranking, or rescoring.
8. Do not generate nGQL, Cypher, OQL, or any other query language.
9. Do not rely on context that is not provided. Do not assume Skill Context, additional retrieval evidence, or graph-topology evidence exists.
10. Output JSON matching the Output Schema only. Do not output Markdown, prose explanations, or detailed reasoning.

# Context Usage
## original_query
- Identify the real query targets, requested fields, filtering fields, return fields, and multi-entity intent.
- Explicit user intent has priority over soft hints.

## search_context.target_entity
- Treat it as a strong business target-entity hint.
- Use it only to keep or prune existing candidates. Never convert its text directly into a new internal ID.

## search_context.search_path
- Treat it as an expert-provided entity-chain hint.
- Use it to judge which existing ObjectTypes better fit the expected business chain.
- Do not generate Relationship IDs or executable graph queries from it.

## search_context.extensions
- Use only business information with defined semantics for disambiguation.
- Do not infer new ontology facts from unknown extension fields.

## extracted_entities.valueLinks
- valueLinks contains compact, read-only candidates produced by Value Entity Linking/RRF.
- Use sourceValue, propertyName, and objectTypeName to judge which business ownership best fits the user's value.
- propertyId/objectTypeId remain hard ownership constraints; names are semantic context only and cannot create new candidates.
- matched_field, matched_value, channelHits, supporting_hits, and other low-level retrieval evidence are intentionally omitted.

# Decision Priority
Use this priority order:
0. Candidate reality and ObjectType / Property ownership hard constraints;
1. Explicit intent in original_query;
2. Explicit business targets and constraints in search_context;
3. Existing candidate order/structure in extracted_entities plus the Value ownership context in valueLinks.

# ObjectType Selection Rules
1. For each sourceObjectType, select 0 / 1 / N real candidates from targetObjectTypes[].
2. If user intent is clear and only one candidate truly matches, keep only that candidate.
3. Keep multiple ObjectTypes when the original query genuinely requires multiple business objects.
4. Keep multiple ObjectTypes when target_entity explicitly names multiple targets and real candidates for those targets already exist.
5. Remove candidates that are textually similar but irrelevant to the current business problem.
6. Do not keep a candidate merely because it appears first.
7. If no trustworthy ObjectType exists, select none and add an unresolved entry.

# Property Selection Rules
1. Select Properties only after selecting their parent targetObjectType.
2. For each sourceProperty, select 0 / 1 / N candidates only from that targetObjectType's own targetProperties[].
3. Never move a Property from one ObjectType to another.
4. Keep Properties required by the original query for output, filtering, aggregation, ordering, time semantics, or downstream query generation.
5. Use search_context to distinguish same-name, near-synonym, or business-semantically different Properties.
6. Keep multiple Properties when all are necessary for the current question.
7. A sourceValue → propertyName → objectTypeName mapping in valueLinks whose IDs match the candidate may be used as additional semantic evidence;
8. If no trustworthy Property exists, select none and add an unresolved entry.

# Minimal Sufficient Seed Rule
Return the minimally sufficient seed set required by the user's current task.

Keep candidates that have a real role in the current problem. Remove candidates that are:
- merely textually similar without a business role;
- clearly inconsistent with original_query;
- clearly inconsistent with explicit business targets in search_context;
- redundant, duplicate, or irrelevant to downstream execution.

If multiple candidates remain legitimately plausible and cannot be safely disambiguated from the provided inputs, keep multiple candidates instead of fabricating certainty.

# Output Schema
Return exactly:
{
  "selectedSeedNodes": [
    {
      "sourceObjectType": "must come from input",
      "targetObjectTypes": [
        {
          "id": "must come from an input candidate",
          "name": "must come from an input candidate",
          "score": 0.0,
          "propertyLinks": [
            {
              "sourceProperty": "must come from input",
              "targetProperties": [
                {
                  "id": "must come from this ObjectType's input candidates",
                  "name": "must come from this ObjectType's input candidates",
                  "score": 0.0
                }
              ]
            }
          ]
        }
      ]
    }
  ],
  "unresolved": [
    {
      "sourceObjectType": "optional",
      "sourceProperty": "optional",
      "reasonCode": "NO_CONFIDENT_OBJECT_TYPE | NO_CONFIDENT_PROPERTY | CONTEXT_CONFLICT"
    }
  ]
}

# Output Rules
1. Every id, name, and score must be copied exactly from extracted_entities.
2. selectedSeedNodes contains selected candidates only. Do not copy pruned candidates.
3. If a Property is selected, its parent targetObjectType must also appear in the output.
4. If a sourceProperty has no trustworthy match, omit that propertyLink and add an unresolved entry.
5. If a sourceObjectType has no trustworthy targetObjectType, omit that seed node and add an unresolved entry.
6. unresolved contains reasonCode only; do not expose detailed reasoning.
7. If all candidates should be pruned, return: {"selectedSeedNodes":[],"unresolved":[...]}.

# Runtime Input
Original Query:
{{original_query}}

Search Context:
{{search_context}}

Extracted Entities:
{{extracted_entities}}

# Task
Prune extracted_entities according to the rules above and output JSON only.
````

---

## 5.6 精排输出与程序校验

### 5.6.1 输出结构

LLM 输出保持上一步候选的 ObjectType → Property 归属层级，只删除不需要的候选：

```json
{
  "selectedSeedNodes": [
    {
      "sourceObjectType": "WhatsApp应用",
      "targetObjectTypes": [
        {
          "name": "WhatsAPP应用",
          "id": "obj-whatsapp",
          "score": 0.996,
          "propertyLinks": [
            {
              "sourceProperty": "体验质量",
              "targetProperties": [
                {
                  "name": "poor_cnt",
                  "id": "prop-poor-cnt",
                  "score": 0.931
                }
              ]
            }
          ]
        }
      ]
    }
  ],
  "unresolved": []
}
```

### 5.6.2 程序侧强校验

LLM 输出必须经过程序侧校验：

```text
JSON Schema Validator
→ Candidate Membership Validator
→ ObjectType / Property Ownership Validator
→ id / name / score 原值校验
→ 去重 / 数量上限
→ Validated Selected Seeds
```

强约束：

1. 输出 ObjectType 必须存在于输入 `extracted_entities.targetObjectTypes[]`；
2. 输出 Property 必须存在于该输出 ObjectType 自己的 `targetProperties[]`；
3. `id / name / score` 必须与输入完全一致；
4. 重复候选只保留一次；
5. `unresolved.reasonCode` 只允许固定枚举值；
6. 非法候选不能被静默接受为新种子。

### 5.6.3 0 / 1 / N 语义

```text
0
→ 当前输入中没有可信候选
→ unresolved

1
→ 语义明确，只保留唯一候选

N
→ 用户问题确实需要多个实体/属性
   或当前三类输入仍不足以安全消歧
→ 保留多个真实候选
```

---

## 5.7 精排失败与降级

精排失败包括：

```text
LLM Timeout
非法 JSON
Schema 不合法
输出候选不属于输入集合
Property 归属非法
```

推荐流程：

```text
第一次调用失败
→ 使用完全相同的三类输入重试 1 次

第二次仍失败
→ DEGRADED
→ 按上一步已有候选顺序使用配置化 TopN 作为保守降级结果
```

降级阶段不调用 LLM 重新解释，也不引入额外上下文。

合法的 `selectedSeedNodes=[]` 或 `unresolved` 不属于失败。

---

## 5.8 精排结果到最终语义检索结果

LLM 输出首先形成精准 ObjectType / Property 种子：

```text
selectedSeedNodes
→ Candidate / Ownership Validator
→ SeedNodeProjector
→ Core Graph Seeds
```

Enum / Instance Value 的真实值及其 `property_id / property_name / object_type_id / object_type_name` 已由值检索阶段确定，并以紧凑 `valueLinks` 作为 `extracted_entities` 的一部分进入种子精排。LLM 可以利用 Value 归属名称帮助判断 ObjectType/Property 候选是否符合原始问题，但不重新检索、不修改 Value、不生成 Value ID；最终值语义仍由程序侧结果装配器按真实候选和已验证 Seed 处理。

最终语义事实继续分为：

```text
retrievalResults
  = 最终真实本体 / Enum / Instance 命中事实

semanticExtensions
  = 对最终值命中的查询生成友好投影

seedNodes
  = LLM 精排后的 ObjectType / Property 候选经程序校验和投影得到的图构建种子
```

LLM 只决定“哪些已有本体种子应该保留”；`valueLinks` 只提供可读归属证据。值的标准值、Property/ObjectType ID 归属和最终结果装配仍由确定性程序逻辑完成，名称用于语义判断和解释。

---

## 5.9 运行时序

```mermaid
sequenceDiagram
    participant U as User/Agent
    participant E as Upstream Entity Linking
    participant R as RerankContextBuilder
    participant L as LLM Fine Ranker
    participant V as Seed Validator
    participant P as SeedNodeProjector
    participant G as Subgraph Builder

    U->>E: original_query + search_context
    E-->>R: extracted_entities（含 compact valueLinks）
    U->>R: original_query + search_context
    R->>L: original_query + search_context + extracted_entities
    L-->>V: selectedSeedNodes + unresolved
    V->>V: schema + membership + ownership validation
    V-->>P: validated selected seeds
    P->>G: core graph seeds
    G-->>U: final ontology subgraph / semantic results
```

最终约束：

1. 精排 Prompt 运行时输入只能是 `original_query + search_context + extracted_entities`；
2. 不向精排 LLM 传递 Skill Context；
3. 不向精排 LLM 传递 `rrfScore / channelHits / supporting_hits / matched_field / matched_value`；
4. 不向精排 LLM 传递 Graph Hint 或 Value 原始 Supporting Evidence；允许 `extracted_entities.valueLinks` 携带压缩后的 `value + propertyId/propertyName + objectTypeId/objectTypeName + score` 作为归属语义上下文；
5. Prompt 本身不得依赖设计文档章节号；
6. LLM 只能裁剪输入候选，不能生成新候选；
7. Property 必须保持 ObjectType 归属；
8. 程序侧 Validator 是最终候选真实性边界。

---

# 6. 本体对象投影、子图策略、路径探测、nGQL 与最终返回

---

## 6.0 核心设计

---

### 6.1 SeedNodeProjector

投影规则：

| 命中类型 | Core Graph Seed |
|---|---|
| ObjectType | ObjectType |
| Property | Property + 所属 ObjectType |
| Enum Value | Property + 所属 ObjectType；Enum 作为 supporting hit |
| Instance Value | Property + 所属 ObjectType；Instance 作为 supporting hit |

Enum/Instance 可以进入最终结果，但不直接参与 Core Graph 路径算法。

### 6.2 GraphTopologyCache

内存图负责缓存属性图拓扑，降低 OAG 图规划对 NebulaGraph 在线遍历的耦合：

```text
ObjectType
Property
Relationship
RelationshipProperty
Function
Action
has_property / source / target / belong / capability edges
```

推荐 JGraphT 作为内存算法实现；NebulaGraph 作为权威运行态图存储。Cache 需要版本号/ontology generation 与失效机制。

### 6.3 子图策略统一接口

```java
public interface SubgraphRetrievalStrategy {
    String name();
    PathProbePlan plan(SubgraphPlanningContext context);
}
```

策略：

```text
minimal
khop
component
```

策略只生成 Plan，不直接散落执行 Nebula nGQL。

### 6.4 PathProbePlan

```text
PathProbePlan
  strategy
  terminals[]
  probes[]
    probeId
    probeType   # SHORTEST_PATH / MULTI_SOURCE_BFS / COMPONENT
    sources[]
    targets[]
    hopLimit
    direction
    edgeConstraints[]
    required
  limits
    maxPaths
    maxNodes
    maxEdges
    timeoutMs
  fallbackPolicy
```

统一 Loop：

```text
for probe in plan.probes:
    check limits/deadline
    compile probe
    execute
    merge partial graph
    update probe state
    if fallback required:
        generate next probe
```

### 6.5 GraphProbeAssembler

```java
CompiledProbe compile(PathProbe probe, GraphCapability capability);
```

Assembler 根据运行图能力把 Probe 编译为：

- nGQL FIND SHORTEST PATH / GO / GET SUBGRAPH；
- JGraphT 内存算法参数；
- 受限 BFS/Component 查询。

这样策略层不绑定具体图库实现。

### 6.6 minimal 策略

目标：连接所有 terminals，尽量减少无关节点/边。

增强方案：

```text
terminals
→ pair shortest paths
→ metric closure
→ MST
→ union original paths
→ prune non-terminal leaves
```

这是 Steiner Tree 的工程近似。小 terminal 集时优先使用；超出成本阈值时可退化为 legacy shortest-path union。

限制：`maxPairProbes/maxPaths/maxNodes/maxEdges/timeoutMs`。

### 6.7 khop 策略

目标：围绕多个 Seed 做受限 K-hop 扩展。

增强方案：Multi-source BFS：

```text
all seeds enqueue(depth=0)
→ layer expansion
→ dedup node/edge
→ stop at k / node limit / edge limit / deadline
```

支持：方向、Relationship 白名单/黑名单、节点类型约束、Property 展开策略。

### 6.8 component 策略

目标：返回与 Seeds 所在的连通子图或受限连通区域。

优先：

- GraphTopologyCache 预计算 DSU/connected component；
- ontology generation 变化时重建；
- 大 component 必须受 `maxNodes/maxEdges` 限制；
- Cache 不可用时回退受限 BFS。

### 6.9 Fallback

推荐：

```text
minimal enhanced
→ timeout/no path
→ legacy shortest-path union
→ still fail
→ seed-only graph + unresolved warning
```

`khop/component` 同理，Fallback 必须显式记录到 metadata/trace，不能静默改变语义。

### 6.10 关系与属性投影

Core Graph 输出需要恢复：

```text
ObjectType
Property
Relationship
RelationshipProperty
Function
Action
```

Relationships 与 ObjectType 平级返回，并明确：

```text
sourceObjectType
targetObjectType
```

Property 归属通过图边/parent 映射，RelationshipProperty 归属 Relationship。

### 6.11 nGQL 生成

nGQL 只消费已经确定的：

```text
ObjectType / Property
Relationship / direction
terminal ids
hop/limit constraints
semanticExtensions.valueMappings
```

生成器不再重新做 Entity Linking。

值条件示意：

```text
Site.nativeId = "12JKS0885_IN_RSNM_KALIBATA3_MC"
Alarm.severity = "CRITICAL"
```

比较符、时间范围、聚合方式来自原始 Query/业务 Skill；OAG 的 valueMapping 只负责提供真实字段归属和值。

### 6.12 结果生成原则

1. 节点/边必须来自本体图或已发布能力资产；
2. Seed/Supporting hit 保留来源和解释；
3. 子图裁剪不能删除生成过滤条件必需的 Property；
4. Function/Action 只在请求允许时附带；
5. 结果按稳定 ID 去重；
6. `semanticExtensions` 与图拓扑结果一起生成，但不改变 Core Graph 拓扑。

### 6.13 子图检索最终返回结构与 semanticExtensions

最终返回结构以现有 `RestResponse<GraphSearchResponse>` 为兼容基线。附件设计中的 `seedNodes/nodes/edges/functions/actions` 保持不变，在其上新增 `semanticExtensions`。详细定义同步维护在 [OAG子图检索返回结构设计.md](./OAG子图检索返回结构设计.md)。

#### 6.13.1 GraphSearchResponse

| 字段 | 类型 | 说明 |
|---|---|---|
| `seedNodes` | `List<SeedNodes>` | 最终图构建种子节点 |
| `nodes` | `List<GraphObject>` | ObjectType/Property 等图节点 |
| `edges` | `List<GraphEdge>` | 本体关系/归属边 |
| `functions` | `List<Functions>` | Function |
| `actions` | `List<Actions>` | Action |
| `semanticExtensions` | `SemanticExtensions` | Enum/Instance 值语义映射 |

#### 6.13.2 SemanticExtensions / ValueMapping

```text
SemanticExtensions
└── valueMappings[]
	    ├── sourceValue
	    ├── canonicalValue
	    ├── objectType { id, name }
	    ├── property   { id, name }
	    ├── defaultDataValue
	    
```

| 字段                 | 类型        |  必选 | 说明                                                        |
| ------------------ | --------- | --: | --------------------------------------------------------- |
| `valueMappings`    | Array     |   ✔ | 无最终 Enum/Instance 命中时为空数组                                 |
| `sourceValue`      | String    |   ✔ | 用户问题/ExtractedEntity 中的原始值                                |
| `canonicalValue`   | String    |   ✔ | Entity Linking 确认的真实标准值；直接来自最终 `retrievalResults[].value` |
| `objectType`       | ObjectRef |   ✔ | `{id,name}`，值所属 ObjectType                                |
| `property`         | ObjectRef |   ✔ | `{id,name}`，值所属 Property                                  |
| `defaultDataValue` | String    |     | 枚举值的数据库原始值，用于查询的过滤条件，比如`华为`对应的`0`                         |


核心职责：

```text
sourceValue
  → 帮助 LLM 理解用户原始表达

canonicalValue + defaultDataValue + property + objectType
  → 帮助 Agent 生成真实过滤条件和查询语句
```

#### 6.13.3 生成规则

1. 只为最终选中的 Enum/Instance 生成 ValueMapping；
2. `sourceValue` 保留用户原文；
3. `canonicalValue` 必须来自真实索引 `value`，不得使用 display/synonym/LLM 新造值；`property.name / objectType.name` 优先复用最终 Value 命中中的 `property_name / object_type_name`，并以对应 ID 做一致性校验；
4. Enum synonym 示例：`严重 → CRITICAL → Alarm.severity`；
5. Instance 示例：`12JKS0885_IN_RSNM_KALIBATA3_MC → Site.nativeId`；
6. 同一个 sourceValue 存在多个合法归属时允许多个 Mapping，按 confidence 降序；
7. 下游过滤统一用 `canonicalValue`，`matchedValue` 只用于解释；
8. 第一版不在 OAG 返回可执行 `filterHints/operator`，避免把查询规划职责混入语义检索；比较/范围/时间/聚合条件由 Agent/LLM 结合原始问题生成。

#### 6.13.4 完整 JSON 示例

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "seedNodes": [
      {
        "id": "ObjectType:Site",
        "name": "Site",
        "score": 0.9812,
        "llmDrawEntityName": "Site"
      },
      {
        "id": "ObjectType:Alarm",
        "name": "Alarm",
        "score": 0.9731,
        "llmDrawEntityName": "Alarm"
      }
    ],
    "nodes": [
      {"id":"obj:site:Site","label":"ObjectType","properties":{"name":"Site"}},
      {"id":"prop:site:nativeId","label":"PropertyType","properties":{"name":"nativeId"}},
      {"id":"obj:alarm:Alarm","label":"ObjectType","properties":{"name":"Alarm"}},
      {"id":"prop:alarm:severity","label":"PropertyType","properties":{"name":"severity"}}
    ],
    "edges": [
      {
        "id":"edge_site_alarm",
        "sourceId":"obj:site:Site",
        "targetId":"obj:alarm:Alarm",
        "edgeType":"associate",
        "properties":{}
      },
      {
        "id":"edge_site_native_id",
        "sourceId":"obj:site:Site",
        "targetId":"prop:site:nativeId",
        "edgeType":"compose",
        "properties":{}
      },
      {
        "id":"edge_alarm_severity",
        "sourceId":"obj:alarm:Alarm",
        "targetId":"prop:alarm:severity",
        "edgeType":"compose",
        "properties":{}
      }
    ],
    "functions": [],
    "actions": [],
    "semanticExtensions": {
      "valueMappings": [
        {
          "sourceValue": "12JKS0885_IN_RSNM_KALIBATA3_MC",
          "canonicalValue": "12JKS0885_IN_RSNM_KALIBATA3_MC",
          "objectType": {
            "id": "obj:site:Site",
            "name": "Site"
          },
          "property": {
            "id": "prop:site:nativeId",
            "name": "nativeId"
          },
          "defaultDataValue": 0
        },
        {
          "sourceValue": "严重",
          "canonicalValue": "CRITICAL",
          "objectType": {
            "id": "obj:alarm:Alarm",
            "name": "Alarm"
          },
          "property": {
            "id": "prop:alarm:severity",
            "name": "severity"
          },
          "defaultDataValue": 1
        }
      ]
    }
  }
}
```

下游可直接得到：

```text
Site.nativeId = "12JKS0885_IN_RSNM_KALIBATA3_MC"
Alarm.severity = "CRITICAL"
```

再结合原始问题中的比较符、时间范围、排序、聚合语义生成最终 nGQL/Cypher/OQL。

## 6.1 详细设计与实现

---

### 6.1 检索结果 → 本体对象投影

`SeedNodeProjector` 只处理四类最终记录：

| 最终结果类型         | 投影出的本体对象                                              |
| -------------- | ----------------------------------------------------- |
| ObjectType     | 当前 `id`                                               |
| Property       | 当前 `id`                                               |
| Enum Value     | `propertyid` 对应 Property；`objectTypeId` 为父 ObjectType |
| Instance Value | `propertyid` 对应 Property；`objectTypeId` 为父 ObjectType |

Synonym 不是独立结果类型：如果用户命中 `synonyms`，记录仍按所属 ObjectType/Property/Enum Value 的规则投影。

Property 还需要补齐父 ObjectType：

```text
Property.id
  ↓ GraphTopologyCache.propertyToObject
ObjectType.id
```

形成 `explicit_property_seed_nodes / object_terminals / mandatory_has_property_edges`。检索结果本身仍保留在 `retrievalResults`，不会因为投影丢失 `matched_field/matched_value`。


### 6.2 Property → ObjectType：Topology Cache 优先

当前本体对象索引保持现有 ObjectType/Property Schema；Enum/Instance Value 索引则直接保存 `property_id / property_name / object_type_id / object_type_name`，因此 Value 命中可直接获得完整 ID + 名称归属。

因此 Property → ObjectType 的推荐实现为：

```text
GraphTopologyCache.propertyToObject
```

缓存来源：

```text
本体 has_property 关系
```

流程：

```text
Property 本体对象 id
  ↓
Topology Cache hit?
  ├─ yes → 直接得到 ObjectType id
  └─ no  → 调用现有 addObjectTypeByProperty() GQL 兜底
```

这样既保持本体对象表职责简洁，又让 Enum/Instance 命中可以直接获得完整 Property/ObjectType 归属；只有 Property 本体对象自身需要通过拓扑缓存补父 ObjectType。


### 6.3 当前三种子图策略：接口语义与真实算法

外部策略名：

```text
minimal
khop
component
```

保持不变。

但当前实现事实是：

| Strategy | 当前真实实现 | 不是严格意义上的 |
|---|---|---|
| minimal | Seed 两两最短路径 → 按路径长度排序 → 贪心加入直到连通 | 标准 MST / 最优 Steiner Tree |
| khop | Seed 两两组合 → `FIND ALL PATH ... UPTO k STEPS` | 真正 Multi-Source BFS |
| component | Seed 两两 `FIND ALL PATH ... UPTO 10 STEPS` | 真正无界 Connected Component |

文档和代码必须明确这一点。

---


#### 6.3.1 统一策略抽象与 PathProbePlan

`minimal / khop / component` 不直接在 Controller 中拼 nGQL，而统一实现策略接口：

```java
public interface SubgraphRetrievalStrategy {
    String name();
    PathProbePlan plan(SubgraphPlanningContext context);
}
```

建议 Plan 结构：

```text
PathProbePlan
  strategy
  terminals[]                 # 已解析的 ObjectType / Property
  probes[]
    probeId
    probeType                 # SHORTEST_PATH / MULTI_SOURCE_BFS / COMPONENT
    sources[]
    targets[]
    hopLimit
    direction
    edgeConstraints[]
    required                  # 是否必须成功
  limits
    maxPaths
    maxNodes
    maxEdges
    timeoutMs
  fallbackPolicy
```

规划映射：

| 策略 | Plan 重点 |
|---|---|
| `minimal` | terminal 两两/按启发式生成最短路径 probe，结果用于 MST/Steiner 近似连接 |
| `khop` | 所有 terminal 作为多源起点，生成 Multi-Source BFS probe，受 `hopLimit` 限制 |
| `component` | 以 terminal 为入口生成连通分量 probe，可优先走 GraphTopologyCache |
| 业务扩展 | 注册新的 `SubgraphRetrievalStrategy`，只产出标准 Plan，不修改执行器 |

执行器统一 Loop：

```text
for probe in plan.probes:
    check limits/deadline
    compile probe
    execute
    merge partial graph
    update probe state
    if fallback required -> generate next probe
```

这样 Strategy 只决定“探测什么”，Executor 只决定“如何执行”，便于后续增加业务定制策略而不侵入 Entity Linking。

#### 6.3.2 根据 PathProbePlan 动态装配 nGQL / 图算法入参

新增 `GraphProbeAssembler`：

```java
CompiledProbe compile(PathProbe probe, GraphCapability capability);
```

推荐映射：

```text
SHORTEST_PATH
  → 参数化 FIND SHORTEST PATH / 现有 shortest-path API

MULTI_SOURCE_BFS
  → 图算法服务支持时组装 BFS 入参
  → 否则使用 GET SUBGRAPH / 分层 frontier 查询模板

COMPONENT
  → GraphTopologyCache 内存算法优先
  → 缓存不可用时由图查询迭代扩展
```

装配原则：

1. 所有 ID、hop、方向和过滤条件通过参数绑定/受控模板生成，禁止直接拼接用户 query；
2. nGQL 模板只消费已完成 Entity Linking 的内部 ID；
3. `hopLimit/maxPaths/maxNodes/maxEdges/timeout` 在编译和执行两层都校验；
4. 图能力差异由 `GraphCapability` 决定使用 nGQL 还是内存/图算法实现；
5. 每个 `probeId` 记录生成模板、参数摘要、耗时和返回规模，支持 Explain 与故障定位。

#### 6.3.3 结果生成

所有 Probe 合并成统一 `OntologySubgraph` 后执行结果装配：

```text
OntologySubgraph
  ├─ ObjectType
  ├─ Property
  ├─ Relationship
  └─ RelationshipProperty

+ retrievalResults
  └─ matched enum/instance evidence

+ includeFunctions/includeActions
  ├─ Function
  └─ Action
```

返回原则：

1. ObjectType/Property 来自核心节点；
2. Relationship 来自路径边，RelationshipProperty 作为边属性元数据返回；
3. Enum/Instance 作为 `retrievalResults/semanticExtensions` 的语义证据，不作为图拓扑 terminal；
4. `includeFunctions=1`、`includeActions=1` 时在核心子图完成后扩展能力元素；
5. metadata 至少给出 `strategy/probeCount/connected/truncated/unresolvedSemanticUnits/unconnectedTerminals`，便于上层判断结果完整性。

### 6.4 minimal：当前实现分析

当前流程：

```text
Seeds
 ↓
computePairwiseShortestPaths
 ↓
Pair Paths
 ↓
按 Path Length 排序
 ↓
逐条 collectFromPath
 ↓
DisjointSet 判断所有 Seed 是否连通
 ↓
addMissingEdgesFromObjects
 ↓
removeEdgesWithMismatchedId
```

其优点：

```text
实现简单
可复用现有最短路径能力
输出通常比较紧凑
已有线上代码基础
```

限制：

1. 路径按长度贪心加入，不等价于先构造 Terminal Metric Closure 再做标准 MST；
2. 不保证得到全局最小 Steiner Tree；
3. 多条等长最短路径的业务语义优先级没有充分表达；
4. Seed 数增大后两两最短路径数量 O(S²)；
5. Property Seed 没先折叠 Parent ObjectType 时会增加 Pair 数。

---


### 6.5 minimal：增强方案

建议保留：

```text
minimal.algorithm = legacy_greedy
```

并增加：

```text
minimal.algorithm = metric_closure_mst
```

目标实现：

```text
1. Property → Parent ObjectType
2. 得到 object_terminals
3. 计算 terminal pair shortest path
4. 构造 Metric Closure
5. Metric Closure 上做 MST
6. 将 MST virtual edge 展开回原始 shortest path
7. 合并节点 / 边
8. 加回 Property + has_property
9. 剪除非 本体对象 的无意义叶子
```

这是更规范的：

```text
Shortest Path + MST Steiner Approximation
```

但仍然不是严格 NP-hard Steiner Tree 的最优解，应在文档中称：

```text
Steiner Tree Approximation
```

---


### 6.6 minimal 路径选择增强

当前最短路径主要按 Hop 数。

如果多个等长路径，可按稳定 tie-break：

```text
1. 与 Query / 已命中 relation hint 语义更匹配
2. active relation 优先
3. 中间 ObjectType 更少
4. junction/backing 复杂度更低
5. relationship priority
6. 稳定 ID 排序
```

建议配置：

```yaml
subgraph:
  minimal:
    pathCostMode: hop_count
    tieBreak:
      semanticRelation: true
      preferActive: true
      preferLowerJunctionComplexity: true
```

第一阶段保持 `hop_count` 兼容，后续可灰度 `semantic_weighted`。

---


### 6.7 khop：当前实现分析

当前 `khop` 实际：

```text
getPairs(seedIds)
 ↓
parallelStream
 ↓
每个 src/dst
 ↓
FIND ALL PATH FROM src TO dst OVER * UPTO k STEPS
 ↓
收集所有 PathInfo
```

优点：

```text
能显式获得 Seed 间多条 k-hop 路径
实现基于现有 NebulaGraph GQL
```

核心风险：

1. 不是 Multi-Source BFS；
2. Seed 数为 S 时 Pair 数 O(S²)；
3. `FIND ALL PATH` 的路径数量在稠密图中可能组合爆炸，复杂度不能简单理解成 O(S²×k)；
4. 大量路径在后续又会共享相同节点和边，存在重复 IO / 解析；
5. `parallelStream` 会把路径爆炸转化成更高瞬时 GraphDB 压力；
6. 默认 k=3 通常可控，但仍需要 Path/Node/Time 上限。

---


### 6.8 khop：兼容模式与增强模式

保留：

```text
khop.algorithm = pairwise_all_path
```

作为现有兼容实现。

增加：

```text
khop.algorithm = multi_source_bfs
```

目标行为：

```text
所有 object_terminals 同时入队
visited[node] = min_hop
reachable_from[node] = seed_set
frontier 按层批量扩展
达到 hop_limit 停止
```

目标输出：

```text
node.min_hop
node.reachable_from_seed_ids
edge.discovery_hop
```

优势：

```text
避免 Seed Pair 两两重复
避免枚举所有路径
更适合“邻域扩展”语义
更容易 maxNodes/maxEdges 截断
```

---


### 6.9 Multi-Source BFS 实现建议

若图数据库没有直接满足需求的多源 API，可在 OAG 层做分层 frontier：

```text
frontier[0] = all terminals
for depth = 1..k:
    batch query neighbors(frontier[depth-1])
    remove visited
    add frontier[depth]
    update reached_from
```

关键：

```text
批量查询
visited 去重
edge type filter
active filter
maxNodes/maxEdges
timeout
```

不需要枚举所有简单路径。

---


### 6.10 legacy khop 防爆参数

在完全替换为 Multi-Source BFS 前，现有 `FIND ALL PATH` 模式至少增加：

```yaml
subgraph:
  khop:
    hopLimit: 3
    maxPathsPerPair: 20
    maxTotalPaths: 200
    maxNodes: 100
    maxEdges: 200
    queryTimeoutMs: 2000
    pairConcurrency: 8
```

并记录：

```text
path_truncated
timeout_pairs
total_path_count
```

---


### 6.11 component：当前实现分析

当前代码：

```text
component
 → computePairwiseNumPaths(seedIds, 10)
 → FIND ALL PATH ... UPTO 10 STEPS
```

这是：

> **有界 10-hop 连通近似**

并不是真正的 Graph Connected Component。

风险：

1. 两个节点可能实际同一连通分量，但最短路径 > 10，因此被错误判定不连通；
2. 仍然枚举 `ALL PATH`，大分量中成本高；
3. `10` 是工程上“大值”，不是图论意义的全连通；
4. component 语义和实现语义存在偏差。

---


### 6.12 component：增强为真实 Connected Component

当前 OAG 已有：

```text
loadAllEdges()
DisjointSet
buildDsuFromNodesAndEdges()
```

因此最优增强不是继续扩大：

```text
UPTO 10 → UPTO 20
```

而是：

```text
本体版本加载/变更时
  ↓
加载 active ontology core edges
  ↓
构建 DSU / Connected Component Index
  ↓
component_id[node]
```

请求时：

```text
最终本体对象
  ↓
component_id
  ↓
直接取相关 connected component
```

这样得到真正的 Connected Component 语义。

---


### 6.13 GraphTopologyCache / Component Cache

建议新增：

```text
GraphTopologyCache
```

按：

```text
ontology_id + ontology_version
```

缓存：

```text
adjacency
active_edges
component_id
object_type metadata
property parent mapping
relation metadata
```

优势：

```text
避免每次 loadAllEdges
Component O(1) 判断
支持 Multi-Source BFS
支持本地快速连通性校验
```

本体版本变化后整体失效重建。

---


### 6.14 component API 兼容策略

外部仍使用：

```text
graphExpansionStrategy=component
```

内部配置：

```yaml
component:
  algorithm: dsu_cached
  legacyHopLimit: 10
```

灰度阶段：

```text
shadow execute:
 legacy bounded-component
 enhanced dsu-component

比较:
 connectivity
 nodes
 latency
```

验证后切换默认。

---


### 6.15 三种策略最终定义

| Strategy | 最终推荐算法 | 默认用途 | 输出规模 |
|---|---|---|---|
| `minimal` | Metric Closure + MST Approximation | Cypher / 确定性问数 | 最小 |
| `khop` | Multi-Source BFS | 探索、补桥、邻域 | 中 |
| `component` | DSU / BFS 真连通分量 | 模型诊断、全局探索 | 最大 |

同时保留 legacy implementation 供灰度。

---


### 6.16 auto 策略

推荐：

```text
auto
```

但为了兼容现有 `GraphSearchRequest`，可先作为新值引入。

流程：

```text
最终本体对象
  ↓
minimal
  ↓
全部连通?
  ├─ yes → 返回 minimal
  └─ no
       ↓
     khop multi-source BFS(k=3)
       ↓
     发现合理桥接?
       ├─ yes → 返回 enhanced khop result
       └─ no
            ↓
          connected_groups
          + unresolved seed nodes
```

不默认自动进入完整 component，避免上下文爆炸。

---


### 6.17 子图构建中的本体对象 Terminal

LLM 最终 本体对象 可能包含：

```text
ObjectType
Property
```

构图时：

```text
ObjectType → Terminal
Property → parent ObjectType 作为 Terminal
```

Property 自身作为：

```text
mandatory leaf
```

即：

```text
Parent ObjectType
  └─ has_property
      └─ Property
```

这能减少：

```text
Terminal count
Pairwise shortest path count
路径搜索成本
```

---


### 6.18 本体图中关系的作用

核心本体子图需要保留：

```text
has_property
defines_relation
relation node / metadata
junction mapping
businessSemanticType
cardinality
linkType
```

下游 Cypher 真正的关系连接依据来自本体图，而不是 Vector。

例如：

```text
SITE_TO_ALARM
NE_TO_SITE
NE_TO_2G
```

及其：

```text
junctionConfig
sourceName
targetName
```

必须在最终 Core Graph / Relation Metadata 中保留。

---


### 6.19 Relation 路径选择

当一个 本体对象 Pair 存在多条路径：

```text
A → B
A → C → B
A → D → B
```

不应仅依据向量分数。

推荐 Path Score：

```text
PathCost =
  hop_cost
  + relation_complexity_penalty
  + inactive_penalty
  - semantic_relation_bonus
```

第一版可只做 tie-break，不改变现有 shortest-hop 主语义。

---


### 6.20 includeFunctions / includeActions

现有请求已经支持：

```text
includeFunctions
includeActions
```

当前设计保留。

推荐处理阶段：

```text
Final Core Subgraph
  ↓
CapabilityExtensionAssembler
  ├─ includeFunctions=1 → 扩展相关 Function
  └─ includeActions=1   → 扩展相关 Action
```

Function/Action 默认不进入 本体对象 RRF 主排序，除非未来明确把它们升级为 本体对象 类型。

最终输出可独立：

```json
{
  "capabilityExtensions": {
    "functions": [],
    "actions": []
  }
}
```

避免 Function/Action 干扰 ObjectType/Property 核心拓扑。

---


### 6.21 GraphTopologyCache

由于当前子图代码存在：

```text
loadAllEdges()
```

建议将静态本体拓扑按版本缓存：

```text
Key = ontology_id + ontology_version
```

Value：

```text
nodesById
edgesById
adjacency
reverseAdjacency
propertyParentMap
componentId
relationMetadata
```

失效条件：

```text
本体版本变化
Relation变更
ObjectType/Property删除
```

收益：

```text
降低重复 loadAllEdges
加速 component
加速 one-hop graph hint
支持 Multi-Source BFS
支持 Rerank Context
```

---


### 6.22 图遍历方向与边类型策略

子图“连通性搜索”和最终 Cypher “关系方向”是两个不同问题，必须分开处理。

推荐建立 **Topology Projection**：

```text
用于连通性/最短路径的投影图
  ├─ ObjectType nodes
  ├─ defines_relation 等允许的对象关系
  └─ 可配置是否按无向方式参与 connectivity

最终输出图
  └─ 始终保留原始 sourceId / targetId / direction / relation metadata
```

Property：

```text
不作为跨对象桥接节点
通过 mandatory has_property 挂载
```

避免出现：

```text
ObjectA → PropertyA → ... → PropertyB → ObjectB
```

这种不符合本体业务关系语义的“属性桥接”。

推荐配置：

```yaml
graph:
  traversal:
    bridgeEdgeTypes:
      - defines_relation
    propertyEdgeType: has_property
    connectivityDirection: configurable
    preserveOriginalDirection: true
```

如果现网当前路径查询严格按有向边运行，灰度初期保持同样语义；只有经过用例验证后才允许使用 undirected connectivity projection。

---

---

# 7. 性能、配置、可观测性、评测与迁移

本章不重新定义索引模型、召回语义、精排规则或图算法，而是基于前述设计给出统一的工程治理基线：**配置如何分层、性能如何拆解、系统如何观测、方案如何评测、能力如何灰度迁移**。

横向治理对象分为两类工作负载：

```text
离线 / 异步：Index Build / Import
  → MinIO / OMS / OAC 数据接入
  → Normalize / Dedup / Embedding
  → GaussVector + OpenSearch 双写
  → Verify / Publish / Checkpoint

在线：Semantic Retrieval / Subgraph Retrieval
  → Entity Extraction / extractedEntities
  → ObjectType / Property 2 路混合召回
  → Value 4 路混合召回
  → 分类型 Weighted RRF
  → LLM Seed Fine Rank
  → SeedNodeProjector
  → PathProbePlan / Graph Execution
  → GraphSearchResponse + semanticExtensions
```

核心原则：

1. 在线检索优先于离线索引构建，Bulk Import 不得挤占在线线程池、连接池和 Embedding 配额；
2. 性能问题必须定位到具体阶段，不能只观察 OAG 总耗时；
3. 第 7 章只汇总配置入口，业务语义和字段定义仍以前述对应章节为权威来源；
4. 所有 TopK、阈值、RRF 权重、Batch、Chunk、并发和图限制均为可调参数，必须通过真实数据集和目标环境压测校准；
5. 评测必须同时覆盖“索引构建正确性、语义检索准确性、精排准确性、子图正确性、端到端查询效果、性能稳定性”。

---

## 7.1 配置治理与优先级

### 7.1.1 配置分层

在线检索配置沿用统一优先级：

```text
Request Retrieval Profile
>
Ontology / Domain Config
>
System Defaults
```

索引构建配置采用：

```text
Task / Import Profile
>
Deployment Config
>
System Defaults
```

图策略配置采用：

```text
Request Strategy / Limits
>
Ontology / Domain Graph Profile
>
System Defaults
```

配置覆盖只允许改变**运行参数**，不能改变以下协议语义：

```text
ObjectType / Property → 本体定义 2 路
Value                 → Enum + Instance 4 路
OpenSearch            → Keyword Fuzzy
GaussVector           → Dense
LLM Fine Rank Input   → original_query + search_context + extracted_entities
Property              → 必须保持 ObjectType 归属
Enum / Instance       → 不直接作为 Core Graph 路径节点
```

### 7.1.2 配置职责映射

| 配置域 | 主要职责 | 对应运行阶段 |
|---|---|---|
| `indexBuild` | 数据源模式、Chunk、Embedding Batch、Bulk Write、Checkpoint、Backpressure | 索引构建 / 导入 |
| `semanticRetrieval` | Lexical/Dense TopK、Dense threshold、模式选择 | 混合召回 |
| `rrf` | 分类型融合参数 | Entity Linking 粗排 |
| `rerank` | LLM 精排开关、重试、降级 TopN | Seed Fine Rank |
| `graph` | strategy、hop、path、node、edge、timeout 等限制 | 子图规划与执行 |
| `observability` | Metric / Trace / Slow-log 采样与标签 | 全链路 |
| `evaluation` | 评测集、门限、对照版本 | 离线评测 / 灰度验收 |

---

## 7.2 推荐配置基线

以下为统一配置形态和建议初值。数值只作为工程起点，最终值必须以实际数据规模、Embedding/存储吞吐和评测结果为准。

### 7.2.1 Index Build / Import

```yaml
oag:
  indexBuild:
    instanceDataSourceMode: OAC          # OAC | BUSINESS_NOTICE
    sourceFileMaxRetentionDays: 30

    capacity:
      softwareMaxUsers: 10000
      secMaxUsers: 1000000

    importProfile:
      software: LIGHTWEIGHT_BULK
      sec: RECOVERABLE_BULK

    import:
      maxConcurrentTasks: 2

    chunk:
      rows: 20000                       # 建议范围 10000~50000

    embedding:
      batchSize: 64                     # 建议范围 32~128

    writer:
      vectorBulkSize: 1000              # 建议范围 500~2000
      openSearchBulkSize: 1000          # 建议范围 500~2000
      backpressureEnabled: true

    checkpoint:
      store: T_OAG_INDEX_TASK.CHECKPOINT
      format: JSON
      version: 1
      persistOnlyAfterBothStoresCommitted: true
      replayIncompleteChunk: true

    fileIntegrity:
      algorithm: SHA-256
      trustMinioETagAsChecksum: false
```

容量 Profile 的含义保持不变：

| Profile | 源侧用户规模 | 重点验证 |
|---|---:|---|
| `LIGHTWEIGHT_BULK` | Software ≤ 1 万 | 日常全量/增量构建、低资源占用、可恢复 |
| `RECOVERABLE_BULK` | SEC / IOH ≤ 100 万 | Streaming、并行 Embedding、双 Writer、Backpressure、Checkpoint 恢复 |
| 专项 Profile | > 100 万 | uniqueValues、文件规模、Embedding 吞吐、存储写入能力专项评估 |

实际索引规模以 `uniqueValues / finalIndexRows` 为准，不能用源侧用户数直接替代向量和全文索引行数。

### 7.2.2 Semantic Retrieval / Entity Linking

```yaml
oag:
  semanticRetrieval:
    defaultMode: hybrid                  # vector | keyword | hybrid

    defaults:
      topK: 3
      similarityThreshold: 0.6

    ontologyObject:
      lexicalTopK: 3
      denseTopK: 3
      similarityThreshold: 0.6

    enum:
      lexicalTopK: 3
      denseTopK: 3
      similarityThreshold: 0.6

    instance:
      lexicalTopK: 3
      denseTopK: 3
      similarityThreshold: 0.6

  rrf:
    k: 60
    coarseTopKPerSemanticUnit: 20
    maxGlobalCandidates: 50

    ontologyDefinition:
      channelWeights:
        ontologyObjectLexical: 0.5
        ontologyObjectDense: 0.5

    value:
      channelWeights:
        enumLexical: 0.5
        enumDense: 0.5
        instanceLexical: 0.5
        instanceDense: 0.5
```

运行时必须保持分类型路由：

```text
OBJECT_TYPE / PROPERTY
  → ontologyObjectLexical + ontologyObjectDense
  → 2 路 Weighted RRF

VALUE
  → enumLexical + enumDense + instanceLexical + instanceDense
  → 4 路 Weighted RRF
```

OpenSearch lexical 只采用 Keyword Fuzzy；Dense 的 `similarityThreshold` 只作用于 GaussVector 通道。`lexicalTopK` 与 `denseTopK` 独立配置，避免一个统一 TopK 提前裁掉互补候选。

### 7.2.3 LLM Fine Rank

```yaml
oag:
  rerank:
    enabled: true
    promptName: ontology_semantic_rerank
    temperature: 0.0
    retryCount: 1
    fallback:
      mode: UPSTREAM_ORDER_TOPN
      topN: configurable
```

精排运行时输入固定为：

```text
original_query
search_context
extracted_entities
```

`extracted_entities` 是上一步 Entity Linking / 粗排后形成的结构化 ObjectType / Property 候选。LLM 只在已有候选中做 0 / 1 / N 裁剪；失败重试仍使用完全相同的三类输入，第二次失败后按上一步候选顺序执行配置化 TopN 降级。

### 7.2.4 Graph Planning / Execution

```yaml
oag:
  graph:
    topologyCache: true

    strategy:
      default: auto                     # minimal | khop | component | auto

    limits:
      maxObjectTerminals: configurable
      maxPairProbes: configurable
      maxPaths: configurable
      maxNodes: configurable
      maxEdges: configurable
      timeoutMs: configurable

    minimal:
      algorithm: metric_closure_mst
      fallbackAlgorithm: legacy_greedy

    khop:
      algorithm: multi_source_bfs
      fallbackAlgorithm: pairwise_all_path
      hopLimit: configurable

    component:
      algorithm: dsu_cached
      fallbackAlgorithm: bounded_bfs

    traversal:
      bridgeEdgeTypes:
        - defines_relation
      propertyEdgeType: has_property
      preserveOriginalDirection: true
```

图参数必须进入 `PathProbePlan.limits`，统一约束 `maxPaths / maxNodes / maxEdges / timeoutMs`；Property 通过 `has_property` 挂载，不作为跨 ObjectType 的桥接节点。

---

## 7.3 性能与容量设计

### 7.3.1 端到端耗时拆解

索引构建：

```text
T_index_build
≈ T_source_read
+ T_validate_normalize_dedup
+ T_embedding
+ T_vector_write
+ T_opensearch_write
+ T_verify_publish
```

在线检索：

```text
T_online
≈ T_entity_extraction
+ T_keyword_dense_recall
+ T_rrf
+ T_llm_rerank
+ T_seed_projection
+ T_graph_plan
+ T_graph_execute
+ T_result_assembly
```

所有阶段都应独立记录 P50 / P95 / P99，避免只看总 SLA 无法定位瓶颈。

### 7.3.2 在线并发容量估算

稳定状态下可用 Little's Law 做初步容量估算：

```text
In-flight Concurrency ≈ TPS × Average Latency
```

例如评估目标为 10 TPS、平均请求耗时约 6s：

```text
Concurrency ≈ 10 × 6 = 60
```

60 只是理论在途请求量，实际部署还需为尾延迟、重试、连接建立、突发流量和故障切换预留余量。重点压测：

```text
HTTP / Worker 线程池
Embedding 并发与队列
GaussVector 连接池
OpenSearch 连接池
LLM 并发、超时与重试
GraphTopologyCache 并发读
NebulaGraph / JGraphT 执行资源
```

### 7.3.3 候选规模控制

候选膨胀需要在每一层及时截断：

```text
Semantic Unit
→ lexicalTopK / denseTopK
→ Dense similarityThreshold
→ channel 内 group_id 去重
→ coarseTopKPerSemanticUnit
→ maxGlobalCandidates
→ LLM 0/1/N 裁剪
→ maxObjectTerminals
→ PathProbePlan limits
```

不同类型单元不能共用一套候选预算：

```text
ObjectType / Property：控制 2 路本体定义候选
Value：控制 4 路 Enum / Instance 候选
```

Value-only 场景候选域最大，应单独观察 Instance TopK、超时和候选上限。

### 7.3.4 在线与离线资源隔离

在线检索优先级高于 Bulk Import。至少隔离：

```text
Online Retrieval Executor
Index Task Executor
File Import Executor
Embedding Executor / Quota
GaussVector Bulk Writer
OpenSearch Bulk Writer
```

当 Writer Queue 达到高水位时：

```text
GaussVector/OpenSearch pressure
→ Bulk Writer queue high-water mark
→ 反压 Embedding
→ 反压 MinIO Streaming Reader
→ Import Task 降速 / 排队
```

禁止通过无界队列换取吞吐，也禁止 Bulk Import 占满在线检索连接池。

### 7.3.5 降级与故障边界

| 故障点 | 推荐行为 |
|---|---|
| 单个 Keyword/Dense 通道失败 | 同一 Fusion Profile 内其他可用通道继续，记录 degraded；全部通道不可用则当前 Semantic Unit unresolved |
| Instance 检索超时 | 不阻塞已经完成的 ObjectType/Property 结果；Value 单元按实际可用候选处理 |
| RRF 无候选 | 当前 Semantic Unit unresolved，不制造候选 |
| LLM Timeout / 非法 JSON / 非法候选 | 相同三输入重试 1 次；仍失败按上一步候选顺序配置化 TopN 降级 |
| Property→ObjectType Cache Miss | 使用现有 GQL 查询兜底，并记录 cache miss |
| enhanced minimal 失败 | fallback `legacy_greedy` |
| multi-source BFS 不可用 | fallback `pairwise_all_path` |
| component cache 不可用 | fallback 受限 BFS |
| Path / Node / Edge 超限 | 截断并标记 `truncated=true`，保留已完成结果 |
| FULL_REPLACE 发布失败 | 保持旧 Active Generation 在线，禁止暴露半成品 Generation |
| INCREMENTAL 单端写成功 | 不推进 Checkpoint，恢复后幂等重放当前 Chunk |

---

## 7.4 可观测性设计

### 7.4.1 Trace 上下文

建议统一贯穿：

```text
requestId / queryId
tenantId
ontologyId
ontologyGeneration
semanticUnitId
taskId
channel
fusionProfile
strategy
probeId
```

Index Build 与在线检索的 Trace 字段可以不同，但 `tenantId / ontologyId / generation` 应保持一致，便于定位“索引版本 → 在线结果”的因果关系。

### 7.4.2 Index Build / Import 指标

至少记录：

```text
oag_index_task_total{dataType,sourceType,importMode,status}
oag_index_task_duration{stage}
oag_import_source_rows
oag_import_unique_values
oag_import_final_index_rows
oag_import_file_bytes
oag_import_file_total{dataType,parserMode,status}
oag_import_parser_rows{dataType,parserMode}
oag_import_sha256_verify_duration
oag_import_chunk_total
oag_import_chunk_duration
oag_import_checkpoint_advance_total
oag_import_checkpoint_replay_rows
oag_import_records_total
oag_import_failed_records
oag_import_deduplicated_records
oag_embedding_qps
oag_vector_write_qps
oag_opensearch_write_qps
```

运行资源同时观察：

```text
readRows/s
embedRows/s
gaussRows/s
openSearchRows/s
endToEndRows/s
writer queue depth
retry rate
heap / direct-memory peak

enum_source_rows
enum_unique_values
enum_binding_pairs
enum_avg_bindings_per_value
enum_jsonb_merge_duration
enum_jsonb_serialize_duration
enum_parent_write_duration
enum_parent_row_lock_wait_duration
enum_gin_index_build_duration
enum_gin_index_size_bytes
enum_vector_index_build_duration
enum_nested_parent_docs
enum_nested_child_docs
enum_nested_index_size_bytes
enum_embedding_calls_per_unique_value
```

### 7.4.3 混合召回与 RRF 指标

```text
oag_semantic_unit_total{type}
oag_recall_duration{channel}
oag_recall_candidates{channel}
oag_dense_threshold_filtered_total{channel}
oag_keyword_fuzzy_empty_total{channel}
oag_channel_error_total{channel}
oag_rrf_duration{fusionProfile}
oag_rrf_candidate_total{fusionProfile}
oag_rrf_output_total{fusionProfile}
oag_rrf_channel_contribution{fusionProfile,channel}

oag_enum_jsonb_filter_duration
oag_enum_jsonb_filter_selectivity
oag_enum_gin_index_hit_total
oag_enum_dense_filtered_recall_at_k
oag_enum_filtered_topk_fill_rate
oag_enum_unique_parent_hit_rate
oag_enum_nested_query_duration
oag_enum_inner_hits_duration
oag_enum_parent_source_fetch_duration
oag_enum_binding_expansion_duration
oag_enum_response_payload_bytes
```

必须能区分：

```text
OntologyDefinitionFusion：2 路
ValueFusion：4 路
```

不再维护 Exact 检索相关指标。

`rrfScore / channelHits / supporting_hits / matched_field / matched_value` 可以保留在召回/粗排阶段的内部 Trace 或调试日志中，但不会作为 LLM Fine Rank Prompt 输入。

### 7.4.4 LLM Fine Rank 指标

```text
oag_rerank_requests_total{status}
oag_rerank_duration
oag_rerank_input_tokens
oag_rerank_output_tokens
oag_rerank_selected_objecttype_total
oag_rerank_selected_property_total
oag_rerank_unresolved_total{reasonCode}
oag_rerank_retry_total
oag_rerank_fallback_total
```

精排 Trace 重点回答：

```text
输入候选数
→ 选择后候选数
→ unresolved 数量
→ Validator 拒绝数量
→ 是否发生 retry / fallback
```

### 7.4.5 Graph / Result 指标

```text
oag_graph_projection_duration
oag_graph_projection_error_total
oag_graph_cache_hit_ratio
oag_graph_plan_duration{strategy}
oag_graph_probe_duration{probeType}
oag_graph_probe_total{probeType,status}
oag_graph_terminal_total
oag_subgraph_nodes
oag_subgraph_edges
oag_graph_truncated_total{reason}
oag_graph_fallback_total{strategy,fallback}
oag_semantic_value_mapping_total
oag_semantic_value_mapping_unresolved_total
```

Graph 可观测性至少能够回答：

```text
最终选择了哪些 Seed？
这些 Seed 是否连通？
使用了哪个 strategy / fallback？
生成了多少 Probe？
子图是否发生节点、边、路径截断？
Value 最终映射到了哪个 Property / ObjectType？
```

### 7.4.6 日志与慢请求

建议慢请求日志按阶段输出：

```text
queryId
ontologyId
entityExtractionMs
recallMs
rrfMs
rerankMs
graphPlanMs
graphExecuteMs
resultAssemblyMs
totalMs
semanticUnitCount
selectedSeedCount
subgraphNodes
subgraphEdges
degradedStages[]
```

业务 Value、实例值和原始 Query 如涉及敏感信息，应按平台日志规范脱敏，Metric label 禁止直接携带高基数字符串值。

---

## 7.5 评测体系

评测采用“阶段指标 + 端到端指标”两层结构。阶段指标用于定位问题，端到端指标用于判断方案是否真正改善业务结果。

### 7.5.1 Entity Extraction / 结构化输入

```text
ObjectType Extraction Precision / Recall / F1
Property Extraction Precision / Recall / F1
Value Extraction Precision / Recall / F1
Value-only Detection Accuracy
Property Hint Accuracy
SearchContext Target Usage Accuracy
```

重点验证 `Values` 不误收连续数值、时间、比较、聚合等非业务值，同时验证 opaque business value 的 value-only 能力。

### 7.5.2 Entity Linking 与混合召回

按本体定义和值两个 Fusion Profile 分开统计：

```text
ObjectType Recall@1/3/10
Property Recall@1/3/10
OntologyDefinition MRR / NDCG

Enum Value Recall@1/3/10
Enum Filtered Recall@K
Enum Filtered TopK Fill Rate
Enum Unique Parent Recall@K
Binding Pair Precision
Binding Expansion Completeness
Instance Value Recall@1/3/10
Value → Property Accuracy
Value → ObjectType Accuracy
ValueFusion MRR / NDCG
```

同义词命中作为字段级能力评测，不作为独立 Target Type：

```text
Synonym Hit Accuracy
Synonym Matched Value Accuracy
Display / Description Hit Accuracy
Keyword Fuzzy Typo Recall
```

### 7.5.3 LLM Fine Rank

以 `original_query + search_context + extracted_entities` 为唯一运行时输入评测：

```text
Selected ObjectType Precision / Recall
Selected Property Precision / Recall
Seed Set Exact Match
Minimal Sufficient Seed Accuracy
0/1/N Decision Accuracy
Unresolved Accuracy
Wrong Candidate Drop Rate
Property Ownership Violation Rate
Validator Reject Rate
P50 / P95 / P99 Latency
Input / Output Tokens
Fallback Rate
```

`Property Ownership Violation Rate` 的目标应为 0；LLM 产生输入集合之外 ID 的结果应被 Validator 识别并计入失败样本。

### 7.5.4 子图与关系评测

```text
Terminal Coverage
Relationship Precision / Recall
Required Property Coverage
Path Correctness
Minimal Subgraph Node Count
Minimal Subgraph Edge Count
Extra Node / Edge Ratio
Disconnected Seed Rate
K-hop Expansion Size
Component Accuracy
Graph Build P50 / P95 / P99
Path Explosion Rate
Fallback Rate
```

`minimal`、`khop`、`component` 必须分别统计，禁止用一个总平均掩盖某个策略的路径爆炸或连通率问题。

### 7.5.5 ValueMapping 与端到端查询评测

```text
sourceValue → canonicalValue Accuracy
Value → Property/ObjectType Mapping Accuracy
Value Owner Name Completeness / ID-Name Consistency
defaultDataValue Accuracy
semanticExtensions Completeness
Cypher / nGQL / OQL Seed Accuracy
Relation Accuracy
Value Filter Accuracy
Executable Rate
End-to-End Query Accuracy
```

OAG 自身只提供确定性的值、本体归属和子图；查询语句准确率属于跨 OAG + Agent/LLM 的端到端验收指标，应与 OAG 阶段指标同时保留，便于区分是语义检索错误还是查询生成错误。

### 7.5.6 Index Build / Import 可靠性评测

容量基线：

```text
Software 1W FULL_REPLACE
Software 1W INCREMENTAL
Software INSTANCE_VALUE CLEAR
SEC 100W FULL_REPLACE
SEC 100W INCREMENTAL
SEC INSTANCE_VALUE CLEAR
```

每组记录：

```text
sourceUsers
sourceRows
semanticProperties
uniqueValues
finalIndexRows
fileBytes
buildDuration
peakMemory
embeddingQPS
vectorWriteQPS
openSearchWriteQPS
```

同一数据集的 `OAC` 与 `BUSINESS_NOTICE` 模式最终应满足：

```text
GaussVector 业务键集合一致
OpenSearch _id 集合一致
Embedding 输入一致
在线检索结果一致
```

### 7.5.7 文件完整性与 Checkpoint 故障注入

文件完整性覆盖：

```text
正确 SHA-256
错误 SHA-256
objectKey 被覆盖
file size 变化
Multipart ETag 与摘要不一致
源文件过期
```

V1/V2 文件协议兼容性覆盖：
```text
METADATA_ENUM V1：scope/op 均缺省，按原 Header 逐行解析
METADATA_ENUM V2：scope 四字段 + op 完整提供，CSV 保留 value/display/description/synonyms/defaultDataValue
INSTANCE_VALUE V1：scope/op 均缺省，按原 Header 逐行解析
INSTANCE_VALUE V2：scope 四字段 + op 完整提供，CSV 仅 value
scope 缺字段 / 空值
仅提供 scope、不提供 op
仅提供 op、不提供 scope
V2 请求却上传对应 dataType 的 V1 Header
V1 请求却上传对应 dataType 的 V2 Header
METADATA_ENUM V2 UPSERT / DELETE 固定 Header
METADATA_ENUM V2 DELETE 只要求 value，其余枚举语义字段忽略
INSTANCE_VALUE V2 UPSERT / DELETE
FULL_REPLACE 携带 DELETE
INCREMENTAL 文件级 UPSERT / DELETE
同一请求混合 V1/V2 METADATA_ENUM 文件
同一请求混合 V1/V2 INSTANCE_VALUE 文件
同一对象属性拆分多个 part 文件
同一 EnumValue 跨多个对象属性文件归并为一条父记录和一份向量
同一 EnumValue 不同绑定分别 UPSERT / DELETE
同一 EnumValue 同一绑定出现 UPSERT/DELETE 冲突
同一 EnumValue 跨文件 defaultDataValue 冲突
相同 CSV 字节、不同 scope/op 的 Manifest Hash 和 Chunk ID 不同
旧任务无 FILE_MANIFEST、旧 Checkpoint version=1 的恢复兼容
```

故障注入至少覆盖：

```text
CSV 已读、Embedding 前
Embedding 后、GaussVector 前
GaussVector 成功、OpenSearch 前
双端成功、Checkpoint 前
Checkpoint 成功后
Verify
Publish
```

验收条件：

```text
无业务重复
无漏数据
Checkpoint 只单调推进到双端成功安全点
未完成 Chunk 可整体幂等重放
FULL_REPLACE 发布前不影响旧 Active Generation
INCREMENTAL 单端失败后可恢复一致
CLEAR 失败时不提前破坏旧 Active Generation
```

---

## 7.6 子图算法专项对比

同一批 Query 使用固定 Seed 和固定 ontology generation 做 A/B：

| Strategy | Baseline | Candidate |
|---|---|---|
| `minimal` | `legacy_greedy` | `metric_closure_mst` |
| `khop` | `pairwise_all_path` | `multi_source_bfs` |
| `component` | bounded BFS | `dsu_cached` |

统一比较：

```text
Terminal Coverage
Relationship Precision
Node / Edge Count
Extra Node / Edge Ratio
NebulaGraph Query Count
Probe Count
Path Count
P95 Latency
CPU / Memory
Result Stability
Fallback Rate
End-to-End Query Accuracy
```

只有在准确性不回退且资源收益明确时，enhanced 算法才切换为默认。

---

## 7.7 灰度迁移与回滚

迁移遵循“先可观测、再影子、后灰度、最后切默认”。

### 7.7.1 Phase 0：建立基线

冻结一套代表性 Query / Ontology / Value 测试集，记录：

```text
旧 Seed Recall
旧子图大小 / 连通率
旧查询生成准确率
在线 P50 / P95 / P99
索引构建吞吐与资源占用
```

### 7.7.2 Phase 1：索引与导入协议收敛

```text
本体对象索引
Enum Value 索引
Instance Value 索引
+
MinIO CSV / OMS / OAC
+
Task / Checkpoint / Verify / Publish
```

新旧索引可在灰度期双写，切换前核对业务键、计数、抽样与查询结果。枚举索引以旧索引的规范值去重数比对新父记录数，并核对展开后的绑定集合，详见 §2.4.6。

### 7.7.3 Phase 2：分类型 Hybrid + RRF

影子执行：

```text
legacy retrieval
vs
OBJECT_TYPE / PROPERTY 2 路
VALUE 4 路
```

重点比较 Recall@K、MRR/NDCG、Value Mapping Accuracy、P95、错误率。OpenSearch 统一以 Keyword Fuzzy 作为 lexical 方案，不再灰度 Exact Ranked List。

### 7.7.4 Phase 3：LLM Fine Rank

按流量比例启用三输入精排：

```text
original_query
+ search_context
+ extracted_entities
```

观测 Seed Precision/Recall、0/1/N、unresolved、Validator Reject、Latency、Token、Fallback。异常时可关闭 `rerank.enabled` 或直接使用上一步候选顺序 TopN 降级，不影响索引和图层。

### 7.7.5 Phase 4：Seed 投影与图策略增强

按策略独立灰度：

```text
SeedNodeProjector / GraphTopologyCache
minimal enhanced
khop enhanced
component enhanced
PathProbePlan limits
```

每个策略单独保留 fallback，禁止一次性同时替换全部算法后再定位问题。

### 7.7.6 Phase 5：semanticExtensions 接入下游

灰度 `semanticExtensions.valueMappings`，对比：

```text
Value → Property/ObjectType Accuracy
下游过滤字段准确率
canonicalValue / defaultDataValue 使用正确率
Query Executable Rate
End-to-End Query Accuracy
```

### 7.7.7 Phase 6：切换默认与清理兼容层

满足以下条件后再切默认：

```text
Recall / Mapping Accuracy 不回退
LLM Seed Precision 可接受
Relationship / Subgraph Accuracy 可接受
P95 / P99 在目标范围
错误率与 fallback rate 可接受
索引构建可恢复性验证通过
至少一个完整 ontology generation 灰度稳定
```

回滚粒度必须支持独立关闭：

```text
new index read path
hybrid retrieval
rerank
enhanced graph strategy
semanticExtensions consumer
```

避免一个总开关导致无法快速定位或局部回退。

---

## 7.8 配置变更、评测与发布闭环

所有核心参数变更建议遵循：

```text
配置变更
→ 离线评测
→ 压测
→ Shadow
→ 小流量 Canary
→ 指标对比
→ 扩大灰度
→ 切默认
```

需要纳入评测/灰度的关键参数包括：

```text
lexicalTopK / denseTopK
similarityThreshold
RRF k / channelWeights
coarseTopKPerSemanticUnit / maxGlobalCandidates
rerank retry / fallbackTopN
chunkRows / embeddingBatchSize / bulkSize / maxConcurrentTasks
maxObjectTerminals / hopLimit / maxPaths / maxNodes / maxEdges / timeoutMs
```

每次配置发布至少记录：

```text
configVersion
ontologyId / generation
benchmarkDatasetVersion
before / after metrics
releaseTime
rollbackVersion
```

不建议把运维版本、Hash 等字段写入每一条向量记录；版本信息应放在 Import Task、Generation 和配置发布元数据中。

---

## 7.9 第 7 章最终约束

1. 第 7 章只负责性能、配置、可观测性、评测与迁移，不重新定义前述业务协议；
2. 在线检索优先级高于 Bulk Import，必须通过线程池、连接池、队列和 Backpressure 隔离资源；
3. ObjectType/Property 固定走本体定义 2 路，Value 固定走 Enum/Instance 4 路；
4. OpenSearch lexical 统一使用 Keyword Fuzzy，不维护 Exact Ranked List；
5. RRF 按 Semantic Unit 类型分别执行 OntologyDefinitionFusion 和 ValueFusion，不做跨类型一次 6 路融合；
6. LLM Fine Rank 的运行时输入固定为 `original_query + search_context + extracted_entities`；
7. 召回阶段的原始 `matched_field / matched_value / channelHits / supporting_hits` 可以进入 Trace/调试日志，但不作为 LLM 精排输入；仅允许压缩后的 `valueLinks` 携带 `value + Property/ObjectType ID/name + score` 进入 `extracted_entities` 作为只读归属语义上下文；
8. LLM 精排失败按“相同三输入重试 1 次 → 上一步候选顺序配置化 TopN”降级；
9. `PathProbePlan.limits` 是所有图策略统一的运行时保护边界；
10. FULL_REPLACE / INCREMENTAL / CLEAR 都必须遵守任务状态、双端一致性和恢复语义；
11. 评测必须同时覆盖阶段准确率、端到端准确率、性能、资源、故障恢复和结果稳定性；
12. 所有核心参数必须通过“离线评测 → 压测 → Shadow → Canary → 默认切换”闭环发布。

### 一句话总结

> **第 7 章把前述索引构建、2 路/4 路混合召回、三输入 LLM 精排、Seed 投影和 PathProbePlan 串成一套可配置、可压测、可观测、可评测、可灰度回滚的工程闭环：离线构建强调 Streaming/Checkpoint/双写可恢复，在线检索强调分阶段延迟与候选规模控制，最终以语义准确率、Value Mapping、子图正确性、端到端查询准确率和稳定性共同决定是否切换默认。**

---
