# Sidebar Behavior Invariants

This document captures the sidebar behaviors that were learned the hard way while making tmux sidebar resizing feel native, stable, and predictable.

If you change sidebar spawning, width sync, tmux hook handling, focus/session switching, or the `sidebar-coordinator` state machine, read this first.

For current automated coverage, see [`sidebar-behavior-test-matrix.md`](./sidebar-behavior-test-matrix.md).

## The Product Contract

The sidebar should behave like a real sidebar, not like an ordinary tmux pane.

That means:

- the sidebar width is server-owned and persisted; the live TUI width slider and an explicit mouse drag on its tmux divider can change it
- every sidebar pane in every managed session/window is continuously repaired back to Fixed Sidebar Width
- full terminal resizes do not redefine the saved width
- session switching does not cause the sidebar to jump, breathe, or re-proportion itself
- background windows should already be correct before the user lands in them
- the UI should clearly show `warming up…` while sidebars are still spawning and `closing…` while the server is draining clients before exit

## Product Behaviors

These are user-visible behaviors. Preserve them even if the implementation details change.

### The sidebar is global within one tmux server

Each tmux server/socket gets its own opensessions server and its own sidebar state. A sidebar in one tmux server must not talk to another tmux server's opensessions server.

The practical product behavior is:

- every sidebar pane inside the same tmux server shows the same session list, filters, lifecycle state, collapsed groups, and Fixed Sidebar Width
- each attached tmux client owns its own confirmed active row and temporary keyboard focus
- generic tmux-driven width changes are rejected and repaired; a mouse drag through OpenSessions' managed divider binding is explicit user intent
- a different tmux server may have a different opensessions width/state/server without conflict
- stale hooks or sidebars talking to another port are considered broken configuration, not valid mixed-server behavior

### Sidebar width is owned by the server, not pane resizing

The sidebar width should feel like a fixed application sidebar, not an ordinary tmux pane. It starts from opensessions configuration for that tmux server, can be changed intentionally from the debounced live TUI width slider or by dragging its tmux divider, and is persisted back to configuration. Generic observed pane width is never promoted to source-of-truth.

Important details from the user's point of view:

- dragging the OpenSessions divider with tmux's default `MouseDrag1Border` binding changes and persists the global sidebar width
- a command-driven pane resize, background sidebar drift, pane exit, or whole-terminal resize must not redefine the sidebar width
- background sidebars should already be at Fixed Sidebar Width before the user lands in them
- pressing `q` in a connected sidebar asks for confirmation and quits opensessions only after `y`; any other key cancels, so a stray `q` cannot stop the control plane. Pressing `q` in a normal tmux pane is just a normal shell/app keypress

### Server shutdown must not leave stale sidebar clients

When an opensessions server exits, every connected sidebar client in that tmux-server namespace should exit too. A dead server with old sidebar panes still rendering stale state is broken.

Expected shutdown behavior:

- quit can be requested by a connected sidebar keypress, websocket command, `/quit`, or process shutdown
- the server marks the sidebar lifecycle as `closing…`, announced from the last built state so shutdown never waits on tmux, Git, or port discovery
- the server broadcasts `quit` to websocket sidebar clients
- the server waits briefly for clients to receive the quit frame, then removes hooks and pid file
- that cleanup holds the identity lock from its ownership check to its last tmux command; a successor generation publishes its identity under the same lock before installing hooks or spawning sidebars, so an exiting server never unsets a successor's hooks or kills its sidebars, and skips cleanup entirely once a newer generation owns the identity
- restarting the same tmux server should create a fresh server/client generation, not reuse stale sidebars from a previous generation
- shutdown is not a user choice to hide the sidebar: no shutdown path (`q`, `/quit`, SIGTERM, the tmux namespace disappearing) changes the recorded sidebar visibility

### Sidebar visibility survives server restarts

