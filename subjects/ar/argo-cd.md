# argo-cd

**Verdict: runs.** Argusic Score 98.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/argoproj/argo-cd, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/argo-cd

## Pinned environment

- Project commit: `6c7e6de0f2b8849318995ba6690c28ec50277ed6`
- Test commit: `6c7e6de0f2b8849318995ba6690c28ec50277ed6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 39.6 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/32f8cb22-e7b1-441f-a1eb-d0ed0d21ca21) |
| 2 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/979b2238-337a-4f79-8a3a-163a0e3ac24a) |
| 3 | pass | 98.67 | 18 | 39.6 | 15 | 14 | standard | not yet reviewed | [run](https://argusic.com/run/960bc48b-8a47-4bf5-b064-c8351e7182df) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `go: command not found`
- 1 min: `pnpm/yarn not found for UI dependencies`
- 2 min: `sudo: command not found during make install-tools-local`
- 1 min: `unzip: command not found during tool installation`
- 1 min: `Git LFS missing (documented prerequisite)`
- 1 min: `Docker/Podman unavailable so the virtualized make build/test targets could not run`
- 6 min: `56 Go test failures from 'Author identity unknown' and missing gpg executable`
- 3 min: `Relocated gpg tried /usr/bin/gpg-agent and failed`
- 4 min: `util/git signature tests failed with 'cannot run gpg: No such file or directory' because the test spawns git with a minimal env lacking PATH`
- 2 min: `gpg-preset-passphrase not found in gpgconf libexecdir; 3 tests skipped`
- 3 min: `UI build failed: copy-webpack-plugin toSorted is not a function and codecov plugin requires Node >=20 on Node 18.19.1`
- 1 min: `pnpm test -- --ci --runInBand passed the flags to Jest as a regex pattern`
- 2 min: `argocd-repo-server fatal: stat /app/config/gpg/keys`
- 1 min: `argocd-repo-server fatal: gpg-wrapper.sh not found`
- 2 min: `argocd-server started but never bound its port because Kubernetes informers could not reach a cluster`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
