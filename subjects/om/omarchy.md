# omarchy

**Verdict: runs.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/omacom/omarchy, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/omarchy

## Pinned environment

- Project commit: `c352b62d67456f56ca898d0e23effc1b20c25ca6`
- Test commit: `c352b62d67456f56ca898d0e23effc1b20c25ca6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 44.6 to 73.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 89.33 | 0 | 73.8 | 15 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/6fa724c2-dba9-4618-aebe-51c0b4184ecd) |
| 2 | pass | 86.67 | 62 | 64.4 | 6 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/abefe539-fc3b-4607-bb16-72df1e719628) |
| 3 | pass | 100 | 45 | 44.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/13f8a322-a85a-4b5e-b4ab-380c67861303) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Template renderer lost newlines by using awk's RT in a getline loop`
- 2 min: `ASCII test expected Hi=18 columns, font now produces 30`
- 4 min: `Grok migration uses mise unuse -y -g but tests expected unuse -g`
- 2 min: `hw-hybrid-gpu test PATH missing $ROOT/bin`
- 2 min: `launch-browser test PATH missing $ROOT/bin`
- 2 min: `mise not installed in container (rootless)`
- 1 min: `socat not installed in container (rootless)`
- 1 min: `lua5.4 not installed in container (rootless)`
- 1 min: `magick (ImageMagick 7) not installed; only convert-im6.q16 available`
- 1 min: `updatedb not installed in container`
- 1 min: `timedatectl fails (no systemd as PID 1 in container)`
- 1 min: `plymouth test needs root-owned directory for publishing validation`
- 1 min: `neovim migration uses vercmp which is not installed`
- 1 min: `omarchy-sudo test needs root-like environment`
- 1 min: `omarchy-provision-user needs mise and update-desktop-database`

Attempt 2:

- 15 min: `omarchy-theme-set-templates uses awk RT (gawk extension) but mawk is the default awk`
- 5 min: `test/cli calls 'python' which does not exist in this container (python3 is available)`
- 30 min: `46 shell test files fail because required commands are absent (mise, lua, gio, magick, socat, visudo, updatedb) , no root access to install them`
- 5 min: `ascii-test.sh fails: 'Hi' renders at 30 columns but test expects 18 (font metric difference in container)`
- 5 min: `2 shell tests hang (clipboard-test.sh, hermes-desktop-install-test.sh) , exceed 30s timeout`
- `Quickshell binary not available; all compositor-dependent shell tests skip. Cannot launch the desktop shell.`

Attempt 3:

- 15 min: `mawk RT support missing in theme-set-templates awk renderer , template output lost all newlines, causing grep -qx to fail matching template lines`
- 2 min: `python command not found in test/cli (only python3 available)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
