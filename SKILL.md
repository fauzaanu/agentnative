---
name: desktop-cli-mcp
description: Build or debug two-way integrations between a desktop app and installed AI CLIs. Use for a desktop app that launches Codex, Claude Code, or Antigravity (agy), streams replies and tool activity, and exposes its workspace to agents through loopback HTTP and stdio MCP.
---

# Desktop CLI MCP

Use this skill when a desktop app needs to launch a signed-in local AI CLI and give it structured access to the same workspace the user is editing. The independent stdio entry point lets an external local agent work with that workspace from its own chat.

```text
Desktop UI <-- replies + activity -- App runner <-- stdio -- Local AI CLI
           --- prompt + Stop ------>            --- stdin -> (Codex / Claude / agy)
    ^                                                              |
    | workspace changes                                   loopback HTTP MCP
    |                                                              |
Workspace service and store <---------- Shared MCP tools <---------+
                                             ^
                                             | stdio MCP via app's mcp subcommand
                                             |
                                      External local AI CLI
```

## Design principles

- Reuse the user's installed CLI and its normal sign-in. Resolve a trusted executable and pass a controlled child environment. Show install and sign-in failures in the app.
- Inject the desktop's authenticated loopback endpoint at launch. Give each chat turn its own route and cancellation context. Keep the route's lifecycle separate from the CLI's resumable conversation ID.
- Route UI and MCP writes through the same domain operations. Provide both focused edits and batch or power tools. Document each `force: true` override, keep hard bounds, and apply user authorization independently of tool approval.
- Publish a workspace change after every committed MCP mutation, including changes already saved when Stop is pressed. Refresh affected views while the model is still running and preserve the user's selection, drafts, and focus.
- Stream replies and CLI-supplied Thinking activity. Use authenticated server events for the app's tool calls with bounded, redacted arguments and errors. Keep draft-only actions reviewable before the user applies them.

## Compliance Warning

- Use Google's unmodified `agy acp` or official `antigravity-acp` binary over ACP JSON-RPC for single-user, user-initiated interactive sessions. Never wrap `agy -p` or `agy --print` inside a third-party app, scrape or proxy OAuth tokens, or call undocumented internal quota endpoints. Section 6 allows Google to suspend or terminate accounts for unauthorized access. [Google ACP documentation](https://antigravity.google/docs/ide/extensions/acp/), [Antigravity FAQ](https://antigravity.google/docs/faq/), [Antigravity terms](https://antigravity.google/terms)
- Use the installed Codex CLI or `codex app-server` with native sign-in for local or open-source integrations. Never extract or proxy OAuth tokens. Use billed APIs for commercial or hosted services and bulk automated image rendering. [Codex App Server authentication](https://learn.chatgpt.com/docs/app-server), [OpenAI image generation API](https://developers.openai.com/api/docs/guides/image-generation)

## Implementation checklist

1. Start with one shared workspace read and one revision-checked write. Wire both Streamable HTTP and stdio to the same registry. Add change notifications, then extend parity to batch and long-running operations. See [Loopback HTTP and stdio MCP](references/loopback-mcp.md).
2. Add a CLI adapter with binary discovery, provider-specific transport, model selection, bounded message parsing, and cancellation. Verify its capabilities for the installed version. See [CLI invocations](references/cli-invocations.md).
3. Wire one persistent sidebar turn through reply streaming, a tool write, and live UI refresh. Reuse the progress model in a compact activity dialog for non-chat actions. See [Chat and activity UI](references/chat-and-activity-ui.md).
4. Verify fresh and resumed turns, a tool failure, Stop during an active call, a live mutation before the reply finishes, and the same read/write through stdio. Use an expendable local workspace and the intended signed-in CLI account.
