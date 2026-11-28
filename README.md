# Desktop CLI MCP

An Agent Skill for connecting desktop apps to Codex CLI, Claude Code, and Antigravity (`agy`). It documents Spinoff's approach to launching signed-in CLIs, giving each chat turn a scoped HTTP MCP route, exposing the same tools over stdio, and streaming replies, tool calls, and workspace updates to the desktop.

## Install

Copy [SKILL.md](SKILL.md) and the [references](references/) directory into a folder named `desktop-cli-mcp` at one of these locations. Keep the paths relative to each other.

| Agent | In a project | Across your projects | Invoke |
| --- | --- | --- | --- |
| Codex | `.agents/skills/desktop-cli-mcp/` | `~/.agents/skills/desktop-cli-mcp/` | `$desktop-cli-mcp` |
| Claude Code | `.claude/skills/desktop-cli-mcp/` | `~/.claude/skills/desktop-cli-mcp/` | `/desktop-cli-mcp` |
| Antigravity app or CLI | `.agents/skills/desktop-cli-mcp/` | `~/.gemini/config/skills/desktop-cli-mcp/` | `/desktop-cli-mcp` |

See the installation docs for each agent. [Codex skill paths](https://developers.openai.com/api/reference/cli#installation), [Claude Code skill paths](https://code.claude.com/docs/en/skills#choose-where-skills-load), [Antigravity skills](https://antigravity.google/docs/skills)

Start a new session in the target project. In any repo, you can also point your agent directly at the local copy of `SKILL.md`. For example, ask it to use `desktop-cli-mcp` to make a desktop editor launch your installed CLI and refresh the current view when an MCP edit commits.

## References

- [CLI invocations](references/cli-invocations.md) covers launch arguments, model discovery, stream parsing, cancellation, and Codex image generation.
- [Loopback HTTP and stdio MCP](references/loopback-mcp.md) covers authentication, turn lifetime, shared tools, revisions, and database contention.
- [Chat and activity UI](references/chat-and-activity-ui.md) covers chat persistence, progress, and live workspace refresh.

The launch examples reflect Spinoff's implementation. Check the installed binaries for version-specific flags and event shapes before adopting them.
