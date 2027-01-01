# sh

**Verdict: runs.** Argusic Score 87.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kejilion/sh, licensed Apache-2.0, written in Shell.

Evidence and recordings: https://argusic.com/subject/sh

## Pinned environment

- Project commit: `478f322a1097b4474a05aaf7fe0d54b05bd68aa9`
- Test commit: `478f322a1097b4474a05aaf7fe0d54b05bd68aa9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 13.1 to 25.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 80.57 | 1 | 25.7 | 7 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f614c6e6-810b-4581-a262-37b4bb8868c9) |
| 2 | pass with mocks | 92 | 13 | 13.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/9628bd71-afb9-46d0-a5de-54c1d463d4f1) |
| 3 | pass | 90 | 0 | 24.2 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e1c8edc6-fb46-499e-83cc-7cb9db183fdd) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `ssh-keygen not found`
- 1 min: `xxd not found`
- 2 min: `npm install -g @tobilu/qmd EACCES`
- 2 min: `disk_management path security check requires root uid`
- 1 min: `system_tuning needs root for OpenSSH config`
- 1 min: `web_certificate needs root for file ownership checks`
- 1 min: `http_nginx_live needs NGINX_BIN env var`

Attempt 2:

- 5 min: `test_kpanel_system_tuning_noninteractive_smoke.sh fails: kpanel_system_tuning_prepare_ssh_service requires systemd or rc-service which are not available to non-root user`
- 3 min: `test_kpanel_disk_management_noninteractive_smoke.sh fails: mount operation expects root (exit 3 instead of expected 1)`
- 2 min: `tests_openclaw_manager_smoke.sh fails: add-all-models-from-provider function (line 16381) not within extracted line ranges (10597-13825)`

Attempt 3:

- `test_kpanel_http_nginx_live.sh requires NGINX_BIN environment variable pointing to isolated test nginx binary - cannot run without external nginx build`
- `test_kpanel_web_certificate_smoke.sh exits with code 1: certbot retry assertion expects 2 certonly calls but gets 1 in non-root test environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
