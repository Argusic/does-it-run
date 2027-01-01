# Wiregate

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NOXCIS/Wiregate, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/wiregate

## Pinned environment

- Project commit: `c8af03eefff9b038779f5f34ceb5bb9e6b537fb0`
- Test commit: `c8af03eefff9b038779f5f34ceb5bb9e6b537fb0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.5 to 11.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 11.2 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0493b453-0039-40bf-9b59-ff6d76a3800c) |
| 2 | pass | 100 | 2 | 3.5 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/eec8022b-f5d5-4ba0-bbbe-057d58585aea) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `psycopg2==2.9.12 requires postgresql-dev C headers and is not available as a wheel`
- 1 min: `stem==1.8.2 has no pre-built wheel for cp312`
- 2 min: `/WireGate/SSL_CERT directory not writable (no root), so auto-generated self-signed certs fail`
- `sudo not installed; startup logs 'Command execution failed: sudo'`
- `/etc/wireguard does not exist; startup logs an ERROR for directory listing`

Attempt 2:

- 1 min: `psycopg2 source build requires pg_config (PostgreSQL dev headers) which is not installed`
- 1 min: `SSL cert auto-generation tries to create /WireGate/SSL_CERT which is not writable as non-root`
- `sudo command not found , expected in a container without root access, but DashboardConfig.permissions.py requires it for iptables/WireGuard operations`
- `WireGuard config path /etc/wireguard does not exist , expected without kernel module or wg tools`
- `Redis not running , DashboardLogger shows connection errors in simple/SQLite mode`
- `Frontend root / returns 500 , static/app/dist/index.html not found (requires Node.js + pnpm build)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
