---
name: setup-pstack
description: 按角色配置 pstack 使用的模型与推理预算。检测可用模型，并写入覆盖技能默认值的配置。用户调用 /setup-pstack、要求配置 pstack 模型或预算，或想更换所用模型时使用。
---

# 设置 pstack

配置 pstack 的角色模型：

- **Cursor** 使用 `~/.cursor/rules/pstack-models.mdc`，作为始终生效的规则。
- **Claude Code** 使用 `~/.claude/rules/pstack-models.md`。每次新建会话时，Claude Code 会加载 `~/.claude/rules/` 中的全部文件。
- **其他运行环境**（Codex、Pi、OpenCode 等）使用 `~/.agents/pstack-models.md`。这些环境不会自动加载它，因此由 pstack 技能在选择模型时读取。

下文的“配置文件”指当前运行环境对应的文件。在 Claude Code 中如果它缺失，就去读 `~/.agents/pstack-models.md`，旧版技能曾写到那里。

## 步骤

### 1. 检测可用模型

列出本次会话可传给子代理工具的模型标识。Cursor 用 `Task`，Claude Code 用 `Agent`，OpenCode 用 `task`，Codex 用 `spawn_agent`。这组实际可选值是可靠依据。如果环境还有列出用户模型的命令，例如 `opencode models` 或 `pi --list-models`，优先用它获取完整列表。如果完全检测不到，就请用户提供可用的模型标识。只写入已经确认可用的实际标识。`inherit-parent` 和 `auto` 是始终有效的别名，无需检测。

### 2. 加载当前状态

步骤 5 给出了角色与模型的默认对应关系。配置文件存在时，读取 `# budget` 行和各角色配置，作为当前选择。没有文件时使用默认值。不在步骤 5 中的配置行属于已停用角色，例如 `hardest tasks`、`architect runners`、`reflect tooling` 和 `why investigators`，应删除。

早期默认配置先在评审席位放过另一种 Gemini 模型，后来改为 `gemini-4-neon-high`。因此，在评审角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）中，`gemini-4-neon-high`，以及匹配 `gemini-4-*` 但不匹配 `gemini-4-neon-*` 的条目，都属于旧默认值。逐个替换为 `gemini-4-neon-xhigh`。其他推理级别的 Gemini 4 Neon 条目是用户的选择，保留。告诉用户替换了哪些条目。

没有 `# defaults: 3` 的配置文件来自旧版。旧版给每个角色都写一行，部分值是历史默认值。进入步骤 3 前按下列规则迁移。

- 如果 `arena cross-judge pool` 恰好包含 `claude-fable-*`、`claude-opus-*` 和 `gemini-*` 各一项（顺序不限），就将整份列表替换为步骤 5 中该角色的默认列表。Fable 和 Opus 来自同一家供应商，Fable 能担任评委的场合，Opus 也能担任评委。
- 将 `# budget: unlimited` 的预算改为 `large`，因为任何角色都不会高于 `xhigh`。
- 如果还没有 `# defaults: 2`，将匹配 `grok-*` 的模型视为旧型号。`feature, refactoring`、`bug-fix`、`perf-issue`、`hillclimb` 和 `swarm workers` 中的旧型号，改用步骤 5 中对应角色的默认值。评审角色（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）的列表如果恰好有一项 `claude-opus-*` 和一项旧型号，不论顺序，整份换成步骤 5 中对应的默认列表。其他列表里的旧型号逐项替换为 `claude-opus-5-5-high-fast`。

保留所有其他值，包括其他角色中的旧型号，以及 `inherit-parent` 和 `auto`。告诉用户替换了哪些值。

### 3. 选择预算、匹配模型并确认

