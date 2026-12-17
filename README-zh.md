# SemWeaver

**面向 AI Agent 的可编程语义层与可组合混合推理引擎**  
*Programmable Semantics for AI Agents*

> **项目状态：架构设计 / 拟开源。** 本 README 描述拟实现的能力与目标 API，代码片段为设计示例，**不是已发布、可直接运行的 SDK**。`SemWeaver` 为暂定名称，发布前需核验仓库、包名和商标。
>
> English: [README.md](README.md) · 中文：[README.zh-CN.md](README.zh-CN.md)

## 为什么做 SemWeaver？

企业知识散落在数据表、指标、API、时序点位、文档和专家经验中。传统语义层能帮助 Agent 生成正确的 SQL，却难以将复杂规则沉淀为可复用的程序；传统本体 / 专家系统有严格逻辑，但知识形式化成本高；完全由 LLM 临时推理则难以重复、测试和溯源。

**SemWeaver 把语义变成可编程、可组合、可验证的资产：**

- **自然语言 + 代码双表示。** 自然语言长期保留，用于业务解释、混合检索、程序生成、测试和语义校验；Prolog / TypeScript 等提供可执行实现。
- **统一 Predicate（谓词）接口。** 谓词可以由 Prolog、JS/TS FaaS、SQL/Metric、API 或 LLM Agent 实现。
- **Prolog 可组合推理。** 通过统一、回溯、递归及规则组合，把小型语义积木构成新的业务逻辑。
- **Agent 在运行时合成逻辑。** 对尚未形式化的规则，Agent 可以直接判断，或者基于已有谓词临时生成 Prolog；经过测试和审核后沉淀下来。
- **分层可解释性。** 保存逻辑依赖、数据证据、外部函数结果与 Agent 的 `reason`，并标记哪些属于形式化证明、哪些属于模型判断。
- **复用现有数据基础设施。** 数据保留在 PostgreSQL、DuckDB、时序系统和 API 中，不要求统一迁移到 RDF 图数据库。

## 一个例子：自然语言规则变成可组合谓词

已有两个 TypeScript 能力：获取设备当前温度、查询历史温度。业务专家提出：

> “设备在最近十分钟内，每秒温度都超过 100℃，就判定为持续高温；缺少任何必要采样时不能判定为正常或异常。”

Agent 检索现有函数和谓词，生成候选 Prolog：

```prolog
% 依赖：temperature_history/4 返回时间戳、温度和质量标记
% complete_second_samples/3 校验 [Start, End) 内的样本覆盖与有效性
continuous_temperature_above(Device, Start, End, Threshold) :-
    temperature_history(Device, Start, End, Samples),
    complete_second_samples(Samples, Start, End),
    forall(member(sample(_, Temp, valid), Samples), Temp > Threshold).

temperature_too_high(Device, Now) :-
    Start is Now - 600,
    continuous_temperature_above(Device, Start, Now, 100).
```

真实实现必须明确区间边界、时间戳对齐、迟到数据和未知状态。以上是**正向成功条件的简化片段**，完整契约不应把无数据、超时或数据质量问题等同于 `false`。

后续 Agent 可以继续组合：

```prolog
potentially_affected_order(Order, Now) :-
    temperature_too_high(Device, Now),
    task_uses_equipment(Task, Device),
    task_belongs_to_order(Task, Order).
```

结果是“**满足规则的潜在受影响订单**”，不是已经证实的交付延误。临时规则成功执行后，可以保存为候选语义，经验证再发布为正式谓词。

## 架构一览

```mermaid
flowchart TB
    U[用户 / 应用 / 监控事件] --> A[Reasoning Agent]
    DOC[文档 / 专家规则] --> C[Semantic Compiler Agent]
    C --> REG[Semantic & Predicate Registry]
    A --> FIND[语义检索 + 可组合谓词发现]
    REG <--> FIND
    FIND --> SYN[临时 Prolog 合成 / 测试]
    SYN --> R[Hybrid Reasoning Runtime]
    A --> R
    REG --> R
    R --> P[SWI-Prolog]
    R --> N[Node.js JS/TS FaaS]
    R --> D[Data / SQL / Metric Adapters]
    R --> L[LLM-backed Agent Predicate]
    N --> SERVICES[数据服务 / API / 自定义计算]
    D --> SERVICES
    L --> SERVICES
    P --> E[Proof & Evidence DAG]
    N --> E
    D --> E
    L --> E
    E --> A
    SYN --> V[验证 / 审核 / 版本发布]
    V --> REG
```

### 三个协作层

