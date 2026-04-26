---
name: writing-skills
描述：在创建新技能、编辑现有技能或在部署之前验证技能是否有效时使用
---

# Writing Skills

## Overview

**Writing skills IS Test-Driven Development applied to process documentation.**

**个人技能位于特定于代理的目录中（Claude Code 为“~/.claude/skills”，Codex 为“~/.agents/skills/”）**

您编写测试用例（子代理的压力场景），观察它们失败（基线行为），编写技能（文档），观察测试通过（代理遵守），然后重构（关闭漏洞）。

**核心原则：** 如果你没有看到代理在没有技能的情况下失败，你就不知道该技能是否教授了正确的东西。

**REQUIRED BACKGROUND:** You MUST understand superpowers:test-driven-development before using this skill. That skill defines the fundamental RED-GREEN-REFACTOR cycle. This skill adapts TDD to documentation.

**官方指导：** 有关 Anthropic 的官方技能创作最佳实践，请参阅 anthropic-best-practices.md。本文档提供了额外的模式和指南，以补充该技能中以 TDD 为中心的方法。

## 什么是技能？

**技能**是经过验证的技术、模式或工具的参考指南。技能帮助未来的克劳德实例找到并应用有效的方法。

**技能是：** 可重复使用的技术、模式、工具、参考指南

**Skills are NOT:** Narratives about how you solved a problem once

## TDD Mapping for Skills

| TDD Concept | Skill Creation |
|-------------|----------------|
| **Test case** | Pressure scenario with subagent |
| **Production code** | Skill document (SKILL.md) |
| **Test fails (RED)** | Agent violates rule without skill (baseline) |
| **Test passes (GREEN)** | Agent complies with skill present |
| **Refactor** | Close loopholes while maintaining compliance |
| **Write test first** | Run baseline scenario BEFORE writing skill |
| **Watch it fail** | Document exact rationalizations agent uses |
| **Minimal code** | Write skill addressing those specific violations |
| **Watch it pass** | Verify agent now complies |
| **重构周期** |寻找新的合理化→堵塞→重新验证|

The entire skill creation process follows RED-GREEN-REFACTOR.

## When to Create a Skill

**Create when:**
- 技术对你来说并不直观明显
- 您可以在项目中再次引用它
- Pattern applies broadly (not project-specific)
- Others would benefit

**不要为以下目的创建：**
- One-off solutions
- Standard practices well-documented elsewhere
- Project-specific conventions (put in CLAUDE.md)
- 机械约束（如果可以通过正则表达式/验证强制执行，则将其自动化 - 保存判断调用的文档）

## Skill Types

### Technique
具体方法和步骤（基于条件的等待、根本原因追踪）

### Pattern
思考问题的方式（带标志的扁平化、测试不变量）

### Reference
API文档、语法指南、工具文档（office文档）

## Directory Structure


```
skills/
  skill-name/
    SKILL.md              # Main reference (required)
    supporting-file.*     # Only if needed
```

**Flat namespace** - all skills in one searchable namespace

**Separate files for:**
1. **大量参考**（100 多行）- API 文档，全面的语法
2. **可重用工具** - 脚本、实用程序、模板

**Keep inline:**
- Principles and concepts
- 代码模式（< 50 行）
- Everything else

## SKILL.md Structure

