# Distinction First Constraint

一个面向 AI 时代软件工程的认知治理项目。

它的核心判断是：

**真正约束 AI 的，不是某种被预设的固定架构，而是高质量区分本身。**

本项目试图解决的问题不是“如何让 AI 更快写代码”，而是：

- 如何让工程师先像哲学家一样思考
- 如何做出更高质量的对象区分、边界区分、真相层区分
- 如何把这种区分最小必要地外化
- 如何在多轮问答与后续实现中，持续回到 specification 基线做纠偏
- 如何防止 AI 因局部注意力、补丁冲动、短上下文偏好而把系统重新带回概念漂移、旁路控制、影子立法与静默改宪

## 这不是一个什么项目

这个项目不是：

- 一个固定架构方法项目
- 一个 DDD 模板项目
- 一个 SDD / Spec 驱动流程项目
- 一个让 AI 自动完成建模的项目
- 一个把工程师训练成哲学史研究者的项目

本项目也不试图规定：

- 一定使用哪种架构风格
- 一定采用某种固定分层
- 一定输出某种固定工件体系

因为这些形式都不是第一性的。

## 这是什么项目

本项目是一个关于**区分即约束**的项目。

它的目标是建立一种能力：

1. 先对世界进行高质量区分  
2. 再将区分最小必要地外化为当前 specification 基线  
3. 然后让 AI 的后续行为始终服从这一基线  
4. 并在多轮问答和实现过程中持续纠偏，防止区分退化

换句话说，本项目关心的不是“怎样先定一个架构让 AI 遵守”，而是：

**怎样先形成足够强的区分，让 AI 自然失去乱长的空间。**

## 为什么这个项目存在

在 AI 辅助开发中，常见问题并不只是“代码质量不稳定”，而是更深层的退化：

- AI 倾向于把问题收缩成局部实现任务
- AI 倾向于用最小补丁让当前行为成立
- AI 倾向于礼让旧代码，只做增量适配
- AI 倾向于沿用已有术语和结构，即使它们本身就是坏的
- AI 会在多轮对话中因为局部注意力和短上下文偏好逐渐遗忘最初的区分结果
- 人类答复本身也可能前后矛盾、发生认知变化，进而悄悄改写对象、边界与结构

这些问题共同导致一个后果：

**系统还能跑，但越来越难解释；越来越难解释，就越来越难继续演进。**

本项目的立场是：

> 真正能对抗这种退化的，不是先验的形式，而是高质量区分与对 specification 基线的持续回归。

## 核心思想

本项目围绕五个判断展开：

### 1. 区分先于实现

任何重要任务都不应直接从“怎么做”开始。  
必须先问：

- 这到底是什么？
- 什么配被当成对象？
- 什么只是表象、痕迹、投影或历史偶然性？
- 哪些边界是真正成立的？
- 哪些概念只是框架、表结构、接口返回值或组织惯性留下的影子？

### 2. 区分比架构更根本

架构可以约束 AI。  
但如果区分是劣质的，那么再漂亮的架构也只是精致地组织错误。

因此，本项目不否认架构的价值，但反对把某种固定架构形式提升为第一性原则。

### 3. specification 是区分的当前基线

区分不能只留在头脑中。  
为了让团队协作和 AI 行为可被持续约束，区分结果必须被最小必要地外化为 specification 基线。

这里的 specification 不是流程主义意义上的中心文档，而是当前被确认的解释秩序，包括：

- 当前术语的含义
- 已确认对象及其成立条件
- 已确认边界及其归属
- 真相层 / 投影层 / 适配层的区分
- 合法关系与非法关系

### 4. 任何新答复都必须回归 specification

在多轮对话中，任何新信息都不得直接进入代码。

必须先判断它是：

- 对既有 specification 的补充
- 对既有 specification 的澄清
- 对既有 specification 的局部修正
- 对既有 specification 的根本变化

如果发生了概念变化，就可能导致结构变化。  
如果结构变化成立，就不能沿旧结构继续实现。

### 5. 实时纠偏是必需的

即使最初区分是高质量的，AI 仍然会不断退化回：

- 局部补丁
- 概念漂移
- 旁路控制
- 旧结构礼让
- 投影反塑核心
- 静默改宪

所以本项目强调一种**实时的纠偏倾向**：

- 每次问答回 specification
- 每次实现前回区分
- 每次新增概念做合法性检查
- 每次结构变化显式说明
- 每次阶段收尾检查是否偏航

