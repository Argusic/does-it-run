# torrent-vpn-stack

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/torrentsec/torrent-vpn-stack, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/torrent-vpn-stack

## Pinned environment

- Project commit: `4151293cf2f796020db0937796302c3bbe5462cb`
- Test commit: `4151293cf2f796020db0937796302c3bbe5462cb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 5.6 to 5.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 16 | 5.6 | 2 | 2 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/e4eedc76-e9ea-4c88-9aeb-2eaff873d707) |

## What was observed on a clean machine

Attempt 1:

- `Docker is not installed in this container. The project is primarily a Docker Compose stack requiring Docker and real VPN credentials (ProtonVPN, PIA, etc.) which cannot be mocked since the VPN container actually connects to the provider's s`
- 3 min: `Electron v45.8.2 binary failed to install via npm postinstall because @electron/get v3.x is ESM-only and incompatible with Node.js 18.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
