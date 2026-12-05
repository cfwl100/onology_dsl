# OAG 枚举元素索引并发入库与混合检索性能测试设计方案

> 文档类型：专项性能设计与测试方案  
> 适用范围：OAG METADATA_ENUM（Enum Value）索引构建、增量更新、GaussVector / OpenSearch 双端写入及在线混合检索  
> 版本：V1.0  
> 状态：设计稿，待目标环境压测验证  
> 关联设计：[OAG 本体锚点语义检索与向量索引设计方案](./OAG本体锚点语义检索与向量索引设计方案.md)

---

## 1. 背景与目标

### 1.1 背景

同一个 Enum Value 可以被多个 ObjectType / Property 引用。例如标准枚举值“华为”可能同时被 Device.brand、Device.vendor 和 Site.supplier 引用。

为避免同一 value 在向量库中重复存储、导致 Dense TopK 被重复记录占满，Enum Value 采用唯一父记录模型：

- 同一租户、同一本体、生效 Generation 内，一个 normalized(value) 对应一个 value_key；
- GaussVector 中一条父记录、一份 1024 维向量；
- OpenSearch 中一个父文档；
- 多组 (object_type_id, property_id) 聚合存储在父记录 property_bindings JSONB / Nested 数组中；
- defaultDataValue 与 value 一一绑定，只保存在父记录，不放入 property_bindings；
- 检索按 value_key 去重，按实际绑定关系过滤，返回父级 defaultDataValue 和需要的绑定信息。

该模型降低了重复向量和重复父文档数量，但也引入了新的并发与性能问题：

1. 多个索引任务可能同时处理同一个 value_key，需要避免 JSONB 绑定丢失、编码覆盖和向量重复生成；
2. 更新一个绑定可能触发父记录 JSONB 整体重写、GIN 索引维护以及 OpenSearch 父文档重写；
3. Dense、Lexical 两个通道并行执行，查询并发会与 Embedding、Bulk Writer、Refresh、Segment Merge 竞争 CPU、内存、磁盘 IO 和连接资源；
4. 全量导入期间仍需要在线检索，必须验证在线查询是否受到导入任务影响；
5. GaussVector 与 OpenSearch 是两个独立写入目标，需要验证部分成功、重试、任务恢复后的双端一致性。

### 1.2 建设目标

本方案聚焦“并发入库、并发查询、读写混合负载”三类能力。

| 目标 | 具体要求 |
|---|---|
| 并发入库 | 多任务、多 Chunk、多 Worker 并行处理，提高全量和增量索引吞吐 |
| 并发写正确性 | 同一 value_key 的多个绑定并发更新不丢失、不覆盖、不重复 |
| 双端一致性 | GaussVector 与 OpenSearch 部分失败后可重试、可恢复，最终父记录和绑定集合一致 |
| Embedding 去重 | 同一个父级语义输入只生成一份向量；绑定增删、名称快照更新不触发无效重算 |
| 并发检索 | 多用户同时执行 Dense、Keyword/Fuzzy、Nested / JSONB 归属过滤和 RRF |
| 读写隔离 | 入库任务不能无限占用查询连接、线程、内存和 IO，在线查询具备资源保障 |
| 过滤准确性 | 对象属性组合必须在同一个绑定元素内匹配，不允许交叉误命中 |
| TopK 质量 | 过滤后以唯一 value_key 为单位返回 TopK，避免 ANN 先全局截断再过滤导致候选不足 |
| 可观测性 | 能定位任务排队、聚合、Embedding、Gauss 写入、OpenSearch Bulk、过滤、ANN、RRF 各阶段瓶颈 |

### 1.3 范围与非目标

**本方案覆盖：**

- METADATA_ENUM 的全量构建与增量 UPSERT / DELETE；
- 唯一值聚合、绑定去重、父级编码校验；
- GaussVector JSONB / GIN / 向量索引写入；
- OpenSearch Nested / Bulk / Refresh / Segment Merge；
- Dense + Keyword/Fuzzy + RRF 的并发查询；
- 查询与入库并行运行时的资源竞争、限流和退化；
- 异常重试、任务恢复、数据一致性与性能验收。

**本方案不改变：**

- Enum Value 唯一父记录的数据模型；
- value_key、normalized(value) 的业务唯一性规则；
- defaultDataValue 位于父记录的约束；
- ObjectType / Property 归属语义；
- 既有 OQL、子图算法、LLM 精排语义。

本方案不预先认定 JSONB GIN、GsIVFFLAT、GsDiskANN 或某种 OpenSearch 查询一定是最优方案，所有索引和并发参数必须以目标版本执行计划及压测数据为准。

---

## 2. 数据模型与现有工程基线

### 2.1 唯一父记录模型

逻辑结构：

~~~text
Enum Value Parent
├── value_key
├── value
├── defaultDataValue
├── vector                 # GaussVector，1024 维
├── display_*
├── description_*
├── synonyms
└── property_bindings[]
    ├── object_type_id
    ├── object_type_name
    ├── property_id
    └── property_name
~~~

约束：

1. value_key 是唯一父记录身份；
2. property_bindings 按 (object_type_id, property_id) 去重；
3. defaultDataValue 与 value 一一绑定，只保存在父记录；
4. 绑定增删不改变父级 Embedding 输入；
5. 只有 value 或父级公共语义文本变化时才重新生成向量；
6. Dense / Lexical 命中统一按 value_key 合并和去重；
7. 双 ID 过滤必须在同一个 property_bindings 元素内完成。

### 2.2 统一入库 Pipeline

~~~text
Index Task
  ↓
Source Reader
  ↓
Schema / Ontology Mapping Validator
  ↓
Normalizer
  ↓
ValueKey Generator
  ↓
Deduplicator + Binding Aggregator
  ↓
Parent Semantic Text Builder
  ↓
Embedding (only when parent semantic input changes)
  ↓
GaussVector Bulk Writer ──────┐
                              ├→ Verify → Checkpoint / Publish
OpenSearch Bulk Writer ───────┘
~~~

METADATA_ENUM 的聚合粒度为 value_key。来源记录可以跨文件、跨 Chunk，但不能因为 Chunk 边界而生成重复父记录。Chunk 内先聚合，Chunk 间通过父记录级原子合并保证完整绑定集合。

### 2.3 当前工程参数基线

以下参数沿用现有设计文档的推荐初值，作为第一轮压测基线，不代表最终最优配置。

| 参数 | 当前建议值 | 压测范围 | 说明 |
|---|---:|---:|---|
| maxConcurrentTasks | 2 | 1、2、4、8 | 同时运行的索引任务数 |
| chunk.rows | 20,000 | 10,000、20,000、50,000 | 每个 Chunk 的来源行数 |
| embedding.batchSize | 64 | 32、64、128 | 单次 Embedding 输入数量 |
| vectorBulkSize | 1,000 | 500、1,000、2,000 | GaussVector 批量写入父记录数 |
| openSearchBulkSize | 1,000 | 500、1,000、2,000 | OpenSearch Bulk 操作数 |
| writer.backpressureEnabled | true | 必须开启 | 队列达到水位后暂停上游生产 |
| checkpoint | 双端成功后推进 | 双端失败注入 | 未完成 Chunk 可幂等重放 |

OpenSearch Bulk 除操作条数外，还应控制请求体大小。建议以 5～15 MB 作为起始测试区间，并采用“达到条数上限或字节数上限即 Flush”的策略；实际批量大小应根据 JSONB / Nested 文档大小、节点内存、网络和 Bulk 延迟调优。

### 2.4 测试时必须固定的环境信息

每次性能测试必须记录：

