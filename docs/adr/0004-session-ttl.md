# 0004 — Expire sessions by client use, not app output

Sessions outlive their client by design (ADR 0001), but nothing closed a forgotten session: an app with a clock or spinner keeps producing output forever, and the daemon's 12h idle shutdown counts any open session as busy. One abandoned TUI can poll an API for weeks.

The daemon records the last client call for each session and closes sessions unused for an hour. `terminal_list` counts as use, so an agent that lists sessions keeps them alive. App output and an open socket do not count: neither proves anyone is driving the terminal. The daemon flag `--session-ttl-ms` changes the limit; `0` restores the old never-expire behaviour.

## Consequences

- Children of abandoned sessions are terminated instead of running indefinitely.
- A session left open for later work is gone after an hour; reopen it, or raise/disable the TTL for that daemon.
- Clients spawn the daemon without flags, so the default applies unless it is started with `playnice daemon start --session-ttl-ms N` (or `--session-ttl-ms` on the daemon entry point).
- Testing needs real process-lifecycle assertions: the child must be gone, not merely unlisted.
