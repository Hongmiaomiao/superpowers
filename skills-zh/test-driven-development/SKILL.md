---
name: test-driven-development
描述：在编写实现代码之前实现任何功能或错误修复时使用
---

# Test-Driven Development (TDD)

## Overview

Write the test first. Watch it fail. Write minimal code to pass.

**核心原则：** 如果你没有看到测试失败，你就不知道它是否测试了正确的东西。

**Violating the letter of the rules is violating the spirit of the rules.**

## When to Use

**Always:**
- New features
- Bug fixes
- Refactoring
- Behavior changes

**Exceptions (ask your human partner):**
- Throwaway prototypes
- Generated code
- Configuration files

想“跳过 TDD 这一次”吗？停止。这就是合理化。

## The Iron Law

```
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
```

测试前先写代码？删除它。重新开始。

**No exceptions:**
- 不要将其保留为“参考”
- 编写测试时不要“适应”它
- 别看它
- Delete means delete

Implement fresh from tests. Period.

## Red-Green-Refactor

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\nWrite failing test", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="Verify fails\ncorrectly", shape=diamond];
    green [label="GREEN\nMinimal code", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="Verify passes\nAll green", shape=diamond];
    refactor [label="REFACTOR\nClean up", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="Next", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="yes"];
    verify_red -> red [label="wrong\nfailure"];
    green -> verify_green;
    verify_green -> refactor [label="yes"];
    verify_green -> green [label="no"];
    refactor -> verify_green [label="stay\ngreen"];
    verify_green -> next;
    next -> red;
}
```

### RED - Write Failing Test

Write one minimal test showing what should happen.

<好>
```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
清晰的名字，测试真实的行为，一件事
</好>

<坏>
```typescript
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
模糊的名称，测试模拟而不是代码
</坏>

**Requirements:**
- One behavior
- Clear name
- Real code (no mocks unless unavoidable)

### Verify RED - Watch It Fail

**MANDATORY. Never skip.**

```bash
npm test path/to/test.test.ts
```

Confirm:
- Test fails (not errors)
- Failure message is expected
- Fails because feature missing (not typos)

**测试通过？ ** 您正在测试现有行为。修复测试。

**测试错误？ ** 修复错误，重新运行，直到正确失败。

### GREEN - Minimal Code

Write simplest code to pass the test.

<好>
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
Just enough to pass
</好>

<坏>
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI
}
```
Over-engineered
</坏>

不要添加功能、重构其他代码或在测试之外进行“改进”。

### Verify GREEN - Watch It Pass

**MANDATORY.**

```bash
npm test path/to/test.test.ts
```

Confirm:
- Test passes
- Other tests still pass
- 输出原始（没有错误、警告）

**测试失败？ ** 修复代码，而不是测试。

**其他测试失败？ ** 立即修复。

### REFACTOR - Clean Up

After green only:
- Remove duplication
- Improve names
- Extract helpers

保持测试绿色。不要添加行为。

### Repeat

Next failing test for next feature.

## Good Tests

| Quality | Good | Bad |
|---------|------|-----|
| **最小** |一件事。名字中的“和”？分开它。 | `test('验证电子邮件、域和空格')` |
| **清除** |名称描述行为 | `测试（'测试1'）` |
| **Shows intent** | Demonstrates desired API | Obscures what code should do |

## Why Order Matters

**“我会在之后编写测试来验证它是否有效”**

Tests written after code pass immediately. Passing immediately proves nothing:
- Might test wrong thing
- 可能测试实施，而不是行为
- Might miss edge cases you forgot
- You never saw it catch the bug

测试优先迫使您看到测试失败，证明它确实测试了某些东西。

**“我已经手动测试了所有边缘情况”**

Manual testing is ad-hoc. You think you tested everything but:
- No record of what you tested
- 代码更改后无法重新运行
- Easy to forget cases under pressure
- “当我尝试时它有效”≠全面

Automated tests are systematic. They run the same way every time.

**“删除 X 小时的工作是浪费”**

Sunk cost fallacy. The time is already gone. Your choice now:
- 使用 TDD 删除并重写（多花几个小时，高可信度）
- 保留它并在之后添加测试（30 分钟，低置信度，可能存在错误）

