# 创建笔记

用户可以从浏览器或命令行保存带标题的笔记，取消未完成的草稿，并从另一个用户可见的入口确认笔记已保存。

## Sub-features

- `create-open` 从每个浏览器入口点打开一个空白编辑器。
- `create-save` 保留了标题和正文。
- `create-cancel` 丢弃未完成的浏览器草稿。
- `create-cli` 从终端生成相同的笔记形状。

## How to get to it (user POV)

- 在浏览器工具栏中选择 `New note` 按钮。
- 在浏览器中，当焦点位于可编辑字段之外时，按下 `n`。
- 在终端中运行 `notes create --title <title> --body <body>`。

## Driving it with control-notes

Preconditions:

- Notes 处于 `http://127.0.0.1:4173` 状态是健康的。
- 没有标题为 `Release checklist` 的笔记。
- `control-notes doctor` 报告了预期的 URL 和一次性数据目录。

- **打开编辑器。** 选择 `New note`。运行 `control-notes browser click --role button --name "New note"`。应出现名为 `Note editor` 的表单，焦点位于 `Title` 文本框。
- **输入内容。**输入标题和正文。运行 `control-notes browser fill --role textbox --name "Title" --value "Release checklist"` 和 `control-notes browser fill --role textbox --name "Body" --value "Tag and publish"`。此时 `Save note` 按钮将被启用。
- **保存笔记。**选择 `Save note`。运行 `control-notes browser click --role button --name "Save note"`。出现名为 `Note saved` 的状态，标题显示为 `Release checklist`。
- **确认已持久化。** 回到笔记列表，再打开这条笔记。依次运行 `control-notes browser click --role link --name "All notes"` 和 `control-notes browser click --role link --name "Release checklist"`。确认编辑器显示已保存的标题和正文。
- **取消草稿。**打开新笔记，输入 `Discard me`，然后选择 `Cancel`。运行 `control-notes browser click --role button --name "New note"`、`control-notes browser fill --role textbox --name "Title" --value "Discard me"` 和 `control-notes browser click --role button --name "Cancel"`。笔记列表返回，但没有 `Discard me` 链接。
- **CLI 条目。** 创建第二个笔记。运行 `control-notes cli -- notes create --title "CLI note" --body "Created from terminal" --format json`。退出代码 `0` 和 stdout 包含新的笔记 ID 和标题。
- **证明。**从`All notes`重新打开两个保存的笔记。运行`control-notes browser snapshot --aria --path artifacts/create-note/list.aria.txt`和`control-notes browser screenshot --path artifacts/create-note/list.png`。这些工件显示`Release checklist`和`CLI note`。

## Gotchas

- 在文本框处于焦点状态时按下 `n`，会输入字符而非打开新的编辑器。
- 保存时会去掉标题首尾的空白。断言界面上实际显示的标题，草稿框中的值只作为输入。
- 仅保存状态不足以作为证据。请从列表中重新打开该笔记。
- 在测试夹具清理过程中移除 `Release checklist` 和 `CLI note`，但保留它们的验证工件。
