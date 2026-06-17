# Markdown-table / box-drawing cells smear when scrolling after adding/deleting terminals

Root cause from a fan-out investigation (6 sub-agents: panel lifecycle, surface resize/redraw, scroll path, Metal-layer/tab-switch, git history, issue/PR triage; cross-verified by direct code reads). High confidence on the area and mechanism; the exact fragile sub-state (stuck-vsync vs. partial damage) is to be pinned by an empirical repro during implementation, but the proposed fix covers all sub-states.

## Symptom

On the macOS desktop app, after the user **adds and/or deletes terminals/panels** and then **scrolls** the (still-open) terminal, markdown **table / box-drawing** content (`──`, `│`) renders with **smeared ghost artifacts** — fragments of horizontal table borders appear in the wrong rows, overlapping live text. The frame *immediately* after add/delete looks correct; the corruption only appears once the user scrolls.

Repro: open a terminal showing a long markdown conversation containing tables → add a split/terminal, then close one → scroll the surviving terminal up/down → stale table borders smear across rows.

## Architecture facts (why this is plausible)

- cmux drives frames from **Ghostty's own renderer wakeups (CVDisplayLink/vsync)**; there is deliberately **no app-level display link or manual `ghostty_surface_draw` loop** (`CLAUDE.md` pitfall: doing so causes typing lag).
- The terminal Metal layer is **`isOpaque = false` + `framebufferOnly = false`** (`Sources/GhosttyTerminalView.swift:3620`, `:3626`) — required for background blur/translucency. Consequence: **any region the renderer does not repaint retains stale pixels** from a previous frame/IOSurface (box-drawing fragments).
- "**stuck-vsync-no-frames**" is a *documented* failure mode of this stack: during rapid reparent (closing splits), Ghostty's CVDisplayLink can start before the display id is valid, so `hasVsync()` is true but **no callbacks fire → the renderer produces no frames**. See the in-code comments:
  - `Packages/macOS/CmuxTerminal/Sources/CmuxTerminal/Surface/TerminalSurface+Renderer.swift:33-44` (`setFocus` reasserts `ghostty_surface_set_display_id` after focus to restart the display link).
  - `Packages/macOS/CmuxTerminal/Sources/CmuxTerminal/Surface/TerminalSurface+Sizing.swift:360-377` (`forceRefresh` reasserts display id before refreshing).

## Root cause

Adding/deleting terminals triggers **split/topology churn** (bonsplit relayout, sibling resize, transient detach/reattach, focus changes). This leaves the surviving surface's renderer in a **fragile post-churn state** (stuck-vsync and/or stale partial-damage).

cmux **already recovers the immediate post-churn frame**: `Sources/Workspace.swift:10141` `reconcileTerminalGeometryPass()` reattaches transiently-detached views and calls `terminalPanel.surface.forceRefresh()` (`:10174`) on every *visible* panel — `forceRefresh` does the canonical recovery (display-id reassert + `ghostty_surface_refresh`, `TerminalSurface+Sizing.swift:332-387`). This is why the screen looks fine **right after** add/delete. (Prior fix: commit `98cf07ce2` "Stabilize terminal render recovery after split topology churn".)

**The gap: the scroll path issues no refresh.** When the user scrolls, the surviving surface is still in the fragile state, and the scroll path never forces a fresh frame — it relies entirely on Ghostty wakeups that are stuck/incomplete:

- `Sources/GhosttyTerminalView.swift:10612` `handleLiveScroll()` only emits `surfaceView.performBindingAction("scroll_to_row:<row>")` (`:10631`).
- `Sources/GhosttyTerminalView.swift:10561` `synchronizeScrollView()` only repositions the `NSScrollView` clip view (`scrollView.contentView.scroll(to:)`, `:10594`).
- `Sources/GhosttyTerminalView.swift:6974` `scrollWheel(with:)` forwards to `ghostty_surface_mouse_scroll` (`:7016`).
- None of these call `forceRefresh` / `ghostty_surface_refresh`.

So the viewport moves but **no fresh frame is forced**: previously-painted box-drawing cells persist and smear into the newly-scrolled rows on the non-opaque, framebuffer-readable Metal layer.

Corroborating asymmetry: in `TerminalSurface.updateSize` (`Packages/macOS/CmuxTerminal/Sources/CmuxTerminal/Surface/TerminalSurface+Sizing.swift:97-138`), the **manualIO** (remote-tmux) path explicitly calls `ghostty_surface_refresh` after `ghostty_surface_set_size` (`:115`), and the mobile-viewport paths do too (`:194`, `:232`), but the **regular shell path does not** (comment `:136` "Let Ghostty continue rendering on its own wakeups") — i.e., the codebase already knows `set_size` alone is insufficient in some contexts.

### Why add/delete-specific (not plain window resize)

Plain window resize keeps the renderer continuously awake (a stream of events) and the display-link bound to the same window/display. Add/delete **transiently detaches/reattaches** the surviving surface ("Split close/reparent churn can transiently detach a surviving terminal view" — `Workspace.swift:10163-10166`) and re-focuses, which is exactly the documented trigger for stuck-vsync. The one-shot post-churn `forceRefresh` repaints once, but does not guarantee the steady-state wakeup invariant survives until the *next* user-driven scroll render.

## Fix plan (minimal, side-effect-free, two-commit red/green)

Force **exactly one** canonical recovery refresh on the **first scroll after a topology change**, reusing the existing `forceRefresh` path (display-id reassert + `ghostty_surface_refresh`). No new rendering mechanism.

