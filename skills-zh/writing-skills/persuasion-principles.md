# Persuasion Principles for Skill Design

## Overview

法学硕士遵循与人类相同的说服原则。了解这种心理可以帮助您设计更有效的技能 - 不是操纵，而是确保即使在压力下也能遵循关键实践。

**研究基础：** Meincke et al. (2025) 通过 N=28,000 次人工智能对话测试了 7 条说服原则。说服技巧使遵守率提高了一倍以上 (33% → 72%, p < .001)。

## The Seven Principles

### 1. Authority
**它是什么：** 对专业知识、证书或官方来源的尊重。

**How it works in skills:**
- 命令式语言：“你必须”、“从不”、“总是”
- 不可协商的框架：“没有例外”
- Eliminates decision fatigue and rationalization

**When to use:**
- 纪律执行技能（TDD、验证要求）
- Safety-critical practices
- Established best practices

**Example:**
```markdown
✅ Write code before test? Delete it. Start over. No exceptions.
❌ Consider writing tests first when feasible.
```

### 2. Commitment
**它是什么：** 与之前的行动、声明或公开声明保持一致。

**How it works in skills:**
- 需要公告：“公告技能使用情况”
- 强制明确的选择：“选择 A、B 或 C”
- Use tracking: TodoWrite for checklists

**When to use:**
- Ensuring skills are actually followed
- Multi-step processes
- Accountability mechanisms

**Example:**
```markdown
✅ When you find a skill, you MUST announce: "I'm using [Skill Name]"
❌ Consider letting your partner know which skill you're using.
```

### 3. Scarcity
**What it is:** Urgency from time limits or limited availability.

**How it works in skills:**
- 有时间限制的要求：“在继续之前”
- 顺序依赖：“紧接在 X 之后”
- Prevents procrastination

**When to use:**
- Immediate verification requirements
- Time-sensitive workflows
- 防止“我稍后再做”

**Example:**
```markdown
✅ After completing a task, IMMEDIATELY request code review before proceeding.
❌ You can review code when convenient.
```

### 4. Social Proof
**它是什么：** 遵循他人的行为或被认为是正常的行为。

**How it works in skills:**
- 通用模式：“每次”、“总是”
- 故障模式：“X 没有 Y = 故障”
- Establishes norms

**When to use:**
- Documenting universal practices
- Warning about common failures
- Reinforcing standards

**Example:**
```markdown
✅ Checklists without TodoWrite tracking = steps get skipped. Every time.
❌ Some people find TodoWrite helpful for checklists.
```

### 5. Unity
**它是什么：** 共享身份、“我们”、群体归属感。

**How it works in skills:**
- 协作语言：“我们的代码库”、“我们是同事”
- 共同目标：“我们都想要质量”

**When to use:**
- Collaborative workflows
- Establishing team culture
- Non-hierarchical practices

**Example:**
```markdown
✅ We're colleagues working together. I need your honest technical judgment.
❌ You should probably tell me if I'm wrong.
```

### 6. Reciprocity
**What it is:** Obligation to return benefits received.

**How it works:**
- Use sparingly - can feel manipulative
- Rarely needed in skills

**When to avoid:**
- Almost always (other principles more effective)

### 7. Liking
**What it is:** Preference for cooperating with those we like.

**How it works:**
- **请勿用于合规性**
- Conflicts with honest feedback culture
- Creates sycophancy

**When to avoid:**
- Always for discipline enforcement

## Principle Combinations by Skill Type

| Skill Type | Use | Avoid |
|------------|-----|-------|
|纪律执行 |权威+承诺+社会证明|喜欢，互惠|
|指导/技术|适度权威+团结|重磅权威|
|协作|团结+承诺|权威、喜欢 |
| Reference | Clarity only | All persuasion |

## Why This Works: The Psychology

**Bright-line rules reduce rationalization:**
- “你必须”消除决策疲劳
- 绝对语言消除了“这是一个例外吗？”问题
- Explicit anti-rationalization counters close specific loopholes

**Implementation intentions create automatic behavior:**
- 明确的触发器+所需的操作=自动执行
- “当 X 时，做 Y”比“通常做 Y”更有效
- Reduces cognitive load on compliance

**LLMs are parahuman:**
- Trained on human text containing these patterns
- Authority language precedes compliance in training data
- 经常建模的承诺序列（陈述→行动）
- Social proof patterns (everyone does X) establish norms

## Ethical Use

**Legitimate:**
- Ensuring critical practices are followed
- Creating effective documentation
- Preventing predictable failures

**Illegitimate:**
- Manipulating for personal gain
- Creating false urgency
- Guilt-based compliance

**测试：** 如果用户完全理解该技术，它是否能满足用户的真正兴趣？

## Research Citations

**Cialdini, R. B. (2021)。** *影响力：说服心理学（新的和扩展的）。* 哈珀商业杂志。
- Seven principles of persuasion
- Empirical foundation for influence research

**Meincke, L.、Shapiro, D.、Duckworth, A. L.、Mollick, E.、Mollick, L. 和 Cialdini, R. (2025)。** 叫我混蛋：说服 AI 遵守令人反感的请求。宾夕法尼亚大学。
- 通过 N=28,000 次 LLM 对话测试了 7 项原则
- 通过说服技巧，服从性提高了 33% → 72%
- 权威、承诺、稀缺最有效
- Validates parahuman model of LLM behavior

## Quick Reference

设计技能时，询问：

1. **它是什么类型？**（纪律、指导、参考）
2. **我想改变什么行为？**
3. **适用哪些原则？**（通常是权威+纪律承诺）
4. **我是否组合了太多？**（不要使用所有七个）
5. **这符合道德吗？**（服务于用户的真正利益？）