**Frontmatter (YAML):**
- Two required fields: `name` and `description` (see [agentskills.io/specification](https://agentskills.io/specification) for all supported fields)
- Max 1024 characters total
- `name`：仅使用字母、数字和连字符（无括号、特殊字符）
- `description`：第三人称，仅描述何时使用（而不是它的作用）
  - 从“Use when...”开始，重点关注触发条件
  - 包括具体症状、情况和背景
  - **永远不要总结技能的流程或工作流程**（请参阅 CSO 部分了解原因）
  - Keep under 500 characters if possible

```markdown
---
name: Skill-Name-With-Hyphens
description: Use when [specific triggering conditions and symptoms]
---

# Skill Name

## Overview
What is this? Core principle in 1-2 sentences.

## When to Use
[Small inline flowchart IF decision non-obvious]

Bullet list with SYMPTOMS and use cases
When NOT to use

## Core Pattern (for techniques/patterns)
Before/after code comparison

## Quick Reference
Table or bullets for scanning common operations

## Implementation
Inline code for simple patterns
Link to file for heavy reference or reusable tools

## Common Mistakes
What goes wrong + fixes

## Real-World Impact (optional)
Concrete results
```


## Claude Search Optimization (CSO)

**Critical for discovery:** Future Claude needs to FIND your skill

### 1. Rich Description Field

**目的：** 克劳德阅读描述来决定为给定任务加载哪些技能。让它回答：“我现在应该读这个技能吗？”

**格式：** 以“Use when...”开头，重点关注触发条件

**关键：描述=何时使用，而不是技能的作用**

描述应仅描述触发条件。不要在描述中总结技能的流程或工作流程。

**为什么这很重要：** 测试显示，当描述总结了技能的工作流程时，克劳德可能会遵循描述而不是阅读完整的技能内容。尽管该技能的流程图清楚地显示了两次审查（规范合规性然后是代码质量），但“任务之间的代码审查”的描述导致克劳德进行了一次审查。

当描述改为“在执行具有独立任务的实施计划时使用”（没有工作流程摘要）时，克劳德正确地阅读了流程图并遵循了两阶段审核流程。

**The trap:** Descriptions that summarize workflow create a shortcut Claude will take. The skill body becomes documentation Claude skips.

```yaml
# ❌ BAD: Summarizes workflow - Claude may follow this instead of reading skill
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ❌ BAD: Too much process detail
description: Use for TDD - write test first, watch it fail, write minimal code, refactor

# ✅ GOOD: Just triggering conditions, no workflow summary
description: Use when executing implementation plans with independent tasks in the current session

# ✅ GOOD: Triggering conditions only
description: Use when implementing any feature or bugfix, before writing implementation code
```

**Content:**
- 使用表明该技能适用的具体触发因素、症状和情况
- 描述*问题*（竞争条件、不一致的行为）而不是*特定于语言的症状*（setTimeout、睡眠）
- Keep triggers technology-agnostic unless the skill itself is technology-specific
- 如果技能是特定于技术的，请在触发器中明确说明
- Write in third person (injected into system prompt)
- **永远不要总结技能的流程或工作流程**

```yaml
# ❌ BAD: Too abstract, vague, doesn't include when to use
description: For async testing

# ❌ BAD: First person
description: I can help you with async tests when they're flaky

# ❌ BAD: Mentions technology but skill isn't specific to it
description: Use when tests use setTimeout/sleep and are flaky

# ✅ GOOD: Starts with "Use when", describes problem, no workflow
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

# ✅ GOOD: Technology-specific skill with explicit trigger
description: Use when using React Router and handling authentication redirects
```

### 2. Keyword Coverage

Use words Claude would search for:
- 错误消息：“挂钩超时”、“ENOTEMPTY”、“竞争条件”
- 症状：“片状”、“悬挂”、“僵尸”、“污染”
- 同义词：“超时/挂起/冻结”、“清理/拆卸/afterEach”
- 工具：实际命令、库名称、文件类型

### 3. Descriptive Naming

**使用主动语态，动词在前：**
- ✅ “创造技能”而不是“创造技能”
- ✅ `基于条件的等待`而不是`异步测试助手`

### 4. Token Efficiency (Critical)

**Problem:** getting-started and frequently-referenced skills load into EVERY conversation. Every token counts.

**Target word counts:**
- 入门工作流程：每个 <150 字
- 常用技能：总字数<200
- 其他技能：<500字（仍要简洁）

**Techniques:**

**Move details to tool help:**
```bash
# ❌ BAD: Document all flags in SKILL.md
search-conversations supports --text, --both, --after DATE, --before DATE, --limit N

# ✅ GOOD: Reference --help
search-conversations supports multiple modes and filters. Run --help for details.
```

**Use cross-references:**
```markdown
# ❌ BAD: Repeat workflow details
When searching, dispatch subagent with template...
[20 lines of repeated instructions]

# ✅ GOOD: Reference other skill
Always use subagents (50-100x context savings). REQUIRED: Use [other-skill-name] for workflow.
```

**Compress examples:**
```markdown
# ❌ BAD: Verbose example (42 words)
your human partner: "How did we handle authentication errors in React Router before?"
You: I'll search past conversations for React Router authentication patterns.
[Dispatch subagent with search query: "React Router authentication error handling 401"]

# ✅ GOOD: Minimal example (20 words)
Partner: "How did we handle auth errors in React Router?"
You: Searching...
[Dispatch subagent → synthesis]
```

**Eliminate redundancy:**
- 不要重复交叉引用技能中的内容
- 不要解释从命令中显而易见的内容
- 请勿包含同一模式的多个示例

**Verification:**
```bash
wc -w skills/path/SKILL.md
# getting-started workflows: aim for <150 each
# Other frequently-loaded: aim for <200 total
```

**Name by what you DO or core insight:**
- ✅ `基于条件的等待` > `异步测试助手`
- ✅ “使用技能”而不是“技能使用”
- ✅ `扁平化标志` > `数据结构重构`
- ✅ `根本原因追踪` > `调试技术`

**Gerunds (-ing) work well for processes:**
- “创建技能”、“测试技能”、“使用日志进行调试”
- 活跃，描述您正在采取的行动

### 4. Cross-Referencing Other Skills

**When writing documentation that references other skills:**

仅使用技能名称，并带有明确的要求标记：
- ✅ 好：`**所需的子技能：** 使用超能力：测试驱动开发`
- ✅ 好：`**所需背景：**你必须了解超能力：系统调试`
- ❌ 不好：`查看技能/测试/测试驱动开发`（如果需要则不清楚）
- ❌ 不好：`@skills/testing/test-driven-development/SKILL.md`（强制加载，烧毁上下文）

**为什么没有 @ 链接：** `@` 语法会立即强制加载文件，在需要它们之前消耗 200k+ 上下文。

## Flowchart Usage

```dot
digraph when_flowchart {
    "Need to show information?" [shape=diamond];
    "Decision where I might go wrong?" [shape=diamond];
    "Use markdown" [shape=box];
    "Small inline flowchart" [shape=box];

    "Need to show information?" -> "Decision where I might go wrong?" [label="yes"];
    "Decision where I might go wrong?" -> "Small inline flowchart" [label="yes"];
    "Decision where I might go wrong?" -> "Use markdown" [label="no"];
}
```

**Use flowcharts ONLY for:**
- Non-obvious decision points
- Process loops where you might stop too early
- “何时使用 A 与 B”决策

**Never use flowcharts for:**
- 参考资料 → 表格、列表
- 代码示例 → Markdown 块
- 线性指令 → 编号列表
- 无语义的标签（step1、helper2）

有关 graphviz 样式规则，请参阅@graphviz-conventions.dot。

**为你的人类伙伴可视化：** 使用此目录中的 `render-graphs.js` 将技能的流程图渲染为 SVG：
```bash
./render-graphs.js ../some-skill           # Each diagram separately
./render-graphs.js ../some-skill --combine # All diagrams in one SVG
```

## Code Examples

**One excellent example beats many mediocre ones**

Choose most relevant language:
- 测试技术 → TypeScript/JavaScript
- 系统调试 → Shell/Python
- 数据处理 → Python

**Good example:**
- Complete and runnable
- Well-commented explaining WHY
- From real scenario
- Shows pattern clearly
- Ready to adapt (not generic template)

**不：**
- 以 5 种以上语言实施
- Create fill-in-the-blank templates
- Write contrived examples

你很擅长移植——一个很好的例子就足够了。

## File Organization

### Self-Contained Skill
```
defense-in-depth/
  SKILL.md    # Everything inline
```
时间：所有内容都合适，不需要大量参考

### Skill with Reusable Tool
```
condition-based-waiting/
  SKILL.md    # Overview + patterns
  example.ts  # Working helpers to adapt
```
何时：工具是可重用的代码，而不仅仅是叙述性的

### Skill with Heavy Reference
```
pptx/
  SKILL.md       # Overview + workflows
  pptxgenjs.md   # 600 lines API reference
  ooxml.md       # 500 lines XML structure
  scripts/       # Executable tools
```
When: Reference material too large for inline

## The Iron Law (Same as TDD)

```
NO SKILL WITHOUT A FAILING TEST FIRST
```

This applies to NEW skills AND EDITS to existing skills.

在测试之前先写技能？删除它。重新开始。
不测试就编辑技能？同样违规。

**No exceptions:**
- 不适合“简单添加”
- 不是为了“只是添加一个部分”
- 不适用于“文档更新”
- 不要将未经测试的更改保留为“参考”
- 运行测试时不要“适应”
- Delete means delete

**REQUIRED BACKGROUND:** The superpowers:test-driven-development skill explains why this matters. Same principles apply to documentation.

## Testing All Skill Types

Different skill types need different test approaches:

### Discipline-Enforcing Skills (rules/requirements)

**示例：** TDD、完成前验证、编码前设计

**Test with:**
- 学术问题：他们理解规则吗？
- 压力场景：他们在压力下服从吗？
- 多重压力叠加：时间+沉没成本+疲惫
- Identify rationalizations and add explicit counters

**Success criteria:** Agent follows rule under maximum pressure

### Technique Skills (how-to guides)

**示例：** 基于条件的等待、根本原因追踪、防御性编程

**Test with:**
- 应用场景：他们能正确应用该技术吗？
- 变化场景：它们是否处理边缘情况？
- 缺失信息测试：说明是否存在空白？

**Success criteria:** Agent successfully applies technique to new scenario

### Pattern Skills (mental models)

**示例：** 降低复杂性、信息隐藏概念

**Test with:**
- 识别场景：他们能识别模式何时应用吗？
- 应用场景：他们能使用心智模型吗？
- 反例：他们知道什么时候不应该申请吗？

**Success criteria:** Agent correctly identifies when/how to apply pattern

### Reference Skills (documentation/APIs)

**示例：** API 文档、命令参考、库指南

**Test with:**
- 检索场景：他们能找到正确的信息吗？
- 应用场景：他们能正确使用他们发现的东西吗？
- 差距测试：是否涵盖常见用例？

**Success criteria:** Agent finds and correctly applies reference information

## Common Rationalizations for Skipping Testing

| Excuse | Reality |
|--------|---------|
| “功力明显清晰”|您清楚≠其他代理清楚。测试一下。 |
| “这只是一个参考”|参考文献可能有空白、不清楚的部分。测试检索。 |
| “测试是矫枉过正”|未经测试的技能存在问题。总是。 15 分钟测试可节省数小时。 |
| “我会测试是否出现问题”|问题=特工无法使用技能。部署之前进行测试。 |
| “测试太繁琐”|测试比调试生产中的不良技能要简单得多。 |
| “我相信这很好” |过度自信会带来问题。无论如何都要测试一下。 |
| “学术评审就够了”|阅读≠使用。测试应用场景。 |
| “没有时间测试”|部署未经测试的技能会浪费更多时间来修复它。 |

**All of these mean: Test before deploying. No exceptions.**

## Bulletproofing Skills Against Rationalization

Skills that enforce discipline (like TDD) need to resist rationalization. Agents are smart and will find loopholes when under pressure.

**心理学注释：** 了解说服技巧为何有效可以帮助您系统地应用它们。有关权威、承诺、稀缺性、社会证明和统一原则的研究基础，请参阅说服原则.md（Cialdini，2021；Meincke 等人，2025）。

### Close Every Loophole Explicitly

不要只是陈述规则 - 禁止特定的解决方法：

<坏>
```markdown
Write code before test? Delete it.
```
</坏>

<好>
```markdown
Write code before test? Delete it. Start over.

**No exceptions:**
- Don't keep it as "reference"
- Don't "adapt" it while writing tests
- Don't look at it
- Delete means delete
```
</好>

### 解决“精神与文字”的争论

Add foundational principle early:

```markdown
**Violating the letter of the rules is violating the spirit of the rules.**
```

这切断了整个阶级的“我追随精神”的合理化。

### Build Rationalization Table

Capture rationalizations from baseline testing (see Testing section below). Every excuse agents make goes in the table:

```markdown
| Excuse | Reality |
|--------|---------|
| "Too simple to test" | Simple code breaks. Test takes 30 seconds. |
| "I'll test after" | Tests passing immediately prove nothing. |
| "Tests after achieve same goals" | Tests-after = "what does this do?" Tests-first = "what should this do?" |
```

### Create Red Flags List

Make it easy for agents to self-check when rationalizing:

```markdown
## Red Flags - STOP and Start Over

- Code before test
- "I already manually tested it"
- "Tests after achieve the same purpose"
- "It's about spirit not ritual"
- "This is different because..."

**All of these mean: Delete code. Start over with TDD.**
```

### Update CSO for Violation Symptoms

添加到描述：当您即将违反规则时的症状：

```yaml
description: use when implementing any feature or bugfix, before writing implementation code
```

## RED-GREEN-REFACTOR for Skills

Follow the TDD cycle:

### RED: Write Failing Test (Baseline)

Run pressure scenario with subagent WITHOUT the skill. Document exact behavior:
- 他们做出了什么选择？
- 他们使用了什么合理化理由（逐字）？
- 哪些压力引发了违规行为？

这就是“观察测试失败”——在编写技能之前，您必须了解代理自然会做什么。

### GREEN: Write Minimal Skill

写出解决这些具体合理化的技巧。不要为假设案例添加额外的内容。

Run same scenarios WITH skill. Agent should now comply.

### REFACTOR: Close Loopholes

代理找到新的合理化？添加显式计数器。重新测试直到防弹。

**测试方法：** 请参阅@testing-skills-with-subagents.md 了解完整的测试方法：
- How to write pressure scenarios
- 压力类型（时间、沉没成本、权威、疲惫）
- Plugging holes systematically
- Meta-testing techniques

## Anti-Patterns

### ❌ 叙述例子
“在 2025 年 10 月 3 日会话中，我们发现空的 projectDir 导致......”
**为什么不好：** 太具体，不可重用

### ❌ 多语言淡化
示例-js.js、示例-py.py、示例-go.go
**为什么不好：** 质量平庸，维护负担重

### ❌ 流程图中的代码
```dot
step1 [label="import fs"];
step2 [label="read file"];
```
**为什么不好：** 无法复制粘贴，难以阅读

### ❌ 通用标签
助手 1、助手 2、步骤 3、模式 4
**Why bad:** Labels should have semantic meaning

## STOP: Before Moving to Next Skill

**写完任何技能后，您必须停止并完成部署过程。**

**Do NOT:**
- Create multiple skills in batch without testing each
- Move to next skill before current one is verified
- 跳过测试，因为“批处理更高效”

**The deployment checklist below is MANDATORY for EACH skill.**

部署未经测试的技能=部署未经测试的代码。这是违反质量标准的。

## Skill Creation Checklist (TDD Adapted)

**IMPORTANT: Use TodoWrite to create todos for EACH checklist item below.**

**RED Phase - Write Failing Test:**
- [ ] 创建压力场景（纪律技能的 3+ 组合压力）
- [ ] Run scenarios WITHOUT skill - document baseline behavior verbatim
- [ ] Identify patterns in rationalizations/failures

**GREEN Phase - Write Minimal Skill:**
- [ ] 名称仅使用字母、数字、连字符（无括号/特殊字符）
- [ ] YAML frontmatter 以及必需的 `name` 和 `description` 字段（最多 1024 个字符；请参阅 [spec](https://agentskills.io/specification)）
- [ ] 描述以“何时使用”开头，并包括特定的触发因素/症状
- [ ] Description written in third person
- [ ] 搜索关键词（错误、症状、工具）
- [ ] Clear overview with core principle
- [ ] Address specific baseline failures identified in RED
- [ ] Code inline OR link to separate file
- [ ] One excellent example (not multi-language)
- [ ] Run scenarios WITH skill - verify agents now comply

**REFACTOR Phase - Close Loopholes:**
- [ ] Identify NEW rationalizations from testing
- [ ] Add explicit counters (if discipline skill)
- [ ] Build rationalization table from all test iterations
- [ ] Create red flags list
- [ ] Re-test until bulletproof

**Quality Checks:**
- [ ] Small flowchart only if decision non-obvious
- [ ] Quick reference table
- [ ] Common mistakes section
- [ ] No narrative storytelling
- [ ] Supporting files only for tools or heavy reference

**Deployment:**
- [ ] Commit skill to git and push to your fork (if configured)
- [ ] Consider contributing back via PR (if broadly useful)

## Discovery Workflow

How future Claude finds your skill:

1. **遇到问题**（“测试不稳定”）
3. **Finds SKILL** (description matches)
4. **扫描概述**（这相关吗？）
5. **Reads patterns** (quick reference table)
6. **Loads example** (only when implementing)

**Optimize for this flow** - put searchable terms early and often.

## The Bottom Line

**Creating skills IS TDD for process documentation.**

Same Iron Law: No skill without failing test first.
相同的循环：红色（基线）→绿色（编写技巧）→REFACTOR（关闭漏洞）。
相同的好处：更好的质量、更少的惊喜、万无一失的结果。

如果您在代码方面遵循 TDD，那么在技能方面也遵循 TDD。这与应用于文档的规则相同。
