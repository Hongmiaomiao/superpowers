---
name: systematic-debugging
描述：在提出修复之前遇到任何错误、测试失败或意外行为时使用
---

# Systematic Debugging

## Overview

Random fixes waste time and create new bugs. Quick patches mask underlying issues.

**Core principle:** ALWAYS find root cause before attempting fixes. Symptom fixes are failure.

**Violating the letter of this process is violating the spirit of debugging.**

## The Iron Law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

如果您尚未完成第一阶段，则无法提出修复建议。

## When to Use

Use for ANY technical issue:
- Test failures
- Bugs in production
- Unexpected behavior
- Performance problems
- Build failures
- Integration issues

**Use this ESPECIALLY when:**
- Under time pressure (emergencies make guessing tempting)
- “只需一个快速解决方案”似乎是显而易见的
- 您已经尝试过多次修复
- 之前的修复不起作用
- 你没有完全理解这个问题

**不要跳过以下情况：**
- Issue seems simple (simple bugs have root causes too)
- 你很着急（着急保证返工）
- Manager wants it fixed NOW (systematic is faster than thrashing)

## The Four Phases

You MUST complete each phase before proceeding to the next.

### Phase 1: Root Cause Investigation

**BEFORE attempting ANY fix:**

1. **Read Error Messages Carefully**
   - 不要跳过过去的错误或警告
   - They often contain the exact solution
   - Read stack traces completely
   - 记下行号、文件路径、错误代码

2. **Reproduce Consistently**
   - 你能可靠地触发它吗？
   - 具体步骤是什么？
   - 每次都会发生吗？
   - 如果不可重现→收集更多数据，不要猜测

3. **Check Recent Changes**
   - 是什么变化可能导致这种情况？
   - Git diff，最近的提交
   - 新的依赖项，配置更改
   - Environmental differences

4. **Gather Evidence in Multi-Component Systems**

   **当系统具有多个组件时（CI → 构建 → 签名、API → 服务 → 数据库）：**

   **在提出修复建议之前，添加诊断工具：**
   ```
   For EACH component boundary:
     - Log what data enters component
     - Log what data exits component
     - Verify environment/config propagation
     - Check state at each layer

   Run once to gather evidence showing WHERE it breaks
   THEN analyze evidence to identify failing component
   THEN investigate that specific component
   ```

   **Example (multi-layer system):**
   ```bash
   # Layer 1: Workflow
   echo "=== Secrets available in workflow: ==="
   echo "IDENTITY: ${IDENTITY:+SET}${IDENTITY:-UNSET}"

   # Layer 2: Build script
   echo "=== Env vars in build script: ==="
   env | grep IDENTITY || echo "IDENTITY not in environment"

   # Layer 3: Signing script
   echo "=== Keychain state: ==="
   security list-keychains
   security find-identity -v

   # Layer 4: Actual signing
   codesign --sign "$IDENTITY" --verbose=4 "$APP"
   ```

   **这揭示了：**哪一层失败了（秘密→工作流程✓，工作流程→构建✗）

5. **Trace Data Flow**

   **WHEN error is deep in call stack:**

   See `root-cause-tracing.md` in this directory for the complete backward tracing technique.

   **Quick version:**
   - 不良价值从何而来？
   - 什么叫这个价值不高？
   - Keep tracing up until you find the source
   - 从根源上解决，而不是从症状上解决

### Phase 2: Pattern Analysis

**Find the pattern before fixing:**

1. **Find Working Examples**
   - Locate similar working code in same codebase
   - 有什么作品与已损坏的作品相似？

2. **Compare Against References**
   - 如果实现模式，请完整阅读参考实现
   - 不要略读 - 阅读每一行
   - Understand the pattern fully before applying

3. **Identify Differences**
   - 工作和坏掉有什么区别？
   - 列出每一个差异，无论多么小
   - 不要认为“那不重要”

4. **Understand Dependencies**
   - 这还需要什么其他组件？
   - 什么设置、配置、环境？
   - 它做出了什么假设？

### Phase 3: Hypothesis and Testing

**Scientific method:**

1. **Form Single Hypothesis**
   - 明确说明：“我认为 X 是根本原因，因为 Y”
   - Write it down
   - 要具体，不要含糊

2. **Test Minimally**
   - Make the SMALLEST possible change to test hypothesis
   - One variable at a time
   - 不要一次修复多个问题

3. **Verify Before Continuing**
   - 有效吗？是 → 第 4 阶段
   - 没起作用？形成新的假设
   - 不要在顶部添加更多修复

4. **当你不知道时**
   - 说“我不明白X”
   - 别假装知道
   - Ask for help
   - Research more

### Phase 4: Implementation

**解决根本原因，而不是症状：**

1. **Create Failing Test Case**
   - Simplest possible reproduction
   - Automated test if possible
   - One-off test script if no framework
   - MUST have before fixing
   - Use the `superpowers:test-driven-development` skill for writing proper failing tests

