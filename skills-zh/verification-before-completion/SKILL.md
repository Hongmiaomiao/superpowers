---
name: verification-before-completion
描述：在提交或创建 PR 之前，在即将声明工作已完成、修复或通过时使用 - 需要在做出任何成功声明之前运行验证命令并确认输出；证据总是先于断言
---

# Verification Before Completion

## Overview

在没有验证的情况下声称工作已经完成是不诚实的，而不是效率。

**核心原则：** 证据先于主张，始终如此。

**Violating the letter of this rule is violating the spirit of this rule.**

## The Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

如果您没有运行此消息中的验证命令，则不能声称它通过了。

## The Gate Function

```
BEFORE claiming any status or expressing satisfaction:

1. IDENTIFY: What command proves this claim?
2. RUN: Execute the FULL command (fresh, complete)
3. READ: Full output, check exit code, count failures
4. VERIFY: Does output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim

Skip any step = lying, not verifying
```

## Common Failures

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
|测试通过 |测试命令输出：0 次失败 |上一次运行，“应该通过”|
|棉绒清洁 | Linter 输出：0 个错误 |部分检查、推断 |
|构建成功|构建命令：exit 0 | Linter 通过，日志看起来不错 |
|错误已修复 |测试原始症状：通过|代码已更改，假设已修复 |
| Regression test works | Red-green cycle verified | Test passes once |
|代理完成 | VCS diff 显示更改 |代理报告“成功”|
| Requirements met | Line-by-line checklist | Tests passing |

## Red Flags - STOP

- 使用“应该”、“可能”、“似乎”
- 在验证之前表达满意（“太棒了！”、“完美！”、“完成！”等）
- About to commit/push/PR without verification
- Trusting agent success reports
- Relying on partial verification
- 想着“就这一次”
- Tired and wanting work over
- **ANY wording implying success without having run verification**

## Rationalization Prevention

| Excuse | Reality |
|--------|---------|
| “现在应该工作了” |运行验证 |
| “我有信心” |信心≠证据|
| “就这一次”|无一例外 |
| “Linter 通过”| Linter ≠ 编译器 |
| 《代理说成功》|独立验证 |
| “我累了” |疲惫≠借口|
| “部分检查就足够了”|部分证明不了什么|
| “不同的词语，因此规则不适用”|精神重于文字|

## Key Patterns

**Tests:**
```
✅ [Run test command] [See: 34/34 pass] "All tests pass"
❌ "Should pass now" / "Looks correct"
```

**Regression tests (TDD Red-Green):**
```
✅ Write → Run (pass) → Revert fix → Run (MUST FAIL) → Restore → Run (pass)
❌ "I've written a regression test" (without red-green verification)
```

**Build:**
```
✅ [Run build] [See: exit 0] "Build passes"
❌ "Linter passed" (linter doesn't check compilation)
```

**Requirements:**
```
✅ Re-read plan → Create checklist → Verify each → Report gaps or completion
❌ "Tests pass, phase complete"
```

**Agent delegation:**
```
✅ Agent reports success → Check VCS diff → Verify changes → Report actual state
❌ Trust agent report
```

## Why This Matters

From 24 failure memories:
- 你的人类伴侣说“我不相信你”——信任被打破
- Undefined functions shipped - would crash
- Missing requirements shipped - incomplete features
- 时间浪费在错误完成→重定向→返工上
- 违规：“诚实是核心价值观。如果你撒谎，你就会被取代。”

## When To Apply

**ALWAYS before:**
- ANY variation of success/completion claims
- ANY expression of satisfaction
- ANY positive statement about work state
- 承诺、公关创建、任务完成
- Moving to next task
- Delegating to agents

**Rule applies to:**
- Exact phrases
- Paraphrases and synonyms
- Implications of success
- ANY communication suggesting completion/correctness

## The Bottom Line

**No shortcuts for verification.**

Run the command. Read the output. THEN claim the result.

This is non-negotiable.