- OAG 版本、JDK 版本、部署实例数、Pod CPU / Memory Limit；
- GaussDB / GaussVector 版本、实例规格、存储类型、分区数；
- GIN 操作符类、向量索引类型及全部索引参数；
- OpenSearch 版本、Data Node 数、CPU / Heap / 磁盘、Primary Shard / Replica 数；
- Embedding 模型、向量维度、模型服务并发限制、平均响应耗时；
- Chunk、Embedding Batch、Bulk Size、连接池和线程池参数；
- 数据规模 N / M / B_avg / B_p95 / B_max；
- 缓存状态、Refresh Interval、Segment Merge 状态；
- 压测机规格、网络带宽、压测工具及请求到达模型。

同一轮对照实验不得同时修改多个关键变量，否则无法判断性能变化的真实原因。

---

## 3. 并发入库设计

### 3.1 并发入库总体模型

采用“任务级并发 + 阶段级线程池 + 有界队列 + 按 value_key 串行化”的模型。

~~~text
                    ┌─────────────────────────┐
                    │ Index Task Scheduler    │
                    │ 全局 / 租户 / 本体限流    │
                    └────────────┬────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              ↓                  ↓                  ↓
           Task A             Task B             Task C
              │                  │                  │
              └──────────────────┼──────────────────┘
                                 ↓
                     Source / Validate Pool
                                 ↓
                       Normalize / Group Pool
                                 ↓
                    Bounded Aggregation Queue
                                 ↓
                    Keyed Merge / Serialize
                      (hash(value_key))
                                 ↓
                       Embedding Pool
                      (single-flight dedup)
                                 ↓
                   ┌─────────────┴─────────────┐
                   ↓                           ↓
             Gauss Writer Pool           OpenSearch Writer Pool
             Batch + Transaction          Bulk + Item Result
                   ↓                           ↓
             GaussVector                  OpenSearch
                   └─────────────┬─────────────┘
                                 ↓
                      Dual-store Verification
                                 ↓
                     Chunk Checkpoint / Publish
~~~

任务级并发不能直接等同于线程池并发。每个 Task 内部的 Source、Embedding、Gauss Writer、OpenSearch Writer 都应使用独立的有界线程池和队列，避免多层 CompletableFuture / Executor 嵌套导致实际并发数失控。

### 3.2 并发控制层次

| 层次 | 控制对象 | 控制策略 | 主要风险 |
|---|---|---|---|
| L1 任务级 | 同时运行的索引 Task | 全局、租户、本体配额 | 多任务争抢 CPU / IO |
| L2 数据处理级 | Reader、Parser、Validator | 有界线程池 | 文件读取和解析堆积 |
| L3 聚合级 | value_key 聚合与 JSONB 组装 | 分区队列、按键归并 | 同一值跨 Chunk 丢绑定 |
| L4 Embedding 级 | 模型请求 | 独立线程池、Semaphore、Batch 限流 | 模型服务 429 / 503、Future 堆积 |
| L5 Gauss 写入级 | 父记录 Bulk / Transaction | 独立连接池、批次限流 | GIN 写放大、行锁竞争 |
| L6 OpenSearch 写入级 | Bulk 请求 | 独立并发度、字节阈值、重试 | write queue 拒绝、Refresh / Merge 竞争 |
| L7 查询级 | Dense、Lexical、RRF | 查询专用线程池和连接池 | 入库任务挤占查询资源 |

必须同时限制全局并发和单 Task 并发。只限制 Embedding 线程池不能约束 Gauss / OpenSearch 写入并发，也不能限制多个 Task 在上游创建的大量 CompletableFuture。

### 3.3 同一 value_key 的并发写控制

#### 3.3.1 并发冲突场景

同一个 value_key 可能同时由多个 Task 或多个 Pod 处理：

~~~text
Task A: value=华为, binding=Device.brand
Task B: value=华为, binding=Site.supplier
Task C: value=华为, binding=Device.vendor
~~~

如果三个 Worker 都执行“先读旧 JSONB → 本地合并 → 覆盖写入”，可能发生 Lost Update：

~~~text
初始绑定：[]

A 读取 []，构建 [Device.brand]
B 读取 []，构建 [Site.supplier]

A 写入 [Device.brand]
B 写入 [Site.supplier]

最终结果：[Site.supplier]
丢失：[Device.brand]
~~~

因此禁止在事务外执行 Read-Modify-Write 后直接覆盖父记录。

#### 3.3.2 推荐控制策略

采用两级保护：

1. **应用层按键分区**：以 hash(value_key) 路由到固定逻辑队列，同一个 value_key 在同一逻辑分区内串行处理，减少热点键并发竞争；
2. **存储层原子保护**：GaussDB 事务内通过唯一键冲突处理、行锁或等价原子 Merge 实现父记录级合并；跨 Pod 的并发最终由数据库约束和事务保证。

逻辑流程：

~~~text
接收 Chunk 内的来源记录
  ↓
按 value_key 聚合
  ↓
按 (object_type_id, property_id) 去重
  ↓
hash(value_key) → Keyed Partition
  ↓
读取 / 锁定父记录
  ↓
校验 normalized(value) 与 defaultDataValue
  ↓
原子合并 property_bindings
  ↓
更新父记录版本
  ↓
提交事务
~~~

实现要求：

- GaussVector 的 value_key 主键 / 唯一约束是最终唯一性保障；
- 多绑定 Merge 必须在同一个事务内完成，禁止事务外读后覆盖；
- Merge 采用集合语义：相同绑定幂等更新，不同绑定合并保留；
- 同一个 value_key 下 defaultDataValue 出现不同非空值时，报编码冲突，不允许“最后写入覆盖”；
- 绑定名称快照以权威本体版本为准，不能由旧 Task 的重试覆盖新版本；
- 不同 value_key 允许并行写入，避免将整个本体写入串行化；
- 对同一个高频 value_key 设置热点监控，观察锁等待、重试次数和单键排队时间。

对于多 Pod 部署，应用层 Keyed Partition 不能单独承担正确性保证。需要通过数据库行锁 / 原子更新、或具有全局一致分区归属的消息分区实现跨实例串行化。

#### 3.3.3 并发版本与乱序保护

同一个绑定的 UPSERT / DELETE 可能来自不同 Task，必须定义更新顺序：

- 每次来源变更具有稳定 event_id，重放同一事件不得产生重复效果；
- 对同一个 (value_key, object_type_id, property_id)，使用源版本、事件序号或可比较的 mutation_version 判定新旧；
- 旧版本事件不能覆盖新版本绑定名称、差异文本或删除结果；
- DELETE 需要有可识别的版本 / 墓碑语义，避免旧 Chunk 重放后把已删除绑定重新插入；
- 父记录版本随绑定集合变化递增，用于双端写入顺序校验和问题排查。

版本字段可以先放在任务变更日志 / Outbox 中；是否持久化到父记录物理 Schema，由实现评审决定。不能只依赖 Worker 本地时间戳决定跨节点事件顺序。

### 3.4 Embedding 并发与去重

Embedding 只针对唯一父记录的公共语义输入执行，不按来源行数或绑定数执行。

规则：

1. Chunk 内先按 value_key 聚合，之后才生成 Embedding 请求；
2. 多 Task 同时遇到同一个 value_key 时，先做 single-flight / 请求去重；
3. Embedding 去重键使用父级 Embedding 输入的稳定摘要，而不是仅使用 value_key；公共 display / description / synonyms 变化时需要重新生成；
4. 仅新增 / 删除 property_bindings 或更新 property_name / object_type_name 快照，不重新 Embedding；
5. Embedding Batch 和并发请求数分别受控，不能通过增大 Batch 变相创建无限并发请求；
6. 超时、429、503 使用有界重试、指数退避和随机抖动；超过重试上限进入可恢复失败状态；
7. 模型请求失败不能阻塞已完成 Embedding 的其他批次，也不能导致同一值重复生成大量 Future。

核心指标：

