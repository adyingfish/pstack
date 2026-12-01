---
name: principle-migrate-callers-then-delete-legacy-apis
description: '引入新的内部接口而旧调用方仍在使用时适用。在同一轮迁移调用方并删除旧接口，避免保留过渡兼容层。'
disable-model-invocation: true
---

# 迁移调用者，然后删除旧版 API

- 更新测试以确认新合同，并删除仅保护重构前实现细节的测试。

**当此条件适用时：**
- 没有外部用户依赖向后兼容性
- 该项目可以吸收协调的破坏性变更。
- 新 API 是简化或重构计划的一部分。
