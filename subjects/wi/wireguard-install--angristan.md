# wireguard-install

**Verdict: could not verify.** Argusic Score 16.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/angristan/wireguard-install, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/run/99514207-b667-46f1-b87d-cf0db2a3d844

## Pinned environment

- Project commit: `832fb9833501a7220e2900cffb61082841dedba8`
- Test commit: `832fb9833501a7220e2900cffb61082841dedba8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 3; wall time 2.7 to 5 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 30 | 0 | 4.2 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/99514207-b667-46f1-b87d-cf0db2a3d844) |
| 2 | fail | 20 | 4.6 | 5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c120d7c3-f075-407d-8902-f0ddd6072721) |
| 3 | fail | 0 | 2 | 2.7 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/89bd69c9-03e0-4343-be98-cf2a330465b4) |

## What was observed on a clean machine

Attempt 1:

- `Cannot run script directly: requires root, wireguard kernel module, and systemd, none of which are available in container`

Attempt 2:

- `Script requires root, no sudo available in container`
- `WireGuard kernel module not loaded/built-in`
- `WireGuard tools (wg, wg-quick, qrencode, iptables) not installed`

Attempt 3:

- 2 min: `Script requires root (EUID check at isRoot()). Container user has no sudo, no unshare, and no write access to /etc.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
