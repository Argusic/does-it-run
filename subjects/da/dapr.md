# dapr

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dapr/dapr, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/dapr

## Pinned environment

- Project commit: `6801e6d54e908e0f7625e2a467d40359c3eb77d6`
- Test commit: `6801e6d54e908e0f7625e2a467d40359c3eb77d6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 15.3 to 39.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 39.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/7a5a3c18-5ebd-4056-9c6a-7a2c312596a1) |
| 2 | pass | 100 | 11 | 15.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/c2bfb647-7949-464e-8cfe-ef6b89e57c0f) |
| 3 | pass | 100 | 21 | 21.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4e1cfc5f-44a9-49c0-bcfa-cd13919b1e3a) |

## What was observed on a clean machine

Attempt 1:

- `IPv6 loopback not available: Integration test TestIntegration_ReconnectAfterServerRestart fails to bind to [::1]:38887 in container`

Attempt 2:

- 1 min: `TestIntegration_ReconnectAfterServerRestart: listen tcp [::1]:36055: bind: cannot assign requested address , IPv6 is disabled in the container (/proc/sys/net/ipv6/conf/all/disable_ipv6=1, no sudo available)`
- 1 min: `Test_Start/trust_bundle_should_be_updated_when_it_is_changed_on_file: 'too many open files' from inotify file watcher , inotify max_user_instances=128 and tests exhausts them`

Attempt 3:

- 2 min: `TestIntegration_ReconnectAfterServerRestart failed: listen tcp [::1]:33895: bind: cannot assign requested address , container has no IPv6 loopback`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
