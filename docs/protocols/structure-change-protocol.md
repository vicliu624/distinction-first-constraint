# Structure Change Protocol

本协议用于判断：当前 specification 的变化，是否已经足以引起结构变化；如果是，应该如何冻结旧推进、重判承载方式，并恢复结构正当性。

这里的“结构变化”不是目录改动数量，也不是文件增删多少。
它指的是：解释秩序已经变到不能继续依赖旧承载方式而不扭曲意义。

---

## 一、触发条件

出现以下任一情况，必须启动本协议：

- specification 回归结果为 `fundamental_change`
- specification 回归结果为 `local_correction`，且 `structure_change_required = maybe / yes`
- 旧结构继续存在会把投影、兼容或历史偶然性重新提升为核心
- 对象主权、边界责任或真相层判断已变化
- 当前只能依靠补丁、旁路或包装层维持旧结构表面成立

---

## 二、标准输入

| 字段 | 是否必填 | 说明 |
| --- | --- | --- |
| `baseline_ref` | 是 | 最近一次稳定的 specification baseline。 |
| `triggering_change_ref` | 是 | 触发本协议的区分结果或回归记录。 |
| `current_structure_snapshot` | 是 | 当前承载方式摘要，例如模块、边界、模板、流程关系。 |
| `affected_objects` | 是 | 受影响对象。 |
| `affected_boundaries` | 是 | 受影响边界。 |
| `affected_layers` | 是 | 受影响的真相层 / 投影层 / 适配层关系。 |
| `pending_work` | 否 | 当前被本协议中断的实现动作。 |

---

## 三、结构变化成立的判定条件

满足任一条件时，必须判定“结构变化成立”：

- 某个核心对象不再由原边界拥有
- 某个边界的存在理由已变化
- 真相层、投影层、适配层之间的归属发生重切
- 旧结构中的某个模块、模板或关系继续存在会误导后续实现
- 若继续沿旧结构推进，只能通过兼容、补丁或命名迁就维持表面一致

---

## 四、不构成结构变化的情况

以下情况默认不构成结构变化：

- 只是补充更多例子
- 只是澄清措辞
- 在既有边界内做局部实现，且未改变对象与层次关系
- 只是补充测试、注释、示意图，但未改变解释主权

如果表面看似很小，但已经触及对象主权或边界合法性，仍然按结构变化处理。

---

## 五、标准输出

| 字段 | 是否必填 | 说明 |
| --- | --- | --- |
| `structure_change_verdict` | 是 | `no / maybe / yes` |
| `unchanged_premises` | 是 | 哪些概念、对象、边界仍然有效。 |
| `invalidated_structure` | 是 | 哪些旧结构、旧承载、旧关系已不再正当。 |
| `new_structure_judgment` | 是 | 新的承载判断是什么。 |
| `migration_constraints` | 是 | 在迁移前、中、后分别不得做什么。 |
| `artifacts_to_update` | 是 | 必须更新的 baseline、报告、模板、README、测试或 prompt。 |
| `implementation_freeze_scope` | 是 | 当前哪些实现被暂停。 |
| `resume_condition` | 是 | 满足什么条件后才允许恢复实现。 |

---

## 六、处理规则

### 如果 `structure_change_verdict = no`

- 允许继续沿现有结构推进
- 但必须写明为什么当前变化不触发结构变化

### 如果 `structure_change_verdict = maybe`

- 不允许直接写代码
- 必须继续收集能决定对象、边界或层次归属的证据
- 必须至少保持 `discussion_only`

### 如果 `structure_change_verdict = yes`

- 立即冻结沿旧结构的继续推进
- 明确宣布哪些旧结构失效
- 更新 baseline 与结构变化报告
- 只有在新结构判断被显式承接后，才允许恢复实现

---

## 七、禁止事项

结构变化协议启动后，禁止：

- 一边承认结构已变，一边继续沿旧结构增量 patch
- 用兼容层、适配层或包装层假装旧结构仍然正当
- 只改命名，不改主权关系
- 不更新 baseline 就继续实现
- 把“目录不想动”当成结构未变的证据

---

## 八、恢复实现前必须满足的条件

只有以下条件同时满足，才允许恢复实现：

- `new_structure_judgment` 已形成
- `invalidated_structure` 已被显式记录
- 相关 baseline 已更新或明确标注待更新顺序
- 受影响的待裁决点已关闭，或已被隔离出当前实现范围
- 当前实现已知道自己依附于哪个新结构判断

---

## 九、一句话原则

**结构变化不是“文件多改一点”。**
**它是“如果继续沿旧承载推进，解释就会被扭曲”这一事实的显式宣布。**
