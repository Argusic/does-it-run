# openriti

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/openriti-platform/openriti, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/openriti

## Pinned environment

- Project commit: `e31319276e3503a77b512f5e1e795baf7e577858`
- Test commit: `e31319276e3503a77b512f5e1e795baf7e577858`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 38.5 to 61.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 50 | 61.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/353956e4-4ffa-46cb-8514-5fb6899e900d) |
| 2 | pass with mocks | 92 | 2 | 38.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f468ff54-c46b-4965-ae4b-cc4fdff906a0) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Go 1.27.4 not installed in container`
- 1 min: `Permission denied installing Go to /usr/local`
- 3 min: `envtest binaries (etcd, kube-apiserver) missing for controller tests`

Attempt 2:

- 2 min: `Go not installed in container`
- 1 min: `2 webhook integration test packages fail: authzrolebinding/crud_integration_test.go and clusterauthzrolebinding/xvalidation_integration_test.go panic on nil k8sClient because envtest (etcd/kube-apiserver) binaries are not present`
- `3 controller packages fail because controller-runtime/envtest cannot start kube-apiserver without etcd binary`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