1. **Flag on the surface.** Add `var pendingScrollRenderRecovery = false` to `TerminalSurface` (near the size-cache fields, `Packages/macOS/CmuxTerminal/Sources/CmuxTerminal/Surface/TerminalSurface.swift:~202`). MainActor-only.
2. **Set it on topology churn.** In `Sources/Workspace.swift` `reconcileTerminalGeometryPass()` (`:10141`), after the existing `forceRefresh()` for visible panels, set `terminalPanel.surface.pendingScrollRenderRecovery = true`. (This is the scoped add/delete signal — it does **not** fire on ordinary typing or steady-state.)
3. **Consume it on the first scroll.** In `GhosttySurfaceScrollView` (`Sources/GhosttyTerminalView.swift`), at the start of the viewport-moving scroll handlers — `handleLiveScroll()` (`:10612`) and `synchronizeScrollView()` (`:10561`) — if `surfaceView.terminalSurface?.pendingScrollRenderRecovery == true`, call `surfaceView.terminalSurface?.forceRefresh(reason: "scroll.after-topology-churn")` and clear the flag. The flag makes it **idempotent: at most one refresh per churn**, so it cannot reintroduce the blink the earlier suppression-window fixes addressed.

### Side effects explicitly avoided

- ❌ No app-level display link / manual draw loop (`CLAUDE.md`).
- ❌ No per-keystroke refresh. `forceRefresh` runs on the keystroke path already; this change hooks the **scroll-after-churn** event only, gated by a flag — not keystrokes. (This is why the unmerged #3118 branch's per-keystroke refresh is the anti-pattern we do not copy.)
- ❌ No `ESC[22J` PTY injection (corrupts alt-screen TUIs).
- ✅ Deduped to one refresh per churn → no blink regression, no steady-state cost, no typing-latency impact.

## Test plan (two commits: failing test first, then fix)

Model-level, deterministic, CI-runnable (no GUI):

- **RED then GREEN:** simulate a topology churn by setting `pendingScrollRenderRecovery = true`, invoke the scroll-handler consume path, and assert: (a) `forceRefresh` is issued exactly once, (b) the flag is cleared afterward, (c) a second scroll with the flag already cleared issues **no** extra refresh (dedupe).
- Use a `forceRefresh` spy/seam on the surface (or a recorder analogous to `Sources/TerminalViewportUITestRecorder.swift`). Prefer a unit test wired into `cmuxTests/` (template: `TabManagerUnitTests.swift`), and **wire the new test file into `cmux.xcodeproj/project.pbxproj`** (CLAUDE.md pitfall: unwired test files silently run 0 tests). CI's `scripts/lint-pbxproj-test-wiring.sh` guards this.
- Commit 1 = failing test only (CI red proves it catches the bug); Commit 2 = the fix (CI green).

## Verification

This session's environment **cannot build the app** (full Xcode absent — CLT only; `zig` absent for GhosttyKit; `ghostty` submodule uninitialized; `bun` absent). Empirical build/repro/verify must run via:
- the user's machine: `./scripts/reload.sh --tag fix-scroll-smear` then the manual repro above, or
- CI (which has the toolchain and runs the wired regression test).

## Related issues / prior art

All OPEN and unmerged — this render-artifact area is genuinely unresolved; the proposed scroll-after-churn refresh is a distinct, narrower angle that does not conflict with these:

- #3118 "tmux pane resize / layout changes render incorrectly inside cmux" — PR **#3120** OPEN (`issue-3118-tmux-resize-layout`): immediate `ghostty_surface_refresh` after size change + reject mismatched-size IOSurfaces in `GhosttyMetalLayer.contents` + (anti-pattern) per-keystroke refresh. Closest mechanical match.
- #3052 "Resizing the window duplicates terminal contents many times" — PR **#4765** OPEN: coalesce pixel-only resizes; strip OSC-133 prompt-redraw markers.
- #1634 "Visual artifacts from previous workspace when switching workspaces with split panes" — PR #1687 CLOSED (not merged): hide portal views on workspace switch.
- #5680 "`clear` doesn't wipe the screen — residual frame remains" — OPEN (alt-screen clear constraint: no libghostty alt-screen API for the embedder).
- Prior fixes on main: `98cf07ce2` (split-churn render recovery — the path we extend), `50f0dd334` (frozen terminals after split churn), renderer-reclamation `#5857` (`Sources/App/RendererRealizationController.swift`, `releaseRenderer`/`realizeRenderer`).

## Key files

- `Sources/GhosttyTerminalView.swift` — scroll path (`synchronizeScrollView` :10561, `handleLiveScroll` :10612, `scrollWheel` :6974), Metal layer (`makeBackingLayer` :3615), `GhosttySurfaceScrollView` (class :7528).
- `Packages/macOS/CmuxTerminal/Sources/CmuxTerminal/Surface/TerminalSurface+Sizing.swift` — `updateSize` :44, `forceRefresh` :332.
- `Packages/macOS/CmuxTerminal/Sources/CmuxTerminal/Surface/TerminalSurface+Renderer.swift` — `setFocus` stuck-vsync reassert :33.
- `Sources/Workspace.swift` — `reconcileTerminalGeometryPass` :10141, `reconcileTerminalPortalVisibilityForCurrentRenderedLayout` :10254.
- `Packages/macOS/CmuxTerminal/Sources/CmuxTerminal/Surface/TerminalSurface.swift` — surface model / flag home.