~~~text
embedding_input_values
embedding_unique_inputs
embedding_request_count
embedding_batch_size
embedding_inflight
embedding_queue_wait
embedding_latency_p50/p95/p99
embedding_retry_count
embedding_429_count
embedding_503_count
embedding_dedup_hit_rate
~~~

### 3.5 GaussVector 并发写入

GaussVector 写入采用独立 Writer Pool 和独立连接池，禁止与在线查询共用一个无上限连接池。

测试与实现要求：

- Chunk 内先按 value_key 聚合，再批量写入父记录；
- 同一个 value_key 的绑定更新需要在事务内原子 Merge；
- 不同 value_key 可并行分批提交；
- 事务批次大小可配置，记录提交耗时、回滚率、锁等待和 WAL 增量；
- GIN 索引维护与向量索引写入开销分别观测；
- 高扇出父记录更新单独统计 JSONB 重写、TOAST（如适用）、GIN 维护和 WAL 写放大；
- 批量失败时按事务边界回滚并重放，不允许将“部分写入”错误记为 Chunk 成功；
- 通过 EXPLAIN / EXPLAIN ANALYZE 检查 JSONB @> 过滤的 GIN 使用情况，以及 Dense 查询中的过滤实际执行位置。

全量 Staging Generation 可对比“先 Bulk、后建索引”和“先建索引、持续维护”两种方式。增量任务必须测试已有 GIN / 向量索引情况下的持续写入成本。

### 3.6 OpenSearch 并发 Bulk 写入

OpenSearch Writer 使用独立线程池和连接池。Bulk 请求采用操作数与请求字节数双阈值：

~~~text
Flush when:
  action_count >= configured_bulk_size
  OR request_bytes >= configured_bulk_bytes
  OR flush_interval elapsed
~~~

建议首轮对照：

| 参数 | 测试值 |
|---|---|
| Bulk 操作数 | 500、1,000、2,000 |
| Bulk 请求体 | 5 MB、10 MB、15 MB |
| Bulk 并发请求 | 1、2、4、8 |
| Refresh | 默认 / 延迟 Refresh / 发布前 wait_for |
| 单父文档绑定数 | 1、5、20、64、128、256 |

规则：

1. 使用 value_key 作为稳定 _id，重试采用幂等写入；
2. Bulk 响应必须逐 item 检查，不能只检查 HTTP 状态；
3. 只对 429、5xx、超时、连接中断等可重试错误进行有限重试；
4. Mapping 错误、字段类型错误、数据非法等永久错误进入失败清单，不无限重试；
5. 使用指数退避 + 随机抖动，并设置最大重试次数和总重试时间；
6. 不在每个 Bulk 请求后执行 refresh=true；
7. 全量 Staging 导入期间优先使用正常批量写入与适当 Refresh Interval，在 Verify / Publish 前执行必要的可见性确认；
8. Refresh / Segment Merge 对查询的影响需要纳入混合负载测试；
9. 只有可接受短期冗余风险且有可靠重建能力的临时 Staging 环境，才单独评估导入期间减少 Replica 的收益；生产环境不得为了压测吞吐直接关闭必要副本。

OpenSearch Bulk 是部分成功模型：一个请求中部分 item 失败时，其他 item 仍可能成功。因此 Task 记录必须区分成功、可重试失败和永久失败，不能按 Bulk HTTP 200 直接推进全量成功。

### 3.7 双端一致性与 Checkpoint

GaussVector 和 OpenSearch 不是一个分布式事务，不能假设两端写入原子成功。

**全量 FULL_REPLACE：**

~~~text
创建 Staging Generation
  ↓
GaussVector 写入
  ↓
OpenSearch Bulk 写入
  ↓
两端 Count / Sample / 归属校验
  ↓
确认 OpenSearch 文档可搜索
  ↓
原子发布 Active Generation
  ↓
清理旧 Generation
~~~

发布前在线查询继续读取旧 Generation；Staging 数据不对在线查询可见。

**增量 INCREMENTAL：**

- 以 value_key 为业务幂等键；
- 每个 Chunk 生成稳定 chunk_id / event_id；
- GaussVector 与 OpenSearch 分别写入并记录成功状态；
- Chunk 只有在双端均成功、关键字段一致后才能推进 CHECKPOINT；
- 如果一端成功、另一端失败，重试未完成 Chunk；两端写入必须幂等；
- 对同一 value_key 的多次更新，使用 mutation_version / 单键串行化防止旧事件覆盖新事件；
- 双端成功后抽样核对 value、defaultDataValue、property_bindings、父级语义字段和版本。

不能只把 GaussVector 写成功作为任务成功，也不能只把 OpenSearch Bulk HTTP 200 作为任务成功。

---

## 4. 并发查询设计

### 4.1 查询链路

~~~text
Query Request
  ↓
Query Normalize / Entity Linking
  ↓
解析 Value、ObjectType、Property、defaultDataValue 条件
  ↓
构造统一 Binding Filter
  ↓
         ┌────────────────────┐
         │ 并行执行            │
         ├────────────────────┤
         ↓                    ↓
   GaussVector Dense     OpenSearch Keyword/Fuzzy
         ↓                    ↓
   Filtered Candidates   Filtered Candidates
         └─────────┬──────────┘
                   ↓
           按 value_key 对齐
                   ↓
               Weighted RRF
                   ↓
         Unique Parent TopK
                   ↓
       按查询语义返回绑定信息
~~~

Dense 和 Lexical 可以并行执行，但必须使用独立的查询并发配额，避免大量请求同时触发双通道后将后端请求量放大一倍。

### 4.2 查询条件组合

| 编号 | 用户 / Agent 输入 | GaussVector 过滤 | OpenSearch 过滤 | 返回语义 |
|---|---|---|---|---|
| Q1 | value | 无归属过滤 | 父级 value / display / synonyms | 唯一值父记录 + 全部绑定 |
| Q2 | value + object_type | JSONB 包含 object_type_id | Nested object_type_id | 唯一值 + 匹配该 ObjectType 的绑定 |
| Q3 | value + property | JSONB 包含 property_id | Nested property_id | 唯一值 + 匹配该 Property 的绑定 |
| Q4 | value + object_type + property | 同一 JSONB 元素双 ID 条件 | 同一 Nested 元素双 ID 条件 | 唯一值 + 精确绑定 |
| Q5 | value + 多组对象属性 | 组内 AND、组间 OR | Nested bool 组内 AND、组间 OR | 唯一值去重后返回命中绑定 |
| Q6 | value + defaultDataValue | 父记录标量精确过滤 | 父级 keyword term | 父记录编码精确匹配 |
| Q7 | defaultDataValue only | 父记录标量精确查询 | 父级 keyword term | 编码精确查询，不混入 Dense TopK |

重要规则：

- ObjectType ID 与 Property ID 必须在同一绑定元素内匹配；
- Property-only 查询如果 Property ID 不是全局唯一，必须返回所有真实归属，不可猜测 ObjectType；
- defaultDataValue 只在父记录过滤，不能放入 property_bindings；
- Dense / Lexical 两个通道均按 value_key 作为唯一结果身份；
- value-only 查询返回完整绑定列表；明确指定归属时优先返回命中的绑定，减少高扇出父记录的响应体；
- 不能先取全局 Dense TopK 再过滤归属，否则会出现 TopK 填充不足和过滤召回下降。

### 4.3 Dense 检索与归属过滤策略

必须对比以下路径：

| 路径 | 说明 | 目的 |
|---|---|---|
| D1 | GsIVFFLAT 全局 ANN，不带归属过滤 | 纯 Dense 基线 |
| D2 | GsIVFFLAT + JSONB @> | 验证目标版本是否支持有效过滤及其执行位置 |
| D3 | GIN 预过滤 value_key，再在候选集精确 COSINE 排序 | 过滤范围内精确 TopK 基线 |
| D4 | 派生 binding_pair_ids BIGINT[] + GsDiskANN 混合索引 | 验证向量与标量过滤联合执行 |
| D5 | 关系型绑定映射表 + 组合索引预过滤 | 仅作为过滤性能对照 |