Restarting the opensessions server (update, crash, SIGTERM, `q`) must not silently turn the sidebar off. The user's last explicit show/hide choice is the source of truth for the next server generation in the same tmux server.

- the choice is stored in the tmux global user option `@opensessions_sidebar_visible` (`on`/`off`) on that tmux server, so it is naturally per-socket, survives opensessions restarts, and disappears with the tmux server; hook cleanup leaves it in place and `uninstall.sh` removes it
- only explicit user transitions record it: toggle-on and the first sidebar connection on a fresh server record `on`; toggle-off records `off`
- on startup, a server that finds no sidebar panes but a recorded `on` restores visibility exactly like toggle-on: `warming up…` and a sidebar in every window, before its `GET /` liveness probe reports it live (it answers `503 … initializing` until then) and before it handles any state request; agent-event ingestion may already be accepted
- sidebar panes still present at startup belong to the previous generation (sidebars exit with their server and never reconnect; a plugin reload deletes the old pid file, so the old server skips its own sidebar cleanup), so the new server kills them and restores every window the same way; counting them as present would leave a window without a sidebar once its old one exits
- a recorded `off` keeps the server hidden, so `/ensure-sidebar` and window/session hooks do not respawn sidebars
- with no recorded choice (first start in a tmux server), the server starts hidden as before and the first toggle shows the sidebar
- `toggle.sh` skips its toggle when its own `ensure_server` call just started a server that already restored sidebars; otherwise the restore would be undone immediately

### Session switching focuses the main pane

Switching to a tmux session, whether from the sidebar (click, `Enter`, `Tab`, number keys) or a keybinding, should leave focus in the destination's main pane so typing goes to the work, not to sidebar shortcuts. tmux restores the destination window's last active pane, which is the sidebar whenever the user last left that session from it; in that case the server selects the window's last-used content pane instead (or its first content pane). Press `prefix o s` (or `prefix C-s`) to return to the sidebar.

Agent-row activation is different: it may switch sessions first, then intentionally focus the target agent pane.

### Pane exits must not let tmux steal sidebar space

tmux's native layout repair can give freed pane width to the left neighbor. The sidebar must not permanently keep space just because tmux temporarily assigned it there.

The canonical case is:

```text
before:  sidebar(40) │ pane1(29) │ pane2(29)
action:  pane1 exits or is killed
after:   sidebar(40) │ pane2(59)
```

The broken behavior is:

```text
before:  sidebar(40) │ pane1(29) │ pane2(29)
action:  pane1 exits or is killed
wrong:   sidebar(70) │ pane2(29)
```

This applies to both explicit `kill-pane` and normal shell/process exit from inside `pane1`.

## Width Authority

The server-owned Fixed Sidebar Width remains the source of truth. It starts from configuration and may be changed by an explicit width command from the live TUI slider or an explicit mouse-divider transaction. Slider keypresses update the local slider immediately, then the TUI debounces/coalesces them into `set-sidebar-width` commands. A managed `MouseDrag1Border` binding marks the affected window before tmux resizes it, then reports that window's resulting sidebar width to the same server authority. The server persists accepted width changes back to configuration for restart.

There is no inference-based resize transaction state machine. Tmux hooks normally observe layout changes and repair sidebar panes back to the configured width. The one exception is the short-lived window marker installed by the managed mouse binding: repair pauses only for that window while the explicit drag completes. The binding—not the resize hook—then reports the resulting width and clears the marker.

The accepted rule set is:

