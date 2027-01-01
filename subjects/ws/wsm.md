# WSM

**Verdict: could not verify.** Argusic Score 20 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mxhm11cr/WSM, licensed Apache-2.0, written in C++.

Evidence and recordings: https://argusic.com/subject/wsm

## Pinned environment

- Project commit: `92e4b99a743180aa0626fb4958c50ef61bf4d278`
- Test commit: `92e4b99a743180aa0626fb4958c50ef61bf4d278`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 4.1 to 26.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 0.3 | 4.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ccba386c-6324-43bc-a0ac-3fe1c02018da) |
| 2 | fail | 20 | n/a | 10.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3df9ec2b-046f-445d-9162-f17e3503f353) |
| 3 | fail | 20 | 26 | 26.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/b02bc429-9d1f-4eb1-8cd8-199ba436e59a) |

## What was observed on a clean machine

Attempt 1:

- 0.3 min: `Missing Windows headers (windows.h, winsock2.h, WinHvPlatform, dxgi, dcomp, d3d11, user32, etc.) required by all C++ source files , not available on Linux and mingw-w64 cross-compiler cannot be installed without root`
- `Missing WebView2 SDK in third_party/webview2/ required by WsmManager target`

Attempt 3:

- 26 min: `Windows-only C++20 project (WSM) cannot be compiled on Linux: CMake requires MSVC/MinGW with Windows SDK headers (WinHvPlatform.h, wrl/client.h, WebView2.h). Native g++ on this Linux host finds no windows.h.`
- 5 min: `Cross-compilation with mingw-w64 under wine compiles but wine lacks AF_UNIX socket support and NTFS reparse point support, causing QMP socket tests and runtime storage tests to fail at runtime.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
