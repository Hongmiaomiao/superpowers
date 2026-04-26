---
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
---

# Executing Plans

## Overview

加载计划，严格审查，执行所有任务，完成后报告。

**开始时宣布：**“我正在使用执行计划技能来实施这个计划。”

**注意：** 告诉你的人类伙伴，通过访问子代理，超级大国的效果会更好。如果在具有子代理支持的平台（例如 Claude Code 或 Codex）上运行，其工作质量将显着提高。如果子代理可用，请使用 superpowers:subagent-driven-development 而不是此技能。

## The Process

### Step 1: Load and Review Plan
1. Read plan file
2. Review critically - identify any questions or concerns about the plan
3. If concerns: Raise them with your human partner before starting
4. If no concerns: Create TodoWrite and proceed

### Step 2: Execute Tasks

For each task:
1. Mark as in_progress
2. Follow each step exactly (plan has bite-sized steps)
3. Run verifications as specified
4. Mark as completed

### Step 3: Complete Development

After all tasks complete and verified:
- 宣布：“我正在使用完成开发分支技能来完成这项工作。”
- **REQUIRED SUB-SKILL:** Use superpowers:finishing-a-development-branch
- 遵循该技能来验证测试、呈现选项、执行选择

## When to Stop and Ask for Help

**STOP executing immediately when:**
- 遇到阻碍（缺少依赖项、测试失败、指令不清楚）
- Plan has critical gaps preventing starting
- 你不明白指令
- Verification fails repeatedly

**Ask for clarification rather than guessing.**

## When to Revisit Earlier Steps

**Return to Review (Step 1) when:**
- Partner updates the plan based on your feedback
- Fundamental approach needs rethinking

**不要强行通过阻碍** - 停下来询问。

## Remember
- Review plan critically first
- Follow plan steps exactly
- 不要跳过验证
- Reference skills when plan says to
- 堵住就停下来，别乱猜
- Never start implementation on main/master branch without explicit user consent

## Integration

**Required workflow skills:**
- **superpowers:using-git-worktrees** - REQUIRED: Set up isolated workspace before starting
- **superpowers:writing-plans** - Creates the plan this skill executes
- **superpowers:finishing-a-development-branch** - Complete development after all tasks
