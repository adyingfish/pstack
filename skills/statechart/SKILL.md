---
name: statechart
description: 使用 TLC 检查 TLA+ 模型或审计 Lean 4 证明，并用 Mermaid 绘图。TLA+ 报告最短缺陷路径。Lean 4 报告通俗英文引理图、证明树、缺口、失败步骤、原生代码和自定义公理。用于 /statechart。
disable-model-invocation: true
---

# 状态与证明图

以操作者熟悉的语言画出 TLA+ 系统的状态变化，或说明 Lean 4 证明如何成立。

## 运行

`scripts/statechart` 使用以下任一运行时执行 `scripts/statechart.ts`：Node 22.18 至任意 22.x、Node 23.6 及以上、Bun 1.1.5 及以上或 Deno 2.0 及以上。原生 Windows 上使用 Node 22.18 至任意 22.x，或 Node 23.6 及以上，运行 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`。第一个位置参数决定用 TLA+ 还是 Lean 4 模式。两种模式都要求 `--out DIR` 指向新建或空目录。

### TLA+ 模型

在仓库外的 scratch 文件夹中工作，编写 TLA+ 规范及其配置，然后运行：

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

首次运行 TLA+ 时会用 mise 安装 TLC 和 Java，需要联网。`--tactics` 只适用于 `.lean` 文件。对 `.tla` 输入使用该选项时，退出码为 2。

### Lean 4 证明

针对被固定在 Lean `v4.34.1` 上的 `.lean` 文件，或是一个没有 `lean-toolchain` 的独立 `.lean` 文件进行运行：

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM` 可以是 `FILE.lean` 中的完整声明名，或由点分隔且唯一的名称后缀。不安全的声明和非定理定义会使程序以状态码 2 退出。
- 让 `--out` 指向仓库外的临时目录，避免图文件进入检出目录。不设 `--out` 时，输出写到 `FILE.lean` 旁的 `<short-theorem>-proof`。
- `--view FILE` 将使用通俗英文标签的视图模块应用到 `lemmas.mmd` 和 `proof.mmd`。
- `--tactics` 在 `proof.mmd` 的方框里显示原始 Lean tactic 代码行。
- `--config` 仅适用于 TLA+ 规约。对 `.lean` 输入使用该选项时，退出码为 2。
- 查找工具链时，依次检查 `LEAN_SYSROOT`、从包根目录按 `PATH` 查找 `lean` 和 `lake`，然后使用由 `mise` 通过 `http:lean` 固定安装的 `v4.34.1`。找到的每个二进制文件都必须报告 `v4.34.1`。固定版本或实际版本不同，退出码均为 2。
- 针对 Lake 包运行时，会在包目录中调用 `lake setup-file`。`lake setup-file` 写入被 Git 忽略的 `.lake/`，没有 `lake-manifest.json` 时还可能创建它。先把 Lake 包复制到临时目录，使 `.lake/` 留在检出目录之外。

## TLA+ 工作流

### 编写规范

- 将操作者同意的每条规则写成 `INVARIANT`。规则可以检查界面、返回结果、存储值或消息。添加规则需要的变量，避免为让检查通过而削弱规则。
- 将 `Next` 写成多个动作的析取，例如 `YouPressPlay \/ YouPressStop`。否则 TLC 会把每一步都命名为 `Next`。
- 没有后续动作的状态会违反 `NoDeadlock`，即使它是有效的终止状态。如果某项 `INVARIANT` 或 `PROPERTY` 已经用了 `NoDeadlock` 这个名称，死锁检查的规则名会用 `CHECK_DEADLOCK`。给 `Next` 增加空操作作为终止状态的后续动作，例如 `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`，并在 `step()` 中标注它。

### 选择 TLA+ 图表

在 `--view FILE` 模块中定义操作者能理解的状态标签和箭头标签，以及阶段、颜色和标题。导出的 `state(vars)` 决定图的形态：

- 字符串绘制出平面图表：`export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 数组绘制父状态：`export const state = (v) => v.main.split(".");`
- 返回对象时，每个键绘制成一个并行区域：`export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

用操作者看到或关心的结果来标注状态，例如“支付中”或“已持有租约，等待写入”。标签里省去变量名。在 `vars` 中，TLA+ 序列是键从 1 开始的对象，因而 `v.pc[1]` 对应 `pc[1]`。集合以数组表示。

导出 `step(action, from, to)`，根据 TLC 动作名以及执行前后的 `vars` 为箭头生成标签。写操作者看到的事件，如“你按下播放”或“连接失败”，省去代码里的名字和 TLA+ 动作名。两个动作如果产生同一种图上转换，就给它们相同的标签，让它们共用一支箭头。

步骤需要满足某项条件时，用方括号追加操作者能懂的文字，例如 `you press play [while the file loads]`。区域图中，不要为其他区域手动加条件。命令会自动添加跨区域条件，如 `[when Offline]`，而手写方括号会覆盖它。如果一个未显示的值决定了目标状态，在标签中注明这个结果，例如“读取名单失败”。

