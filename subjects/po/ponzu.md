# ponzu

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ponzu-cms/ponzu, licensed BSD-3-Clause, written in Go.

Evidence and recordings: https://argusic.com/subject/ponzu

## Pinned environment

- Project commit: `5c57b559e76bbde372cfe2551caca252f3633abf`
- Test commit: `5c57b559e76bbde372cfe2551caca252f3633abf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 6.6 to 53.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 16.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/b5ef02f9-491f-4360-a46d-4f2d6e3a7236) |
| 2 | pass | 100 | 14 | 53.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/200f70c7-bbf7-482c-8498-ae6ce5c1823f) |
| 3 | fail | 20 | n/a | 6.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/28c8bfc4-c130-41aa-8985-d97def569d10) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go (1.22+) not installed`
- 3 min: `GOPATH-mode go get failed on modern Go; no go.mod found`
- 3 min: `golang.org/x/crypto v0.57.0 requires go 1.26+; building with go 1.22.10`

Attempt 2:

- 2 min: `Go 1.22+ required but not installed in container`
- 5 min: `GOPATH not set; vendor directory incomplete for master branch GOPATH-mode build`
- 4 min: `Bleve/vellum/zap/RoaringBitmap transitive dependency chain missing from GOPATH`
- 2 min: `Generated Person/Blog content types lack Createable/Trustable/Updateable/Deleteable interface methods`
- 1 min: `CLI unit tests fail due to GOPATH working-directory mismatch: TestParseType uses os.Getwd() for template path, TestNewName2Path requires test-fixtures directory`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
