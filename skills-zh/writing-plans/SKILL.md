---
name: writing-plans
描述：当您在接触代码之前对多步骤任务有规范或要求时使用
---

# Writing Plans

## Overview

假设工程师对我们的代码库的背景为零并且品味有问题，则编写全面的实施计划。记录他们需要知道的一切：每个任务要接触哪些文件、代码、测试、他们可能需要检查的文档、如何测试它。将整个计划作为小任务交给他们。干燥。亚格尼。时分驱动。频繁提交。

假设他们是一位熟练的开发人员，但对我们的工具集或问题领域几乎一无所知。假设他们不太了解良好的测试设计。

**开始时宣布：**“我正在使用写作计划技能来创建实施计划。”

**Context:** This should be run in a dedicated worktree (created by brainstorming skill).

**将计划保存到：** `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`
- (User preferences for plan location override this default)

## Scope Check

如果规范涵盖多个独立的子系统，则应在头脑风暴期间将其分解为子项目规范。如果不是，建议将其分成单独的计划——每个子系统一个。每个计划都应该自行生成可工作、可测试的软件。

## File Structure

在定义任务之前，先确定将创建或修改哪些文件以及每个文件负责什么。这就是分解决策被锁定的地方。

- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
- 您可以最好地推理可以立即在上下文中保存的代码，并且当聚焦于文件时，您的编辑会更加可靠。优先选择较小的、集中的文件，而不是功能过多的大文件。
- 一起更改的文件应该一起存在。按职责划分，而不是按技术层划分。
- 在现有代码库中，遵循既定模式。如果代码库使用大文件，请不要单方面重组 - 但如果您正在修改的文件变得难以处理，那么在计划中进行拆分是合理的。

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**
- “编写失败的测试”-步骤
- “运行它以确保它失败”-步骤
- “实现最少的代码以使测试通过” - 步骤
- “运行测试并确保它们通过”- 步骤
- “提交”-步骤

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

- [ ] **Step 1: Write the failing test**

```python
def test_specific_behavior():
   结果 = 函数（输入）
   断言结果==预期
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m“壮举：添加特定功能”
```
````

## No Placeholders

每个步骤都必须包含工程师需要的实际内容。这些是**计划失败**——永远不要写它们：
- “待定”、“TODO”、“稍后实施”、“填写详细信息”
- “添加适当的错误处理”/“添加验证”/“处理边缘情况”
- “为上述内容编写测试”（没有实际的测试代码）
- “与任务 N 类似”（重复代码 - 工程师可能会乱序读取任务）
- Steps that describe what to do without showing how (code blocks required for code steps)
- 对任何任务中未定义的类型、函数或方法的引用

## Remember
- Exact file paths always
- 每个步骤中的完整代码 - 如果某个步骤更改了代码，请显示代码
- Exact commands with expected output
- DRY、YAGNI、TDD、频繁提交

## Self-Review

写完完整的计划后，以新的眼光审视规范并对照它检查计划。这是您自己运行的清单，而不是子代理调度。

**1.规范覆盖范围：** 浏览规范中的每个部分/要求。你能指出一个实现它的任务吗？列出所有差距。

**2.占位符扫描：** 在您的计划中搜索危险信号 - 上面“无占位符”部分中的任何模式。修复它们。

**3.类型一致性：** 您在后续任务中使用的类型、方法签名和属性名称是否与您在早期任务中定义的相匹配？任务 3 中名为“clearLayers()”但任务 7 中名为“clearFullLayers()”的函数是一个错误。

如果发现问题，请内联修复它们。无需重新审查——只需修复并继续。如果您发现没有任务的规范要求，请添加任务。

## Execution Handoff

保存计划后，提供执行选择：

**“计划完成并保存到 `docs/superpowers/plans/<filename>.md`。两个执行选项：**

**1.子代理驱动（推荐）** - 我为每个任务调度一个新的子代理，在任务之间进行审查，快速迭代

**2.内联执行** - 使用执行计划、带检查点的批量执行来执行此会话中的任务

**哪种方法？”**

**If Subagent-Driven chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:subagent-driven-development
- 每个任务新的子代理+两阶段审查

**If Inline Execution chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:executing-plans
- Batch execution with checkpoints for review
