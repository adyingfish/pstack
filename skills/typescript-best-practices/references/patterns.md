# TypeScript 模式

`SKILL.md`中每条规则的代码示例。其基本原则是语言无关。请参阅**type-system-discipline**和**boundary-discipline**原则技能。

## 品牌类型

品牌原语，以免混淆。在边界处验证一次。下游代码信任该类型。

```ts
type AgentId = string & { readonly __brand: "AgentId" };

function isAgentId(input: string): input is AgentId {
  return isUUID(input);
}

function parseAgentId(input: string): AgentId {
  if (!isAgentId(input)) throw new Error(`Invalid agent id: ${input}`);
  return input;
}

function focusAgent(id: AgentId): void {
  /* input is trusted */
}
```

匹配 `readonly __brand: 'X'` 形状。不要创造新的约定。

## 歧视性联盟

具有明确判别器的模型变体。每个变体共享字段名称，且每个变体的值都是唯一的，因此无法表示不可能组合的情况。

```ts
// Don't. Boolean + optionals lets contradictory states exist.
type DiffState = { loading: boolean; diff?: GitDiff; error?: string };

// Do. Only valid states exist.
type DiffState =
  | { kind: "loading" }
  | { kind: "ready"; diff: GitDiff }
  | { kind: "error"; error: string };
```

选择其中一个判别名称（`kind`，`type`，`tag`）并坚持使用它。

## 建设性建模

从所有合法的部件构建类型，而不是通过运行时检查来限制松散的类型。

非空，通过变量化元组表示：

```ts
type NonEmpty<T> = [T, ...T[]];

// Don't: T[] plus a length check every caller must repeat
function pickWinner(entries: string[]): string {
  if (entries.length === 0) throw new Error("no entries");
  return entries[Math.floor(Math.random() * entries.length)];
}

// Do: an empty value of the type can't exist
function pickWinner(entries: NonEmpty<string>): string {
  return entries[Math.floor(Math.random() * entries.length)];
}
```

当普通 `T[]` 到达时，会有一名守卫守卫着狭窄的道路。这一事实随后以以下类型传播：

```ts
const isNonEmpty = <T>(arr: T[]): arr is NonEmpty<T> => arr.length > 0;
```

等长，成对呈现：

```ts
type Pairs<T> = [T, T][];
```

一个时间范围，包括开始时间和持续时间：

```ts
// Don't: a comment holds the invariant
type TimeRange = { start: Date; end: Date }; // start <= end

// Do: a negative range can't be written; derive end when needed
type TimeRange = { start: Date; durationMs: number };
```

保持 `durationMs` 为纯数字。只有在预期有持续时间的情况下才能使用原始数字进行标记（根据品牌类型），而不是出于惯性。选择一种能使得不良状态无法构建的表示方式，然后在顶部暴露所需的读取方式（`pairs.flat()`，一个 `rangeEnd()` 辅助工具）。

## 最简单的全类型

不要强化所有内容。当对其进行任何操作时，始终保持 `T[]`：

```ts
const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0); // [] is 0, fine
```

当松散类型在使用现场强制使用谎言时，加强。提示为 `!`、`arr[0] as T` 以及“永远不应发生”的投掷：

```ts
// Don't: partiality smuggled past the compiler
function newestSession(sessions: Session[]): Session {
  return sessions.at(0)!;
}

// Do: strengthen the input; the assertion disappears
function newestSession(sessions: NonEmpty<Session>): Session {
  return sessions[0];
}
```

将结果弱化为 `Session | undefined` 是另一个总签名。

## `unknown` 到 `any`

外部数据始终为 `unknown`。使用前需缩小范围。

```ts
// Don't
function handle(input: any) {
  return input.foo.bar;
}

// Do
function handle(input: unknown) {
  if (typeof input === "object" && input !== null && "foo" in input) {
    // narrowed; compiler verifies access
  }
}
```

外部来源包括 RPC 负载、`JSON.parse`、`postMessage`、IPC、文件内容、环境变量和数据库结果。

## 预先设计的模式-卷绕守卫

在为外部数据编写逐属性类型保护器之前，请查找仓库的运行时模式库和现有模式。让一个模式负责验证，并从其中派生出 TypeScript 类型。不要维护一个模式、一个重复的接口以及一个可能变得不同的保护器。

```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  role: z.enum(["admin", "member"]),
});

type User = z.infer<typeof UserSchema>;

function parseUser(input: unknown): User {
  return UserSchema.parse(input);
}
```

当故障是预期分支时，使用 `safeParse`。当仓库使用其他模式库时，使用相应的推理辅助工具。不要为单个守卫添加新的模式依赖项。此规则优先使用代码库已信任的模式系统。

## 无 `as` 执行

