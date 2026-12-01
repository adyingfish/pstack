---
name: poteto-help
description: '指导用户配置 pstack、使用 /poteto-mode，并按任务选择技能、操作手册或原则。在 /poteto-help 后附上问题。'
disable-model-invocation: true
---

# Poteto 帮助

回答用户关于 pstack 的问题，提供他们可以发送的提示词，并链接答案的来源文件。对于帮助类问题，不要开始处理。用户询问了如何操作，而 pstack 运行会消耗真实资源，因此让他们发送提示词。

要求工作的消息，例如“使用 pstack 修复这个错误”，不属于求助问题。阅读 [`poteto-mode`](../poteto-mode/SKILL.md)，在下方完成工作，并提及一次自定义模式使其保持开启状态。

此文件将问题映射到包含答案的技能和指南页面。这些文件保存了详细信息。在引用该文件之前，请先阅读其内容，并在其与此映射不一致时信赖该文件。这里的链接指向已安装的插件，用户可能无法打开该插件，因此请用户提供文件的公共副本：`https://github.com/cursor/plugins/blob/main/pstack/` 后跟其路径。

## 查明他们需要什么

从消息和对话中推断出需求。对于像“哪个技能可以评审PR？”这样的具体场景，直接跳到相关部分。如果需求仍不清楚，则提出一个包含以下选项的多项选择题，然后仅回答他们选择的选项：

- 准备就绪
- 使用 `/poteto-mode` 启动任务
- 为情境选择一项技能
- 修复一次失败的运行
- 让 pstack 成为自己的东西

检查会改变答案的状态，并仅在状态发生变化时提及：

- 没有 pstack 设置文件（在 Cursor 中为 `~/.cursor/rules/pstack-models.mdc`，在 Claude Code 中为 `~/.claude/rules/pstack-models.md`，在其他运行环境中为 `~/.agents/pstack-models.md`）意味着 `/setup-pstack` 尚未为该用户运行，因此每个角色都使用其默认模型。
- 项目中没有 `verify-*` 技能或其他运行环境，这意味着代理没有脚本化的方式来运行应用。当问题涉及证明变更有效时，请提及 `/create-verification-skill`。
- 项目中没有正式的验证技能意味着没有任何属性会经过测试范围之外的检查。当问题涉及竞赛、不变量或案例测试很少触及的情况时，请提及 `/create-formal-verification-skill`。如果存在问题且代码在提交后发生了变化，请将其记录为最后同步状态，并提及 `/maintain-formal-verification-skill`，如果问题涉及该代码的话。

当模型规则缺失且很重要时，询问用户是否希望为每个角色选择模型以及当前的推理预算。当用户是新手时，这个问题涉及设置或成本，或者答案取决于运行哪些模型。每次聊天最多询问一次。如果需求也不明确，则同时询问这两个问题。提供两个选项：

- 现在：给他们输入 `/setup-pstack`，并回答他们的问题。
- 稍后：回答他们的问题，并添加一行文字说明每个角色在运行 `/setup-pstack` 之前保持其默认模型。

## 准备就绪

1. 在聊天中通过 `/add-plugin pstack` 安装，或从侧边栏的“自定义”选项进行安装。在Cursor外运行 `npx skills add backnotprop/pstack` 并选择技能。
2. 运行 [`/setup-pstack`](../setup-pstack/SKILL.md)。它要求提供推理预算，将模型映射到每个角色，并编写规则。该规则适用于新的聊天。然后它会分别提供一次生成项目的验证技能和正式验证技能，除非项目已经拥有这些技能。
3. 使用 `/poteto-mode` 启动一个真实任务，包含目标和可通过的检查。

安装更改时保持静止，直到用户调用技能。只有`/setup-pstack`会根据用户的指令加载内容。[README](../../README.md)和[指南第1页](../../docs/guide/01-setup.md)中有详细信息。根据[`references/prompting.md`](references/prompting.md)的要求，建议他们一起编写第一个提示词。

如果成本是困扰，那么就要考虑代币的用途以及如何减少使用量。pstack 会在子代理和审核小组上花费额外的代币。重新运行 `/setup-pstack`，并选择更低的预算或更便宜的模型。设置为 `auto` 或 `inherit-parent` 的角色将在聊天模型上运行，这样当聊天在 Auto 或更便宜的模型上运行时，可以节省代币。更短的审核小组列表会运行更少的子代理，每个条目对应一个子代理。将 `/poteto-mode` 保留用于需要严格性的工作。