| 层 | 核心资源 | 职责 |
|---|---|---|
| **数据语义与查询层** | Dataset、Field、Dimension、Metric、DataRelationship、Grain | 数据映射、Join 路径、基数、聚合语义、正确 SQL / 指标查询 |
| **可编程业务语义层** | EntityType、Knowledge、Predicate、Implementation | 轻量实体/关系、自然语言双表示、规则代码与依赖 |
| **Agent–Prolog 混合推理层** | Compiler、Resolver、Session、Proof DAG | 谓词检索、动态程序合成、逻辑求解、Agent 判断、解释与沉淀 |

**数据关系不等于推理关系。** `order.id = order_item.order_id` 是 SQL Join 关系，应由数据语义层管理，以防止错误 Join 和重复计量；“设备异常可能影响订单”是业务推导，应由 Prolog 规则表达。语义查询可参考 Apache Ossie 的数据模型思路，但 SemWeaver **不是 Apache Ossie 的官方实现或兼容性声明**；复杂 `derived_by` / `requires` 式规则不再另造一套 DSL，优先交给 Prolog。

## 统一谓词：一个语义身份，多种执行方式

每个 Predicate 有稳定的 ID、自然语言定义、签名、类型、参数模式、来源、版本、依赖、适用范围和验证状态。实现可选：

| 实现 | 主要用途 | 需要特别约束 |
|---|---|---|
| `prolog` | 逻辑组合、递归、关系查询、规则推导 | 终止性、Tabling、执行预算 |
| `javascript` / `typescript` | API、复杂计算、npm 库、业务函数 | 隔离、超时、回溯副作用 |
| `sql` / `metric` | 数据事实、指标与聚合 | Join、时间、数据快照、缺失值 |
| `agent` | 尚未形式化的自然语言判断 | 证据、未知/冲突、判断可靠性 |
| `hybrid` | 多种实现组合 | 来源标记、执行策略、语义边界 |

### 谓词契约示例（拟议 Schema）

```yaml
id: equipment.temperature_high
name: temperature_high
description: 判断设备在给定窗口内是否持续高于阈值
parameters:
  - {name: device, type: Equipment, mode: in}
  - {name: start, type: Timestamp, mode: in}
  - {name: end, type: Timestamp, mode: in}
  - {name: threshold, type: Celsius, mode: in}
result: {kind: verdict, values: [true, false, unknown, conflict]}
semantics:
  interval: "[start,end)"
  missing_data: unknown
  comparison: strict_greater_than
implementation:
  kind: prolog
  entry: temperature_high/4
validation: candidate
```

返回 `unknown` 不是普通 Prolog goal 失败，应由显式结果项、异常路径或带状态的谓词处理；`conflict` 表示证据冲突，也不自动等同于形式逻辑矛盾。

## Node.js / TypeScript 轻量 FaaS

为了降低 Prolog 的学习门槛，SemWeaver 将提供 **Node.js 常驻函数运行时**，供开发者通过 JS/TS 编写基础谓词和业务计算逻辑，而不必掌握 Prolog。

### TypeScript 业务函数（拟议 API）

```typescript
// functions/temperature.ts
import type { FunctionContext } from "@semweave/sdk";

export async function temperatureHistory(
  device: string,
  start: number,
  end: number,
  ctx: FunctionContext
) {
  return ctx.timeseries.history({
    entity: device,
    metric: "bearing_temperature",
    start,
    end
  });
}

export async function currentTemperature(
  device: string,
  ctx: FunctionContext
): Promise<number> {
  const reading = await ctx.metrics.latest({
    entity: device,
    metric: "bearing_temperature"
  });
  return reading.value;
}
```

注册定义（拟议）：

```yaml
name: temperature_history
implementation:
  kind: typescript
  entry: functions/temperature.ts#temperatureHistory
arguments:
  - {name: device, type: Equipment, mode: in}
  - {name: start, type: Timestamp, mode: in}
  - {name: end, type: Timestamp, mode: in}
returns: {type: TemperatureSamples}
effects: readonly
```

### Prolog 内置 JS 调用辅助谓词

计划提供：

```prolog
js_call(+FunctionId, +Arguments, -Result).
```

示例：

```prolog
temperature_history(Device, Start, End, Samples) :-
    js_call(temperature_history, [Device, Start, End], Samples).

vibration_abnormal(Device) :-
    js_call(analyze_vibration, [Device], Result),
    get_dict(status, Result, abnormal).
```

`js_call/3` 为 **SemWeaver 计划实现的适配谓词**，不是 SWI-Prolog 的标准内置函数。第一版通过常驻 SWI-Prolog 与 Node.js Worker Pool 之间的 RPC（如本机 Socket / HTTP）实现，**不会每次调用都启动 Node 进程**。

