---
name: tech-doc-validation
description: Use after brainstorming and before writing-plans when a proposed solution depends on frameworks, SDKs, CLIs, or APIs that may have changed recently.
---

# Tech Documentation Validation Gate

## Purpose

Add a mandatory pre-plan research gate between `brainstorming` and `writing-plans`.

This skill verifies that the plan will target current official docs and version behaviors, not stale assumptions.

## When to Use

Use this skill when all are true:
- You already have an approved design/spec.
- You are about to invoke `writing-plans`.
- The design uses one or more versioned technologies (frameworks, libraries, SDKs, CLIs, cloud APIs).

## Hard Gate

Do NOT invoke `writing-plans` until this skill completes and produces required outputs.

If external docs cannot be confirmed, stop and ask the user whether to:
- pin to a known stable version, or
- pause planning until documentation access is available.

## Required Outputs

Write these files under `docs/team-workflow/`:

1. `tech-stack-inventory.md`
   - Technologies in scope
   - Current assumed versions
   - Critical APIs/features used by the design

2. `doc-validation-report.md`
   - Official documentation URLs checked
   - Latest version found (or explicitly pinned version)
   - Breaking changes / deprecations relevant to the design
   - Confidence and unresolved risks

3. `planning-constraints.md`
   - Constraints that `writing-plans` must follow
   - Forbidden outdated syntax/APIs
   - Required migration or compatibility decisions

## Validation Checklist

- [ ] Extract all technologies from the approved design.
- [ ] For each technology, confirm official docs source and version.
- [ ] Identify breaking changes and deprecated APIs affecting design.
- [ ] Convert findings into explicit plan constraints.
- [ ] Save required outputs.
- [ ] Ask user for confirmation before invoking `writing-plans`.

## Handoff Message

After writing all outputs, send:

`Tech doc validation complete. Outputs saved to docs/team-workflow/. Please confirm whether to proceed to writing-plans using these constraints.`

