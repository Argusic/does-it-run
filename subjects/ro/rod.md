# rod

**Verdict: runs.** Argusic Score 94.2 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/go-rod/rod, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/rod

## Pinned environment

- Project commit: `d38c75327872c72a1cf2010dad7527f9e52eebf3`
- Test commit: `d38c75327872c72a1cf2010dad7527f9e52eebf3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 34.5 to 65.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 96 | 0.15 | 59 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/ce5f45b2-d92e-4908-ae04-fc205ef83eb0) |
| 2 | pass | 86.67 | 5 | 65.2 | 3 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5a62428b-bc19-4d31-8d9f-635de1db3c58) |
| 3 | pass | 100 | 35 | 34.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/d667001c-bc64-4c26-a983-ed8877bbe377) |

## What was observed on a clean machine

Attempt 1:

- 0.15 min: `Go compiler not found in environment`
- 0.1 min: `gotrace requires GODEBUG=tracebackancestors=1000`
- 0.1 min: `TestShapeInIframe: X coordinate delta 2.89 > tolerance 1`
- 0.2 min: `TestLaunchUserMode: container has no sandbox, chromium crashes without --no-sandbox`
- `TestManaged: pre-existing flaky race condition with context timeout causing net.OpError type assertion panic`

Attempt 2:

- 2 min: `Go compiler binary not found in container`
- `TestShapeInIframe: pixel tolerance failure (delta 240.89 vs 238, tolerance 1.0)`
- `TestLaunchUserMode: Chrome sandbox crash in container (test explicitly unsets --no-sandbox)`

Attempt 3:

- 5 min: `TestShapeInIframe failed: coordinate delta pt.X=240.9 vs expected 238 beyond tolerance of 1 (Chromium 128 rendering)`
- 10 min: `TestManaged in launcher: bare type assertion panic on error type`
- 5 min: `TestLaunchUserMode fails: no usable sandbox, test explicitly sets NoSandbox(false)`
- 5 min: `TestLaunchErr hangs: leakless mechanism with non-existent binary path hangs on PID channel`
- 5 min: `Example tests (24) connecting to real external websites slow, cause 5-min test timeout`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