- persisted `sidebarWidth` seeds Fixed Sidebar Width for the tmux server
- deprecated `OPENSESSIONS_WIDTH` is ignored by runtime width ownership; persisted `sidebarWidth` is the restart source of truth
- debounced `set-sidebar-width` from the live TUI width slider and authenticated `/set-sidebar-width` from the managed mouse binding are the only runtime paths that mutate Fixed Sidebar Width; accepted values are saved back to persisted config
- every sidebar pane whose title is `opensessions-sidebar` must be repaired to that width
- `repair-width` from a TUI client carries no width; it only asks the server to re-apply Fixed Sidebar Width after tmux resized the pane
- `after-resize-pane` starts direct background repair of only the pane that triggered the hook, except while that pane's window carries the short-lived mouse-resize marker; it fires during our own repairs, so it must remain idempotent and must not launch a global scan
- OpenSessions extends only tmux's default `MouseDrag1Border resize-pane -M` binding; an existing custom border binding is preserved rather than overwritten
- `after-kill-pane`, `pane-exited`, `after-resize-window`, and `client-resized` request server-owned global repair; queued requests settle for 50 ms and coalesce into one pass
- `pane-exited` (and `pane-died`) also notify the server for orphan-sidebar cleanup and the dead-pane sweep
- hook repair must be idempotent: only panes whose current width differs from Fixed Sidebar Width are resized
- global repair is single-flight: a request that arrives during a pass causes one follow-up pass rather than concurrent work, and every pass reads the latest configured width
- each provider starts a global pass with one mux invocation when possible, then uses independent race-tolerant pane repairs so interactive commands can interleave
- proportional content-pane widths are absolute values computed from a pane listing; each window's sidebar and content resizes run as one tmux command guarded by the window layout listed with those widths, and a window whose layout changed in between is re-listed and recomputed (bounded retries, then a sidebar-only fallback) so stale widths never redistribute its content panes
- `pane-exited`/`after-kill-pane` queue the width repair before orphan-sidebar cleanup, and that cleanup builds at most one state snapshot, so fixed-width repair never waits behind snapshot work under load
- never install an unconditional `after-resize-pane -> resize-pane` loop; that can recurse and destabilize tmux

## Global Width Repair Rules

When width drift is observed:

- Fixed Sidebar Width stays unchanged unless the TUI width slider or managed mouse-divider binding sends a new explicit value
- the drifting pane is snapped back when possible
- all other sidebar panes are checked and repaired to Fixed Sidebar Width
- rapid switching must not be delayed by width repair
- another window reporting its old width must be corrected back to the configured target, not promoted to the new target

This intentionally rejects the older inferred "a width changed, so a drag owns width" model. It was too easy for background panes, terminal resizes, and tmux layout repair to look like user intent. The managed mouse binding provides an explicit interaction boundary, so stale observations still cannot steal authority.

## Terminal Resize Rules

External terminal resizing is not the same thing as sidebar resizing.

Expected behavior:

- moving between monitor sizes or resizing Ghostty/iTerm should not change the saved sidebar width
- the foreground window should be corrected quickly so the sidebar does not visually breathe
- background windows can catch up with a staggered sync pass after a short settle delay
- transient half-window widths reported during client resizes must never become the persisted width

The server therefore treats client resize as a repair trigger only. Transient widths during full terminal resize are drift signals and must never become Fixed Sidebar Width.

## Session Switching Rules

Session switching should feel boring.

That means:

- the destination session/window should already have a sidebar at the current global width
- switching must not trigger visible layout jumps
- switching must not reset the width to an older value
- when a stale flat window expands on return, restoring Fixed Sidebar Width must preserve the relative widths of its content panes rather than giving all reclaimed space to the sidebar's nearest neighbor
- transient sidebar widths produced while tmux settles after a session/window switch must not redefine the global width
- switching immediately after a slider or managed divider change converges to its new Fixed Sidebar Width; unrelated tmux resize observations are not adopted
- switching sessions should leave focus on the destination main pane, not the destination sidebar pane

Without a custom order, sessions are listed in tmux creation order (`$N` session id). `#{session_created}` has whole-second resolution, so sessions created in the same second must not fall back to name order; otherwise `Tab` and number-key targets depend on whether the clock ticked between creations. When a session closes, its clients fall back to the previous session (else the next); the tmux hook scripts that close a session without the server use the same creation order.

