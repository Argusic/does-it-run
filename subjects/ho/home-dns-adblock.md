# home-dns-adblock

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/abclq/home-dns-adblock, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/home-dns-adblock

## Pinned environment

- Project commit: `349fc1f27af519e92ecfe02b15652615ff197da0`
- Test commit: `349fc1f27af519e92ecfe02b15652615ff197da0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 2.6 to 6.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 10 | 6.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d2e5d26c-6fcf-4044-b54f-9f4b5d830182) |
| 2 | pass | 100 | 14 | 2.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/624719d4-d9ca-454e-a45e-b3fa3c38d780) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `dnsmasq was not installed in the container (no root for apt)`
- 3 min: `dig/nslookup not available for DNS testing`

Attempt 2:

- 8 min: `dnsmasq binary not found in container (no root, no apt install)`
- 5 min: `Missing shared libraries: libnetfilter_conntrack, libnftables, libmnl, libnftnl, libxtables, libnfnetlink`
- 3 min: `dig/dnsutils not available for DNS query verification`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