pstack 是为 Cursor 构建的，它也会在 Claude Code 中安装，分别使用 `/plugin marketplace add cursor/plugins` 和 `/plugin install pstack@cursor-plugins` 版本。在那里，每个命令都带有 `pstack:` 前缀，例如 `/pstack:poteto-mode`。[Claude Code 适配器](../../docs/harness/claude-code.md) 会映射 Cursor 名称，而需要仅支持 Cursor 功能的步骤，如 Bugbot 或 Automations，则会通过一行注释跳过。

此镜像的功能也通过 `npx skills add backnotprop/pstack` 适用于其他运行环境（Claude Code、Codex、Pi、OpenCode 等）。[`poteto-mode`](../poteto-mode/SKILL.md) 中的“运行环境”部分将 Cursor 的子代理、问题、记录文本和设置路径映射到运行环境自身的路径。自定义模式和 `/loop` 是 Cursor 的功能。

## 使用 `/poteto-mode` 启动任务

`/poteto-mode` 将任务与操作手册匹配，将操作手册中的步骤复制到待办列表中，并根据步骤需求运行其他技能。一个好的提示语应明确说明目标及实现方式。它不会列出技能，因为手写序列往往会导致步骤丢失或重新排序，而操作手册会保持顺序。在编写提示语之前，请阅读[`references/prompting.md`](references/prompting.md)。[指南第2页](../../docs/guide/02-poteto-mode.md) 提供了示例。

`/poteto-mode` 是否保持开启状态取决于用户启动它的方式：

- 在 `/poteto-mode` 上输入会将技能附加到一条消息上。随着聊天继续，该效果会逐渐消失。
- 在 Mac 上使用 Option+Enter，或在 Windows 上使用 Alt+Enter，或者从技能条目中选择“用作模式”，即可将其设置为自定义模式。该模式会持续存在于每个回合中，直到用户退出该模式，并且不会参与休闲回合。
- Cursor的文档在Agent窗口和CLI中列出了自定义模式。在其他地方，每个新任务都以`/poteto-mode`开头。

