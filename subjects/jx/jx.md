# jx

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jenkins-x/jx, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/jx

## Pinned environment

- Project commit: `57d19731f810cea02f552015354986debb395835`
- Test commit: `57d19731f810cea02f552015354986debb395835`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.8 to 14.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 14.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2799ff49-90c2-428e-99b0-5ca7716a4bf6) |
| 2 | pass | 100 | 22 | 5.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d82a04ee-254f-489b-b6d1-59f96ba2cc96) |
| 3 | pass | 100 | 2 | 3.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/78a82930-f705-4338-8098-33401cef01e6) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Go not installed in container`
- 5 min: `Go 1.27.3 broke k8s.io/kube-openapi dependency (undefined json.SkipFunc)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
