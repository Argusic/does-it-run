# httpx

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/HoneyryderChuck/httpx, licensed Apache-2.0, written in Ruby.

Evidence and recordings: https://argusic.com/subject/httpx

## Pinned environment

- Project commit: `8a441ac779e9dfc89f848949250e247da30f5c3e`
- Test commit: `8a441ac779e9dfc89f848949250e247da30f5c3e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 33.2 to 33.2 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 30 | 33.2 | 4 | 4 | [run](https://argusic.com/run/c459cc72-372d-4603-80df-fd5268686868) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `Ruby not installed in container - needed to compile from source`
- 4 min: `Missing zlib, psych, fiddle, readline C extensions - zlib.h, yaml.h, ffi.h, readline.h headers absent`
- 2 min: `ruby-filemagic 0.7.3 gem requires libmagic shared library and headers`
- 14 min: `Full test suite 528 failures, 90 errors - nghttpx proxy returning 502 Bad Gateway (https://nghttp2.org/httpbin unreachable)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
