### Worktree 和模拟器清理

1. 快照和审计。记录 `df -h /`，然后运行 `scripts/worktree-audit.sh [-b <pr-base-ref>] [repo-path]` (principle-build-the-lever)。如果没有 `-b`，它会将 `MERGED` 与 `origin/HEAD` 进行比较，因此当 PR 针对另一个分支时，通过 `-b origin/<branch>`。它从 `git worktree list` 读取路径，从不手动输入，因为手动输入的 `myrepo-worktrees/x` 会遗漏位于 `.cursor/worktrees/myrepo/x` (principle-encode-lessons-in-structure) 的路径。它根据大小、年龄、合并状态、未提交的工作、PR 状态以及最近修改它的聊天记录来分类每个工作树，然后建议一个桶。记录扫描速度较慢，因此将其置于后台运行。
2. 桶是建议，而非许可。被固定且处于活动状态的聊天才是真正的工件（principle-prove-it-works）。从用户或侧边栏获取该设置，并对每个候选者进行交叉验证。该操作杆上标有 `safe`，表示用户曾经固定的工作树，因此被固定的集合获胜。
3. 在删除之前验证使用情况。对于每一行 `verify-recent-chat` 或任何您有疑问的内容，子代理负责读取记录并报告聊天是否已固定或仍在进行，以及它涉及哪些工作树（principle-guard-the-context-window，记录是批量处理的）。已固定的聊天会通过后台子代理在同级工作树中生成竞技场和重放树，即使这些工作树的名称从未出现在侧边栏中，它们仍然被使用。根据“子代理”部分，选择每个子代理执行该任务的推理级别。
4. 暂停处理不可逆转的丢失。`wip:N` 表示未跟踪的未提交编辑。首先显示差异并做出决策，因为移除干净的工作树可以从其分支恢复，但未提交的工作已丢失。`scratch:N` 是未跟踪的临时文件，可以安全删除，但需为文件命名。根据自主性原则，进行清理、合并且不再使用的操作。`wip` 以及正在使用的暂停。
5. 修剪已确认的集合。按照路径，`git worktree remove --force <path>`。如果目录在忽略的构建工件上仍然有效，则设置为 `rm -rf`，然后设置为 `git worktree prune`。分支引用仍然有效，因此不会丢失任何提交。通过 `df -h /` 确认并重新列出。
6. 模拟器和其他回收工具。模拟器通常是最主要的收益来源。`xcrun simctl --set testing delete all`（XCTestDevices 克隆）、`xcrun simctl delete unavailable` 和 `xcrun simctl runtime list` 用于旧运行时环境，`runtime delete <id>` 则用于旧版本。需要时还可以使用：Xcode `DerivedData` 和 `iOS DeviceSupport`、`~/Library/Application Support/Cursor`（`state.vscdb.backup` 和 `snapshots/roots/<root>` 中，名为 `<root>` 的文件夹用于工作空间命名），包缓存（pnpm、uv、brew、yarn）。仅清除用户未要求保留的缓存。

这是那种无需代码审查就能删除用户状态以发现错误的操作手册，因此上述关卡需要进行审查。

**回复：**`df -h /` 在回收空间、修剪工作树以及为每个被保留项提供一行简短原因（由哪个聊天频道使用或处于未提交状态的工作）之前和之后。