**（a）询问预算。** 优先使用结构化提问工具：Cursor 用 `AskQuestion`，Claude Code 用 `AskUserQuestion`，OpenCode 用 `question`。按下面的文字原样列出三个选项。如果配置中有预算，说明当前的选项。没有配置时，说明 `large` 对应技能默认设置。

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**（b）应用预算。** 以技能默认值建立配置表。重新运行时，保留用户改过的模型系列、列表或别名（`inherit-parent`、`auto`）。系列按 **arena** 的阶段 A 划分，Fable 单独算一个系列。每个角色以默认推理级别为起点，按预算得出目标级别。`large` 不变，`medium` 降一级，`small` 降两级，顺序为 `xhigh` > `high` > `medium` > `low`。上限为 `xhigh`，最低级别不再下降。多数角色默认是 `xhigh`，预算选项写出的级别就是这些默认角色调整后的级别。将每个角色中的实际模型标识（含评审列表中的每项）都改到该角色的目标级别。推理级别一般是模型标识的最后一段，有 `fast` 后缀时是倒数第二段。改出的标识如果不在检测结果中，就选同系列且不高于目标级别的最高可用项。没有符合条件的模型时，将该角色标为待选。`inherit-parent` 和 `auto` 保持不变。例如 `medium` 把 `claude-opus-5-5-xhigh-fast` 改为 `claude-opus-5-5-high-fast`，把 `claude-opus-5-5-high-fast` 改为 `claude-opus-5-5-medium-fast`。`small` 则分别改为 `claude-opus-5-5-medium-fast` 和 `claude-opus-5-5-low-fast`。Opus 5.5 始终用 `-fast` 版本，因此它的所有型号值都以 `-fast` 结尾。Fable 5.2 和 Gemini 没有 fast 型号。Gemini 4 Neon 从 `low` 到 `xhigh`，没有 `max` 或 `fast`，其最高型号为 `gemini-4-neon-xhigh`。评审角色中的 Gemini 4 Neon 以 `xhigh` 为基准按预算调整，`large` 保留 `gemini-4-neon-xhigh`，`medium` 写 `gemini-4-neon-high`，`small` 写 `gemini-4-neon-medium`。

**（c）展示角色并确认。** 列出每个角色及其模型。实际标识未被检测到时，标记该角色待选。另列步骤 2 删除的配置行。优先用结构化提问，让用户接受当前设置或调整指定角色。选项包括检测到的 `xhigh` 及以下的模型，以及 `inherit-parent` 和 `auto`。这两个别名都表示继承主会话模型，主会话为 Auto 时也保持 Auto。多方评审角色（arena runners、interrogate reviewers）使用列表，每项启动一个子代理，别名也计入数量。`arena cross-judge pool` 同样是列表，但 Arena 只启动一位评委。按偏好排列，执行时依次尝试与主会话模型供应商不同的条目。Fable 与其他 Claude 模型算同一家。`inherit-parent` 和 `auto` 不参与评审。`swarm workers` 是各工作代理的默认模型，竞速或比较明确为各方案指定模型时除外。

### 4. 验证

写入的每个实际模型标识都必须在检测结果中，且推理级别不得高于 `xhigh`。`inherit-parent` 和 `auto` 始终有效。如果选定的实际模型不可用，停止写入并重新询问。

### 5. 编写规则

把 `# defaults: 3` 写入配置文件。另写一行 `# budget`，包含所选标签和它对应的推理级别。每个角色单独一行，沿用 poteto-mode 的标签。在 Cursor 中加上下例的 YAML 元数据区，其中包含 `alwaysApply: true`。其他环境省略元数据区，从第一个 `#` 开始。整份覆盖写入，使重复执行得到同样结果。格式如下：

```
---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit the subagent `model` and spawn a general-purpose subagent). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: claude-opus-5-5-xhigh-fast
bug-fix: claude-opus-5-5-xhigh-fast
perf-issue: claude-opus-5-5-xhigh-fast
hillclimb: claude-opus-5-5-xhigh-fast
judgment and prose: claude-opus-5-5-xhigh-fast
arena runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
arena cross-judge pool: claude-opus-5-5-high-fast, gemini-4-neon-xhigh
swarm workers: claude-opus-5-5-high-fast
interrogate reviewers: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
```

### 6. 确认

告诉用户写了哪个文件。Cursor 和 Claude Code 会在新会话中使用它。其他环境由 pstack 技能选模型时读取 `~/.agents/pstack-models.md`。重新运行本技能即可更新配置。

### 7. 提供验证技能（可选）

检查该项目是否有驱动真实应用进行验证的方法（`verify-*` 技能或现有的运行环境）。如果没有，请回答：“需要项目本地验证技能，以便代理能够像用户那样驱动应用并验证更改是否有效？我可以用 /create-verification-skill. 生成一个。”如果回答是肯定的，则调用 `/create-verification-skill`（在 pstack 安装的位置进行解析：工作区、用户或插件）。如果回答是否定的，则无需继续推进。

### 8. 提供正式的验证功能（可选）

检查项目是否已有正式验证技能（一种运行模型检查器、证明或其他验证器来检测代码的技能）。如果没有，请提出：“是否需要正式验证技能，以便代理能够在所有范围内证明您的代码的关键属性都成立，而不仅仅是测试到的案例？我可以用 /create-formal-verification-skill. 生成该技能。”如果回答是肯定的，请调用 `/create-formal-verification-skill`（在 pstack 安装的位置进行解析：工作区、用户或插件）。如果回答是否定的，则无需进一步推进。