该视图还可以导出三个可选属性：

- `group(vars)` 返回阶段名称。如果一个图上状态对应的模型状态分属多个组，就不给该图上状态上色。
- `colors` 将每个组名映射到 `blue`、`orange`、`purple`、`yellow`、`teal`、`tan` 或 `pink`。
- `title` 设置图表标题。

使 `state()`、`group()` 和 `step()` 只依赖各自的参数。每个模型状态最多调用一次 `state()` 和 `group()`，每个步骤最多调用一次 `step()`。图表与 `report.md` 共用这些返回值。

图中省略标签不变的步骤。如果操作者需要看到其中某一步，就拆分该标签。

尽量把箭头控制在 20 支以内。先合并 `state()` 标签中行为相同的取值，省去操作者不需要的细节，例如某个未完成的调用返回时不会改变结果。保留所有缺陷路径上的状态，以及所有违规标记。不要把 `breaks` 改为 `mayBreak`，也不要合并违反不同规则的状态。图仍然太复杂时，可让 `step()` 对全局重置、重复箭头等无关步骤返回 `null`。隐藏步骤时遵守以下四条：

- 每个图上状态都必须能从某个起始状态沿箭头到达。
- 只要图上某个状态在模型中还有后续步骤，就为该状态保留至少一支出边。
- 同一支箭头代表的步骤要么全部隐藏，要么全部显示，避免无意缩窄箭头的条件。
- 交接时列出隐藏的步骤。

### 阅读 TLA+ 报告

- 某个图上状态对应的所有模型状态都违反规则时，标为 `breaks`。只有部分违反时标为 `mayBreak`。图例按标记列出被违反的规则，多条规则可归到同一个标记。交接时写明哪个状态违反哪条规则。区域图中，只要每个包含该区域状态的组合都可能违反某条规则，该状态就获得标记。如果某个组合可能违反规则，而组合内没有任何状态已被标记，就给该组合中的每个状态都加上标记。
- TLC 发现违规状态后仍会继续探索，图中因此可能出现缺陷发生后的状态。无界模型可能无限运行。把常量设小，或添加 `CONSTRAINT`。
- 使用 `VIEW` 或 `SYMMETRY` 时，TLC会将等效状态合并为同一个代表状态。箭头可以指向该代表状态，而不是该步骤到达的状态，`report.md` 会在这种情况发生时进行标记。
- TLC 会检查超出 `CONSTRAINT` 或 `ACTION_CONSTRAINT` 范围的状态是否违反规则，但不会继续探索它们，也不会检查这些状态的死锁。只有最短缺陷路径恰好在某个超界状态终止时，图中才绘制它。`report.md` 会列出该路径。即使另有路径能到达下一状态，TLC 也会检查被 `ACTION_CONSTRAINT` 排除的步骤执行之后是否违反规则。只有某条最短缺陷路径以一个被排除的步骤结束时，图中才绘制该步骤。
- 命令按配置原样使用单个工作进程运行 TLC。发现某条规则被违反后，将其从检查中排除并重跑，直到没有规则被违反。首次发现违规后的每次重跑最多处理 100,000 个不同状态。如果重跑触顶或因错误中止，`report.md` 会在 “Rules not checked” 下列出略过的规则，图中也不给这些规则标记。略过的规则仍可能成立或被违反。可从配置中移除已知被违反的规则，或缩小模型，再检查这些规则。用于限制数量的模块会改变 TLC 的变量顺序，所以 `PROPERTY` 重跑时可能给出不同的反例。
- `tlc.out` 保存 TLC 按原配置运行的输出。如果图中省略了某条违规规则的缺陷路径，`tlc-RULE.out` 保存找到该路径的那次运行输出。Java 使用 `-XX:+UseParallelGC` 且 TLC 重复发出第一条警告时，`tlc.out` 只记录一次，因为 TLC 会在 `-tool` 输出中略过重复项。

## Lean 4 工作流

每次运行只对 `FILE.lean` 做一次精化，最多把四份文件写入 `--out`：

- `lemmas.mmd` 绘制定理依赖图 `flowchart TD`，上限 60 个节点。每个引理的短名称上方显示其文档字符串摘要，在单词或从句边界截断。图例说明 `Arrows mean uses`。实线只跨过编译器生成的辅助声明。`via def` 虚线跨过用户定义、不透明定义或归纳类型。粗线表示通往未证明声明的最短路径。
- 定理含有 tactic 步骤时，`proof.mmd` 绘制证明树 `flowchart TD`，最多 40 个区块。方框省去类型和绑定变量的前置信息，并从嵌套分支中移除重复的父级前缀，如 `mp.`。Lean 的标准分支标签 `mp`、`mpr`、`inl`、`inr`、`zero`、`succ`、`nil`、`cons`、`true`、`false` 会转为通俗英文。未启用 `--tactics` 时，方框省去原始 tactic 脚本，展示命题、新的局部假设、所用引理和结果：`Proven`、`Unproven gap (sorry)`、`Failing step`、`Open goal` 或 `Depends on unproven gap`。
- `report.md` 列出审计结论、通往未证明声明的最短路径、完整公理清单、各区块未经截断的假设、目标和 tactic 脚本，以及引理陈述和与目标定理相关的 Lean 诊断。
- `facts.json` 存储来自 `scripts/lean/Extract.lean` 的 `format: 1` JSON。

