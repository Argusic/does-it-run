# herdr-browser

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ogulcancelik/herdr-browser, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/herdr-browser

## Pinned environment

- Project commit: `ab5c60b1e15521ff4ac4a168ccd80b5b0133edc8`
- Test commit: `ab5c60b1e15521ff4ac4a168ccd80b5b0133edc8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 6.4 to 32.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1 | 32.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/65d0ce1e-0659-4bd9-834b-0d85ba74e976) |
| 2 | fail | 80 | 2 | 6.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/281536e8-7989-4aea-86b6-02711cb81db3) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `PaneGraphicsStream.open test: timeout promise rejection not caught; server close event missed`
- 3 min: `staleChrome test: Bun.spawn with bash exec -a returns before exec completes`

Attempt 2:

- 10 min: `Test 'dead daemon with a live chrome-named process reaps it' failed because Bun.spawn(["bash", "-c", "exec -a ..."]) produces a PID whose /proc/PID/cmdline shows 'bash', not the renamed argv0, so looksLikeChromeProcess returned false and ne`
- 8 min: `Test 'PaneGraphicsStream.open destroys socket when ack read times out' timed out because in Bun, a Unix socket server-side close event doesn't fire when the client destroys the connection with buffered unread data on the server socket`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
