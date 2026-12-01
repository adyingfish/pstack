---
name: principle-guard-the-context-window
description: '遇到长文件、大段输出、反复读取或规划并行任务导致上下文吃紧时使用。把批量工作交给子代理，主会话保留摘要。'
disable-model-invocation: true
---

# 保留上下文窗口

**为什么：** 上下文溢出会降低推理质量，产生压缩伪影，并导致进程中断。

**模式：**
- ** 阶段大小和上限范围。** 限制每个阶段的文件数量，设定任务预算，考虑机制成本。
