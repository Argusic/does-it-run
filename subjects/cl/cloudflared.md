# cloudflared

**Verdict: runs with mocks.** Argusic Score 68 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cloudflare/cloudflared, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/cloudflared

## Pinned environment

- Project commit: `f9676c585623c86c0a48dbb6ae80840b4c834718`
- Test commit: `f9676c585623c86c0a48dbb6ae80840b4c834718`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 4.4 to 44 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 43 | 44 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/758cfd6d-8673-44a9-850e-353d950417c1) |
| 2 | fail | 20 | n/a | 15.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/928ed678-8c2a-49eb-ad9f-3ef3a96edb37) |
| 3 | pass with mocks | 92 | 5 | 4.4 | 2 | 2 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/f9a7f763-9167-4233-beb8-ad0db2c6674d) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Go 1.27+ not found in PATH`
- 5 min: `TestSupportedCurvesNegotiation fails on Go 1.27: P256Kyber768Draft00 no longer advertised in TLS handshakes`
- `ICMP/ping tests fail: GID 1001 outside ping_group_range`
- `quic TestDatagram times out at 30s when run with resource-heavy packages (sshgen, token)`
- 3 min: `golangci-lint v1.62 built with Go 1.23 cannot parse Go 1.26 config`

Attempt 3:

- 1 min: `TestSupportedCurvesNegotiation in crypto package fails: Go 1.26 no longer advertises the deprecated P256Kyber768Draft00 (0xfe32) curve ID in TLS ClientHello. The curve was replaced by SecP256r1MLKEM768.`
- 1 min: `TestConcurrentRequestsToSameDst in ingress package fails: ICMPv6 proxy cannot be instantiated because this container lacks IPv6 support.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