### 函数与关系谓词的区别

普通 JS 函数一般对绑定输入返回一个值，不自动支持 Prolog 的双向绑定和多解回溯。若要表达 `equipment_of_line(Device, Line)`，需声明 `(out, in)` 等合法模式，由适配器将列表或游标转换为可枚举结果；无声明的模式应拒绝执行，不能猜测其可逆性。

### FaaS 最小能力与边界

- **开发体验：** 文件导出函数、TypeScript 构建、自动生成候选函数签名、CLI 本地调试、测试。
- **运行时：** 常驻 Worker、函数注册、超时/取消、并发配额、结构化错误与日志、批量/流式结果按需扩展。
- **统一上下文：** `ctx.sql`、`ctx.metrics`、`ctx.timeseries`、`ctx.api`、`ctx.reason`，共享租户、权限、时间快照与追踪 ID。
- **双向调用：** Prolog → `js_call/3` → JS；JS → `ctx.reason.query()` → Prolog，必须带会话调用栈、深度限制和环检测。
- **执行安全：** 推理期间默认只读；不可信代码需进程/容器隔离及受控网络、文件、密钥权限。Node `vm`、Worker Threads 不应被当作可信安全边界。

## Agent 谓词：让未形式化知识也能执行

当某条自然语言规则尚无可信 Prolog / JS 实现时，系统可将**已注册的规则定义、参数及相关证据**交给 LLM Agent，要求返回符合谓词契约的判断。

```json
{
  "predicate": "operating_unstable",
  "arguments": {"device": "A1"},
  "verdict": "true",
  "reason": "过去30分钟振动波动增大，并出现多次短时报警。",
  "evidence": ["timeseries:vibration:A1", "alarm:A1:latest"],
  "basis": "agent_assessment"
}
```

Agent 谓词允许返回 `true`、`false`、`unknown`、`conflict`，并附带 `reason` 和可追踪的 `evidence`。这些结果**是模型判断，而非数学证明**；不能把自然语言理由直接提升为确定事实。未知、不可信或冲突的结果必须依据明确的组合策略处理。

## 渐进式知识可编程化

```mermaid
flowchart LR
    A[自然语言知识] --> B[Agent 判断]
    A --> C[检索已有 Predicate]
    C --> D[运行时合成 Prolog]
    D --> E[沙箱执行 + 测试]
    E --> F[候选规则]
    F --> G[审核 + 发布]
    G --> H[可复用 Predicate]
    H --> C
    B --> I[记录 Reason / Evidence / 反馈]
    I --> C
```

**两种触发方式：** 入库时主动编译；业务问答时按需编译。任何一次成功的临时推理都可以沉淀为**候选规则**，但正式发布需要语义校验、自动测试、历史案例回放，以及必要的领域专家审核。

自然语言不会在转为 Prolog 后被删除：它持续用于语义检索、代码合成、用例生成、变更影响分析、解释生成与语义漂移检查。

### 可组合谓词发现

目标不是只搜索名字相似的函数，而是找到**可以合成目标程序的一组依赖**：

1. 自然语言向量检索 + FTS / 模糊检索召回相关知识、谓词和函数。
2. 检查参数类型、绑定模式、单位、时间语义、权限及适用领域。
3. 搜索谓词依赖图，生成候选组合与 Prolog 计划。
4. 通过静态校验、测试、执行和失败反馈修正合成结果。

底层可使用 PostgreSQL + pgvector + FTS + pg_trgm 实现混合检索，图依赖由关系表或专门索引管理。

## 推理执行与解释

一个推理会话应固定规则版本、租户权限、数据读取时间或快照、模型配置和资源预算。Prolog 的求解依赖可能包含 SQL 结果、JS 函数输出与 Agent 判断；系统记录 **Proof & Evidence DAG**，而不只保存最终布尔值。

```json
{
  "goal": "equipment_risk(A1)",
  "verdict": "true",
  "derivation": {
    "rule": "equipment_risk/1",
    "premises": ["temperature_high(A1)", "operating_unstable(A1)"]
  },
  "assessments": [
    {
      "predicate": "operating_unstable(A1)",
      "basis": "agent_assessment",
      "reason": "振动波动增大，报警频繁",
      "evidence": ["alarm:A1:latest"]
    }
  ],
  "provenance": {"rule_version": "1.0", "snapshot": "example-snapshot"}
}
```

最终解释由 Agent **依据实际推导图及证据**生成，明确区分：严格规则推导、外部事实、模型判断和待核实的诊断假设。普通 Prolog 并不会自动产生完整解释树，这需要运行时额外埋点和证明记录机制。

## 关键接口（拟议）

