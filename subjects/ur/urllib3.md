# urllib3

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/urllib3/urllib3, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/urllib3

## Pinned environment

- Project commit: `ed0ed075c6b93f7c515ebd3abe9a7248507ef8c5`
- Test commit: `ed0ed075c6b93f7c515ebd3abe9a7248507ef8c5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.4 to 14.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 14.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/93fefd2b-e7c9-4e68-a71d-556a6176869f) |
| 2 | pass | 80 | 0.1 | 3.4 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e08db2a7-c900-4750-ab6c-9bd8c7ba9018) |
| 3 | pass | 100 | 4 | 7.8 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/375c37eb-379e-450e-9458-26887684bf71) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `IPv6 not available on loopback (errno 99) caused hypercorn socket binding to fail`
- 2 min: `test_client_intermediate failed because stock hypercorn doesn't expose client_cert_name in TLS extensions`
- 1 min: `ipv6_san_proxy_with_server fixture tried binding ::1 without checking HAS_IPV6`
- 1 min: `test_socks_with_invalid_username didn't use _set_up_fake_getaddrinfo, causing PySocks to fail on IPv6 resolution`

Attempt 2:

- `test/contrib/test_socks.py::TestSOCKS4Proxy::test_socks_with_invalid_username fails because it tries to connect to example.com:80 which has no network egress`

Attempt 3:

- 0.5 min: `externally-managed environment blocks system-wide pip install`
- 1 min: `standard hypercorn from PyPI incompatible with project's custom Config.create_sockets()`
- 1 min: `Custom Config._create_urllib3_sockets() fatally fails when IPv6 is disabled (Errno 99)`
- 1.5 min: `trustme 1.2.1 incompatible with cryptography >= 51: empty SubjectAlternativeName rejected`
- 0.5 min: `ipv6_san_proxy_with_server fixture missing HAS_IPV6 guard`
- 0.5 min: `SOCKS4 test fails because PySocks tries IPv6 localhost connection that fails`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