每个 `as` 都是潜在的运行时崩溃。仅在类型系统验证该声明后才能执行转换。

```ts
import { z } from "zod";

// Don't
const user = data as User;

// Don't
function isUser(data: unknown): data is User {
  return typeof data === "object" && data !== null && "id" in data;
}

// Do
const userSchema = z.object({ id: z.string(), name: z.string() });
type User = z.infer<typeof userSchema>;

function parseUser(data: unknown): User {
  return userSchema.parse(data);
}
```

当类型优先时，用其证明的类型来标注验证器。然后，编译器会拒绝证明的类型低于该类型的验证器。从下面的对象中移除 `name`，赋值操作将无法编译。

```ts
type User = { id: string; name: string };

const userSchema: z.ZodType<User> = z.object({ id: z.string(), name: z.string() });
```

在重构现有代码中的`as`时，需要确定为什么TypeScript无法进行推断：

- 缺失的判别式：加一，转换为有判别的联合。
- 过宽的来源类型（例如 `Record<string, unknown>`）：请缩小范围。
- 未类型化的边界：使用拥有该形状的模式进行解析。仅在不存在模式的情况下添加模式。
- 【难以表达：使用品牌类型或 `satisfies`。】

## 缩小层级结构

从最佳方案到最后手段：

1. ** 区分式联合开关 / 如果。** 编译器自动缩小范围。
2. **`in` 操作员。**`"key" in obj` 缩小范围至包含该关键字的变体。
3. **`typeof` / `instanceof`.** 适用于原语和类实例。
4. **用户定义类型保护。**当上述不够时。
5. **`as` 施放。** 仅在验证后。

```ts
function area(s: Shape): number {
  if ("radius" in s) return Math.PI * s.radius ** 2; // narrowed to circle
  return s.width * s.height; // narrowed to rect
}
```

## 类型守卫

守卫必须实际验证该声明。说谎的守卫比`as`更糟糕。

```ts
function isCircle(s: Shape): s is Shape & { kind: "circle" } {
  return s.kind === "circle";
}
```

尽可能选择区分度降低的方式。

## 全面性

在默认武器中，将判别器分配给 `never`-typed 本地。

```ts
// Value-returning switch
function area(s: Shape): number {
  switch (s.kind) {
    case "circle":
      return Math.PI * s.radius ** 2;
    case "rect":
      return s.width * s.height;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}

// Void switch
function handle(s: Shape): void {
  switch (s.kind) {
    case "circle":
      drawCircle(s);
      break;
    case "rect":
      drawRect(s);
      break;
    default: {
      const _exhaustive: never = s;
      void _exhaustive;
    }
  }
}
```

返回值开关采用返回风格，语句开关采用空值风格。

## `satisfies` 到 `as`

`satisfies` 在无需扩展字面类型的情况下进行验证。

```ts
// Don't. Widens, loses literal types.
const config = { theme: "dark", cols: 3 } as Config;

// Do. Validates AND preserves literal types.
const config = { theme: "dark", cols: 3 } satisfies Config;
// config.theme is "dark" (literal), not string
```

## 边界验证

在数据进入时进行一次验证。信任内部类型。参见**边界纪律**原则技能。

- ** -wire 格式** (proto, JSON-RPC)：使用 `ignoreUnknownFields` 进行解析，以确保向后兼容的变更不会破坏旧客户端。
- **保存的 JSON：** 带有 try/catch 版本的 blob 正在解析中。
- **不要重新验证**呼叫链深处的内容。

## 模式派生类型

当 `.proto`、OpenAPI 规范、GraphQL 模式或数据库迁移已经定义了某种形状时，应从生成的类型中派生，而不是重复创建。

```ts
// Don't. Duplicate shape, drifts when the schema changes.
type CheckSummary = {
  totalCount: number;
  checks: { name: string; status: string }[];
};
function renderChecks(s: CheckSummary) {
  /* ... */
}

// Do. Derive from the generated schema type.
import type { ChecksMessage } from "<generated module>";
function renderChecks(s: Pick<ChecksMessage, "totalCount" | "checks">) {
  /* ... */
}
```

在编写新接口之前，请先获取 `Pick`，`Omit`，`Parameters`，`ReturnType`，`Awaited`，`typeof`。

## 对象 args

```ts
// Don't. Swap two args, still compiles.
openFile(uri, {
  startLineNumber: 10,
  startColumn: 1,
  endLineNumber: 10,
  endColumn: 1,
});

// Do. Order-independent, self-documenting.
openFile({
  uri,
  selection: {
    startLineNumber: 10,
    startColumn: 1,
    endLineNumber: 10,
    endColumn: 1,
  },
});
```

跳过热门路径：每帧渲染、分词器、解析器，以及任何分配成本至关重要的循环操作。