## 项目结构

```text
distinction-first-constraint/
├─ README.md
├─ AGENTS.md
├─ CHANGELOG.md
├─ ROADMAP.md
├─ docs/
│  ├─ philosophy/
│  ├─ engineering/
│  └─ protocols/
├─ skills/
├─ prompts/
├─ templates/
├─ examples/
├─ tests/
└─ src/
```

### 目录说明

#### `docs/`

思想说明、哲学基础、工程原则、反模式与长期论述。

其中：

- `docs/philosophy/` 放哲学背景与问题意识
- `docs/engineering/` 放工程说明、实践导向文档
- `docs/protocols/` 放可执行协议，定义输入、输出、分类、阻断条件与放行条件

#### `skills/`

面向 agent 的主 skill 及其配套协议。

#### `prompts/`

不同场景下可复用的 prompt 片段与交互模式。

#### `templates/`

区分报告、specification 基线、漂移报告、结构变化报告等模板。

#### `examples/`

好的案例、坏的案例、从坏到好的重写案例。

#### `tests/`

用于验证本项目是否真的能识别概念漂移、结构退化与静默改宪。

#### `src/`

用于构建、检查、评估与导出不同版本 skill 的辅助脚本。

## 当前协议层

当前已经显式外化的核心协议包括：

- [docs/protocols/distinction-protocol.md](docs/protocols/distinction-protocol.md)：规定一次区分分析的标准输入、标准输出、放行结果与阻断条件。
- [docs/protocols/specification-regression-protocol.md](docs/protocols/specification-regression-protocol.md)：规定新答复如何归类为补充、澄清、局部修正或根本变化。
- [docs/protocols/structure-change-protocol.md](docs/protocols/structure-change-protocol.md)：规定何时必须宣布结构变化，以及如何冻结旧推进。
- [docs/protocols/decision-required-protocol.md](docs/protocols/decision-required-protocol.md)：规定什么问题必须升级为待裁决点，AI 在裁决前不得擅自决定什么。

与这些协议配套的模板包括：

- [templates/distinction-report.md](templates/distinction-report.md)
- [templates/specification-baseline.md](templates/specification-baseline.md)
- [templates/semantic-drift-report.md](templates/semantic-drift-report.md)
- [templates/structural-change-report.md](templates/structural-change-report.md)
- [templates/decision-required-record.md](templates/decision-required-record.md)
- [templates/minimal-externalization-plan.md](templates/minimal-externalization-plan.md)
- [templates/terminology-verdict.md](templates/terminology-verdict.md)

## 使用方式

### 面向工程师

当你面对一个需求、问题、旧系统或重构任务时，不要立刻问：

* 该怎么做？
* 用什么框架能力做？
* 先补哪里最安全？

先问：

* 我面对的是对象还是影子？
* 当前术语真的稳定吗？
* 哪些区分还没做，或者做得很差？
* 当前结构是在解释世界，还是在沿用历史偶然性？

### 面向 AI / Agent

在进入代码之前，必须先：

1. 列出当前混淆项
2. 给出候选区分
3. 识别非法区分
4. 标出待工程师裁决点
5. 形成当前 specification 基线
6. 对后续新答复持续做 specification 回归检查
7. 仅在这些成立后，再进入实现

## 项目原则

本项目坚持以下原则：

* 区分先于解释，解释先于实现
* 架构不是起点，区分才是起点
* specification 是区分的当前基线，不是形式主义文档
* 新答复不得静默改写 specification
* 变化必须显式说明
* 代码可运行不等于任务完成
* 真正的完成意味着：区分没有退化、概念没有漂移、系统仍然更容易被解释

## 这个项目最终想保护什么

本项目最终想保护的，不是某个模式，也不是某个框架，更不是某张架构图。

它想保护的是：

* 工程师做高质量区分的能力
* 团队维持共同解释秩序的能力
* 系统在时间中持续被解释、被修正、被演进的能力
* AI 始终被限制在解释秩序之内，而不是反过来成为系统立法者

## 当前状态

这是一个持续演化中的项目。

它会不断扩充：

* 更强的区分协议
* 更好的 specification 回归机制
* 更丰富的反模式案例
* 更稳定的实时对抗规则
* 更可靠的评测与回归测试

## 一句话总结

**区分本身就是约束。**
**specification 是区分的当前基线。**
**形式只是承载物。**
**实时纠偏是约束得以持续的必要条件。**
