---
name: typescript-best-practices
description: 'TypeScript 最佳实践。阅读或编辑任何 .ts 或 .tsx 文件时使用。'
paths: ["**/*.ts", "**/*.tsx"]
disable-model-invocation: true
---

# TypeScript 最佳实践

先应用 **type-system-discipline** 原则技能。

| 规则 | 摘要 |
|------|---------|
| 歧视性联盟 | 具有 `kind` 字面判别器的模型变体使得不可能状态无法表示。不允许使用可选字段包。 |
| 品牌类型 | 带有 `& { readonly __brand: "X" }` 的品牌原语，以免混淆。在边界处验证一次。品牌来自验证类型守卫（`input is AgentId`），而非 `as`。 |
| 建设性建模 | 构建出这样的形状，使非法值无法构造。`[T, ...T[]]` 用于非空情况，`[T, T][]` 用于偶数长度，`start` 加上 `duration` 用于范围。这不是运行时保护，也不是对细化类型的需求。 |
| 最简单的全类型 | 保持 `T[]`，同时其上的所有操作保持完整。仅在松散类型强制 `!`、施放或“永远不应发生”的投掷时加强至 `NonEmpty<T>`。 |
| `unknown` 到 `any` | 外部数据为 `unknown`。 |
| 守卫前的模式 | 在逐条编写属性类型守卫之前，请使用仓库的运行时模式库，并从模式中推断出类型，例如 `z.infer`。 |
| 无 `as` 执行 | 每个 `as` 都是等待运行时的崩溃。仅在验证后才会执行。 |
| 缩小层级结构 | Discriminant switch > `in` 操作符 > `typeof`/`instanceof` > 用户定义类型保护 > `as`。 |
| 类型守卫 | 必须验证该声明。一个说谎的守卫比`as`更糟糕，因为该漏洞隐藏在一个声称安全的名字背后。将其命名为`isX`或`hasX`。 |
| 全面性 | 默认参数中包含 Inline `const _exhaustive: never = x;`，因此当添加新变体时，编译器会报错。 |
| `satisfies` 到 `as` | 验证值时无需扩展字面类型。 |
| 边界验证 | 将数据交叉点解析为命名的领域类型。`Record<string, unknown>`（无论拼写如何）在此解析处停止。信任内部的类型。参见**边界约束**原则技能。 |
| 模式派生类型 | 在声明新接口之前，先获取 `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof`。 |
| 对象 args | 传递对象，不是位置参数，因此参数顺序具有自述性。跳过热点路径（每帧渲染、分词器、解析器）。 |
| 真实测试 | 不要嘲笑你能运行的内容。优先使用带有 leak/disposable 检查的框架真实测试原语，并在运行中的构建过程中验证用户界面。仅对无法本地运行的内容进行模拟。 |
| 结构化遥测 | 1、使用具有足够上下文的结构化日志器诊断功能，以便从标识符进行调试。发货的代码中不得有 `console.log` 格式的占位符。 |

示例：`references/patterns.md`。
