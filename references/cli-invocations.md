# CLI invocations

These launch examples use the `myapp` server name. Substitute your app's server name consistently in config, permission rules, and event filters. Angle-bracket arguments are supplied by the launcher. Construct an argument vector and pass the prompt through stdin.

## Discovery, login, and models

- Resolve an absolute executable using `PATH`. Fall back to executable files in `~/.local/bin`, `/opt/homebrew/bin`, and `/usr/local/bin` for desktop sessions with a sparse `PATH`. Report installation and sign-in errors separately.
- For login-backed chat and drafts, resolve home from the OS account and construct the child environment from a short `PATH` beginning with the CLI binary directory, the resolved `HOME`, and the generated app MCP bearer when needed. Leave provider API keys and alternate config or home overrides out of chat. A working CLI login avoids a separate API-key setup in the desktop app. Model work can still use an online account and its quota.
- Populate the picker without a network call. The example app parses the bounded `~/.codex/models_cache.json` catalog for Codex, keeping unique valid slugs with `visibility: "list"` and using a curated fallback. For Claude Code it uses aliases such as `sonnet` and `opus`. For Antigravity ACP, populate the picker from session configuration options when the agent exposes a model selector. [Google ACP documentation](https://antigravity.google/docs/ide/extensions/acp/)
- For process-per-turn CLI adapters, offer Default by omitting `--model`. Pass an explicit choice as two arguments, `--model` and the validated ID. The example app accepts identifiers matching `^[A-Za-z0-9][A-Za-z0-9._:/-]{0,127}(\[1m\])?$`. Treat selected and reported models separately. Carry forward the latest model reported in normalized progress.
- Verify flag availability, one new turn, one resume, and one authenticated test tool call against the version you ship. The launch patterns below are source-checked. Provider flags, model catalogs, and event formats can change between versions.

## Codex CLI

Use `codex app-server` over stdio for interactive clients that need native sign-in, approvals, and streamed events. The local CLI examples below are scoped to local or open-source integrations using native sign-in. Never extract or proxy OAuth tokens. Use billed APIs for commercial or hosted services and bulk automated image rendering. [Codex App Server](https://learn.chatgpt.com/docs/app-server), [OpenAI image generation API](https://developers.openai.com/api/docs/guides/image-generation)

### Chat

```text
codex --no-daemon --ask-for-approval never exec
  --json --skip-git-repo-check --ignore-user-config --ignore-rules
  --disable shell_tool --disable hooks --disable enable_mcp_apps
  -c 'sandbox_mode="read-only"' -c 'web_search="disabled"'
  -c 'mcp_servers.myapp={url="<scoped-endpoint>",bearer_token_env_var="MYAPP_MCP_TOKEN",default_tools_approval_mode="approve"}'
  -
```

Pass the inline TOML table as a single `-c` value. Set `MYAPP_MCP_TOKEN` in the subprocess environment to the listener's runtime bearer. The approval override applies to this server's tools. The shell tool stays disabled and the sandbox stays read-only. Authenticated workspace writes go through the desktop service. Keep consent checks in that service. [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)

For continuation, use `exec resume` and insert the validated thread ID before the final stdin marker `-`. Insert `--model <id>` before any thread ID. Send the current selection and instructions with every prompt and inject a fresh endpoint on resume. Keep sessions persistent for chat.

### Structured draft

Use `--no-daemon --ask-for-approval never exec` with optional `--model <id>`, followed by `--sandbox read-only --skip-git-repo-check --ephemeral --ignore-user-config --ignore-rules --disable shell_tool --disable hooks --disable enable_mcp_apps`. Add `-c 'web_search="disabled"'` for a regular draft. On a research-enabled action, the example app passes global `--search` before `exec` and changes the override to `-c 'web_search="live"'`. End with `--output-schema <schema-file> --output-last-message <reply-file> --color never --json -`. Read and validate the bounded reply file as an object against the app's draft contract. Keep draft review in the app.

### Built-in image generation

```text
codex -a never --no-daemon exec --json --ephemeral
  --ignore-user-config --ignore-rules --disable hooks --disable apps
  --disable plugins --disable shell_tool --enable image_generation
  -i <absolute-reference-path>
  --skip-git-repo-check --sandbox read-only -C <private-work-dir>
  --model gpt-6-luna -c 'model_reasoning_effort="low"'
  -c 'forced_login_method="chatgpt"' -c 'cli_auth_credentials_store="auto"' -
```

- Repeat `-i` for each optional reference in order, with a limit of five in this example. End the variadic image arguments with another flag before `-`, including when using a single reference. The stdin prompt asks for one `image_gen.imagegen` call and passes the ordered paths as `referenced_image_paths`.
- Use the intended Codex home and let the CLI handle its normal login. The example app's image runner resolves `CODEX_HOME` or defaults to `~/.codex`, removes inherited `OPENAI_*`, `CODEX_*`, and the app MCP bearer from the image process, then sets the resolved `CODEX_HOME`. A short `codex -c 'forced_login_method="chatgpt"' -c 'cli_auth_credentials_store="auto"' login status` check classifies sign-in without reading the credential store.
- Stream status and safe, bounded activity from `item.started` and `item.completed` while the command runs. Handle reasoning summaries and image item types `image_generation` and `image_gen`. Capture `thread.started.thread_id` and wait for both successful process exit and `turn.completed`.
- Validate the thread ID as a UUID and restrict discovery to `<codex-home>/generated_images/<thread-id>/`. The reply path can rank candidates inside that directory. Open only bounded regular image files under a rooted handle and reject symlinks and invalid image dimensions. The example app accepts PNG, JPEG, or WebP, stages an encoded PNG next to the destination, and renames it into place. Remove the private work directory and only that validated thread's artifact directory on exit, including failure.
- The example app bounds a run to five minutes and classifies diagnostics without publishing raw stderr. Retry bounded transient failures with cancellable backoff. Surface quota, sign-in, blocked output, and unsupported-version errors without switching providers automatically.

## Claude Code CLI

### Chat

```text
claude --print --verbose --output-format stream-json --include-partial-messages
  --mcp-config <private-config-file> --strict-mcp-config
  --tools "" --allowedTools 'mcp__myapp__*'
  --permission-mode dontAsk --setting-sources "" --restricted
  --disable-slash-commands --system-prompt <turn-instructions>
```

`-p` is the short form of `--print`. The stdin stream contains the user's message. The config has the shape below. Write it with mode `0600` inside the private turn directory and remove it afterwards. Substitute the scoped URL and runtime header when serializing. Use `--resume <session-id>` for continuation and optional `--model <id>`. Strict config and the MCP allowlist keep ambient servers and built-in workspace tooling out of the chat run. [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)

```json
{
  "mcpServers": {
    "myapp": {
      "type": "http",
      "url": "<scoped-endpoint>",
      "headers": { "Authorization": "Bearer <runtime-value>" }
    }
  }
}
```

### Structured draft

For the login-backed draft path, use `--print --output-format stream-json --json-schema <inline-schema> --tools "" --strict-mcp-config --mcp-config '{"mcpServers":{}}' --setting-sources "" --no-session-persistence --verbose --include-partial-messages --system-prompt <instructions> --restricted --safe-mode --disable-slash-commands`, with optional `--model <id>`. For an action that needs research, the example app uses `--tools WebSearch,WebFetch`. Send the draft input as JSON on stdin and consume the successful terminal `result.structured_output` field.

## Antigravity CLI

### Interactive ACP sessions

Launch Google's official, unmodified `agy acp` in the project working directory, or launch the official `antigravity-acp` executable if installed through the ACP registry. Keep stdin and stdout open and exchange newline-delimited JSON-RPC 2.0 messages. Keep stderr separate and redact diagnostics before displaying them. [Google ACP documentation](https://antigravity.google/docs/ide/extensions/acp/), [ACP transport](https://agentclientprotocol.com/protocol/transports)

1. Send `initialize` with `protocolVersion: 1` and the client capabilities you implement. Use the returned agent capabilities and authentication methods.
2. When sign-in is required and `oauth-personal` is advertised, send `authenticate` with `methodId: "oauth-personal"`. Let the official process open the browser and manage its own credentials.
3. Send `session/new` with an absolute project `cwd` and the app's scoped MCP registration in `mcpServers`. Use the HTTP example below when the agent advertises `agentCapabilities.mcpCapabilities.http`. Otherwise use the app's stdio MCP entry point if supported and appropriate, or report that the required transport is unavailable. Retain the returned `sessionId`.
4. Send `session/prompt` with the session ID and a `prompt` array of content blocks such as `{"type":"text","text":"<user message>"}`. Stream `session/update` notifications for that session and answer `session/request_permission` requests based on the user's choice. Use the matching prompt response and its `stopReason` to finish the turn.
5. On Stop, send the `session/cancel` notification with `sessionId` and wait for the pending prompt response. If the agent stops responding, terminate and reap the app-owned process. Reuse a live session across turns. Across processes, use `session/load` only when the agent advertises `loadSession`.

An HTTP MCP registration looks like this.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/new",
  "params": {
    "cwd": "/absolute/project",
    "mcpServers": [
      {
        "type": "http",
        "name": "myapp",
        "url": "<scoped-loopback-endpoint>",
        "headers": [{"name": "Authorization", "value": "Bearer <runtime-value>"}]
      }
    ]
  }
}
```

The bearer belongs to the app's loopback service. Keep it out of logs and revoke it when the registration ends. If a turn needs its own route, create a new session with that registration, or load a session with the new registration when supported. Verify MCP access with an actual tool call. [ACP session setup](https://agentclientprotocol.com/protocol/session-setup), [ACP prompt turn](https://agentclientprotocol.com/protocol/prompt-turn)

### Compliance Warning

Use ACP for single-user, manually initiated interactive work with user oversight. Never wrap `agy -p` or `agy --print` inside a third-party app, scrape or proxy OAuth tokens, or call undocumented internal quota endpoints. Google's ACP documentation supports launching its official server from ACP clients. Its FAQ excludes third-party headless wrappers on consumer plans, and Section 6 permits suspension or termination for unauthorized access. Use billed APIs for unattended bulk workloads. [Google ACP documentation](https://antigravity.google/docs/ide/extensions/acp/), [Antigravity FAQ](https://antigravity.google/docs/faq/), [Antigravity terms](https://antigravity.google/terms)

## Stream handling and Stop

| CLI | Normalize these events |
| --- | --- |
| Codex | Capture `thread_id`. Key `item.started`, `item.updated`, and `item.completed` by item ID. Map reasoning, response text, and tool status into distinct rows. Replace snapshots and append deltas. Treat `turn.failed` as terminal failure. |
| Claude Code | Capture `session_id`. Merge `stream_event` block starts, text/thinking/JSON deltas and stops with assistant and user snapshots. Correlate tool results by tool-use ID and deduplicate snapshots against partial events. Check `result`, `is_error`, and the result subtype. |
| Antigravity | Route `session/update` by session ID. Append message and thought chunks, and merge tool updates by tool-call ID. Match JSON-RPC responses by request ID and finish on the prompt response or error. |

- Buffer partial lines, skip malformed and oversized chat/draft records, and flush a final line at EOF. The example app caps harness lines at 1 MiB. Its separate image scanner cancels the process on a scan error, including a record that exceeds its 4 MiB buffer limit. Keep terminal errors separate from displayable reasoning and never relay raw diagnostics. Reject a missing chat response or invalid conversation ID.
- Give each process a run ID. Gate live callbacks until the PID is available. Serialize progress with a monotonic sequence and stable item IDs. Use the authenticated MCP middleware as the source of workspace tool rows and suppress duplicate CLI rows.
- For process-per-turn adapters and ACP shutdown fallback, use `exec.CommandContext` and `SysProcAttr: &syscall.SysProcAttr{Setpgid: true}` on Unix. Set `cmd.Cancel` to signal the child group with `syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)`. Map `ESRCH` to `os.ErrProcessDone`. Use a short `WaitDelay`, reap the process and drain output before finalizing the run. On other platforms, use the corresponding process-tree primitive. Stop accepts a run ID and resolves it to the app-owned cancel function.
