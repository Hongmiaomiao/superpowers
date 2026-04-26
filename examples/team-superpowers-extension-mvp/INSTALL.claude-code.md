# Install Guide (Claude Code)

This guide shows one practical way to install the team extension MVP while keeping superpowers core untouched.

## Prerequisite

- Superpowers is already installed in Claude Code.
- You can use local skills from your user skills directory.

## Install Steps

1) Create a local team skills directory:

```bash
mkdir -p ~/.agents/skills/team-superpowers-extension/skills
```

2) Copy this MVP skill into that directory:

```bash
cp -R /workspace/examples/team-superpowers-extension-mvp/skills/tech-doc-validation \
  ~/.agents/skills/team-superpowers-extension/skills/
```

3) Restart Claude Code session so it can discover newly added skills.

4) Verify the skill is available by asking:

```text
Use tech-doc-validation and explain when it should run.
```

If the agent can explain the gate and required outputs, installation is successful.

## Team Distribution Recommendation

For team use, do not rely on manual copy in the long term. Prefer one of these:

- Internal git repo for team skills + a bootstrap install script
- Internal plugin package published via your company marketplace

This MVP keeps installation simple for fast validation.