The sidebar session list has one durable local active row: this tmux client's confirmed active session. The keyboard-focused row may temporarily diverge while the user browses with `j`/`k`/arrow keys, but that temporary selection is local-only and must not be server-synced. `Enter` switches to the temporary selection and keeps that row visible as the pending switch target until `YourSession`/pane identity confirms the new context; it must not snap back to the old active row for an intermediate frame. `Tab`/`Shift-Tab` are the only keys that immediately switch to the next/previous visible session without first moving temporary focus. Mouse clicks on sessions also make the clicked concrete session the pending focus target. In all cases, the durable active row stays on the confirmed active session until confirmation.

Worktree group headers are normal temporary focus targets. `j`/`k`/arrow navigation can land on them, and `Enter` toggles collapse/expand. Once the user chooses a concrete child session inside an expanded worktree group, pending focus moves from the group header to that child session row; the group header must not remain focused in the destination session.

Temporary focus must not look like active focus. The confirmed active row owns the strong green active marker; a temporary keyboard selection uses a weaker cursor marker. Otherwise a normal `j`/`k` browse shows two active-looking rows and feels like focus randomly split.

Temporary focus is allowed to diverge only until a concrete activation/switch-settled event. When tmux activates session B, every sidebar pane whose own confirmed local session is B must reset its keyboard focus back to B. This is a session-scoped reset: if session B has sidebars in multiple tmux windows, all of B's sidebars reset; sidebars belonging to other sessions keep their own local temporary focus. The reset is triggered by the settled switch/activation event, not by generic websocket state snapshots or server-owned global focus.

When `Enter` or `Tab` switches from session A to session B, the old A sidebar remains alive in the background. If A keeps `pending=B` forever, returning to A later replays stale focus and feels random. A server `Focus` broadcast is only a fast intent echo and can arrive before tmux visibly switches the attached client, so it must not clear pending state. A settled `State` snapshot for B is allowed to clean up this one local case: if a sidebar has `pending=B` but its own local session is still A, it clears pending and rehomes focus to A. This does not make server focus authoritative; it only cleans up the source pane after its switch request moved the attached tmux client elsewhere.

This keeps per-window state simple: every attached tmux client can show a different active session row if that client is in a different tmux session, while shared server state still provides the common session list, width, filters, collapsed groups, and lifecycle labels. Server focus broadcasts are compatibility hints only; they must not move a client's local active/focused session row.

One specific regression we already paid for: forcing `resize-window` during the session-switch path caused visible layout jumps. The fix was to stop doing that in the switch path and instead use targeted width enforcement plus background pre-layout where appropriate.

Another regression: switching into a session can briefly resize the destination sidebar through impossible widths such as `1 → 20 → 58 → 20` while tmux restores layout. Those reports are layout-settle echoes, not user drags, even when they come from the active session/window/sidebar pane. The fixed-width rule makes this boring: every such report repairs back to Fixed Sidebar Width.

## Warmup And Closing Semantics

There are two user-visible lifecycle labels and they mean different things.

`warming up…` means:

- sidebars are being spawned/restored across windows
- the system is still converging on presence, not width

`closing…` means:

- the server has accepted shutdown and is draining clients
- sidebars should receive `quit` and exit rather than staying around as stale clients

Important nuance:

- width repair should not produce a user-visible lifecycle state; it should be fast and boring
- warmup must not get stranded forever because unrelated hook events arrive while sidebars are spawning

## tmux-Specific Invariants

tmux has several behaviors that look reasonable until they break the sidebar.

These are non-negotiable:

