---
name: swarm
description: '把任务交给 N 个并行子代理，收齐结果后汇成一份报告。用于 /swarm、并行覆盖、竞速、多轮检验或探索。'
disable-model-invocation: true
---

# 并行分工（Swarm）

## 开始

在启动任何操作之前，先打开一个todolist，每个阶段只包含一个条目。

1. 帧
2. 扇出
3. 聚合
4. 报告

## 阶段 A：框架

1. 说明完成的谓语以及必须返回的产物或报告。
2. 选择形状。分割成切片，让相同任务下的 N 个工人竞争，或两者结合。对于竞争或混合形状，在生成前声明 `first pass`、`rank all` 或 `best-of`。
3. 从 pstack 设置文件中的 `swarm workers` 行中选择工作模型（在 Cursor 中为 `~/.cursor/rules/pstack-models.mdc`，在 Claude Code 中为 `~/.claude/rules/pstack-models.md`，在其他运行环境中为 `~/.agents/pstack-models.md`）。如果文件或该行缺失，请使用 `claude-opus-5-5-high-fast`。对于 `auto` 或 `inherit-parent`，省略 `model`，使子代理在父模型上运行。如果您的子代理工具拒绝某个 slug，请使用默认值并说明原因。如果它拒绝默认值，请从其错误信息或运行环境的模型列表中选择同一系列中最接近的有效 slug。对于模型竞赛，请提前命名每个臂的模型。根据 **poteto-mode** 技能中的“子代理”部分，选择每个子代理的推理级别。
4. 每个工人写入时，都会生成自己的可写入输出。当工人验证或测量提交时，每个简报都会明确标注具体的 SHA 值。测量简报还会注明方法（样本数量、样本内容、顺序）。工人会将这两部分记录在其结果中。

## 阶段 B：扩散

使用 `subagent_type: generalPurpose`、`environment: "cloud"`、`run_in_background: true` 以及步骤 3 的模型，一次性生成所有 N 个工作节点，其中 `auto` 或 `inherit-parent` 的字段保持未设置状态。仅在工作节点需要访问用户计算机上的某些内容时，才使用 `environment: "local"`。

当工人必须从非默认推送的分支开始时，传递 `cloud_base_branch`。

**其他运行环境。**这些参数属于 Cursor 的 `Task`工具，并且 `environment: "cloud"`运行一个 Cursor 云代理。在其他运行环境中，使用其子代理工具：`Agent`在 Claude Code 中（`subagent_type: general-purpose`），`task`在 OpenCode 中（`subagent_type: general`），`spawn_agent`在 Codex 中。工作进程在本地运行，因此为每个进程提供独立的工作树或输出路径。保持简洁，并专注于模型。删除工具中不存在的参数。如果您的运行环境没有子代理工具，例如 Pi 没有扩展名的情况，请手动依次运行工作进程。

每个简报都是独立的。包括目标、范围、具体的切片或赛道臂、验证方法以及报告内容。报告使用 `PASS`、`ISSUES` 或 `BLOCKED` 并附上证据。能够证明缺陷的工人需报告 `ISSUES`，并列出其能证明的所有问题，而不仅仅是第一个问题。

如果工人退出，继续进行 N-1 步骤并记录下来。

## 阶段C：汇总

阅读终端结果。删除未记录 SHAs 及其简称的结果，并重新生成该工人一次。第二次失败后，记录一个缺口。缺口不计入通过。对于覆盖情况，每个必需的切片都需要一个结果。对于比赛，应用事先声明的选择规则。使用第一次通过、按排名或最佳结果。不要粘贴原始的工人输出。

## 阶段 D：报告

返回一份整合的聊天报告，包含结果表格、单条语句、遗漏或中断情况，以及使用的比赛规则。