D4 的 pair ID 必须由完整 (object_type_id, property_id) 组合映射而来。不能把 object_type_ids[] 和 property_ids[] 分别过滤后 AND，否则会产生跨绑定交叉匹配。

GaussDB 当前集中式 V2.0-10.x GsDiskANN 文档给出：混合索引最多支持 31 个标量字段，数组标量字段最多 2 列，数组元素数量建议不超过 128；不符合支持的字段类型 / 操作符条件时可能退化为索引后过滤，召回率不保证。因此需要特别统计 B_p95、B_max，并将超过 128 的高扇出值单独压测，不能仅凭建索引成功认定性能满足要求。

### 4.4 Keyword / Nested 检索策略

OpenSearch 使用 Nested 保证一组 ObjectType / Property ID 在同一个绑定元素内匹配。

并发查询测试区分：

1. 父级 value / display / synonyms 关键词查询；
2. Nested 单字段过滤；
3. Nested 双 ID 过滤；
4. 多组 Nested 条件 OR；
5. 带 inner_hits 返回命中绑定；
6. 不带 inner_hits，只返回父级文档；
7. 完整读取 property_bindings 的 Source 回传。

inner_hits 只代表当前查询命中的绑定证据，不等于完整绑定列表。需要完整绑定时，从父文档 Source 获取，并单独统计 Source 解析、响应字节和网络耗时。

### 4.5 查询并发隔离

查询侧使用独立的：

- Dense 查询线程池 / Semaphore；
- OpenSearch Search 连接池；
- GaussVector 查询连接池；
- RRF 合并线程池；
- 单请求超时与全局查询截止时间。

建议采用请求级 Deadline：Dense、Lexical 共用同一个请求总截止时间，子查询按剩余时间执行。单通道超时可以按配置降级为另一通道结果，但必须记录 partial_result，不能将部分结果伪装成完整混合召回。

查询资源优先级高于后台全量导入。对后台写入采用限流和 Backpressure；查询并发超过系统可处理能力时应受控排队或快速限流，不允许无界排队造成内存耗尽。

---

## 5. 读写资源隔离与流量治理

### 5.1 资源池隔离

| 资源 | 写入侧 | 查询侧 | 隔离要求 |
|---|---|---|---|
| OAG Executor | Reader / Aggregator / Embedding / Writer | Query Orchestrator / RRF | 不共享无界线程池 |
| Gauss 连接池 | Bulk / Merge / Transaction | JSONB Filter / Dense Query | 分配独立连接配额，查询保留连接 |
| OpenSearch 连接池 | Bulk / Update / Refresh | Search / Inner Hits | 写读请求独立限流 |
| Embedding 客户端 | Batch Request Pool | Query Embedding Pool（如同服务） | 防止索引任务占满模型并发 |
| 队列 | Import / Bulk Queue | Query Queue | 均有界，写入队列可 Backpressure |
| CPU / Memory | 聚合、序列化、Bulk Buffer | 查询解析、ANN、RRF | 设置容器资源限制并监控 GC / Direct Memory |

物理数据库和 OpenSearch 集群仍然共享 CPU、内存和磁盘 IO；应用层连接池隔离不能代替后端资源容量验证。

### 5.2 Backpressure 策略

每个阶段队列设置容量上限，并基于以下信号触发降速：

- 队列长度和排队时长；
- Gauss 事务提交 P95、锁等待、连接池等待；
- OpenSearch Bulk P95、write queue、rejected、429；
- Embedding P95、429 / 503、inflight 数量；
- CPU、Heap、GC、Direct Memory、磁盘 IO；
- 在线查询 P95 / P99 和超时率。

推荐控制方式：

~~~text
下游健康
  → 上游按配置速率生产

下游延迟升高 / 队列达到高水位
  → 降低 Chunk 消费速度
  → 降低 Embedding / Writer 并发
  → 暂停领取新 Chunk

队列下降到低水位且下游恢复
  → 缓慢恢复消费速率
~~~

高低水位和降速比例均为压测调优参数，不在未压测前写死。Backpressure 必须逐级向上游传导，不能通过不断增加队列容量掩盖后端处理能力不足。

### 5.3 OpenSearch 读写资源治理

- 监控 write、search 线程池的 active、queue、rejected；
- 监控 indexing pressure、shard indexing backpressure、search backpressure；
- 观察 Refresh、Merge、Segment 数量及磁盘 IO；
- 全量构建期间可以评估延长 Refresh Interval，但需要测试索引可见性延迟；
- 不在每个 Bulk 后执行强制 Refresh；
- 评估并发写入与搜索资源隔离的可行性；如果集群版本和部署形态支持 Search Replica / 独立 Search Node，再进行专项对照；
- 对 429 和资源拒绝采用限速、退避和重试，不允许客户端立即高并发重试形成重试风暴。

### 5.4 查询保护

- Query 请求设置全局并发上限、单租户配额和超时；
- Dense 与 Lexical 各自设置并发上限，避免每个用户请求无限扇出；
- RRF 只处理有限候选集合，不在合并阶段执行全量排序；
- 大 TopK、多组 OR、超大 inner_hits 需要独立限额；
- 在线查询队列不得与 Bulk Writer 共用；
- 查询拒绝、超时、降级均需要返回明确错误码或 partial 标记。

---

## 6. 性能模型与测试数据设计

### 6.1 核心数据规模定义

| 符号 | 含义 | 统计口径 |
|---|---|---|
| S | 来源记录数 | CSV / MinIO 原始枚举来源行数 |
| N | 唯一枚举值数 | 按 value_key 去重后的父记录数，也是向量数 |
| M | 绑定总数 | 所有父记录 property_bindings 元素数量之和 |
| B_avg | 平均绑定数 | M / N |
| B_p95 | 绑定数 P95 | 单父记录绑定数的 P95 |
| B_max | 最大绑定数 | 单父记录最大绑定数 |
| D | 去重比例 | 1 - N / S |
| F | 归属过滤选择率 | 满足归属条件的唯一父记录数 / N |

必须同时统计 N 和 M。GaussVector 父记录数主要随 N 增长；GIN 项数量、JSONB 体积、OpenSearch Nested 子文档数量、绑定回传成本随 M 增长。

### 6.2 测试数据规模

| 维度 | 建议档位 | 说明 |
|---|---|---|
| N 唯一值数 | 1 万、10 万、50 万、100 万、200 万 | 覆盖小规模、目标规模和容量压力 |
| B_avg | 1、5、20、64、128 | 观察 JSONB / Nested 扇出增长 |
| B_max | 128、256、生产最大值 | 高扇出专项 |
| F 过滤选择率 | 0.1%、1%、10%、50%、80% | 低选择率与高选择率 |
| OR 条件组 | 1、5、20 | 多对象属性条件 |
| TopK | 10、20、50 | 召回深度 |
| 数据分布 | 均匀、Zipf 长尾、高频热点 | 避免仅测均匀随机数据 |
| 重复率 | 低、中、高三档 | 观察跨来源聚合收益和热点 |

不做全笛卡尔积。主矩阵建议使用 N=10 万 / 100 万，B_avg=1 / 5 / 20 / 64；高扇出和 200 万父记录作为专项容量测试。

### 6.3 并发测试维度

