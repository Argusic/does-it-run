# neutrino

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/iffiX/neutrino, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/neutrino

## Pinned environment

- Project commit: `073b3992a410659b2917a95f65424b7d820ab189`
- Test commit: `073b3992a410659b2917a95f65424b7d820ab189`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 32.4 to 32.4 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 19 | 32.4 | 6 | 6 | [run](https://argusic.com/run/4a1a2ef2-8e95-4aca-8294-73ba8ada58df) |

## What was observed on a clean machine

Attempt 1:

- `15 hub dnsmasq renderer tests fail: dnsmasq binary not found`
- `8 hub install_script tests fail: package manager lock processes not running`
- `2 agent account_service tests fail: getfacl (acl package) not found`
- `1 agent vscode hook test fails: tries to mkdir /etc/sysctl.d, blocked by file guard`
- `2 client desktop tests fail: Windows/Darwin platform-specific, expected on Linux`
- `Go transport not testable: go binary not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
