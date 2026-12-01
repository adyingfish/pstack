### 打开PR

在每个操作手册结束时调用。

从 trunk 下的 git worktree 开始工作，并将无关的工作排除在外。将代码重新合并为小的、可合并的提交。在提交之前，先运行 `cursor-team-kit` 中的 `/deslop`，处理差异。

标题：`type(scope): subject`，在带来变革时命名一个真实符号。正文：一个不超过40行的一分钟简报，按以下 `##` 标题顺序排列，省略空标题：`## Why`、`## What changed`、`## Scope`、`## Tradeoffs`（仅包含审稿人可能会询问的被拒绝的替代方案），`## Blast Radius`、`## Verification`。

按基础分支进行堆栈跟进。已准备好开放的 PR，通过运行中的 PR 工具使用 `draft: false` 进行跟进。如果没有该工具，则使用 `gh pr create` 而不使用 `--draft`，或者当 Origin 的 CLI 能够解析仓库时，使用 `origin pr create --status open`。打开 PR 并不会自动开始托管过程。
