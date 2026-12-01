---
name: show-me-your-work
description: '为长时间或无人值守的工作维护可审查的决策记录。用 TSV（制表符分隔值）日志逐项记录决定、原因、证据和结果。默认留在本地，评审需要据此确认结果时再提交。用于 /show-me-your-work、自主或分阶段工作，以及用户稍后回来审查的任务。'
disable-model-invocation: true
---

# 展示你的工作过程。

保留一份规范日志。

## 格式

一个 TSV 文件，每个决策对应一行。单元格保持单行格式。证据是指针，而非文字。

复制 `references/decision-log-template.tsv`（标题行）以开始一个干净的日志。列：

- **ts.** ISO8601 时间戳。
- **阶段。** 阶段或工作流。
- **决策。** 已选择或执行的内容，一行。
- **为什么。**用通俗的话说明原因。如果是原则驱动的，那就直说，不要用术语。
- **证据。** 证明该证据的连接或路径：提交 SHA、PR 编号、`file:line`，或 artifact、trace 或截图路径。绝不能使用段落。
- **结果。**结果或谓词状态：`tests green`，`reverted`，`pixel-diff 0`，`INCONCLUSIVE`，`open`。

一个示例，语言自然，以便审阅者一目瞭然。

```
ts	phase	decision	why	evidence	result
2026-05-24T09:02:00Z	frame	counted the work first, about 100 components and roughly 75 hours	wanted to know the size before starting a long run	commit 3a9f1c2	found 5 things to sort out before starting
2026-05-24T09:40:00Z	harness	took screenshots of the old version before changing anything	so we can compare old against new and catch any visual change	scripts/snapshot.sh, baseline/	saved 120 reference screenshots
2026-05-24T11:15:00Z	widget	moved the widget styles over without changing how it looks	keep the change small and the result identical	commit 7c21e0a, pixel-diff 0	looks identical, tests pass
2026-05-24T12:30:00Z	widget	threw out a helper's work because its screenshots were blank	checked the real files instead of trusting its summary	worktree reset	reverted, tightened the instructions for next time
```

## 记录一行数据

将每条记录按照你向队友讲述自己所做事情的方式撰写。使用通俗易懂的语言，描述具体的行动，避免使用人工智能术语或抽象的专业词汇（**unslop**技能同样适用于日志文本）。

使用辅助工具 `scripts/log.sh <logfile> <phase> <decision> <why> <evidence> <result>`。它标记 `ts`，首次使用时写入标题，清除多余的 tabs/newlines，并在以 `=`、`+`、`-` 或 `@` 开头的单元格前加上单引号。附加在行末的裸 `printf` 也可以，但如果单元格来自生成的或用户提供的文本，请注意这些相同的字节。

记录决策点和检查点，而非每个动作：选择分支，完成一个单元并验证结果，进行切换或回退并触发条件，发现阻塞问题，固定关卡。对于循环运行，每次迭代一行。跳过琐碎和显而易见的内容。

一次运行指的是一个智能体之间的对话，包括其后续的各轮对话及其任何总结。当智能体被替换或开始新的对话时，就会开启新的运行。当一次运行添加到已有行数的日志中时，其第一行标记为`start`，另一个运行的第一行则标记为`start`。因此，如果某次运行在后续轮次回到日志中，它会先读取日志的最后几行，以查看是否有其他运行在此之后进行了记录。`start`行会标记该运行未写入的前几行的`ts`范围，其证据也会为该运行命名，例如其智能体ID。其他情况下使用阶段`start`。

## 它生活在哪里

默认情况下，日志是一个正在使用的工件，不会提交。将其保留在工作目录的 `decisions.tsv` 中，或者当多个项目同时运行时保留在 `.audit/<task-slug>.tsv` 中，并不要将其放入 Git 中。

仅在工作足够雄心勃勃，需要评审者提供线索来信任结果时再进行提交。

## 规则

- 仅追加。错误的调用会生成一个新的行来覆盖原有行。切勿编辑或删除历史记录。
- 1、使用由专业脚本生成的证据，而非手工制作的一次性文件（**无编码课程**原则技能）。

## 根据记录文本审核日志

在运行结束时，在归还之前，检查日志是否真实。从活动工作区的会话目录中读取本次运行的记录：在 Cursor 中，`agent-transcripts/` 目录是系统提示名称的存储位置。在 Claude Code 中，`~/.claude/projects/<slug>/`（工作区路径，其中所有非字母或数字字符都转换为“-”）。在 Pi 中，`~/.pi/agent/sessions/--<slug>--/`。在 Codex 中，`~/.codex/sessions/` 文件的第一行包含 `payload.cwd` 等于工作区路径。不要跨所有项目目录进行全局匹配，这可能会读取到无关的私人聊天记录。将本次运行的行与实际发生的情况进行比对。每一行都始于本次运行的 `start` 行之一，或者如果本次运行创建了日志，则始于第一行，并结束于另一次运行的下一个 `start` 行：

- 确保每一行都对应一个真实的决策或行动。
- 检查每行证据是否解析并展示该行的声明内容。
- 一种被放弃的、未能记录下来的、影响工作的方法或方式，就是个缺口。将其添加进去。

纠正日志，而不是故事。审计不会编辑或删除任何行，即使是编造的行。当某行既未记录真实决策也未记录真实行动，或其声明或证据有误时，添加一行来替代它，并附上实际发生情况的说明和指向该信息的指针。此审计不会检查此运行范围之外的行。如果此运行自己的工作显示其中一行有误，则像处理任何错误的判断一样将其替换。

## 跨模型路径审查

在归还之前，在与执行工作的供应商不同的模型上生成子代理。自我审查不能替代。子代理会读取审计日志和运行记录，然后标记出用户需要注意的事项。这不是对工作的重新执行，而是对次优或风险情况的扫描。根据**poteto-mode**技能中的“子代理”部分，选择每个子代理的推理级别以完成该任务。

- 记录下来的决策缺乏或没有证据支持。
- 在记录中，有些验证步骤被跳过或未提供证明。
- 事后看来看似冒险的选择（过早行动、范围扩张、掩盖症状）。
- 避免用户在日常浏览中错过的遗漏内容。

每个产生结果的运行回复都以“Attention”部分开头。首先在其单独的行中列出评审者的模型（`reviewed by <model>`），然后列出指向特定行或时刻的每个标志。“No flags”是一个有效的取值。模型名称除外。

## 回顾路径

从上到下阅读，遵循证据指针，进行抽查。GitHub 将已提交的 TSV 渲染为表格。`column -s$'\t' -t decisions.tsv` 在终端中将其渲染为表格。

## 构建此技能

其他技能在此处引导审计轨迹，而不是自行创建。引用其名称并采用该格式。不要重复列内容。
