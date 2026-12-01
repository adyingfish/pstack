# 搜索笔记

用户可以按标题或正文搜索笔记、打开匹配的笔记，并区分无匹配项与搜索功能不可用。

## Sub-features

- `search-open` 从每个支持的浏览器入口点开启搜索。
- `search-match` 返回标题和正文匹配情况，不更改注释数据。
- `search-open-result` 在笔记编辑器中打开一个结果。
- `search-empty` 表示查询没有匹配项时的完全空状态。
- `search-clear` 移除查询并恢复最近的笔记视图。
- `search-cli` 从终端返回相同的匹配注释。

## How to get to it (user POV)

- 在浏览器工具栏中选择 `Search` 按钮。
- 在浏览器中，当焦点位于可编辑字段之外时，按下 `/`。
- 在终端中运行 `notes search <query>`。

## Driving it with control-notes

Preconditions:

- Notes 处于 `http://127.0.0.1:4173` 状态是健康的。
- 一次性数据目录包含带有正文文本 `Draft budget` 的 `Quarterly plan`。
- `control-notes doctor` 报告了预期的 URL 和数据目录。

- **工具栏条目。**选择 `Search`按钮。运行 `control-notes browser click --role button --name "Search"`。一个名为 `Search notes` 的对话框出现，其搜索框处于焦点状态。
- **键盘输入。**关闭对话框，聚焦页面，然后按`/`。运行`control-notes browser press --key "/"`。同样的对话框会出现，但页面不会插入斜线。
- **标题匹配。**类型`quarterly`。运行`control-notes browser fill --role searchbox --name "Search notes" --value "quarterly"`。`Search results`列表包含`Quarterly plan`但不包含`Grocery list`。
- **正文匹配。**将查询替换为 `budget`。运行 `control-notes browser fill --role searchbox --name "Search notes" --value "budget"`。结果 `Quarterly plan`仍可通过正文匹配摘录查看。
- **打开结果。**选择 `Quarterly plan`。运行 `control-notes browser click --role link --name "Quarterly plan"`。对话框关闭后，编辑器标题显示为 `Quarterly plan`。
- ** 空状态。** 重新打开搜索并输入 `volcano`。运行 `control-notes browser fill --role searchbox --name "Search notes" --value "volcano"`。搜索完成后会出现名为 `No matching notes` 的状态。
- **清除查询。**选择 `Clear search`。运行 `control-notes browser click --role button --name "Clear search"`。搜索框为空，`Recent notes`区域替代结果列表。
- **CLI 匹配。**从终端进行搜索。运行 `control-notes cli -- notes search "quarterly" --format json`。退出代码 `0` 和 stdout 包含一个名为 `Quarterly plan` 的对象。
- **命令行无匹配项。** 搜索不存在的值。运行 `control-notes cli -- notes search "volcano" --format json`。退出码为 `0`，标准输出为 `[]`。
- **证明。**捕获已填充的结果状态。运行 `control-notes browser snapshot --aria --path artifacts/search/results.aria.txt` 和 `control-notes browser screenshot --path artifacts/search/results.png`。这两个工件都标识了 Notes、查询和 `Quarterly plan`。

## Gotchas

- 在编辑器或搜索框处于焦点状态下按下 `/` 时，会插入文本而非打开搜索。
- 短暂延迟后更新结果。等待结果列表或空状态，而非固定等待时间。
- 已归档的笔记将被排除，除非用户启用 `Include archived`。
- CLI默认输出为人类可读格式。使用 `--format json` 进行稳定的断言。
- 打开结果会更改浏览器状态。在验证另一个查询之前，请重新打开搜索。