| 维度 | 档位 |
|---|---|
| 并发 Index Task | 1、2、4、8 |
| 每 Task Chunk 消费 Worker | 1、2、4、8 |
| Embedding 并发请求 | 1、2、4、8、16（受模型服务上限约束） |
| Gauss Writer 并发 | 1、2、4、8 |
| OpenSearch Bulk 并发 | 1、2、4、8 |
| 查询并发用户 | 1、5、10、20、50 |
| 查询到达速率 | 10、20、50、100 QPS，按环境能力逐级递增 |
| 混合负载 | 1 / 2 / 4 个入库 Task × 10 / 20 / 50 查询并发 |

各并发维度先独立调优，再进行组合压测；不应一开始就将所有线程池调到最大值。

---

## 7. 并发入库性能测试方案

### 7.1 测试目标

1. 确认多 Task 并发是否提高整体 uniqueValues/s 和 bindingPairs/s；
2. 确认 Embedding 并发不会超出模型服务能力；
3. 确认 GaussVector GIN / 向量索引维护不会造成写入吞吐断崖式下降；
4. 确认 OpenSearch Bulk 在高并发下无持续 429、拒绝和堆积；
5. 确认同一 value_key 多来源并发更新不丢失绑定；
6. 确认全量任务与增量任务并发时不会发生 Generation 覆盖或旧数据回放；
7. 确认失败重试、Worker 重启和 Task 恢复后结果正确。

### 7.2 并发入库测试场景

| 编号 | 场景 | 并发方式 | 核心观察 |
|---|---|---|---|
| I01 | 单 Task 全量导入 | 1 Task | 单任务基线吞吐和阶段耗时 |
| I02 | 多 Task 不同 value_key | 2 / 4 / 8 Task | 总吞吐、资源利用率、扩展效率 |
| I03 | 多 Task 相同 value_key、不同绑定 | 同一个值由多个 Task 同时写入 | 是否丢绑定、重复绑定、行锁竞争 |
| I04 | 多 Task 同一绑定重复 UPSERT | 相同 value_key + binding | 幂等性、Embedding 去重、重复写 |
| I05 | 热点 value_key 更新 | 少量高频值被持续更新 | Keyed Queue、锁等待和热点退化 |
| I06 | 不同 value_key 均匀写入 | 高基数随机值 | 最大并行吞吐 |
| I07 | 高扇出父记录更新 | B_avg / B_max 逐档增加 | JSONB 重写、GIN 维护、Nested 父文档重写 |
| I08 | 增量 UPSERT + DELETE 并发 | 多 Task 更新同一父记录 | 更新顺序、墓碑、旧事件重放 |
| I09 | 多本体并行全量构建 | 不同 ontology_id | 资源隔离和租户公平性 |
| I10 | 同一本体两个 FULL_REPLACE | 两个全量 Task 同时提交 | Generation 发布锁、任务冲突处理 |
| I11 | FULL_REPLACE + INCREMENTAL | 同一本体并发 | 增量是否丢失，是否排队或重放到 Staging |
| I12 | Gauss 成功、OpenSearch 失败 | 人工注入 Bulk 失败 | Chunk 不提前完成，双端重试 |
| I13 | OpenSearch 成功、Gauss 失败 | 人工注入事务失败 | 双端最终一致和幂等重放 |
| I14 | Worker / Pod 中途重启 | 写入中、Checkpoint 前后终止 | 恢复位置、重复写和数据完整性 |
| I15 | Embedding 服务限流 | 429 / 503 / Timeout | 限流、退避、队列长度和恢复能力 |

### 7.3 并发入库执行步骤

每组测试按以下步骤执行：

1. 初始化相同规模的空 Staging Generation；
2. 记录数据库、OpenSearch、Embedding 服务的资源基线；
3. 运行 1 Task，测得单任务基线；
4. 逐步提升到 2、4、8 Task；
5. 在固定并发度下分别测试不同 Chunk / Batch / Bulk 参数；
6. 加入同 value_key 冲突、热点值和高扇出数据；
7. 加入在线查询负载，进入读写混合测试；
8. 完成导入后执行 Count、Sample、Binding Set、编码一致性校验；
9. 记录吞吐、P50 / P95 / P99、资源、错误和重试；
10. 每个配置至少重复 3 轮，取中位数并保留最差轮次。

### 7.4 全量索引构建顺序对照

| 编号 | 顺序 | 适用场景 | 测试目标 |
|---|---|---|---|
| A1 | 建表 → 建 GIN / 向量索引 → Bulk 写入 | 增量或必须持续可检索的场景 | 测量索引持续维护成本 |
| A2 | 建表 → Bulk 写入 → 创建 GIN / 向量索引 → OpenSearch Refresh / Merge → Verify | FULL_REPLACE Staging Generation | 测量离线批量构建效率 |

对比全量总耗时、在线查询可用性、索引大小、WAL、CPU、磁盘 IO 和失败恢复成本。不能只比较 Bulk 写入阶段耗时。

### 7.5 入库指标

~~~text
source_rows_total
source_rows_per_second
unique_values_total
unique_values_per_second
binding_pairs_total
binding_pairs_per_second
jsonb_aggregation_duration
jsonb_serialization_duration
embedding_queue_wait
embedding_inflight
embedding_requests_per_second
embedding_dedup_hit_rate
gauss_bulk_rows_per_second
gauss_transaction_duration
gauss_row_lock_wait
gin_index_maintenance_duration
opensearch_bulk_docs_per_second
opensearch_bulk_bytes
opensearch_bulk_duration
opensearch_bulk_rejected
opensearch_item_failure
refresh_duration
segment_merge_duration
checkpoint_duration
task_total_duration
retry_count
queue_depth
backpressure_duration
~~~

### 7.6 入库结果判定

- 同一 value_key 最终只有一个父记录；
- 同一 (value_key, object_type_id, property_id) 只有一个有效绑定；
- 并发合并后绑定集合与源数据集合完全一致；
- defaultDataValue 在父记录级一致，不允许最后写入覆盖冲突；
- 绑定变化不触发无效 Embedding；
- 同一父级语义输入在并发任务下只产生一次有效 Embedding 结果；
- 失败 Chunk 可重放，不丢数据、不重复创建父记录；
- 两端写入部分成功后最终能够收敛；
- 高水位触发 Backpressure，队列和内存不会无界增长；
- 记录 2 / 4 / 8 Task 的整体吞吐提升率和资源成本，判断实际并发扩展效率。

---

## 8. 并发查询性能测试方案

### 8.1 测试目标

1. 评估不同查询并发下 Dense、Lexical、RRF 的吞吐和延迟；
2. 评估 JSONB GIN 过滤在不同选择率和绑定数量下的查询性能；
3. 评估 OpenSearch Nested 查询、inner_hits 和完整绑定回传的成本；
4. 验证过滤范围内的唯一父记录 TopK 填充率和召回率；
5. 评估高并发下 GaussVector 与 OpenSearch 的资源竞争；
6. 确认查询线程池、连接池和请求超时能够限制资源放大。

### 8.2 查询测试场景

| 编号 | 查询场景 | 过滤条件 | 重点指标 |
|---|---|---|---|
| Q01 | Value-only | 无归属过滤 | Dense / Lexical 基线 |
| Q02 | Value + ObjectType | object_type_id | JSONB / Nested 单字段过滤 |
| Q03 | Value + Property | property_id | Property 过滤和跨 ObjectType 归属 |
| Q04 | Value + ObjectType + Property | 同一绑定元素双 ID | 精确归属、过滤召回 |
| Q05 | Value + 多组 ObjectType / Property | 组内 AND、组间 OR | 多条件查询扩展 |
| Q06 | Value + defaultDataValue | 父记录编码 term / 等值过滤 | 标量精确过滤 |
| Q07 | defaultDataValue-only | 只按编码 | 精确查询，不走语义 TopK |
| Q08 | 高扇出父记录查询 | B_max 128 / 256 / 生产最大值 | Source 回传和响应大小 |
| Q09 | 高选择率过滤 | F=50% / 80% | GIN 是否退化为顺序扫描 |
| Q10 | 低选择率过滤 | F=0.1% / 1% | GIN 过滤效率 |
| Q11 | 高 OR 组数 | 5 / 20 组 | Nested / JSONB 组合条件成本 |
| Q12 | 高 TopK | K=50 | 候选数量、RRF 和响应序列化 |

