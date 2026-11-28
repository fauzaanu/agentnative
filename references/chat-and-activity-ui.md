# Chat and activity UI

## Persistent sidebar

Keep AI Chat available alongside the workspace. Opening or closing the drawer should preserve the current conversation. Display the current target next to the composer and attach the active workspace, timeline, and item IDs to each new turn. Show an installed harness picker and a model picker with Default. Disable switching during a run, keep model preferences per harness, and show the reported model on the response when the CLI supplies it.

Spinoff keys chat history to the selected universe and retains a separate resume ID per harness in that conversation. An active turn always belongs to the workspace it started in. Persist terminal replies, errors, permitted activity, and valid resume IDs. Spinoff keeps up to 25 turns, stores up to 20 bounded Thinking/tool rows per turn, and trims old turns toward its localStorage size target. On reload, treat a saved pending turn as stopped. Allow a new conversation to clear the transcript and resume IDs while idle. Leave the in-memory UI usable if storage is unavailable.

- Render live output while awaiting the terminal reply. Prefer the final reply when available and fall back to ordered output entries. Render a Markdown subset into escaped elements. Spinoff's `ChatReply` supports headings, lists, code, and emphasis with text interpolation.
- Keep input focus during sends and background refresh. Use Enter to send and Shift+Enter for a newline, and respect input method composition. Tail the transcript only while the user is near the bottom. Preserve scroll when they read older messages and offer a Latest button.
- Swap Send for Stop while running, show Stopping while cancellation is pending, then show Stopped, a readable failure, or the completed reply. Keep the Stop action bound to the active run's ID.

## Harness activity rows

Subscribe before invoking the backend so early events can reach the UI. Reduce progress by run ID, monotonic sequence, and stable item ID. Replace snapshots, append deltas, and keep bounded recent history. Unsubscribe and stop timers at completion. Spinoff emits `ai:harness:progress` with run ID, sequence, elapsed time, kind, item ID, mode, text, model, and tool metadata.

Use a compact Thinking row and elapsed time for CLI-reported reasoning summaries or status. Show a tool name, MCP indicator, and Running, Done, Failed, or Stopped state. Keep arguments and errors in a keyboard-accessible expandable row. Source one row per app MCP call at the authenticated listener, even when the CLI emits no tool events.

Spinoff's listener redacts sensitive argument fields recursively, removes known bearer and secret values from text, and summarizes encoded attachments. It caps rendered argument details at 1,500 characters and MCP errors at 500 characters. The CLI fallback parser uses limited argument summaries for MCP rows. Persist only the bounded, display-safe representation.

## Refresh when a write commits

Send `workspace:changed` from the backend as each mutation commits. The app subscribes independently of any chat run. Spinoff's `App.svelte` coalesces events on a short timer, runs one background refresh at a time, and records a pending refresh if events arrive while a fetch is in flight. Its request counter and timeline revision check prevent older responses from replacing newer UI state. It preserves the selection when it still exists and uses a fallback when a record was deleted.

Fetch current data without remounting the chat, re-focusing the composer, or replacing unsaved editor input. Defer a queued refresh while a context switch is in progress. A completion response marked Mutated can request another refresh as a fallback. Verify that a committed edit appears before the reply completes and that the transcript and editor focus survive the update.

## Compact activity dialog for other AI actions

Reuse the normalized harness or media progress model for drafting, still generation, narration, and rendering. Spinoff's `AiActivityModal` accepts either a `HarnessRun` or `MediaActivity` and can render as a modal or inline. It displays the action, provider/model, elapsed time, a bounded activity stream, and completed/total progress when available. A running action has Stop. A terminal action shows its error when applicable and offers Dismiss.

In modal mode, give the dialog an accessible title and a keyboard-reachable control and restore the opener's focus on dismissal when it is still appropriate. Spinoff keeps the dialog open during a pending stop and prevents Escape from dismissing a running action. Keep draft output review or generated media previews in the workspace UI. Use the activity component for progress and cancellation.

Spinoff source anchors are `frontend/src/SidebarChat.svelte`, `HarnessPicker.svelte`, `harness-model.svelte.ts`, `harness-run.svelte.ts`, `HarnessActivity.svelte`, `ChatReply.svelte`, `AiActivityModal.svelte`, `media-activity.svelte.ts`, and `App.svelte`.
