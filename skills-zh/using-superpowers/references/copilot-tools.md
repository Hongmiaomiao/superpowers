# Copilot CLI Tool Mapping

技能使用 Claude Code 工具名称。当您在技能中遇到这些问题时，请使用您的平台等效项：

| Skill references | Copilot CLI equivalent |
|-----------------|----------------------|
| `Read` (file reading) | `view` |
| `Write` (file creation) | `create` |
| `Edit` (file editing) | `edit` |
| `Bash` (run commands) | `bash` |
| `Grep` (search file content) | `grep` |
| `Glob` (search files by name) | `glob` |
| `Skill` tool (invoke a skill) | `skill` |
| `WebFetch` | `web_fetch` |
| `Task` tool (dispatch subagent) | `task` (see [Agent types](#agent-types)) |
| Multiple `Task` calls (parallel) | Multiple `task` calls |
|任务状态/输出 | `read_agent`、`list_agents` |
| `TodoWrite` (task tracking) | `sql` with built-in `todos` table |
| `网络搜索` |没有等效项 — 将“web_fetch”与搜索引擎 URL 一起使用 |
| `进入计划模式` / `退出计划模式` |没有同等内容 - 留在主会议 |

## Agent types

Copilot CLI 的“task”工具接受“agent_type”参数：

| Claude Code agent | Copilot CLI equivalent |
|-------------------|----------------------|
| `通用` | `“通用”` |
| `探索` | `“探索”` |
| Named plugin agents (e.g. `superpowers:code-reviewer`) | Discovered automatically from installed plugins |

## Async shell sessions

Copilot CLI 支持持久异步 shell 会话，该会话没有直接的 Claude Code 等效项：

| Tool | Purpose |
|------|---------|
| `bash` with `async: true` | Start a long-running command in the background |
| `write_bash` | Send input to a running async session |
| `read_bash` | Read output from an async session |
| `stop_bash` | Terminate an async session |
| `list_bash` | List all active shell sessions |

## Additional Copilot CLI tools

| Tool | Purpose |
|------|---------|
| `store_memory` | Persist facts about the codebase for future sessions |
| `report_intent` | Update the UI status line with current intent |
| `sql` |查询会话的 SQLite 数据库（todos、元数据）|
| `fetch_copilot_cli_documentation` | Look up Copilot CLI documentation |
| GitHub MCP 工具 (`github-mcp-server-*`) |本机 GitHub API 访问（问题、PR、代码搜索）|
