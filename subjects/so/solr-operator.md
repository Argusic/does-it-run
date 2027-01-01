# solr-operator

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/apache/solr-operator, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/solr-operator

## Pinned environment

- Project commit: `ed5c5c7d28a4c1189d19f581259e05385c0d4b20`
- Test commit: `ed5c5c7d28a4c1189d19f581259e05385c0d4b20`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.8 to 14.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10.8 | 11.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e611761c-0287-45a5-905b-d3b08c860ba9) |
| 2 | pass | 100 | 18 | 14.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ed1a6a05-5558-4ca7-a9ea-785c65bcfadf) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `Go 1.27.3 not installed on system`
- 6 min: `kubebuilder envtest binaries (etcd, kube-apiserver) not found at /usr/local/kubebuilder/bin/`

Attempt 2:

- 2 min: `Go 1.26 compiler not installed in container (needed by go.mod)`
- 1 min: `envtest binaries (etcd, kube-apiserver) missing at /usr/local/kubebuilder/bin/`
- 1 min: `All controller test files used Ginkgo focused decorators (FDescribe/FContext/FIt) causing PASS | FOCUSED and non-zero exit code`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