- ignore control-mode clients with empty `client_tty` when inferring current session or foreground client
- infer current session/window/pane from the active tmux command context where possible; do not let an unrelated attached client make width or focus decisions for the current sidebar
- keep tmux windows in `window-size latest`; do not leave them in manual mode after `resize-window`
- install both `pane-exited` and `after-kill-pane`; normal shell/process exit is not covered by `after-kill-pane` alone
- treat `pane-exited` and `after-kill-pane` as topology-change signals only; they must never adopt tmux's redistributed sidebar width as user intent
- use `after-resize-pane` only as an idempotent fixed-width repair trigger for the pane that caused the hook when it is titled `opensessions-sidebar`; it must not scan or resize unrelated panes
- do not refocus the main pane immediately after sidebar spawn/restore; let the TUI refocus after capability detection settles so escape sequences do not leak into the main pane; that refocus returns to tmux's last-active pane in the window (the pane the user was in before the spawn), not the first content pane
- invalidate cached sidebar pane listings before logic that depends on just-spawned or just-hidden panes
- `remain-on-exit` is forced `on` only while a window has a sidebar (the prior value is saved in `@opensessions_remain_on_exit_previous`); hiding the sidebar, a sidebar pane exiting or being killed, and shutdown restore the saved value, so panes in sidebar-less windows exit normally instead of lingering as "Pane is dead"
- the `pane-died` hook removes a dead content pane only when the user's saved `remain-on-exit` would not have kept it (never for `on`, clean exits only for `failed`); dead sidebar panes are always removed, and a window found without a sidebar gets its saved value back
- `pane-died` is best-effort: tmux 3.4 (Ubuntu 24.04) runs no hook at all for a sizeable share of pane deaths (those for which it never records an exit status), so the server sweeps dead panes as a fallback with the same rules (`MuxProvider::close_dead_content_panes`): every window with a sidebar or a saved `remain-on-exit`, one `list-panes -a` read, then only the option, kill, and fallback-switch commands the hook would have run; closing a window is guarded by its listed pane count so a pane created after the read is never taken along. The rules live in `dead_pane_cleanup` (Rust) and the hook script, and a unit test runs the script against every case to keep them identical
- a dead pane without a recorded exit status counts as failed, as tmux itself treats it: under the user's `failed` it is kept (tmux 3.4 alone keeps it too), under `off` it is removed
- the sweep runs whenever the tmux state fingerprint changes (it covers `pane_dead`, so a death is noticed by the next poll: 2 s while active, up to 30 s when idle) and on every `/pane-exited` request, which catches a pane whose hook was skipped when a sibling's hook did run
- target sessions by exact name (`=name`, or `=name:` for window/pane targets); a bare `-t name` falls back to prefix/pattern matches and can act on another session

## Per-tmux-server Technical Contract

The tmux socket is the namespace boundary.

Derived configuration must be stable for a given tmux socket and distinct across tmux sockets:

- `server_key` is derived from the tmux socket path unless explicitly overridden in tmux-scoped environment
- server port, pid file, and log file derive from that key
- tmux hooks for that tmux server point only to that tmux server's derived server port
- sidebar clients derive the same endpoint as the server launcher
- explicit overrides such as `OPENSESSIONS_PORT`, `OPENSESSIONS_HOST`, and `OPENSESSIONS_PID_FILE` should be tmux-scoped, not ambient shell leftovers

Symptoms of broken per-server wiring:

- multiple `opensessions-server` processes for the same tmux socket
- hooks in one tmux server point to another tmux server's port
- sidebars inside the same tmux server have mixed widths after settle
- pressing `q` in a connected sidebar does not stop the expected derived server
- sidebars keep rendering after their server pid file has been removed

The recovery path is: clear stale tmux-scoped overrides, refresh hooks from the current plugin, and restart the derived server for that tmux socket. The restarted server respawns sidebar panes on its own when the recorded visibility is `on`.

### Background work must scale with visible activity

The control plane may have a sidebar process in every managed window, but only sidebar panes in an active window of an attached tmux client are visible. Hidden panes must not run animation timers. Visible running/warmup spinners use a deliberately modest cadence; state changes still render immediately.

