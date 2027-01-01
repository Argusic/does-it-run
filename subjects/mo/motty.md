# motty

**Verdict: runs.** Argusic Score 94.4 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/t8y2/motty, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/motty

## Pinned environment

- Project commit: `a4603b3093e6e522ad59ae5ab6d574096452217a`
- Test commit: `a4603b3093e6e522ad59ae5ab6d574096452217a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 10.4 to 18 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 90 | 14 | 16.9 | 2 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/842a54b2-4f2c-4de1-9353-b92ff99f916f) |
| 2 | pass | 100 | 18 | 18 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e7963d9d-8b36-4db9-994e-1aa21fd9ba31) |
| 3 | pass | 93.33 | 9.8 | 10.4 | 3 | 2 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/153983c1-54ad-4904-b2d6-c205447fd74c) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `internal/x11fwd: TestReachableDefaultDisplayWinsOverBuiltin failed because the external-server listener goroutine accepted the Probe connection then exited, leaving no one to accept the forwarded channel`
- `internal/rdpcore: TestCloseDuringReconnectionEndsTheClient and TestFailedRedirectionEndsTheSessionWithItsCause fail on Go 1.27.5 due to timing-sensitive reconnect handshake paths`

Attempt 2:

- 5 min: `TestReachableDefaultDisplayWinsOverBuiltin in x11fwd: external server did not receive the channel , the test's temporary X server accept goroutine accepted the hub's probe connection and exited, leaving no listener for the forwarded channel`
- 3 min: `TestFailedRedirectionEndsTheSessionWithItsCause in rdpcore: the server saw 3 connections, want 2 , the client's protocol fallback (RDSTLS→TLS+NLA→TLS) created extra TCP connections that the test's mock server counted because the acceptLoop`
- 3 min: `TestCloseDuringReconnectionEndsTheClient in rdpcore: the reconnection did not end , client's protocol fallback created a second pipe connection whose server side was never consumed, blocking X.224 negotiation`

Attempt 3:

- 1.5 min: `builtin viva dependency path (../viva) didn't exist; cloned viva to /home/runner/viva and updated go.mod replace directive`
- 0.5 min: `Go not pre-installed`
- `3 pre-existing flaky test failures: TestCloseDuringReconnectionEndsTheClient, TestFailedRedirectionEndsTheSessionWithItsCause (rdpcore), TestReachableDefaultDisplayWinsOverBuiltin (x11fwd) , all 5-second timeout/network-race conditions in c`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
