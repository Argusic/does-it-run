# d2r-mobile

**Verdict: runs with mocks.** Argusic Score 41.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/jhaizhou-ops/d2r-mobile, licensed MIT, written in C.

Evidence and recordings: https://argusic.com/subject/d2r-mobile

## Pinned environment

- Project commit: `21cf97b91823111ead237858ea79929afacf71a5`
- Test commit: `21cf97b91823111ead237858ea79929afacf71a5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 3; wall time 1.9 to 7.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 15 | 7.3 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/121e3011-4adc-4ee3-945f-ae98f2689fd9) |
| 2 | pass with mocks | 92 | 2 | 3.4 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/cc6db0c4-5220-46e6-a3f5-eaa7ed10bc4b) |
| 3 | fail | 13.33 | 0 | 1.9 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/8322b613-871b-4c21-b758-131455d47360) |

## What was observed on a clean machine

Attempt 1:

- `System is Linux x86_64, not Apple silicon macOS (required by setup.sh)`
- 5 min: `Python packages could not be installed system-wide (externally managed environment on Ubuntu 24.04)`
- 5 min: `Many C tests fail on Linux due to missing macOS-only headers (TargetConditionals.h, mach/mach.h, malloc/malloc.h, sys/clonefile.h, mach/mach_time.h)`
- 2 min: `dm_textbox_core.c has multi-line comment that triggers GCC -Werror=comment`
- `dm_rift.c uses macOS-specific st_mtimespec; fails on Linux which uses st_mtim`
- `Several Python tools (nso.py, x18.py, sweep.py, movie_cut.py etc.) require game files (main.bin etc.) which are not present`

Attempt 2:

- `Apple silicon Mac with macOS 26+, Xcode, Metal required for iOS/macOS app build and host , running on Linux x86_64 instead`
- `Game files (ExeFS/main, sdk, subsdk0 from Switch release 1.0.34.0) not available , required for rewriting, asset generation, and verification against ground truth`
- `3 iOS tests skipped , test_native_art_capture, test_native_binding_seam, test_skill_aim_front require generated files (dm_touch_native_art.c) produced only from game files at build time`

Attempt 3:

- `This project requires an Apple silicon Mac with macOS and Xcode, but running on Linux x86_64`
- `Python-only tests cannot be built or launched as a real app; no Apple SDKs available`
- `Missing iOS source file dm/ios/Sources/dm_touch_native_art.c referenced by 3 test scripts`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
