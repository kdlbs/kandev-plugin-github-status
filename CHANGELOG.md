# Changelog

## [0.6.0] - 2026-12-06

### Changed

- fix(settings): simplify GitHub Status notifications (9bf9660)


## [0.5.0] - 2026-11-06

### Changed

- test: cover portable smoke paths and explicit diagnostics (5e9cb4f)
- test: harden migration smoke checks and package verification (ebff2d2)
- test: record standalone SDK and minimum-host validation (cb8e0a4)
- test: verify normalized host package manifests semantically (849d009)
- build: migrate GitHub Status to public plugin SDK v0.1.0 (25e8a9e)


## [0.4.0] - 2026-10-07

### Changed

- feat: improve GitHub status briefing and refresh control (067d886)


## [0.3.0] - 2026-10-06

### Changed

- fix: keep stale status visible on legacy icon (08ae658)
- ui: make GitHub status icon-only (da6fcda)


## [0.2.0] - 2026-10-05

### Changed

- Use semantic actions for GitHub status (865adb0)


## [0.1.3] - 2026-09-30

### Changed

- Fix marketplace release archive checksum (#4) (10efbe7)


## [0.1.2] - 2026-08-21

### Changed

- fix: use official marketplace icon (ba4fcf4)
- fix: make package verification fail closed (6ab33a9)
- feat: add marketplace icon (c321fd8)


## [0.1.1] - 2026-08-11

### Changed

- fix(ui): show status in task top bar (52071dd)


## [0.1.0] - 2026-08-08

Initial release.

### Added

- Polls `githubstatus.com`'s Statuspage `summary.json` on a 60s floor, with
  conditional GETs (`ETag` / `Last-Modified`), an identifying User-Agent,
  exponential backoff to 15 minutes, and a last-good cache reported as *stale*
  rather than flapping to "unknown" on a single failed fetch.
- Severity driven by the six components kandev depends on (Git Operations, API
  Requests, Webhooks, Actions, Pull Requests, Issues) plus unresolved incidents
  naming one of them. GitHub's page-level indicator is displayed for context
  but never drives the colour, so an outage confined to Copilot or Codespaces
  leaves the UI quiet.
- `app-status-bar-right` chip: recessed while healthy, severity-coloured when
  not, hollow dot when stale.
- `main-top-bar` indicator: a 32×32 severity-tinted GitHub mark with a pulsing
  pip, rendered only during a degradation.
- Click-through modal with the key components, active incidents (impact,
  status, latest update with HTML stripped, timestamp), upcoming scheduled
  maintenance, and a link out.
- Transition toasts that fire only on a change, acknowledged by a stable id so
  a reload never replays one; the last-notified severity is persisted in Host
  state so a restart mid-outage stays silent.
- `plugin-settings` toggle for the notification behaviour.
- Config-driven source table (`server/sources.go`) so another Statuspage-backed
  provider is a data change; GitHub ships as the only enabled source.
- Five fixtures plus an offline render harness, since the degraded states are
  otherwise unreachable.