### 编写 Lean 4 视图

在 `--view FILE` 模块中用通俗英文写标题、命题摘要、组名和分支说明：

- `title` 是一个字符串或 `{ lemmas?: string, proof?: string }`。
- `lemma(info)` 可以返回通俗英文字符串、`{ label, group?, hide? }`、`null`（隐藏无审计问题的辅助引理）或 `undefined`。
- `group(info)` 可以返回通俗英文子图标题，替代原始模块名，也可返回 `null` 或 `undefined`。
- `branch(info)` 为证明树节点返回通俗英文字符串或 `{ label, detail? }`。`info` 提供稳定的 `id` 值，例如 `"root"` 和 `"root.0"`，另有 `goal`、`newHyps`、`tactics`、`lemmas`、`status`、`caseTag`、`rawCaseTag`、`depth`、`isRoot`、`isLeaf` 和 `times`。如果 `times > 1` 合并了目标不同的分支，`info.goal` 为 `""`，`info.newHyps` 为空。
- `caseLabel(tag, info)` 返回分支拆分处的通俗英文边标签，或返回 `undefined`。

编译器强制执行三条可靠性规则：

- 任何视图都不能隐藏目标定理、含有 `sorry` 或失败步骤的节点、自定义公理、原生计算节点，或依赖未证明缺口或公理的引理。试图隐藏这些内容时，退出码为 2。
- 视图不能更改可信度分类，也不能把未证明的分支标绿。状态分类、红色或琥珀色形状、粗边和可信度标记，始终以 Lean 提取的事实为准。
- 若视图隐藏了没有审计问题的辅助引理，编译器会跨过它连接传递依赖边，保留全部公理，使 `checkAxioms` 的结果仍与 `Lean.collectAxioms` 一致，并在图例和 `report.md` 中记录隐藏数量。

### 退出码和信任边界

- 退出码 `0` 表示证明已闭合，使用的公理不超出 `propext`、`Classical.choice` 和 `Quot.sound`。
- 退出码 `1` 表示发现审计问题：`sorry`、目标定理中的失败步骤、未完成的目标、`native_decide` 或 `Lean.ofReduceBool` 等未经检查的原生代码，或自定义公理。
- 退出码 `2` 表示参数无效、`--view` 导出无效或违反可靠性规则、固定的 Lean 版本不受支持、文件以 `module` 为头、定理缺失或有歧义，或 `checkAxioms` 或 `checkTree` 不变式检查失败。
- 退出 `130` 或 `143` 表示 `SIGINT` 或 `SIGTERM` 停止了运行，杀死了工作进程组，并且没有写入任何内容。

提取 tactic 时会对包代码做精化。Lean 图用于解释证明，独立构建和公理验证仍需单独执行。

## 显示图表

用 `mermaid` 代码块展示图。TLA+ 展示 `chart.mmd`。Lean 4 先展示 `lemmas.mmd`，需要细看时再展示 `proof.mmd`。

TLA+ 全图的上限是 TLC 按原配置计数得到的 500 个状态。超过 500 个就只画缺陷路径。如果没有违反规则，就不写 `chart.mmd`。命令仍会检查每条规则，并在 `report.md` 中给出状态数量和每条缺陷路径。需要全图时缩小模型。

操作者要求图片，或图表太大、用文本难以阅读时，按 `references/render.md` 用 Pele 渲染。只有操作者要求时才换渲染器。

## 移交

给操作者提供每张图、对应的 Mermaid 源文本，以及在新 `--out` 目录重新生成文件的命令。

- TLA+ 每个缺陷写一行，给出违反的规则、操作者对该规则的原话，以及 `report.md` 中按序编号的路径。说明模型省略了什么，以及 `--view` 隐藏了哪些步骤。
- Lean 4 先看通俗英文引理图 `lemmas.mmd`，必要时用 `proof.mmd` 看细节。列出 `report.md` 中每条通往未证明声明的路径和退出结论，说明 `--view` 隐藏了哪些辅助引理。

TLA+ 模型描述的是代码时，要在真实代码上通过测试或现场复现重放每条缺陷路径，一个动作对应一步。如果缺陷没有出现，先视为模型有误，直到有证据证明并非如此。
