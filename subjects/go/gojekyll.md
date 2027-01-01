# gojekyll

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/osteele/gojekyll, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/gojekyll

## Pinned environment

- Project commit: `e4135dfb43762346a89117fb948e2d22489b68cc`
- Test commit: `e4135dfb43762346a89117fb948e2d22489b68cc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3 to 4.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 4.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/621dd126-0f6b-40f3-9992-f9224f7816b9) |
| 2 | pass | 100 | 12 | 3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/65877d5e-eed8-4661-a552-b6ea293291ab) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `go: not found , no Go toolchain installed`
- 2 min: `sass: executable file not found in $PATH , 2 filter tests failed (sassify/scssify)`

Attempt 2:

- 3 min: `go binary not found in PATH`
- 1 min: `Corrupted Go stdlib from stale /tmp/go directory caused compile errors (hash64, traceexp)`
- 2 min: `sass executable not found , test TestFilters/36 and /37 failed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