| API / 能力 | 作用 |
|---|---|
| `registry.search(query, filters)` | 混合搜索知识、指标、函数与谓词 |
| `registry.findComposable(goal, context)` | 发现适合组合的谓词集合 |
| `predicate.invoke(id, args, session)` | 统一调用 Prolog / JS / Data / Agent 实现 |
| `reason.query(goal, options)` | 创建受控推理会话、执行目标并返回依据 |
| `compiler.synthesize(knowledge, context)` | 生成候选 Prolog 和测试 |
| `validation.run(candidate)` | 类型、模式、沙箱、回归及语义检查 |
| `registry.promote(candidate, approval)` | 验证通过后发布版本化谓词 |

不向用户直接暴露任意 Prolog `consult/1` 或不受限的 goal 执行权限；临时代码只能在限制能力的隔离环境执行。

## 技术选型与实施计划

| 组件 | 候选技术 | 说明 |
|---|---|---|
| 逻辑运行时 | SWI-Prolog | 目标求解、回溯、规则、Tabling |
| JS/TS FaaS | Node.js + TypeScript + esbuild | 常驻 Worker、函数注册和 RPC |
| 元数据 | PostgreSQL | 语义资源、契约、版本、证据 |
| 混合检索 | pgvector + FTS + pg_trgm | 语义召回、精确匹配、相似度 |
| 统一查询 | DuckDB + 数据源连接器 | SQL、指标和跨源访问 |
| Agent | 可插拔 LLM / MCP | 程序合成、Agent 谓词、解释 |
| 标准兼容 | 可选 OWL / RDF / Ossie 导入导出 | 非推理运行时的强制依赖 |

**里程碑**

- **M0 — 核心原型：** Predicate Registry、SWI-Prolog Runtime、Node FaaS、`js_call/3`、单个温度诊断例子。
- **M1 — 完整数据语义：** Dataset/Metric/DataRelationship/Grain、DuckDB 查询适配、时间快照与数据证据。
- **M2 — Agent 编译与混合执行：** 自然语言规则生成、Agent 谓词、混合搜索、临时沙箱。
- **M3 — 知识治理：** Proof DAG、语义一致性、自动回归、候选晋升、版本与权限。
- **M4 — 性能与生态：** 查询下推、批量谓词、关系型多解、开发者 SDK、标准导入导出。

## 拟议仓库布局

```text
semweave/
├── packages/
│   ├── core/                 # 共用契约 / 类型 / 语义资源
│   ├── registry/             # Predicate / Knowledge / 实现注册
│   ├── semantic-query/       # 数据语义 + SQL / Metric
│   ├── prolog-runtime/       # SWI-Prolog 适配
│   ├── node-faas/            # Node.js / JS / TS Worker
│   ├── predicate-runtime/    # 统一解析、分发、状态语义
│   ├── agent-runtime/        # Agent 谓词、程序合成
│   ├── proof/                # 证明 / 证据 / 溯源
│   ├── sdk/                  # JS / TS SDK
│   └── cli/                  # 开发、测试、部署命令
├── examples/
│   ├── temperature-monitoring/
│   ├── equipment-diagnosis/
│   └── order-impact/
├── docs/
├── README.md
└── README.zh-CN.md
```

## 安全、正确性与非目标

- **确定性有条件。** 相同规则、数据快照和调用结果可重复求解；引入 LLM、实时 API 或有副作用的函数后，整体结论不再自动确定。
- **缺失值不是假。** 外部数据异常应独立表达为 `unknown`/error，不能无条件映射为 Prolog 失败。
- **避免副作用回溯。** Prolog 调用的外部函数默认只读，写操作通过独立的事务/工作流确认机制执行。
- **控制递归与交叉调用。** 统一预算、超时、循环检测、并发配额、缓存范围和取消机制。
- **不要把相关性当因果。** `suspected_fault` 与 `confirmed_fault` 必须分开；故障根因诊断需要额外的机理、溯因或概率模型。
- **不承诺完整 OWL 2 DL 推理。** OWL/RDF/Ossie 可作为标准兼容层，而非本项目核心推理语义。

## 开源协作与许可证

当前为**方案草案**。实现、CLI、npm 包和正式许可证尚待发布；本文件中的 API、目录及命令均为拟议设计。建议在发布前完成名称冲突检查、依赖许可证审查，并选择合适的开放源代码许可证（例如 Apache-2.0，取决于实际依赖与贡献政策）。

欢迎未来围绕 Predicate 契约、JS/TS 适配、Prolog 证明记录、语义查询和 Agent 程序合成提交讨论与实现。

---

**SemWeaver：让自然语言知识逐步变成可以被 Agent 发现、组合、执行和验证的程序。**
