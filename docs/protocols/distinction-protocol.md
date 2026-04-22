# Distinction Protocol

本协议用于把一次“区分分析”从原则话语收敛成可重复、可检查、可阻断的工程动作。

它不是新的理念说明，也不是实现计划。
它回答的是：

- 一次区分分析的标准输入是什么
- 输出必须包含哪些字段
- 哪些字段是必填，哪些允许待裁决
- 什么情况下不得继续实现

如果当前任务尚未经过本协议，就不要假装已经具备了可进入实现的区分结果。

---

## 一、适用范围

在以下场景中，默认必须启动本协议：

- 新需求进入
- 旧系统治理
- 准备重构、补兼容、修 bug
- 准备新增对象、状态、事件、service、util、handler、adapter
- 多轮问答后术语、边界或真相层判断开始摇晃
- 发现当前结构无法稳定承接新情况

如果你不确定是否需要启动，默认需要。

---

## 二、标准输入

一次区分分析至少必须接收以下输入。

| 字段 | 是否必填 | 说明 |
| --- | --- | --- |
| `trigger` | 是 | 触发原因，例如新需求、回归纠偏、结构重判、旧系统治理。 |
| `problem_statement` | 是 | 当前表面问题，用 1 段话描述，不得直接写成技术补丁。 |
| `source_materials` | 是 | 本轮判断所依据的对话、文档、代码片段、历史说明。 |
| `current_baseline_ref` | 条件必填 | 若已存在 specification baseline，必须给出引用；若不存在，必须明确写“当前无稳定 baseline”。 |
| `scope` | 是 | 当前分析涉及的对象、边界、子系统或解释范围。 |
| `implementation_intent` | 否 | 当前原本想进入的实现动作，用于判断是否应被阻断。 |
| `known_constraints` | 否 | 已知约束、前置裁决、已有非法区分。 |
| `known_unknowns` | 否 | 已知但未决的问题。 |

### 输入合法性要求

- `problem_statement` 不得偷换成“要写哪个类 / 哪个函数”。
- `source_materials` 不得只给结论，不给来源。
- 若 `current_baseline_ref` 存在，不得绕开它直接重写术语。
- 若 `scope` 无法说清，先不要进入区分结果阶段。

---

## 三、标准输出

一次有效的区分分析，输出必须至少包含以下字段。

| 字段 | 是否必填 | 说明 |
| --- | --- | --- |
| `confusion_items` | 是 | 当前问题中被混在一起的内容。至少 1 项。 |
| `candidate_distinctions` | 是 | 候选对象、候选边界、候选层次关系。至少 1 项。 |
| `illegal_distinctions` | 是 | 明确指出哪些切法不正当。至少 1 项。 |
| `decision_required` | 是 | 待工程师裁决点。若无，也必须显式写“当前无待裁决点”。 |
| `current_specification_baseline` | 是 | 当前已确认的术语、对象、边界与层次关系摘要。 |
| `structure_change_signal` | 是 | `no / maybe / yes`，表示当前区分是否已指向结构变化。 |
| `minimal_externalization` | 是 | 本轮区分最小必要地要写回哪些承载物。 |
| `implementation_gate` | 是 | `allow / discussion_only / block`。 |
| `realtime_constraints` | 是 | 进入后续问答或实现时，AI 被明确禁止做什么。 |

---

## 四、输出字段约束

### 1. `confusion_items`

每一项至少包含：

- `name`
- `why_confused`
- `risk_if_untouched`

### 2. `candidate_distinctions`

每一项至少包含：

- `subject`
- `kind`：`object / boundary / truth-layer / projection-layer / adapter-layer / relation`
- `status`：`candidate / confirmed / not-established`
- `rationale`
- `what_it_is_not`

### 3. `illegal_distinctions`

每一项至少包含：

- `invalid_cut`
- `why_invalid`
- `misleading_shadow`
- `consequence_if_followed`

### 4. `decision_required`

每一项至少包含：

- `decision_type`：`terminology / object / boundary / truth-layer / structure`
- `question`
- `why_ai_cannot_decide`
- `blocked_work`

### 5. `current_specification_baseline`

至少要显式总结：

- 当前关键术语
- 当前已确认对象
- 当前已确认边界
- 当前真相层 / 投影层 / 适配层关系

### 6. `implementation_gate`

只允许以下三种结果：

- `allow`：可以进入实现
- `discussion_only`：只允许继续澄清或局部讨论，不允许写代码
- `block`：必须继续区分、回归或裁决

---

## 五、待裁决字段与已确认字段的边界

本协议允许“待裁决”，但不允许“假装已确认”。

### 可待裁决的内容

- 候选对象是否成立
- 候选边界是否成立
- 某个术语是否需要拆分
- 某次变化是否已经引起结构变化

### 不得待裁决却仍继续实现的内容

- 当前术语是否稳定到足以支持实现
- 当前核心对象是否已被确认
- 当前实现依附于哪个 baseline
- 当前是否存在直接阻断实现的未决点

---

## 六、何时禁止继续实现

出现以下任一情况，`implementation_gate` 必须为 `block`：

- 当前关键术语含义仍不稳定
- 当前核心对象尚未成立
- 当前真实边界与历史目录边界仍混杂不清
- `illegal_distinctions` 还未写明
- `decision_required` 中的未决点会直接影响即将实现的内容
- 当前没有可回去的 specification baseline
- `structure_change_signal = yes` 但尚未进入结构变化协议
- 当前最小外化尚未落地

出现以下情况，`implementation_gate` 至少应为 `discussion_only`：

- 关键区分已基本形成，但仍有不直接影响当前实现的待裁决点
- 当前更适合先补 baseline、术语判决或最小外化，而不是直接写代码

---

## 七、最小执行顺序

一次完整的区分分析，最少按以下顺序执行：

1. 识别混淆项
2. 给出候选区分
3. 标出非法区分
4. 提取待裁决点
5. 回写当前 specification baseline 摘要
6. 判断是否已触发结构变化信号
7. 给出最小外化建议
8. 给出 `implementation_gate`
9. 给出实时约束点

如果顺序被打乱，必须能证明没有造成“先实现、后补解释”。

---

## 八、完成标准

一次区分分析只有在以下条件同时满足时才算完成：

- 输入来源清楚
- 混淆项被显式列出
- 合法区分与非法区分被切开
- 待裁决点被显式保留
- 当前 baseline 有了可回看的摘要
- 是否触发结构变化已有结论
- 是否允许进入实现已有明确放行结果

---

## 九、一句话原则

**区分协议的目标不是让我们更会写说明。**
**它的目标是让“还没切清楚”这件事无法再被伪装成“已经可以实现”。**