2. **Implement Single Fix**
   - Address the root cause identified
   - ONE change at a time
   - 没有“当我在这里”的改进
   - No bundled refactoring

3. **Verify Fix**
   - 现在测试通过了吗？
   - 其他测试没有被破坏吗？
   - 问题真的解决了吗？

4. **如果修复不起作用**
   - STOP
   - 计数：您尝试过多少次修复？
   - 如果 < 3：返回阶段 1，用新信息重新分析
   - **如果 ≥ 3：停止并质疑架构（下面的步骤 5）**
   - 在没有进行架构讨论的情况下，不要尝试修复 #4

5. **如果 3 个以上修复失败：问题架构​​*

   **Pattern indicating architectural problem:**
   - Each fix reveals new shared state/coupling/problem in different place
   - 修复需要“大规模重构”才能实施
   - Each fix creates new symptoms elsewhere

   **STOP and question fundamentals:**
   - 这种模式从根本上来说合理吗？
   - 我们是“纯粹因为惯性而坚持下去”吗？
   - 我们应该重构架构还是继续修复症状？

   **Discuss with your human partner before attempting more fixes**

   This is NOT a failed hypothesis - this is a wrong architecture.

## Red Flags - STOP and Follow Process

If you catch yourself thinking:
- “现在快速修复，稍后再调查”
- “尝试改变 X 看看是否有效”
- “添加多个更改，运行测试”
- “跳过测试，我手动验证”
- “可能是X，让我解决这个问题”
- “我不完全明白，但这可能有用”
- “模式说 X，但我会以不同的方式对其进行调整”
- “以下是主要问题：[列出未经调查的修复]”
- Proposing solutions before tracing data flow
- **“再尝试一次修复”（当已尝试 2+ 次时）**
- **Each fix reveals new problem in different place**

**ALL of these mean: STOP. Return to Phase 1.**

**如果 3 个以上修复失败：** 质疑架构（参见阶段 4.5）

## 你的人类伴侣发出的信号表明你做错了

**Watch for these redirections:**
- “那不是发生了吗？” - 你假设没有验证
- “它会告诉我们……吗？” - 你应该增加证据收集
- “停止猜测”——你在不理解的情况下提出修复方案
- “Ultrathink this”——质疑基本面，而不仅仅是症状
- “我们被困住了？” （沮丧）-你的方法不起作用

**When you see these:** STOP. Return to Phase 1.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| “问题很简单，不需要流程”|简单的问题也有根本原因。对于简单的错误，处理速度很快。 |
| “紧急情况，没有时间处理”|系统调试比猜测和检查颠簸更快。 |
| “先尝试一下，然后再调查” |第一个修复设置了模式。从一开始就做对。 |
| “确认修复有效后我将编写测试” |未经测试的修复不会持续下去。首先测试证明这一点。 |
| “一次进行多个修复可以节省时间”|无法隔离有效的方法。导致新的错误。 |
| “参考资料太长，我会调整模式”|部分理解肯定会出现错误。完整地阅读它。 |
| “我看到问题了，让我解决它” |看到症状≠了解根本原因。 |
| “再尝试一次修复”（两次以上失败后）| 3+次失败=架构问题。问题模式，不要再修复。 |

## Quick Reference

| Phase | Key Activities | Success Criteria |
|-------|---------------|------------------|
| **1.根本原因** |读取错误、重现、检查更改、收集证据 |了解什么和为什么 |
| **2.图案** |查找工作示例，进行比较 |找出差异|
| **3.假设** |形成理论，最少测试 |证实的或新的假设|
| **4.实施** |创建测试、修复、验证 |错误已解决，测试通过 |

## 当流程显示“没有根本原因”时

如果系统调查显示问题确实是环境性的、时间相关的或外部的：

1. 您已完成该过程
2. Document what you investigated
3. 实施适当的处理（重试、超时、错误消息）
4. Add monitoring/logging for future investigation

**但是：** 95% 的“无根本原因”案例调查不完整。

## Supporting Techniques

These techniques are part of systematic debugging and available in this directory:

- **`root-cause-tracing.md`** - Trace bugs backward through call stack to find original trigger
- **`defense-in-depth.md`** - Add validation at multiple layers after finding root cause
- **`condition-based-waiting.md`** - Replace arbitrary timeouts with condition polling

**Related skills:**
- **superpowers:test-driven-development** - 用于创建失败的测试用例（第 4 阶段，步骤 1）
- **superpowers:verification-before-completion** - Verify fix worked before claiming success

## Real-World Impact

From debugging sessions:
- Systematic approach: 15-30 minutes to fix
- Random fixes approach: 2-3 hours of thrashing
- 首次修复率：95% vs 40%
- New bugs introduced: Near zero vs common
