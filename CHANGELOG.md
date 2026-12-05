# Changelog

All notable changes to Reprieve. Versions follow SemVer.

## Unreleased

### Fixed
- A parked window brought forward by its app, as when the app is launched
  again or raises its own window, comes home as `Super+Z` would bring it.
  Before, Hyprland focused it on the hidden park workspace or opened that
  workspace over the user's own. The window then covered the workspace,
  and workspace keys such as a layout toggle acted on the workspace behind
  it. With several windows parked and none of them focused, the park
  workspace is hidden again and the windows stay parked.
- The same holds when the activation is refused, as when a link clicked in
  a mail client is meant for a parked browser: Hyprland then marks the
  window urgent without focusing it or showing the park workspace.

## [1.5.5] — 2026-10-25

### Fixed
- `reprieve doctor` checks the removal and restoration animations
  separately. It used to read only the shared `flight` fallback, so with
  both directions Off it could still fail on a missing renderer, and with
  `flight` Off but restoration animated it skipped the renderer check. When
  the two directions differ, the Flight row names both.
- `reprieve bar install` without a section leaves an already placed widget
  where it is. It used to move it to the right section while printing
  "already placed". `reprieve bar install SECTION` still moves it, now says
  so, and reports a failed move.
- `reprieve bar status` with the shell stopped prints the usual "plugin is
  not running" message instead of a Python traceback, and reports
  hide-when-idle as off when the service omits it (the setting's default).
- Two `bindings.lua` writes within the same second (an install followed by
  a quick reinstall with an alternate key, say) no longer share one backup
  name, which made the second backup overwrite the first. Same-second
  backups get a numbered suffix and are pruned in order.
- Reinstalling bindings that are already current writes nothing, so it no
  longer adds a backup that pushes an older one out of the five kept.
- A `bindings.lua` that is not valid UTF-8 is reported by
  `reprieve-binds status` and refused by install and remove (the setup card
  shows the reason), which used to stop with a Python traceback.
  `reprieve doctor` names any bindings file it cannot read safely
  (symlink, oversized, not UTF-8) on its own row, and no longer reports
  such a file as "not installed" or suggests `reprieve setup` for it.

### Documentation
- The README's trust boundaries and troubleshooting table describe the
  current media helper (MPRIS pause and resume, no mute changes) instead of
  the stream muting that ended in 1.1.1, and the `reprieve doctor` sample
  shows every row the command prints.

## [1.5.4] — 2026-10-19

### Added
- Removal and restoration animations are set independently with
  `parkFlight` and `restoreFlight` (`off`, `subtle` or `angel`). Removal Off
  with restoration Angel parks with a plain cut and brings the window back
  with the angel; Reprieve captures the restoration snapshot silently, without
  a removal flight.
- Timeline controls: **F** cycles Removal and **R** cycles Restoration;
  Shift reverses either cycle. The Animations card groups both.

### Compatibility
- The shared `flight` setting is still accepted. Both directions inherit it
  until set on their own, and `reprieve set flight VALUE` still sets both.
  The default remains `subtle`; existing settings behave as before.

Thanks to @keylimesoda for the change
([#11](https://github.com/GreyforgeLabs/reprieve/pull/11)).

## [1.5.3] — 2026-10-14

### Fixed
- Parked windows cannot receive focus while on `special:reprieve`, preventing
  a dismissed bar panel from making them visible again after the last window
  is parked. Restoring moves the window out of that workspace before focusing it.
- Existing installations need their managed bindings refreshed to add the rule;
  see the upgrade note in the README.
- A window that closes while its park or restore flight is in the air is
  forgotten at once: its deferred move, pending expectations and flight are
  dropped, so an unrelated window that Hyprland maps at the same address is
  never hidden by the old cut.
- Closing a parked window no longer flags it as stranded (the bar's alert dot)
  for a moment before the window list refreshes.
- A window mapped at a reused address starts from a fresh snapshot instead of
  inheriting the previous window's floating or workspace state.
- The recovery journal is written only after the journal read at startup has
  been merged. Enabling the timeout or parking during startup can no longer
  replace the file with a partial history.
- Redo parks a window in the state it has now. A window restored onto another
  workspace (or moved, floated or made fullscreen after its restore) returns
  there on the next undo instead of to the place it was first parked from.
- Redo after a Reopen no longer brings back the spent Reopen row with a
  "Parked" toast; the relaunched app is a new window.
- A restore flight is skipped when the window comes back on a different
  monitor than the one its snapshot was taken on; the window appears with a
  plain cut where it lands.
- "Restore here" while a scratchpad (special workspace) is open uses the
  monitor's regular workspace instead of workspace 1.

### Performance
- The media helper lists MPRIS players with one `ListNames` bus call instead
  of `busctl list`, which also reported activatable names and resolved every
  peer's credentials (about 5 ms against 29 ms locally). It queries playback
  status only for players that match the parked window and finds the window's
  processes by walking up from the PIDs named by those players, instead of
  reading the stat file of every process. With four players on the bus and
  none matching, a pause launches one `busctl` instead of five.
- `Super+W` no longer resolves the plugin directory: the CLI starts two
  processes for a park instead of four. Commands that run a sibling helper
  still resolve it through the `~/.local/bin` link.
- An unchanged bar anchor is not re-published to the flight overlay on every
  bar relayout. Label and class sanitizing are about 1.7x faster in a local
  Node benchmark and each parked entry sanitizes its title once.

### Code
- The service and flight overlay share two small map-copy helpers
  (`assoc`/`dissoc`) instead of hand-written copy loops; `Flight.qml` is
  18 lines shorter. Hyprland event handling moved into a plain service
  function so the offline suite exercises it directly.

### Tests
- New regression tests for each fix above (model, service, media helper and
  CLI wrapper). `tests/bench_helpers.py` counts the processes and times the
  `Super+W` and media-pause helper paths with stubbed tools.

## [1.5.2] — 2026-09-30

### Fixed
- Duplicate parks during a flight are idempotent. Early undo, close and re-park
  finish the previous cut before starting another operation on that window.
- Redo follows the configured flight effect and clears fullscreen before parking.
- Flight capture reads current compositor geometry after drag/resize. Logical
  coordinates are no longer divided by monitor scale twice.
- The angel remains visible through lift; snapshot pruning preserves active
  flights and releases orphaned frames after landing.
- Parking uses the Wayland activation flag when the compositor focus object is
  temporarily unavailable. Own moves remain authoritative while IPC catches up.
- Newly granted timeout grace is journaled. Setting an unchanged value succeeds;
  rejected writes keep the last accepted local settings.
- Recovery-notice text no longer creates a height binding loop.

### Diagnostics and verification
- Status includes renderer screens, active scenes, cached frames and the last
  geometry-read/fallback result. Doctor fails when enabled effects have no renderer.
- Service/lifecycle regressions and scoped live motion/timer qualification are
  documented in `docs/BUG-HUNT-2026-09-30.md`.
- The companion control-panel fix yields Super+W to Reprieve's installed managed
  binding, including forced calls and older preferences without ownership.
  It is published separately in
  [Control Panel PR #1](https://github.com/avillagran/omarchy-control-panel/pull/1);
  it is not bundled into Reprieve. README documents the interim workaround.

## [1.5.1] – 2026-09-28

### Fixed
- **All-Reopen timeline is usable again.** Reopen rows no longer reserve the
  96 px Del slot for a button that never shows, so titles use the full row
  width and the REOPEN chip sits at the right edge.
- **Reopen restore works.** `pushRelaunch` no longer stores the dead
  Hyprland address; the timeline resolves Reopen rows by stable sequence
  (`restoreBySequence`), so a timeout sweep expiring a parked entry above
  can no longer shift the click onto the wrong window.
- **Del forgets a Reopen entry.** Reopen windows are already gone, so a
  single Delete drops the entry (`forgetReopen`) instead of doing nothing.
  Parked windows keep the two-step confirm and media cleanup.

## [1.5.0] – 2026-09-28

### Added
- An optional native C recovery journal handles reads, atomic writes,
  quarantine, and inspection. Build it with `make native` in the plugin
  directory; the launcher uses Python when the native binary is absent.
  The build needs a C compiler, `pkg-config`, and `json-c` development headers.
- The offline suite now runs in CI with both journal implementations, and
  `tests/bench_journal.py` reproduces the read/write benchmark.

### Performance
- In a local benchmark, the median of 60 launches with a 64-entry journal
  was roughly 45 ms for Python and 3.3 ms for C via
  the launcher, for both reads and writes: about 14× lower latency. Process
  CPU time also fell by about 14–15×. These are local measurements of the
  optional native path, not a guarantee for every system.

## [1.4.1] – 2026-09-18

### Fixed
- **Second Super+W no longer destroys the parked window.** After a park,
  Hyprland focus routinely lingers on the just-hidden window (with a single
  window on the workspace it never leaves), so a second Super+W targeted
  Reprieve's own hidden window. The service answered `passthrough` and the
  keybind wrapper turned that into a real close. Pressing Super+W on an
  already-parked window is now a no-op (`empty`); all flight modes affected.
- **Slow shell no longer turns Super+W into a close.** The wrapper
  distinguished only the response text, so an IPC answer arriving after the
  0.6 s `timeout` (empty output) fell through to a real Hyprland close.
  A timed-out park (`timeout` exit 124) now exits quietly and leaves the
  window alone; only an explicit refusal or a fast transport failure
  (shell truly down) still degrades to a close, as documented.
- New offline coverage: `tests/test_wrapper.sh` drives the real
  `bin/reprieve` against stubbed `omarchy-shell`/`hyprctl` (park, refusal,
  dead shell, empty output, forced timeout, close action) and runs as part
  of `tests/run.sh`.

### Changed
- **New angel branding.** The bar mark, the setup/timeline hero, the empty
  timeline state and the corner toast now wear the guardian-wings mark
  (halo over swept wings, cyan to electric blue) from `brand/icons/`
  (`brand/ReprieveAngel.qml`, compact geometry at taskbar sizes, deeper
  art automatically on light surfaces). State the old hexagon carried in
  its core now rides a status dot on the mark's lower-left: amber while
  windows are parked, the theme urgent colour when attention is needed;
  the park pulse stays a swell of the whole mark. The Greyforge Labs
  hexagon remains as the foundry signature in the wordmark footers.
- **The bar widget stays put.** `hideBarWhenIdle` now defaults to `false`:
  the mark is visible at all times so the safety net reads as present even
  when idle. Set it `true` (`reprieve bar hide-idle on`) for the old
  fade-out behaviour; existing explicit settings are honoured.

## [1.4.0] – 2026-09-17

### Added
- **Flights.** Parking a window flies a snapshot of it into the Reprieve
  bar mark (which flares as it lands); restoring flies it back and the live
  window takes over on touchdown. New `flight` setting — `subtle` (default),
  `angel` (a winged light swoops down from the mark, lifts the window and
  carries it home; restoring is the same trip in reverse — she rises out
  of the mark with it, sets it down, and flies back) or `off` (the previous
  cut) — via `reprieve set flight …`, the timeline's **Flight** control
  (**F** / Shift+F) or the shell.json entry. `Flight.qml` draws on a
  per-screen overlay layer that is mapped only while a flight is in the
  air and never takes input. The service keeps ownership of the real
  move: the overlay calls back at the handover frame and a 1.4 s watchdog
  moves the window anyway if it never does. Restores landing on another
  workspace stay cuts; snapshots are not persisted across shell restarts.
- The bar widget publishes the mark's on-screen position per screen
  (`status` reports it under `flight.anchors`) so flights land on it;
  `flight.flown` counts completed flights.
- A restore to another workspace switches there first and then flies
  (the focus would have switched anyway); restores without focus that
  land elsewhere stay cuts.

### Changed
- The timeline's preference cards are a 2×2 grid, each with a one-line
  description (Toasts, Pause audio, Auto-close, Flight) instead of a
  single cramped row.

## [1.3.0] – 2026-09-16

### Changed
- The overlay, the toast and the bar widget carry the Greyforge Labs
  identity: the steel hexagon mark with cyan seams and a single amber core
  (`brand/GreyforgeMark.qml`, drawn on a Canvas so it follows the theme's
  foreground and background), a "GREYFORGE LABS" byline under the product
  name, a signature wordmark at the foot of every card, and a blueprint
  plate behind the timeline.
- Timeline rows show the application icon on a steel plate, a
  PARKED / RECOVERED / REOPEN chip, a cyan selection rail, and the timeout
  countdown in amber. Keyboard hints are rendered as keycaps instead of a
  run-on sentence.
- Restore All is an amber primary button above a preferences strip:
  Toasts (`T`), Pause audio on park (`M`), and the 1.2.0 park timeout as an
  **Auto-close** stepper (`P` / click / wheel for the next preset, Shift+P /
  right-click for the previous: Off, 15 s, 30 s, 1 min, 2 min). The strip
  writes through the service, so `reprieve set …` and the overlay agree; a
  CLI value off the preset list steps to the nearest preset. The
  setup card lays the five keybindings out as a keycap table and explains
  what parking means before asking for consent.
- The bar widget's status glyph is now the Greyforge mark: the amber core
  grows and the plate flares when a window is parked, the core takes the
  theme's alert colour when attention is needed, and the overflow count
  rides the corner as a badge. Tray icons sit on small cyan-edged plates
  with an amber (parked) or cyan (recovered) marker.
- The toast leads with the mark and an amber edge rail.
- Screenshots in `docs/screenshots/`.

## [1.2.0] – 2026-09-16

### Added
- Optional `parkTimeout` setting: auto-close parked windows not restored
  within N seconds. Off (`0`) by default; `5`–`120` when enabled
  (`reprieve set parkTimeout 30`, `0` to disable). The clock starts at park
  time, restoring cancels it, and entries parked before this setting
  existed are exempt until re-parked. Enabling the timeout grants parked
  windows a full interval from that moment; a shell restart with the
  timeout on grants the same fresh interval. Re-hiding a restored window
  restarts its clock. Journal schema is unchanged (v1):
  `parkedAt` is an optional field, so old and new versions read each
  other's journals without quarantine.
- Timeline rows show a per-window `closes in Ns` countdown while the
  timeout is active (exempt rows show none).
- `reprieve doctor` and `reprieve bar status` report the park timeout.
- `reprieve set` reports the effective value when a setting is clamped
  (`ok (using 5)`).
- Live acceptance matrix covers the timeout: expiry, enable-grace, and
  restore-cancels.

### Fixed
- A shell restart with the timeout on grants parked windows a fresh
  interval instead of expiring them on the spot for age accrued while the
  shell was down (same grace as enabling at runtime).
- The timeline restores the clicked row by address, so a timeout sweep
  landing between render and click can no longer restore the wrong window.
- `reprieve remove-binds` removes the `~/.local/bin/reprieve` link even
  when `bindings.lua` is already gone.
- Binding backups are pruned to the five most recent.
- A truncated `shell.json` read no longer resets all settings to defaults;
  the last good entry is kept until the file parses again.
- Quarantine filenames are PID-qualified so two quarantines within the
  same second no longer overwrite each other.
- The media helper answers `{"unmuted": 0, "played": 0}` instead of
  tracebacking on a malformed resume payload, and skips non-dict mute
  records and non-string player names.

### Removed
- `reprieve migrate` and the setup card's migration path for marker blocks
  written by earlier close-parking plugins. Reprieve now manages only its own
  `tech.greyforge.reprieve` block.

## [1.1.2] — 2026-09-14

### Fixed
- MPRIS player matching no longer pauses the wrong player. A PID substring
  (e.g. pid 86 inside `instance5868`) could match an unrelated bus name;
  PIDs must now match as whole numbers.

## [1.1.1] — 2026-09-13

### Fixed
- Parking no longer changes persistent application mute. A disappearing or
  replaced stream could leave browser audio muted even after restore or an
  application restart. Existing journal records still clean up matching live
  streams; already-orphaned mutes require application-level unmute once.
- Disabling media pausing no longer skips recorded cleanup before closing a
  parked window. Failed media commands are no longer counted as successful.

### Changed
- Media pausing uses MPRIS only. Players without pause support can keep
  playing while parked; mixer mute and volume remain under user control.

## [1.1.0] — 2026-09-11

### Added
- Bar widget (`kinds: bar-widget`, placed in the right section on install):
  glyph with `+N` overflow, per-window app icons that restore on click
  (right-click restores here), alert color + tooltip when setup, unloaded
  bindings, or a stranded window needs attention; pulses on park; hides when
  idle.
- Settings `showInBar`, `barTray`, `barMaxIcons`, `hideBarWhenIdle`; `reprieve
  set KEY VALUE`; `reprieve bar status|install|show|tray|hide-idle|icons`.
- `strandedCount`, `attention`, `restoreAddress` and `windowParked` on the
  service; `settings`/`setSetting`/`restoreAddress` IPC.

### Changed
- Settings are read from wherever Omarchy keeps the plugin's entry (bar layout
  or `plugins[]`). Existing installs move the entry with `reprieve bar install`.

## [1.0.0] — 2026-09-11

First release.

### Added
- Persistent, session-bound recovery journal with atomic writes, quarantine of
  malformed state, and startup reconciliation against live Hyprland windows.
- Recovery of stranded windows on `special:reprieve` as **Recovered** entries;
  adoption of windows moved there by anything other than Reprieve.
- `restore-all`, `clear` (refuses while windows are parked), and a `reset`
  that restores before forgetting.
- Exact floating and fullscreen (`internal` + `client`) restoration; focus on restore.
- Conversion of a dead parked window into a **Reopen** entry when allowlisted.
- Address-scoped expected-event tracking for Reprieve's own moves and closes.
- Conflict-aware keybinding install with live-bind inspection, alternate
  combinations, explicit replace, atomic backup+rename writes, and exact
  removal.
- First-run setup card with delayed keyboard arming; timeline Restore All,
  two-step permanent close, recovery notice.
- `reprieve` CLI, `reprieve doctor`, `~/.local/bin/reprieve` link on setup.
- Offline tests for model, journal, bindings, media; GitHub Actions CI.

### Changed
- Product identity: `tech.greyforge.reprieve`, `special:reprieve`,
  `~/.local/state/reprieve/`. Settings live in `shell.json` and are read from
  disk (the third-party shell API exposes none).
- Plugin directory resolved without `__sourceDir` (stripped by Omarchy 4 for
  third-party plugins), which had left the media helper unreachable.

### Fixed
- Restored windows no longer flip floating state: Hyprland's `window.float`
  treats `action = "set"`/`"unset"` as toggle; Reprieve uses `enable`/`disable`.
- Journal-free reloads no longer lose parked windows.
