# kubeeye

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kubesphere/kubeeye, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/kubeeye

## Pinned environment

- Project commit: `5eeeb40c4dcadf69cd1336d057879e5c101fd68a`
- Test commit: `5eeeb40c4dcadf69cd1336d057879e5c101fd68a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 5 to 6.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 6.6 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/50bfe29d-ad92-4520-a3db-8e3066ef3f53) |
| 2 | pass with mocks | 92 | 4 | 5 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/99d11bbc-2803-4264-b2da-019d3035d3fe) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go 1.23 not installed`
- 1 min: `klog.Error call has possible Printf formatting directive %s in pkg/inspect/opa_inspect.go:78`
- 2 min: `Controller test envtest CRD path incorrect (../config/crd/bases from pkg/controllers/)`
- 3 min: `envtest (etcd, kube-apiserver) binaries missing for controller tests`

Attempt 2:

- 1 min: `pkg/inspect/opa_inspect.go:78: klog.Error with Printf directive %s should be klog.Errorf`
- 1 min: `pkg/controllers/suite_test.go: ../config/crd/bases path wrong (resolved to pkg/config/crd/bases instead of config/crd/bases)`
- 1 min: `pkg/controllers/suite_test.go: JUnitReporter{} with no args writes to directory, producing error`
- 1 min: `Go toolchain not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
