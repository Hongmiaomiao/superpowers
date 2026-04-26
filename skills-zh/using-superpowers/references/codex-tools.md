# Codex Tool Mapping

技能使用 Claude Code 工具名称。当您在技能中遇到这些问题时，请使用您的平台等效项：

| Skill references | Codex equivalent |
|-----------------|------------------|
| `Task` tool (dispatch subagent) | `spawn_agent` (see [Named agent dispatch](#named-agent-dispatch)) |
| Multiple `Task` calls (parallel) | Multiple `spawn_agent` calls |
| Task returns result | `wait` |
| Task completes automatically | `close_agent` to free slot |
| `TodoWrite` (task tracking) | `update_plan` |
| `Skill` 工具（调用技能）|技能本地加载 - 只需按照说明操作即可 |
| `读取`、`写入`、`编辑`（文件）|使用您的本机文件工具 |
| `Bash` (run commands) | Use your native shell tools |

## Subagent dispatch requires multi-agent support

添加到您的 Codex 配置（`~/.codex/config.toml`）：

```toml
[features]
multi_agent = true
```

这使得“spawn_agent”、“wait”和“close_agent”能够实现“调度并行代理”和“子代理驱动开发”等技能。

## Named agent dispatch

Claude Code skills reference named agent types like `superpowers:code-reviewer`.
Codex 没有命名代理注册表 - `spawn_agent` 创建通用代理
来自内置角色（“default”、“explorer”、“worker”）。

When a skill says to dispatch a named agent type:

1. 找到代理的提示文件（例如“agents/code-reviewer.md”或技能的
   local prompt template like `code-quality-reviewer-prompt.md`)
2. Read the prompt content
3. 填充任何模板占位符（“{BASE_SHA}”、“{WHAT_WAS_IMPLMENTED}”等）
4. Spawn a `worker` agent with the filled content as the `message`

| Skill instruction | Codex equivalent |
|-------------------|------------------|
| `任务工具（超能力：代码审查器）` | `spawn_agent(agent_type="worker", message=...)` 和 `code-reviewer.md` 内容 |
|带有内联提示的“任务工具（通用）” | `spawn_agent(message=...)` 具有相同的提示 |

### Message framing

“message”参数是用户级输入，而不是系统提示。构建它
for maximum instruction adherence:

```
Your task is to perform the following. Follow the instructions below exactly.

<agent-instructions>
[filled prompt content from the agent's .md file]
</agent-instructions>

Execute this now. Output ONLY the structured response following the format
specified in the instructions above.
```

- 使用任务委托框架（“你的任务是……”）而不是角色框架（“你是……”）
- 将指令包装在 XML 标签中 — 该模型将带标签的块视为权威
- End with an explicit execution directive to prevent summarization of the instructions

### When this workaround can be removed

这种方法弥补了 Codex 的插件系统尚不支持“代理”的情况
`plugin.json` 中的字段。当“RawPluginManifest”获得“agents”字段时，
plugin can symlink to `agents/` (mirroring the existing `skills/` symlink) and
skills can dispatch named agent types directly.

## Environment Detection

Skills that create worktrees or finish branches should detect their
environment with read-only git commands before proceeding:

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

- `GIT_DIR != GIT_COMMON` → 已经在链接的工作树中（跳过创建）
- `BRANCH` 空 → 分离 HEAD（无法从沙箱分支/推送/PR）

See `using-git-worktrees` Step 0 and `finishing-a-development-branch`
Step 1 for how each skill uses these signals.

## Codex App Finishing

When the sandbox blocks branch/push operations (detached HEAD in an
外部管理的工作树），代理提交所有工作并通知
用户使用应用程序的本机控件：

- **“创建分支”** — 命名分支，然后通过应用程序 UI 提交/推送/PR
- **“移交到本地”** — 将工作转移到用户的本地结帐处

代理仍然可以运行测试、暂存文件并输出建议的分支
供用户复制的名称、提交消息和 PR 描述。