### 8.3 查询并发执行方式

并发用户档位：1、5、10、20、50。

查询到达速率档位：10、20、50、100 QPS，逐级压测，达到错误率、超时或资源水位阈值时停止继续加压。

每个场景：

- 预热 5 分钟；
- 稳态采样 20 分钟；
- 至少重复 3 轮；
- 分别执行冷缓存和预热缓存；
- 同时记录客户端端到端耗时和服务端各阶段耗时；
- 采用固定到达速率压测和固定并发用户压测两种模型，避免仅使用闭环压测掩盖排队延迟；
- 记录请求分布、TopK、过滤选择率和命中绑定数，保证不同轮次可比较。

### 8.4 Dense / Lexical / RRF 分阶段测量

每个 Query 至少记录：

~~~text
query_parse_duration
query_embedding_duration
gauss_connection_wait
jsonb_filter_duration
dense_ann_duration
dense_candidate_count
dense_filtered_recall_at_k
dense_topk_fill_rate
opensearch_connection_wait
nested_filter_duration
keyword_fuzzy_duration
inner_hits_duration
parent_source_fetch_duration
lexical_candidate_count
rrf_merge_duration
unique_value_key_count
binding_expansion_duration
response_serialize_duration
end_to_end_duration
~~~

必须分别测量 Dense 和 Lexical 单通道、双通道并行、RRF 合并三个阶段，不能只记录一个总耗时。

### 8.5 TopK 正确性测试

以过滤范围内精确 COSINE TopK 为 Ground Truth：

~~~text
FilteredRecall@K
= ANN 返回 TopK 与过滤范围精确 TopK 的交集数量
  / min(K, 过滤范围内可用唯一值数量)

FilteredTopKFillRate
= 实际返回的唯一 value_key 数量
  / min(K, 过滤范围内可用唯一值数量)

UniqueParentHitRate
= 去重后的 value_key 数量 / 原始命中数量
~~~

当过滤范围内可用唯一值数量不少于 K 时，初始调优目标：

- FilteredRecall@K >= 95%；
- FilteredTopKFillRate >= 95%；
- 同一 value_key 不因多个 property_bindings 重复占用 TopK；
- 错误绑定组合误命中率为 0。

如果 ANN 过滤在 TopK 之后执行，必须将其标记为后置过滤路径，不能以最终 SQL 有 WHERE 条件作为过滤下推成功的证据。

---

## 9. 并发入库与并发查询混合负载测试

### 9.1 测试目的

纯写入和纯查询测试只能分别说明单侧能力，不能代表实际运行环境。必须在导入任务持续运行时同时发起查询，评估资源争抢对在线服务的影响。

### 9.2 混合负载矩阵

| 编号 | 并发入库 Task | 查询并发 | 数据状态 | 目的 |
|---|---:|---:|---|---|
| M01 | 0 | 10 | 稳态数据 | 查询基线 |
| M02 | 1 | 10 | 全量构建 | 单任务对查询影响 |
| M03 | 2 | 10 | 全量构建 | 当前建议并发配置 |
| M04 | 2 | 20 | 全量构建 | 中等查询压力 |
| M05 | 2 | 50 | 全量构建 | 高并发查询保护 |
| M06 | 4 | 20 | 全量构建 | 写入并发扩展 |
| M07 | 4 | 50 | 全量构建 | 高压读写竞争 |
| M08 | 2 | 20 | 增量 UPSERT / DELETE | 增量更新对查询影响 |
| M09 | 2 | 50 | 高扇出绑定更新 | JSONB / Nested 写放大影响 |
| M10 | 2 | 20 | Refresh / Merge 高峰 | OpenSearch 后台任务竞争 |
| M11 | 2 | 20 | Embedding 延迟 / 限流 | 上游排队和 Backpressure |
| M12 | 2 | 20 | Gauss / OpenSearch 部分失败 | 查询稳定性与恢复 |

### 9.3 混合负载重点观察

1. 查询 P95 / P99 是否随导入并发上升而明显恶化；
2. Dense 查询是否受到 Gauss GIN 维护、向量索引写入和磁盘 IO 影响；
3. OpenSearch Search 是否受到 Bulk、Refresh、Merge 和 write queue 的影响；
4. Query 连接池是否被后台 Writer 占满；
5. Embedding 是否与 Query Embedding 争抢模型服务并发；
6. Bulk 429 / Gauss 锁等待是否引发重试风暴；
7. Backpressure 是否能降低写入速度并恢复查询延迟；
8. FULL_REPLACE Staging 构建时，查询是否始终读取旧 Active Generation；
9. 发布切换期间是否出现查询短暂无数据或两端 Generation 不一致。

### 9.4 混合负载性能计算

~~~text
Query P95 Degradation
= P95(mixed read/write) / P95(read-only baseline)

Query P99 Degradation
= P99(mixed read/write) / P99(read-only baseline)

Ingest Throughput Retention
= ingest throughput under mixed load
  / ingest throughput under write-only baseline

Concurrent Ingest Speedup
= aggregate throughput at C concurrent tasks
  / throughput at 1 task

Concurrent Ingest Efficiency
= Concurrent Ingest Speedup / C
~~~

这些指标用于判断资源隔离是否有效、并发扩展是否接近线性，以及为在线查询保留资源后入库吞吐损失多少。不能仅以总吞吐提升判断系统成功。

---

## 10. 故障注入与恢复测试

| 编号 | 故障注入 | 验证内容 | 通过条件 |
|---|---|---|---|
| F01 | Embedding 返回 429 / 503 | 限流、退避、请求去重 | 不产生无界重试和重复向量 |
| F02 | Gauss 写入超时 | 事务结果未知时的幂等恢复 | 不重复父记录、不丢绑定 |
| F03 | OpenSearch Bulk 部分 item 失败 | item 级结果识别和重试 | 成功项不反复写，失败项可恢复 |
| F04 | OpenSearch 返回 429 | Bulk 降速、退避和队列控制 | 不形成重试风暴 |
| F05 | Gauss 与 OpenSearch 一端成功、一端失败 | 双端一致性恢复 | CHECKPOINT 不提前完成 |
| F06 | Worker / Pod 在写入中退出 | 任务恢复与 Chunk 重放 | 最终绑定集合完整 |
| F07 | 同一 value_key 多 Pod 并发写 | 行锁 / 版本保护 | 不发生 Lost Update |
| F08 | UPSERT 与 DELETE 乱序 | mutation_version / tombstone | 旧事件不能复活已删除绑定 |
| F09 | FULL_REPLACE 发布前失败 | Active Generation 保护 | 旧 Generation 仍可查询 |
| F10 | FULL_REPLACE 与 INCREMENTAL 并发 | 变更排队 / 日志重放 | 增量不丢失 |
| F11 | 查询期间 Refresh / Merge | 在线查询稳定性 | 查询可用、延迟可观测 |
| F12 | 查询线程池或连接池耗尽 | 受控限流 | 不发生进程级 OOM |

所有故障测试完成后，执行全量对账：

- 父记录总数；
- 唯一 value_key 集合；
- 每个 value_key 的 property_bindings 集合；
- defaultDataValue；
- 向量维度和向量输入版本；
- OpenSearch 父文档数；
- 双端 value_key 差集；
- Task / Chunk / event_id 的成功与失败状态。

---

## 11. 性能指标与可观测性

### 11.1 入库指标

