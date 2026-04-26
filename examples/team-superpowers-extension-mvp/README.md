# Team Superpowers Extension MVP

This MVP demonstrates how to extend superpowers without modifying core skills.

## What this MVP adds

- A custom skill: `tech-doc-validation`
- A process gate between `brainstorming` and `writing-plans`
- Standard output artifacts for plan-time technology verification

## Why this is an extension (not a core modification)

- Superpowers core skills stay unchanged.
- Team-specific process control lives in a separate skill package.
- The extension can evolve independently and be reused across projects.

## Expected flow

1. `brainstorming` completes and design is approved.
2. `tech-doc-validation` runs.
3. Agent writes:
   - `docs/team-workflow/tech-stack-inventory.md`
   - `docs/team-workflow/doc-validation-report.md`
   - `docs/team-workflow/planning-constraints.md`
4. After user confirmation, `writing-plans` starts.

## Quick validation prompt

In Claude Code, after brainstorming is done, ask:

```text
Use tech-doc-validation now. Validate the latest official docs for all technologies in the approved design, write required outputs under docs/team-workflow, then wait for my confirmation before writing-plans.
```

## Notes

- This folder is an MVP example package for team workflow design.
- You can copy `skills/tech-doc-validation/` to your internal skills/plugin repo and expand it with company-specific policies.
