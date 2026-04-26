# Gemini CLI Tool Mapping

技能使用 Claude Code 工具名称。当您在技能中遇到这些问题时，请使用您的平台等效项：

| Skill references | Gemini CLI equivalent |
|-----------------|----------------------|
| `Read` (file reading) | `read_file` |
| `Write` (file creation) | `write_file` |
| `Edit` (file editing) | `replace` |
| `Bash` (run commands) | `run_shell_command` |
| `Grep` (search file content) | `grep_search` |
| `Glob` (search files by name) | `glob` |
| `TodoWrite` (task tracking) | `write_todos` |
| `Skill` tool (invoke a skill) | `activate_skill` |
| `WebSearch` | `google_web_search` |
| `WebFetch` | `web_fetch` |
| `Task` 工具（调度子代理） |没有等效项 — Gemini CLI 不支持子代理 |

## No subagent support

Gemini CLI 没有相当于 Claude Code 的“Task”工具。依赖子代理调度的技能（“子代理驱动开发”、“调度并行代理”）将通过“执行计划”回退到单会话执行。

## Additional Gemini CLI tools

These tools are available in Gemini CLI but have no Claude Code equivalent:

| Tool | Purpose |
|------|---------|
| `list_directory` | List files and subdirectories |
| `save_memory` | Persist facts to GEMINI.md across sessions |
| `ask_user` | Request structured input from the user |
| `tracker_create_task` |丰富的任务管理（创建、更新、列表、可视化）|
| `enter_plan_mode` / `exit_plan_mode` | Switch to read-only research mode before making changes |