| 指标 | 含义 | 维度 |
|---|---|---|
| source_rows_per_second | 来源行处理吞吐 | Task / Tenant / Ontology |
| unique_values_per_second | 唯一父记录生成吞吐 | Task / Generation |
| binding_pairs_per_second | 绑定处理吞吐 | Task / Generation |
| task_queue_wait | Task 排队时间 | Task |
| stage_queue_depth | 阶段队列长度 | Stage / Worker |
| embedding_inflight | Embedding 在途请求 | Model |
| embedding_latency_p95 | Embedding P95 | Model |
| embedding_dedup_hit_rate | Embedding 去重命中率 | Ontology |
| gauss_write_latency_p95 | Gauss 写入 P95 | Writer |
| gauss_row_lock_wait | 父记录锁等待 | value_key hash bucket |
| gin_index_size_bytes | GIN 索引大小 | Ontology / Generation |
| gin_maintenance_duration | GIN 写入维护耗时 | Writer |
| opensearch_bulk_latency_p95 | Bulk P95 | Index / Shard |
| opensearch_bulk_rejected | Bulk 拒绝次数 | Node / Index |
| opensearch_item_failure | Bulk item 失败数 | Error Code |
| refresh_merge_duration | Refresh / Merge 耗时 | Index |
| checkpoint_duration | Checkpoint 耗时 | Task |
| retry_count | 重试次数 | Stage / Error Code |
| backpressure_duration | Backpressure 持续时间 | Stage |

### 11.2 查询指标

| 指标 | 含义 | 维度 |
|---|---|---|
| query_qps | 查询吞吐 | Query Type |
| query_p50 / p95 / p99 | 端到端延迟 | Query Type / Tenant |
| dense_latency | Dense 耗时 | Filter Type |
| lexical_latency | Lexical 耗时 | Query Type |
| jsonb_filter_latency | JSONB 过滤耗时 | Filter Selectivity |
| nested_filter_latency | Nested 过滤耗时 | Filter Type |
| inner_hits_latency | inner_hits 耗时 | Query Type |
| rrf_latency | RRF 合并耗时 | Candidate Count |
| filtered_recall_at_k | 过滤后召回率 | K / Filter Type |
| filtered_topk_fill_rate | 过滤后 TopK 填充率 | K / Filter Type |
| unique_parent_hit_rate | 唯一父记录命中比例 | Query Type |
| response_payload_bytes | 响应体大小 | Binding Count |
| query_timeout_count | 查询超时次数 | Query Type |
| query_partial_result_count | 单通道降级次数 | Channel |

### 11.3 资源指标

- OAG Pod CPU、Memory、Heap、Direct Memory、GC、线程数、线程池队列；
- Gauss CPU、内存、连接数、事务提交、锁等待、Buffer 命中、磁盘 IO、WAL；
- GIN 索引大小、向量索引大小、表 / TOAST 大小；
- OpenSearch JVM Heap、CPU、磁盘 IO、写线程池、搜索线程池、队列、Rejected、Indexing Pressure、Refresh、Merge、Segment；
- Embedding 服务 QPS、并发、响应延迟、429 / 503；
- 网络吞吐、请求体大小、响应体大小和重试流量。

### 11.4 指标标签治理

可使用的低基数标签：

~~~text
tenant_id (按监控系统脱敏策略)
ontology_id (必要时映射为受控 ID)
generation
task_stage
writer_type
query_type
filter_type
error_code
backend
~~~

禁止将原始 value、value_key、完整 property_bindings 或用户问题直接作为 Metric Label，避免高基数指标导致监控系统内存和存储膨胀。需要定位单条数据时使用 Trace / Log 中的脱敏标识。

---

## 12. 性能验收标准

### 12.1 数据正确性

| 验收项 | 目标 |
|---|---:|
| 同一 value_key 父记录重复数 | 0 |
| 同一父记录重复绑定数 | 0 |
| 并发绑定丢失数 | 0 |
| 错误 ObjectType / Property 交叉匹配 | 0 |
| defaultDataValue 冲突被静默覆盖 | 0 |
| 双端最终 value_key 差异 | 0 |
| 双端最终绑定集合差异 | 0 |
| 失败 Chunk 重放后重复数据 | 0 |
| 绑定增删触发无效 Embedding | 0 |

### 12.2 检索正确性

| 验收项 | 初始目标 |
|---|---:|
| Filtered Recall@K | >= 95% |
| Filtered TopK Fill Rate | >= 95% |
| 唯一父记录重复占位 | 0 |
| 双 ID 交叉误命中 | 0 |
| 编码父级过滤错误 | 0 |

Recall 和 Fill Rate 的分母均为过滤范围内可用的唯一 value_key 数量与 K 的较小值。

### 12.3 并发和稳定性

| 验收项 | 建议判定 |
|---|---|
| 多 Task 并发 | 记录 1 / 2 / 4 / 8 Task 的吞吐、扩展效率和资源成本；确认当前默认 2 Task 配置稳定 |
| 同 value_key 并发 | 不丢绑定、不覆盖编码、不发生旧版本复活 |
| 查询并发 | 1 / 5 / 10 / 20 / 50 并发下记录 P50 / P95 / P99、QPS、错误率 |
| 混合读写 | 与只读基线比较 P95 / P99 退化；建议将 P95 不超过基线 1.5 倍作为首轮目标，最终由业务 SLA 确认 |
| 错误率 | 稳态压测建议 <= 0.1%；可恢复的后端瞬时错误单独统计 |
| 队列与内存 | 队列有界，内存无持续增长，Backpressure 能够生效 |
| 故障恢复 | 失败任务可重放，最终双端数据一致 |
| 在线可用性 | FULL_REPLACE 构建期间旧 Generation 保持可查询，发布切换无空窗 |

上述 1.5 倍、0.1% 是本专项首轮建议门限，不替代正式生产 SLA。绝对延迟目标必须结合部署规格、实际查询复杂度和项目验收要求确认。若当前 OAG 端到端验收仍采用 10 QPS / 3s，应将该负载加入混合压测，但需要分别报告 Enum 检索耗时与完整子图检索耗时，不能混为同一指标。

### 12.4 入库性能判定

不预设多 Task 吞吐必须线性增长。通过以下指标判断并发收益：

- 总吞吐是否提升；
- 单 Task 吞吐是否合理下降；
- Embedding、Gauss、OpenSearch 是否出现独立瓶颈；
- 资源利用率是否趋于饱和；
- 是否因锁竞争、Bulk Rejected、Refresh / Merge 导致吞吐反降；
- 2 Task 是否能在在线查询目标内稳定运行；
- 4 / 8 Task 是否只是增加排队和重试而没有有效吞吐收益。

最终选取“总吞吐、在线查询延迟、错误率、资源成本”综合最优的并发参数，而不是单纯选择最大并发数。

---

## 13. 推荐首轮压测执行计划

### 阶段一：单链路基线

| 顺序 | 测试项 | 输出 |
|---|---|---|
| 1 | 单 Task、无在线查询全量入库 | 单任务吞吐和阶段耗时 |
| 2 | 单查询并发、只读 | 查询基线 |
| 3 | Gauss GIN / 向量过滤对照 | 执行计划、索引大小、过滤延迟 |
| 4 | OpenSearch Nested / Bulk 对照 | Nested 查询、Bulk、Refresh、Merge 指标 |

### 阶段二：并发能力

| 顺序 | 测试项 | 输出 |
|---|---|---|
| 5 | 2 / 4 / 8 个 Task 并发 | 总吞吐、扩展效率 |
| 6 | 同 value_key 多 Task 并发 | Lost Update、锁等待、热点数据表现 |
| 7 | Embedding / Gauss / OpenSearch 分别增加并发 | 阶段瓶颈和推荐并发度 |
| 8 | 1 / 5 / 10 / 20 / 50 查询并发 | QPS、P95 / P99、错误率 |

### 阶段三：读写混合与稳定性

