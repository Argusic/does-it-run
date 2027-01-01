# piratecontextprotocol

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/thom-heinrich/piratecontextprotocol, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/piratecontextprotocol

## Pinned environment

- Project commit: `880d129f0365d6c42e920cb83abe0a3ad7a6bc02`
- Test commit: `880d129f0365d6c42e920cb83abe0a3ad7a6bc02`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2 to 14.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/edce2ca4-e20c-4c56-b0c7-e0c609012066) |
| 2 | pass | 100 | 0.5 | 14.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2bfe0061-4028-4829-becb-28d2a48312c9) |

## What was observed on a clean machine

Attempt 2:

- `test_h08_h09_h13_concurrent_writes_and_claims: expected ALREADY_APPLIED but got BUSY in concurrent nonce-dedup test`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
