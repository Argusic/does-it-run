# k8s

**Verdict: runs.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Thakurvaibhav/k8s, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/k8s

## Pinned environment

- Project commit: `b36530262a20f68245d6b60ad35eecc63aa3c79a`
- Test commit: `b36530262a20f68245d6b60ad35eecc63aa3c79a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 39.8 to 44.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 42 | 44.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/8f2d3e78-4179-427d-a7a6-f8f58c59ca66) |
| 2 | pass with mocks | 84 | 40 | 39.8 | 5 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/13f76d4b-062f-43ce-9c49-5acdb77f7e55) |

## What was observed on a clean machine

Attempt 1:

- 6 min: `Missing required binaries (helm, yq, trivy, checkov)`
- 3 min: `cert-manager Helm dependency resolution failed - repo mismatch against Chart.yaml versions v1.16.3 and reflector 7.1.262`
- 13 min: `scripts/scan.sh debug() function uses (( DEBUG )) arithmetic which returns exit code 1 with set -e when DEBUG=0, killing the entire scan silently`
- 2 min: `Missing helm repos for eck-operator, elastic-stack, envoy-gateway, external-dns, jaeger, kyverno, redis, sealed-secrets, valkey`
- `checkov scan reports 4 failures for kyverno chart (CPU/memory limits on upstream dependency templates)`

Attempt 2:

- 8 min: `scripts/scan.sh aborts under set -euo pipefail when debug() uses (( DEBUG )) arithmetic - returns non-zero for DEBUG=0`
- 3 min: `charts/sealed-secrets/values.yaml missing data subkey under globalExampleSecret - template references .Values.globalExampleSecret.data.username`
- 3 min: `charts/envoy-gateway/values.yaml missing gateway.defaultHttps section required by gateway-infra-shared-01 template`
- 3 min: `kubeseal binary not installable - GitHub release download returned Not Found for both v0.20.0 and v0.41.2`
- `xmlstarlet not found - scan script uses it for XML post-processing (non-critical)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