“浪费”是保留你不信任的代码。没有真正测试的工作代码是技术债务。

**“TDD 是教条主义的，务实意味着适应”**

TDD IS pragmatic:
- Finds bugs before commit (faster than debugging after)
- Prevents regressions (tests catch breaks immediately)
- Documents behavior (tests show how to use code)
- 启用重构（自由更改，测试捕获中断）

“实用”快捷方式=生产中的调试=速度较慢。

**“达到相同目标后进行测试 - 这是精神而不是仪式”**

不。回答后测试“这有什么作用？”测试优先回答“这应该做什么？”

之后的测试因您的实现而存在偏差。您测试您构建的内容，而不是测试所需的内容。您验证记住的边缘情况，而不是发现的情况。

测试优先强制在实施之前发现边缘情况。测试 - 验证您记住了所有内容（您没有记住）。

≠ TDD 之后 30 分钟的测试。你得到了保险，失去了证明测试的工作。

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| “太简单了，无法测试” |简单的代码中断。测试需要 30 秒。 |
| “之后我会测试” |测试立即通过并不能证明什么。 |
| “达到相同目标后进行测试” | Tests-after =“这是做什么的？”测试优先=“这应该做什么？” |
| “已经手动测试”|临时性≠系统性。没有记录，无法重新运行。 |
| “删除 X 小时是浪费”|沉没成本谬误。保留未经验证的代码是技术债务。 |
| “留作参考，先写测试” |你会适应它。后面就是测试了删除就是删除的意思。 |
| “需要先探索”|美好的。放弃探索，从 TDD 开始。 |
| “努力测试=设计不清楚”|听听测试。难以测试=难以使用。 |
| “TDD 会让我放慢速度” | TDD 比调试更快。务实=测试第一。 |
| “手动测试速度更快”|手册不能证明边缘情况。您将重新测试每个更改。 |
| “现有代码没有经过测试” |你正在改进它。为现有代码添加测试。 |

## Red Flags - STOP and Start Over

- Code before test
- Test after implementation
- Test passes immediately
- 无法解释测试失败的原因
- “稍后”添加测试
- 合理化“就这一次”
- “我已经手动测试过了”
- “达到相同目的后进行测试”
- “这是关于精神而不是仪式”
- “保留作为参考”或“改编现有代码”
- “已经花了X个小时了，删除太浪费了”
- “TDD 很教条，我很务实”
- “这是不同的，因为……”

**All of these mean: Delete code. Start over with TDD.**

## Example: Bug Fix

**Bug:** Empty email accepted

**RED**
```typescript
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**Verify RED**
```bash
$ npm test
FAIL: expected 'Email required', got undefined
```

**GREEN**
```typescript
function submitForm(data: FormData) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

**Verify GREEN**
```bash
$ npm test
PASS
```

**REFACTOR**
Extract validation for multiple fields if needed.

## Verification Checklist

Before marking work complete:

- [ ] Every new function/method has a test
- [ ] Watched each test fail before implementing
- [ ] 每个测试均因预期原因而失败（功能缺失，而非拼写错误）
- [ ] Wrote minimal code to pass each test
- [ ] All tests pass
- [ ] 输出原始（无错误、警告）
- [ ] Tests use real code (mocks only if unavoidable)
- [ ] Edge cases and errors covered

无法选中所有框吗？你跳过了 TDD。重新开始。

## When Stuck

| Problem | Solution |
|---------|----------|
|不知道如何测试 |编写想要的 API。先写断言。询问你的人类伙伴。 |
| Test too complicated | Design too complicated. Simplify interface. |
| Must mock everything | Code too coupled. Use dependency injection. |
|测试设置巨大|提取助手。还是很复杂？简化设计。 |

## Debugging Integration

发现错误了吗？编写失败的测试来重现它。遵循 TDD 周期。测试证明可以修复并防止回归。

Never fix bugs without a test.

## Testing Anti-Patterns

添加模拟或测试实用程序时，请阅读 @testing-anti-patterns.md 以避免常见陷阱：
- Testing mock behavior instead of real behavior
- Adding test-only methods to production classes
- Mocking without understanding dependencies

## Final Rule

```
Production code → test exists and failed first
Otherwise → not TDD
```

未经您的人类伴侣许可，也不例外。
