# plexo

**Verdict: runs.** Argusic Score 98.9 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/anmolkapil/plexo, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/plexo

## Pinned environment

- Project commit: `5366a8c01c68b53a1d5fcc04cdad41e53444d37f`
- Test commit: `5366a8c01c68b53a1d5fcc04cdad41e53444d37f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 8.3 to 76.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 96.67 | 4 | 76.7 | 6 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/27d78f7e-afad-4509-8372-02086b13b8c2) |
| 2 | pass | 100 | 8 | 8.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/caaec80e-839a-4742-a051-5c4f69aa0cc2) |
| 3 | pass | 100 | 8 | 10.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d077237f-c3f3-4382-9683-e616da563e4c) |

## What was observed on a clean machine

Attempt 1:

- 25 min: `IPv6 disabled in container: 4 E2E tests failed with listen EADDRNOTAVAIL ::1`
- 3 min: `Electron chrome-sandbox SUID not configured in container`
- 8 min: `downloads-page tests: #panel-linux not visible (macOS tab selected for Mac UA)`
- 15 min: `schedule datepicker: calendar popover animation made click unstable`
- 30 min: `moved-file dialog test raced background history re-check (menu lost Show in folder, row label inconsistent)`
- 20 min: `1 hedge timing flake under parallel load (2 KB/s crawl vs 400ms hedge)`

Attempt 2:

- 1 min: `Node.js 18.19.1 (system) is too old; project requires Node.js 22.12+. Installed custom node v22.14.0 from tarball.`
- `electron/install.js: require() of ES Module @electron/get failed under system Node 18.`
- `IPv6 loopback (::1) not available in this container , 4 smoke tests fail with EADDRNOTAVAIL`

Attempt 3:

- `4 smoke tests failed because IPv6 (::1) is not bound to loopback in this container`
- `4 non-smoke tests failed: 2 from #panel-linux summary not visible (test navigates to Mac tab but clicks Linux panel without opening the tab), 1 from React DayPicker next-month button detached on click, 1 from Show-in-File-Manager menu item`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