当出现 [Cursor's skills docs](https://cursor.com/docs/skills) 时点击链接。聊天过程中，“new task”会使模式匹配新的操作手册。`/poteto-mode` 已经使用 `poteto-agent` 来指定其操作手册生成的子代理。要从自己的子代理中获得相同的风格，请用 `subagent_type: "poteto-agent"` 生成它。

## 选择一项技能

默认答案是 `/poteto-mode`，当其步骤需要其他答案时，它会运行大多数其他答案。当用户想要比操作手册提供的更多或更少某种物品时，直接命名该技能。在推荐之前先阅读该技能，并给出一个示例提示。

| 用户想要 | 技能 |
|---|---|
| 以严谨的态度完成任何非平凡的任务 | [`/poteto-mode`](../poteto-mode/SKILL.md) |
| 在开始之前，确认代理理解了他们的目标和问题。 | [`/in-your-own-words`](../in-your-own-words/SKILL.md) |
| 在发送之前，获取一个更详细、而非更长的重新撰写的提示：顶级专业人士会添加的内容、他们的原材料和方法，以及外部审核。它返回提示，但不执行任务。 | [`/sharpen`](../sharpen/SKILL.md) |
| 学习他们正在构建的内容中的专业词汇，包括从相邻领域借来的词汇，并核实所有引用的来源，然后用这些词汇重新撰写他们的描述。 | [`/reframe`](../reframe/SKILL.md) |
| 现在了解代码的工作原理，或新代码应放置的位置 | [`/how`](../how/SKILL.md) |
| 了解代码为何如此结构，或数字源自何处 | [`/why`](../why/SKILL.md) |
| 理解一项变更或子系统，用简单明了的方式解释 | [`/teach`](../teach/SKILL.md) |
| 跟进他们最近在某一主题上的工作。 | [`/recall`](../recall/SKILL.md) |
| 用简单明了的语言和直观的图示，展示自上次消息以来聊天中的变化，所有待处理的项目都列出，且只需回复即可确定。 | [`/ketchup`](../ketchup/SKILL.md) |
| 像 `/ketchup` 那样进行追赶，以简短的幻灯片视频形式呈现，等待的电话信息作为文字显示在下方。 | [`/ketchup-video`](../ketchup-video/SKILL.md) |
| 了解小型差异可能在其外部引发的问题。 | [`/blast-radius`](../blast-radius/SKILL.md) |
| 在代码跨越函数边界之前，设置类型和模块形状 | [`/architect`](../architect/SKILL.md) |
| 对一个简报进行多次尝试，合并出最佳版本。 | [`/arena`](../arena/SKILL.md) |
| 在云代理上并行检查切片，或竞争工作。 | [`/swarm`](../swarm/SKILL.md) |
| 让不同的模型审查差异并尝试破解它。 | [`/interrogate`](../interrogate/SKILL.md) |
| 当存在便宜的本地测试时，先进行缺陷测试。 | [`/tdd`](../tdd/SKILL.md) |
| 将 TypeScript 规则应用于 `.ts` 或 `.tsx` 工作项 | [`/typescript-best-practices`](../typescript-best-practices/SKILL.md) |
| 在评审前删除评论，使用未编写这些评论的评审员。 | [`/no-comments`](../no-comments/SKILL.md) |
| Clean AI 输出散文形式的内容 | [`/unslop`](../unslop/SKILL.md) |
| 编写文档、RFC、README、PR描述或提交消息，使其符合标准。 | [`/technical-writing`](../technical-writing/SKILL.md) |
| 再次用通俗易懂的语言听最后的回复。 | [`/bro`](../bro/SKILL.md) |
| 为代理提供脚本化的方式来驱动应用并验证行为。 | [`/create-verification-skill`](../create-verification-skill/SKILL.md) |
| 将验证技能及其功能图与应用程序保持一致。 | [`/maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| 正式验证很少达到的竞赛、不变性或其他属性。 | [`/create-formal-verification-skill`](../create-formal-verification-skill/SKILL.md) |
| 在覆盖的代码发生变化后，重新进行正式验证，并判断故障是漂移还是错误。 | [`/maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.md) |
| 以 Mermaid 图表形式展示 TLA+ 模型或 Lean 4 证明，显示每条规则断点或未验证差距的最短路径。 | [`/statechart`](../statechart/SKILL.md) |
| 在报告或采取行动之前，先验证性能数据。 | [`/benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| 执行一项大型或跨领域的变更，或是在离开后需要审查的变更。 | [`/figure-it-out`](../figure-it-out/SKILL.md) |
| 在运行过程中保留决策日志，并在之后进行回顾 | [`/show-me-your-work`](../show-me-your-work/SKILL.md) |
| 为每个角色选择模型并设定推理预算。 | [`/setup-pstack`](../setup-pstack/SKILL.md) |
| 将他们自己的工作习惯转化为个人模式技能 | [`/automate-me`](../automate-me/SKILL.md) |
| 将完成的任务教学转化为技能编辑 | [`/reflect`](../reflect/SKILL.md) |
| 阻止代理在此仓库中重复相同的错误。 | [`/correct`](../correct/SKILL.md) |
| 构建一个页面，其按钮通过 webhook 唤醒 Grok Bot。 | [`/make-bot-ui`](../make-bot-ui/SKILL.md) |
| 在 pstack 中找到导航方法 | `/poteto-help` |

如果此技能目录在表中缺失，请阅读其前言并按描述进行路由。`principle-*` 目录将在下文中介绍。

险些出错：

- `/how` 解释了代码的作用。`/why` 解释了原因。`/teach` 运行其中一个或两个，并清楚地说明结果。
- `/arena` 为每位工人提供相同的任务概要，并合并最佳部分。`/swarm` 将工作拆分为多个部分或竞赛，并返回一份报告。
- `/interrogate` 审核差异。`/blast-radius` 查找差异之外的损坏情况，并证明这一事实使得更改是安全的。
- `/recall` 在最近的聊天中重建上下文。`/ketchup` 仅覆盖用户上次消息之后的该聊天内容。恢复特定聊天或分支是会话恢复的规范操作。
- `/figure-it-out` 设计了一个严格的运行流程。自动运行操作手册将一项任务推进到完成状态。

不在 pstack 中：

- `/deslop`, `control-cli` 和 `control-ui` 包含在 `cursor-team-kit` 插件中。
- `/loop` 和 `/create-skill` 是 Cursor 的内置功能。
- pstack 没有 `/orchestrate` 技能。如果菜单显示 `/orchestrate`，则需要另一个插件提供该技能。

## 操作手册和原则

Playbook 是 `/poteto-mode` 内的步骤列表，而非技能，因此它们没有斜杠命令。在 `/poteto-mode` 中，描述任务时会选择一个，而这些短语会直接命名该任务。

- “babysit this pr”或“check on pr 123”会触发 Babysit 功能。该功能会将 PR 推进到合并准备状态并停止在此。除非用户请求合并、着陆或发送，否则不会进行合并。
- “land the stack”运行 Shipping。
- “接管这个分支”运行 Session pickup。
- “pause safely”运行 Pause safely。
- “full autopilot on this queue” 运行 Autopilot-full。“autopilot, don't merge” 运行 Autopilot-stack。
- “run the eval playbook”用于运行Eval。

如果没有 `/poteto-mode`，像“babysit this pr”这样的短语可以改用 Cursor 自身的技能来完成相同任务。[`poteto-mode`](../poteto-mode/SKILL.md) 的 Playbooks 部分列出了所有操作手册。[指南第 6 页](../../docs/guide/06-verify-and-ship.md) 介绍了开启、保姆和获取 PR 的流程。

pstack 没有规划技能。Cursor 的计划模式与其协同工作。对于跨阶段或堆叠的 PR 工作，请求 `/poteto-mode` 制定计划时会运行 [多阶段计划操作手册](../poteto-mode/playbooks/multi-phase-plan.md)，该操作手册会编写计划但不执行。对于设计问题，则先通过原型操作手册或 `/architect` 在代码中解决。

原则是一种规则技能，`/poteto-mode` 在其回复中引用和提及。用户很少使用这种技能。他们更倾向于使用名称来引导，例如“应用并证明其有效性。展示真实输出。”输入 `/principle-<name>` 时，系统仍会根据需求加载该技能。[指南第8页](../../docs/guide/08-principles.md) 列出了这些原则。

## 修复一次失败的运行

| | 修复 |
|---|---|
| 该模式在几轮后停止适用。 | 它以 Enter 开始。可以以自定义模式启动，或者每次任务都以 `/poteto-mode` 开始。 |
| 一个问题被当作上一个任务的下一步处理 | 说“新任务”，或者说明当前轮次不需要该模式。 |
| 新的模型选择没有效果 | `/setup-pstack`中的规则适用于新聊天。开始一个。 |
| 运行成本高于预期 | 参见“设置”下的成本段落。 |
| 某个技能无法独立加载 | 仅加载来自用户词汇的 `/setup-pstack`。其他内容在用户输入或 `/poteto-mode` 运行时加载，且并非所有技能都会运行。 |
| 并行代理相互覆盖了对方 | 为每个代理分配自己的工作树，或将其作为云代理运行，每个代理都拥有自己的机器。 |
| 夜间运行未能完成任何任务。 | `/loop` 需要一个可以通过或失败的检验，而不是持续时间。参见[指南第7页](../../docs/guide/07-overnight.md)。 |
| 回复声称从绿色构建中成功完成。 | 询问真实的命令、流程、存储值或配置文件。这就是“证明即生效”的原则。 |

对于漂移的跑动，[`references/prompting.md`](references/prompting.md) 有一行指令。[指南页面 10](../../docs/guide/10-recipes-and-pitfalls.md) 有更多的陷阱和值得复制的配方。

## 让 pstack 成为自己的东西

- [`/automate-me`](../automate-me/SKILL.md) 从用户的历史记录中起草一项个人模式技能，与 `/poteto-mode` 一起使用。
- [`/reflect`](../reflect/SKILL.md) 在会话结束后，将其课程转换为技能编辑，用户进行批准。
- `/poteto-mode write a skill for <workflow>` 运行创作操作手册。评估操作手册测试技能变更盲测。
- 修复该行为异常的技能，应在其自身的PR中进行，而不是在导致问题的功能内部进行修复。

[指南页面 9](../../docs/guide/09-make-it-yours.md) 分别介绍了这些内容。

## 回复

以答案开头。在代码块中最多给出一个示例提示，该提示需改编自[`references/recipes.md`](references/recipes.md)，并附上该文件的链接。除非用户要求提供完整地图，否则保持简短。