Server backstops are adaptive rather than fixed-rate full snapshots:

- tmux topology/focus fingerprints back off while unchanged, and only a changed fingerprint builds a complete state snapshot and sweeps dead panes (one extra `list-panes -a` when nothing is dead)
- agent filesystem scans back off while no agent is active
- Git and port discovery run independently on a slower adaptive schedule, so routine tmux polling cannot launch Git, `ps`, or `lsof`
- synchronous state-provider work (tmux commands, Git, `ps`, and `lsof`) runs on Tokio's blocking pool rather than the HTTP/WebSocket event loop
- every such subprocess is bounded (tmux, `ps`, and `kill` 5s; Git and `lsof` 10s); one that outlives its bound is killed, reaped, and reported as a failed command, so a wedged tmux cannot hold the state operation lock or keep the blocking pool, and therefore shutdown, waiting forever. A timed-out `list-sessions` is a transient failure, not an empty list
- port cache refresh is single-flight, so a burst of new sidebar connections cannot turn one empty cache into one `ps`/`lsof` pair per connection
- the owned tmux socket is checked without spawning commands; when it stops accepting connections, the server exits and skips cleanup commands that cannot succeed against the missing namespace
- a transiently failed `tmux list-sessions` (tmux could not be spawned or reached) is not an empty session list: it never prunes session metadata, session order, or hidden sessions, and never counts toward deciding the namespace is gone; only tmux reporting its server missing or exiting (`no server running`, `server exited unexpectedly`, a refused or missing socket) means no sessions
- debug logging is opt-in through `OPENSESSIONS_DEBUG_LOG`

E2E tmux clients also monitor their test parent and use tmux `exit-unattached`, so an interrupted test converges toward stopping its tmux namespace and server instead of leaving a polling environment behind.

## Regressions We Already Paid For

These are the big historical failure modes worth remembering.

### 1. Jamming tmux's resizer

What happened:

- the server tried to do too much synchronous resize work during tmux resize storms
- or it got stuck in echo/enforcement loops where programmatic resizes caused more programmatic resizes

What fixed it:

- idempotent tmux hook repair: only sidebar panes whose current width differs from Fixed Sidebar Width are resized
- targeted `after-resize-pane` repair: each hook invocation checks only its triggering pane, preventing global repair scans from recursively fanning out
- targeted `after-resize-pane` repair restores a changed sidebar without scanning every pane
- coalesced global repair: topology and client-resize bursts are handled by one server worker instead of concurrent hook pipelines
- no width-authoring path from generic observed pane width; only the managed mouse binding can report the result of its marked interaction
- no unconditional resize hook that can recursively trigger itself

### 2. Treating external width changes as user intent

What happened:

- full terminal resizes and other layout churn produced observed pane widths that looked like drags in the old model
- the saved width changed even though the user never dragged the divider

What fixed it:

- no sidebar pane or resize hook can author width by observation
- tmux hooks and `repair-width` are drift signals only
- the explicit slider and managed divider binding submit intent to Fixed Sidebar Width, which remains the source of truth

### 3. Switching quickly exposed stale widths

What happened:

- a destination session could briefly expose a stale or tmux-restored sidebar width
- old width transaction code could treat the switch-time width as meaningful
- session switching could be delayed by resize fan-out work

What fixed it:

- switch paths no longer carry resize handoff state
- destination width is repaired to Fixed Sidebar Width by hooks/ensure/backstop polling
- width repair is not allowed to become a higher-priority operation than tmux switching

### 4. Background windows were stale

What happened:

- only the active session/window got corrected promptly
- switching into a background window revealed a stale sidebar width flash

What fixed it:

- tmux-local hook repair across panes titled `opensessions-sidebar`
- server backstop repair when hooks or client reports reveal drift

### 5. Manual window-size mode poisoned layouts

What happened:

- `resize-window` left tmux windows in `window-size manual`
- later terminal behavior looked padded or broken

