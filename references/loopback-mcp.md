# Loopback HTTP and stdio MCP

## One workspace service, two entry points

| Entry point | Lifecycle | Service and change delivery |
| --- | --- | --- |
| Desktop Streamable HTTP | Start with the open project. Inject its endpoint into the desktop-launched CLI. Stop accepting requests and drain the listener before closing the project. | Share the desktop's service and database handle. Committed writes can immediately emit desktop events. |
| External agent stdio | The MCP client starts the desktop executable in server mode. Spinoff uses `spinoff mcp`. | Open the same project in the server process and build the same MCP tool registry. The subprocess's events need IPC or another cross-process invalidation mechanism to reach an already-running desktop. |

Register schemas and handlers in a shared server factory. Give desktop RPCs and MCP handlers the same domain operations, validation, and committed state. Stdio carries newline-delimited MCP JSON-RPC on stdin/stdout. Reserve stdout for the protocol and write diagnostics to stderr or the app logger. The CLI's reply/progress JSONL is a separate stream from either MCP transport. [MCP transport specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)

For a stdio-capable client, register the app binary's absolute path and server-mode arguments in its MCP configuration. Here is the shape for clients that use `mcpServers` JSON.

```json
{
  "mcpServers": {
    "spinoff": {
      "command": "/absolute/path/to/spinoff",
      "args": ["mcp"]
    }
  }
}
```

## Loopback listener and request lifetime

1. Bind TCP4 to `127.0.0.1:0` and build the URL from the returned address. Generate a 32-byte random bearer with a cryptographic RNG and hex-encode it. Keep it server-side and pass it only through the child configuration channel. Use stateless MCP Streamable HTTP with JSON replies and a 64 MiB request body limit (`64 << 20`).
2. Validate `Host` and `Origin` before forwarding. Spinoff accepts `localhost` or IP literals parsed as loopback, including an authority with a port. It permits an absent Origin for CLI use. When present, require one HTTP or HTTPS loopback Origin with no credentials, path, query, or fragment. Return 403 on failed host or origin validation. Require exactly one `Authorization` header and compare the complete bearer header in constant time. Return 401 on failure. These checks prevent relying on loopback binding alone for local access control. [MCP Streamable HTTP security](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports#security-warning)
3. Make a fresh opaque scope on each chat turn and register `/mcp/<scope>` with the run context, selection defaults, and progress emitter. Authenticate every request and return 404 for unknown or expired scopes. Spinoff also serves an authenticated base `/mcp` with no chat context. The listener bearer is shared for its lifetime. A turn scope binds requests to their run, activity feed, and defaults. If your product needs record-level authorization, add it in the service and enforce it on explicit IDs as well.
4. On an accepted scoped request, increment an in-flight counter under the registry lock and combine the HTTP request and turn lifetimes. Make tool handlers honor this context. When a turn ends, remove the route under the same lock, cancel the turn context, then wait for accepted handlers to drain without holding the lock. Record whether a write committed before marking the run finished. Tie listener shutdown to the project lifetime.
5. Bound the listener's read and idle time. Spinoff uses a 5-second header timeout, a 15-second read timeout and a 30-second idle timeout. Use operation deadlines where handlers would otherwise wait indefinitely. The request body limit is a transport bound. Validate decoded media size, identifiers, paths, and per-tool limits in the service as well.

## Tool contracts and overrides

- Match workspace operations users can perform in the UI, including edit, reorder, clear, media and render actions, and non-secret settings. Include summary and paginated reads, targeted details, and batch tools. Use shared domain transactions for related writes, such as deleting scenes and reconciling their production state. Keep narrowly scoped batch inputs so the caller can see what will change.
- Accept expected revisions and versions to prevent stale writes. Spinoff normalizes `revision`, `expected_revision`, and `expectedRevision` for timeline writes. Supplied aliases must agree in normal mode. Zero is meaningful. Omission selects the head inside the write transaction. Keep the distinction between head selection and broader override authority explicit.
- Add a documented optional `force: true` only to mutable tools. Spinoff carries it in request-scoped context and applies it where supported to stale revisions and versions, review digests and source/style fingerprints, ordinary planning/render caps, and certain export and confirmation checks. The forced planning and render path still caps shots at 500. Explicit consent for cloud spending or publishing comes from the user. A successful tool approval, possession of the bearer, and the force parameter do not supply that consent. When adopting the pattern, keep authorization separate from convenience confirmation and expose each override's effects in its schema.
- Emit a workspace-change event after each successful mutation, with `kind` and available workspace, timeline, entity, and item IDs. Use the mutation result where possible so notification can follow commit even if the request is cancelled. Service methods that already publish an event should bypass the generic mutation emitter. If a multi-step call can commit pieces independently, emit per committed piece. Expose truthful mutation status on cancellation.
- Instrument authenticated `tools/call` at the listener. Give each call a stable row ID and update that row at completion. Treat both a handler error and an MCP response with `isError` as failures. Limit and redact rendered arguments and errors. Keep progress events independent from commit notifications so a failed tool row and a successfully committed earlier write are both visible.

## Deadlocks, jobs, and cancellation

Spinoff's SQLite handle uses WAL, foreign keys, an immediate transaction lock, a 5-second `busy_timeout`, and `SetMaxOpenConns(1)`. SQLite's busy timeout does not bound the Go connection-pool wait. A transaction or unclosed row iterator can hold the only connection while another call waits for it.

- Use `BeginTx`, `QueryContext`, and `ExecContext` with cancellable deadlines. Inside a transaction, run nested queries on that transaction. Close rows promptly, including early-return paths. Commit or roll back before emitting events that might trigger more queries.
- Release the connection, transaction, and service locks before waiting on a CLI, HTTP callback, media generator, or desktop refresh. The originating process and the callback can both need the same database. For post-commit enrichment or cleanup that must survive cancellation, use a detached context bounded by its own timeout.
- Persist a job and its input snapshot or revision in a short transaction. Perform media work outside the transaction and keep the UI event loop available. Use a job ID with status, cancellation, and resume for long operations. If the caller should return immediately, enqueue and let a project-owned worker claim it. Spinoff's render call enqueues and claims a persistent job, then waits for the render result while work proceeds outside the enqueue transaction under a cancellable context. Its failure/cancellation bookkeeping uses a separate bounded context.
- Check cancellation before an irreversible write and verify the relevant version or job lease when publishing the result. Expect Stop to leave earlier commits in place.

## Verify the integration

- Exercise loopback with a valid request, a bad Host or Origin, a missing or duplicate bearer header, and an expired route. Check that a large request below the HTTP cap succeeds when it meets the tool's limits and a request above the cap is rejected.
- Exercise the same read and write through stdio and loopback. Test a blocked database connection with a deadline, Stop during a request, two rapid committed edits during a turn, and stale writes with and without force. Verify that app events contain the committed target IDs.

Spinoff source anchors are `internal/automation/loopback.go`, `server.go`, `story.go`, and `production.go` in that package, plus `internal/ui/chat.go`, `internal/ui/production.go`, `internal/store/store.go`, and the entry points in `cmd/spinoff`. The automation package has loopback, parity, and force fixtures.