| 顺序 | 测试项 | 输出 |
|---|---|---|
| 9 | 2 Task + 10 / 20 / 50 查询并发 | 在线查询退化比例 |
| 10 | 4 Task + 20 / 50 查询并发 | 高压资源竞争 |
| 11 | 高扇出 JSONB 更新 + Nested 查询 | 高扇出退化拐点 |
| 12 | 429 / 503 / 超时 / Pod 重启 / 部分成功 | 故障恢复与最终一致性 |
| 13 | 2～4 小时持续混合压测 | 内存、队列、Segment、连接和延迟稳定性 |

每轮预热 5 分钟、采样 20 分钟、重复 3 轮；长稳测试不少于 2 小时。实际执行时间可以根据环境容量调整，但所有对照组必须使用相同时间窗口和数据分布。

---

## 14. 最终调优输出与报告模板

### 14.1 入库测试结果

| 测试配置 | Task 并发 | Chunk | Embedding Batch | Gauss Bulk | OS Bulk | 来源行/s | 唯一值/s | 绑定/s | 总耗时 | CPU / Memory |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 基线 | 1 | 20,000 | 64 | 1,000 | 1,000 | 待测 | 待测 | 待测 | 待测 | 待测 |
| 并发 A | 2 | 20,000 | 64 | 1,000 | 1,000 | 待测 | 待测 | 待测 | 待测 | 待测 |
| 并发 B | 4 | 20,000 | 64 | 1,000 | 1,000 | 待测 | 待测 | 待测 | 待测 | 待测 |
| 并发 C | 8 | 20,000 | 64 | 1,000 | 1,000 | 待测 | 待测 | 待测 | 待测 | 待测 |

### 14.2 查询测试结果

| 查询场景 | 查询并发 | QPS | P50 | P95 | P99 | Filtered Recall@K | Fill Rate | Error Rate |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Value-only | 10 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |
| Value + ObjectType | 10 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |
| Value + Property | 10 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |
| Value + ObjectType + Property | 10 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |
| 多组 OR | 10 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |

### 14.3 混合负载结果

| 入库 Task 并发 | 查询并发 | 查询 QPS | 只读 P95 | 混合 P95 | P95 退化倍数 | 入库吞吐保留率 | 错误率 |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 10 | 待测 | 待测 | - | 1.0 | - | 待测 |
| 2 | 10 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |
| 2 | 20 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |
| 2 | 50 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |
| 4 | 20 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |
| 4 | 50 | 待测 | 待测 | 待测 | 待测 | 待测 | 待测 |

### 14.4 最终需要给出的结论

1. 推荐 maxConcurrentTasks；
2. 推荐每个阶段的 Worker / Semaphore 并发；
3. 推荐 Chunk Rows、Embedding Batch、Gauss Bulk Size、OpenSearch Bulk Size / Bytes；
4. 推荐 GIN 操作符类和向量索引路径；
5. 是否需要 binding_pair_ids 派生字段或独立映射表；
6. JSONB 平均 / P95 / 最大绑定数的性能拐点；
7. OpenSearch Nested 的容量和查询拐点；
8. 读写混合情况下在线查询可承受的最大入库并发；
9. 连接池、线程池、队列和 Backpressure 配置；
10. 故障恢复、重试和双端一致性结论。

---

## 15. 推荐首轮配置与调优顺序

### 15.1 首轮基线配置

~~~yaml
oag:
  indexBuild:
    import:
      maxConcurrentTasks: 2

    chunk:
      rows: 20000

    embedding:
      batchSize: 64
      maxConcurrentRequests: configurable

    writer:
      vectorBulkSize: 1000
      openSearchBulkSize: 1000
      openSearchBulkBytes: 10mb
      maxConcurrentVectorBulk: configurable
      maxConcurrentOpenSearchBulk: configurable
      backpressureEnabled: true

    checkpoint:
      persistOnlyAfterBothStoresCommitted: true
      replayIncompleteChunk: true

  query:
    maxConcurrentRequests: configurable
    dense:
      maxConcurrentRequests: configurable
    lexical:
      maxConcurrentRequests: configurable
    deadlineMs: configurable
    partialResultEnabled: true
~~~

配置值为测试起点。maxConcurrentRequests、连接池大小和队列容量必须根据后端实际承载能力测得，不应直接配置为 CPU 核数的固定倍数。

### 15.2 调优顺序

建议按以下顺序逐层调优：

1. **先保证正确性**：完成 value_key 聚合、原子 Merge、编码校验、版本保护和幂等重放；
2. **再测单阶段能力**：分别测 Reader、Normalizer、Embedding、Gauss Writer、OpenSearch Writer；
3. **再测任务并发**：从 1 → 2 → 4 → 8，确定整体吞吐拐点；
4. **再测查询并发**：从 1 → 5 → 10 → 20 → 50，确定查询侧承载能力；
5. **再做混合负载**：为查询预留连接和线程资源，调节写入 Backpressure；
6. **最后做长稳与故障测试**：验证队列、内存、重试、索引 Merge 和双端一致性。

禁止同时将 Task、Embedding、Gauss Bulk、OpenSearch Bulk、查询并发全部调高。应一次只调整一类变量，并保留上一轮基线。

---

## 16. 参考资料

### 16.1 关联内部设计

- [OAG 本体锚点语义检索与向量索引设计方案](./OAG本体锚点语义检索与向量索引设计方案.md)
  - §2.4 Enum Value 唯一父记录与 property_bindings 设计
  - §2.4.7 多条件混合检索逻辑
  - §2.4.8 JSONB 绑定存储的性能分析与测试方案
  - §3.5 索引任务状态机与幂等
  - §3.6 Import Pipeline、FULL_REPLACE、INCREMENTAL 和 Checkpoint
  - §7.2 Index Build / Semantic Retrieval 配置

### 16.2 GaussDB / GaussVector

- [GaussDB GsDiskANN 向量标量混合索引](https://support.huaweicloud.com/intl/zh-cn/centralized-vector-devg-v10-gaussdb/gaussdb-80-0012.html)
- [GaussDB 向量数据库常见问题与索引约束](https://support.huaweicloud.com/centralized-vector-devg-v10-gaussdb/gaussdb-80-0018.html)
- [GaussDB JSONB 操作符与 GIN 操作符类](https://support.huaweicloud.com/intl/zh-cn/centralized-ref-v10-gaussdb/gaussdb-38-0052.html)
- [GaussDB CREATE INDEX](https://support.huaweicloud.com/intl/zh-cn/centralized-ref-v10-gaussdb/gaussdb-38-0258.html)

### 16.3 OpenSearch

- [Bulk API](https://docs.opensearch.org/latest/api-reference/document-apis/bulk/)
- [Indexing Speed Tuning](https://docs.opensearch.org/latest/tuning-your-cluster/performance-tuning/indexing-speed/)
- [Thread Pool Settings](https://docs.opensearch.org/latest/install-and-configure/configuring-opensearch/thread-pool-settings/)
- [Managing Cluster Resource Usage](https://docs.opensearch.org/latest/tuning-your-cluster/)
- [Concurrency Limits](https://docs.opensearch.org/latest/tuning-your-cluster/load-protection/concurrency-limits/)
- [Separating Index and Search Workloads](https://docs.opensearch.org/latest/tuning-your-cluster/separate-index-and-search-workloads/)
- [Nested Field Type](https://docs.opensearch.org/latest/field-types/nested/)
- [Inner Hits](https://docs.opensearch.org/latest/search-plugins/searching-data/inner-hits/)

> 说明：GaussDB / GaussVector 和 OpenSearch 的索引能力、线程池、数组过滤及资源治理均存在版本差异。上述资料用于确定测试边界和配置候选项，最终以当前部署版本的产品文档、执行计划和实测结果为准。