What fixed it:

- always restore `window-size latest` after forced window resizes

### 6. Pane exit gave width to the sidebar

What happened:

- with `sidebar | pane1 | pane2`, tmux gave `pane1`'s freed width to the left sidebar when `pane1` exited
- if the sidebar accepted that observed width, it permanently grew and pane2 did not absorb the space

What fixed it:

- `pane-exited` covers normal shell/process exit and `after-kill-pane` covers explicit kill-pane
- pane-exit handlers re-enforce the coordinator-owned width instead of adopting observed tmux width
- the remaining non-sidebar pane absorbs the freed space

### 7. Active pane was the wrong model for width authority

What happened:

- a border drag can resize the sidebar while tmux focus remains in the main pane
- trying to infer user intent from tmux focus or pane identity made width ownership fragile

What fixed it:

- do not infer user intent from focus or pane identity
- mark the mouse interaction at the binding boundary, then report only its resulting sidebar width

## Rejected Approaches

These are not theoretical. They were tried and caused problems.

- using `after-resize-pane` as the main width-authority mechanism
- forcing `resize-window` directly in the normal session-switch path
- inferring drag intent from `after-resize-pane`, focus, timing, or generic width observations
- setting drag suppression in a way that made the server fight the user's live drag
- requiring tmux's active pane to be the sidebar pane before accepting a sidebar width report
- treating every TUI as authoritative instead of only the current foreground one
- treating any observed TUI pane width as authoritative instead of requiring the explicit slider or managed mouse-divider command

## Performance Constraints

The sidebar should not make tmux feel heavy.

Keep these constraints in mind:

- stagger expensive cross-window work instead of doing it all inline in hooks
- avoid repeated full `list-panes -a` scans inside the same resize cycle
- batch where possible, cache briefly, and invalidate on real topology changes
- prioritize the active window first, then let the rest catch up quickly in the background
- polling may correct a detected sidebar-width drift after a short settle window, but it must not redefine Fixed Sidebar Width

## Change Checklist

Before shipping any sidebar behavior change, verify all of these.

- command-driven `resize-pane` changes snap back to Fixed Sidebar Width
- dragging the OpenSessions divider with the default tmux mouse binding persists and fans out the new Fixed Sidebar Width, even while focus remains in the main pane
- switching sessions immediately after manual/sidebar/tmux resize preserves Fixed Sidebar Width
- clicking a session row leaves focus in the destination main pane
- resizing the whole terminal does not redefine the persisted width
- in `sidebar | pane1 | pane2`, killing or exiting `pane1` leaves `sidebar` fixed-width and lets `pane2` absorb the freed width
- background windows land at the current width without visible proportional flash
- `warming up…` clears once spawn/restore is complete
- no `adjusting…` lifecycle appears for width repair
- server shutdown broadcasts `quit` to websocket sidebar clients before cleanup
- restarting the server restores visible sidebars in every window, and a hidden sidebar stays hidden
- control-mode clients cannot steal foreground/current-session authority
- hooks and sidebar clients point to the derived server for the current tmux socket
- tmux windows remain in `window-size latest`
- no resize or enforcement loop appears in the debug log (`OPENSESSIONS_DEBUG_LOG`)

## Files To Read Before Changing This Area

- `apps/server-rs/src/lib.rs`
- `apps/tui-rs/src/main.rs`
- `apps/tui-rs/tests/tmux_e2e.rs`
- `packages/runtime-rs/src/sidebar_coordinator.rs`
- `packages/sidebar-core-rs/src/app.rs`
- `packages/runtime-rs/src/mux.rs`
- `packages/runtime-rs/src/tmux_provider.rs`
- `apps/tui/scripts/start.sh`
- `integrations/tmux-plugin/scripts/server-common.sh`

If a future change violates this doc but seems necessary, update the doc in the same change and explain the new invariant explicitly.
