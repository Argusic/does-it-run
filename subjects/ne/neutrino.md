# neutrino

**Verdict: runs.** Argusic Score 95 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/iffiX/neutrino, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/neutrino

## Pinned environment

- Project commit: `073b3992a410659b2917a95f65424b7d820ab189`
- Test commit: `073b3992a410659b2917a95f65424b7d820ab189`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.7 to 32.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 19 | 32.4 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/4a1a2ef2-8e95-4aca-8294-73ba8ada58df) |
| 2 | pass | 90 | 3 | 13.7 | 6 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c609a65f-5fcd-4b20-bcc1-8d712c006cd1) |

## What was observed on a clean machine

Attempt 1:

- `15 hub dnsmasq renderer tests fail: dnsmasq binary not found`
- `8 hub install_script tests fail: package manager lock processes not running`
- `2 agent account_service tests fail: getfacl (acl package) not found`
- `1 agent vscode hook test fails: tries to mkdir /etc/sysctl.d, blocked by file guard`
- `2 client desktop tests fail: Windows/Darwin platform-specific, expected on Linux`
- `Go transport not testable: go binary not installed`

Attempt 2:

- 2 min: `15 hub tests failed because dnsmasq is not installed in the container`
- 2 min: `2 agent tests failed because getfacl (acl package) is not installed`
- 1 min: `1 client test (test_no_check_evidence_reaches_a_release) failed: release.yml content mismatch in checkout`
- 1 min: `1 client test (test_a_defaults_that_cannot_be_asked_falls_back_to_the_locale) failed: macOS only, expected on Linux`
- 2 min: `nhub scan-secrets hung during execution`
- 1 min: `Go toolchain not available: transport/ and agent/sshserver/ cannot build`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
