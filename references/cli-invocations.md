# CLI invocations

These argv patterns come from Spinoff's adapters. The examples use its `spinoff` server name. Substitute your app's server name consistently in config, permission rules, and event filters. Angle-bracket arguments are supplied by the launcher. Construct an argument vector and pass the prompt through stdin.

## Discovery, login, and models

- Resolve an absolute executable using `PATH`. Fall back to executable files in `~/.local/bin`, `/opt/homebrew/bin`, and `/usr/local/bin` for desktop sessions with a sparse `PATH`. Report installation and sign-in errors separately.
- For login-backed chat and drafts, resolve home from the OS account and construct the child environment from a short `PATH` beginning with the CLI binary directory, the resolved `HOME`, and the generated app MCP bearer when needed. Leave provider API keys and alternate config or home overrides out of chat. A working CLI login avoids a separate API-key setup in the desktop app. Model work can still use an online account and its quota.
- Populate the picker without a network call. Spinoff parses the bounded `~/.codex/models_cache.json` catalog for Codex, keeping unique valid slugs with `visibility: "list"` and using a curated fallback. For Claude Code it uses aliases such as `sonnet` and `opus`. For `agy` it uses a curated list of slugs. Use `agy models` for an explicit catalog check when network access is intended. [Antigravity headless mode](https://antigravity.google/docs/cli/headless/)
- Offer Default by omitting `--model`. Pass an explicit choice as two arguments, `--model` and the validated ID. Spinoff accepts identifiers matching `^[A-Za-z0-9][A-Za-z0-9._:/-]{0,127}(\[1m\])?$`. Treat selected and reported models separately. Carry forward the latest model reported in normalized progress.
- Verify flag availability, one new turn, one resume, and one authenticated test tool call against the version you ship. The launch patterns below are source-checked. Provider flags, model catalogs, and event formats can change between versions.

## Codex CLI

### Chat

```text
codex --no-daemon --ask-for-approval never exec
  --json --skip-git-repo-check --ignore-user-config --ignore-rules
  --disable shell_tool --disable hooks --disable enable_mcp_apps
  -c 'sandbox_mode="read-only"' -c 'web_search="disabled"'
  -c 'mcp_servers.spinoff={url="<scoped-endpoint>",bearer_token_env_var="SPINOFF_MCP_TOKEN",default_tools_approval_mode="approve"}'
  -
```

Pass the inline TOML table as a single `-c` value. Set `SPINOFF_MCP_TOKEN` in the subprocess environment to the listener's runtime bearer. The approval override applies to this server's tools. The shell tool stays disabled and the sandbox stays read-only. Authenticated workspace writes go through the desktop service. Keep consent checks in that service. [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)

For continuation, use `exec resume` and insert the validated thread ID before the final stdin marker `-`. Insert `--model <id>` before any thread ID. Send the current selection and instructions with every prompt and inject a fresh endpoint on resume. Keep sessions persistent for chat.

### Structured draft

Use `--no-daemon --ask-for-approval never exec` with optional `--model <id>`, followed by `--sandbox read-only --skip-git-repo-check --ephemeral --ignore-user-config --ignore-rules --disable shell_tool --disable hooks --disable enable_mcp_apps`. Add `-c 'web_search="disabled"'` for a regular draft. On a research-enabled action Spinoff passes global `--search` before `exec` and changes the override to `-c 'web_search="live"'`. End with `--output-schema <schema-file> --output-last-message <reply-file> --color never --json -`. Read and validate the bounded reply file as an object against the app's draft contract. Keep draft review in the app.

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

- Repeat `-i` for each optional reference in order, up to five in Spinoff. End the variadic image arguments with another flag before `-`, including when using a single reference. The stdin prompt asks for one `image_gen.imagegen` call and passes the ordered paths as `referenced_image_paths`. The dispatch model and effort above are Spinoff's choices.
- Use the intended Codex home and let the CLI handle its normal login. Spinoff's image runner resolves `CODEX_HOME` or defaults to `~/.codex`, removes inherited `OPENAI_*`, `CODEX_*`, and the app MCP bearer from the image process, then sets the resolved `CODEX_HOME`. A short `codex -c 'forced_login_method="chatgpt"' -c 'cli_auth_credentials_store="auto"' login status` check classifies sign-in without reading the credential store.
- Stream status and safe, bounded activity from `item.started` and `item.completed` while the command runs. Handle reasoning summaries and image item types `image_generation` and `image_gen`. Capture `thread.started.thread_id` and wait for both successful process exit and `turn.completed`.
- Validate the thread ID as a UUID and restrict discovery to `<codex-home>/generated_images/<thread-id>/`. The reply path can rank candidates inside that directory. Open only bounded regular image files under a rooted handle and reject symlinks and invalid image dimensions. Spinoff accepts PNG, JPEG, or WebP, stages an encoded PNG next to the destination, and renames it into place. Remove the private work directory and only that validated thread's artifact directory on exit, including failure.
- Spinoff bounds a run to five minutes and classifies diagnostics without publishing raw stderr. Retry bounded transient failures with cancellable backoff. Surface quota, sign-in, blocked output, and unsupported-version errors without switching providers automatically.

## Claude Code CLI

### Chat

```text
claude --print --verbose --output-format stream-json --include-partial-messages
  --mcp-config <private-config-file> --strict-mcp-config
  --tools "" --allowedTools 'mcp__spinoff__*'
  --permission-mode dontAsk --setting-sources "" --restricted
  --disable-slash-commands --system-prompt <turn-instructions>
```

`-p` is the short form of `--print`. The stdin stream contains the user's message. The config has the shape below. Write it with mode `0600` inside the private turn directory and remove it afterwards. Substitute the scoped URL and runtime header when serializing. Use `--resume <session-id>` for continuation and optional `--model <id>`. Strict config and the MCP allowlist keep ambient servers and built-in workspace tooling out of the chat run. [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)

```json
{
  "mcpServers": {
    "spinoff": {
      "type": "http",
      "url": "<scoped-endpoint>",
      "headers": { "Authorization": "Bearer <runtime-value>" }
    }
  }
}
```

### Structured draft

For the login-backed draft path, use `--print --output-format stream-json --json-schema <inline-schema> --tools "" --strict-mcp-config --mcp-config '{"mcpServers":{}}' --setting-sources "" --no-session-persistence --verbose --include-partial-messages --system-prompt <instructions> --restricted --safe-mode --disable-slash-commands`, with optional `--model <id>`. For an action that needs research, Spinoff uses `--tools WebSearch,WebFetch`. Send the draft input as JSON on stdin and consume the successful terminal `result.structured_output` field.

## Antigravity CLI

### Chat and MCP registration

```text
agy --print= --input-format stream-json --output-format stream-json
  --mode plan --sandbox --disable-slash-commands --settings <inline-settings-json>
  --app_data_dir=<relative-data-dir>
```

Send one newline-terminated input record of the form `{"event":"user","message":{"content":"<instructions and message>"}}`. Append `--model <id>` when selected. Spinoff resumes using `--resume <conversation-id>`. The public headless reference also documents `--conversation <id>`. Verify which flag your build supports. [Antigravity headless mode](https://antigravity.google/docs/cli/headless/)

Use a private stable working directory per harness. Write `.agents/mcp_config.json` under that directory at mode `0600`, using the following shape. Spinoff serializes `agy` chat turns because that config filename is shared. Remove the config at turn end. Workspace-local registration keeps the runtime endpoint out of user-global settings. [Antigravity MCP configuration](https://antigravity.google/docs/cli/mcp/), [Customization discovery](https://antigravity.google/docs/customization-discovery/)

```json
{
  "mcpServers": {
    "spinoff": {
      "serverUrl": "<scoped-endpoint>",
      "headers": { "Authorization": "Bearer <runtime-value>" }
    }
  }
}
```

- Keep the ordinary CLI login home. Create a private app-managed data directory for conversations and tool data, then pass its path relative to the user's `.gemini` directory in `--app_data_dir=`. The directory stays stable across resumes.
- Pass `toolPermission: "request-review"` and `allowNonWorkspaceAccess: false` in the settings JSON. Under `permissions.allow` grant `mcp(spinoff/*)` plus recursive `read_file(<data-dir>/brain)` and `read_file(<data-dir>/mcp/spinoff)` access for spill files and tool schemas. Use actual absolute paths in these rules.
- Under `permissions.deny` use `read_file(<work-dir>/.agents)`, `write_file(*)`, `command(*)`, `read_url(*)`, and `execute_url(*)`. Plan mode alone leaves inherited tool permissions in play. A `read_file(*)` deny takes precedence over the narrow read grants and breaks spill/schema reads.
- Inspect `init.tools` when present and correlate absence of the workspace tools with the live listener's connection flag. Spinoff reports a workspace MCP setup error if discovery reports no workspace tools and the scoped endpoint was never reached. Headless approval denials can still return exit code zero. Verify required calls with actual tool and mutation results.

### Structured draft

Use `--print= --input-format stream-json --output-format stream-json --json-schema <schema-file> --mode plan --sandbox --disable-slash-commands --settings <inline-settings-json>`, with optional model selection and the same stdin envelope. The draft runs in a private temporary directory. Deny file reads/writes, commands, MCP, and URL execution. Deny URL reads for regular drafts and allow `read_url(*)` for research drafts. Check for a terminal `result` with `status: "SUCCESS"` and a nonempty `structured_output` object.

## Stream handling and Stop

| CLI | Normalize these events |
| --- | --- |
| Codex | Capture `thread_id`. Key `item.started`, `item.updated`, and `item.completed` by item ID. Map reasoning, response text, and tool status into distinct rows. Replace snapshots and append deltas. Treat `turn.failed` as terminal failure. |
| Claude Code | Capture `session_id`. Merge `stream_event` block starts, text/thinking/JSON deltas and stops with assistant and user snapshots. Correlate tool results by tool-use ID and deduplicate snapshots against partial events. Check `result`, `is_error`, and the result subtype. |
| Antigravity | Decode the `event` envelope. Use `init`, `step_update` keyed by step index and kind, and tool events. Require a usable `result.conversation_id` and a successful terminal result. Prefer `result.response` for the final chat reply. |

- Buffer partial lines, skip malformed and oversized chat/draft records, and flush a final line at EOF. Spinoff caps harness lines at 1 MiB. Its separate image scanner cancels the process on a scan error, including a record that exceeds its 4 MiB buffer limit. Keep terminal errors separate from displayable reasoning and never relay raw diagnostics. Reject a missing chat response or invalid conversation ID.
- Give each process a run ID. Gate live callbacks until the PID is available. Serialize progress with a monotonic sequence and stable item IDs. Use the authenticated MCP middleware as the source of workspace tool rows and suppress duplicate CLI rows, including the Antigravity `call_mcp_tool` wrapper.
- Use `exec.CommandContext` and `SysProcAttr: &syscall.SysProcAttr{Setpgid: true}` on Unix. Set `cmd.Cancel` to signal the child group with `syscall.Kill(-cmd.Process.Pid, syscall.SIGKILL)`. Map `ESRCH` to `os.ErrProcessDone`. Use a short `WaitDelay`, reap the process and drain output before finalizing the run. On other platforms, use the corresponding process-tree primitive. Stop accepts a run ID and resolves it to the app-owned cancel function.

Spinoff source anchors are `internal/ui/harness.go`, `harness_models.go`, `harness_events.go`, `chat.go`, `chat_events.go`, `harness_mcp.go`, and `internal/render/codex_image.go`. The checkout includes launcher and stream fixtures in `internal/ui/chat_test.go` and `harness_events_test.go`, plus artifact and cancellation fixtures in `internal/render/codex_image_test.go`.
