---
name: how
description: '解释子系统的架构、运行流程及入门时需要理解的概念。适用于询问某部分如何运行、修改前梳理代码，以及组件放在哪里、归哪个包所有、层级是否合适等问题。设计动机交给 why。'
disable-model-invocation: true
---

# 如何

探索代码库以回答“X 是如何工作的？”这类问题。

如果范围不明确，请说明您的解释并展开讨论。用户可以重定向。

## 1. 解释

启动一个只读的通用子代理，让它一次完成调查和解释。Cursor 用 `Task`，设置 `subagent_type: generalPurpose` 和 `readonly: true`。Claude Code 用 `Agent`（`subagent_type: general-purpose`），OpenCode 用 `task`（`subagent_type: general`），Codex 用 `spawn_agent`。如果当前环境没有子代理工具，例如没装扩展的 Pi，就自己调查并撰写解释。将用户问题和下面的任务说明一起交给子代理：

> 您正在为一位资深工程师撰写架构说明。请探索代码库，并撰写一份该领域不熟悉代码库的人能够阅读并从中获得清晰概念模型的内容。他们应该对架构有足够的了解，能够自信地开始工作。您只能读取代码库的内容。

## 2. 现在

提供子代理的输出。为了清晰或上下文的考虑进行轻微编辑即可，不要大幅重写。
