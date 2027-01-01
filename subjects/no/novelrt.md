# NovelRT

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/novelrt/NovelRT, licensed NOASSERTION, written in C++.

Evidence and recordings: https://argusic.com/subject/novelrt

## Pinned environment

- Project commit: `7b23d9d5f66d3d19003504d89d576169893dc44f`
- Test commit: `7b23d9d5f66d3d19003504d89d576169893dc44f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 18.1 to 21.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 21 | 21.1 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1e9daf53-1341-417e-8ced-63ed42b42597) |
| 2 | pass | 100 | 18 | 18.1 | 9 | 9 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/eccdb76f-1074-4f44-9a30-49ad5a3f87ed) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Missing X11 development headers (libx11-dev, x11proto-dev, libxcb-*-dev, etc.)`
- 1 min: `Missing wayland-scanner binary`
- 3 min: `Missing Vulkan development headers (libvulkan-dev only provided v1.3.275, code requires v1.4+ for VK_KHR_MAINTENANCE_7)`
- 1 min: `CMake 3.28 too old for cmake_policy(VERSION 3.29..3.31) in NovelRTBuildSystem.cmake`
- 6 min: `GCC compilation errors: -Wabi warns about nothing, unused variables, extra semicolons, -Wconversion errors`
- `Samples abort at runtime due to missing Vulkan GPU driver`

Attempt 2:

- 1 min: `Missing wayland-scanner for glfw3 Wayland support`
- 3 min: `Missing X11 development headers`
- 1 min: `Missing X11/extensions/Xrender.h`
- 1 min: `Missing X11/extensions/Xfixes.h`
- 3 min: `Missing VK_KHR_MAINTENANCE_7_EXTENSION_NAME (Vulkan headers 1.3.275 too old)`
- 1 min: `Missing vk_video headers after Vulkan header upgrade`
- 1 min: `Missing GL/gl.h`
- 1 min: `cmake_policy VERSION 3.29..3.31 too new for CMake 3.28.3`
- 1 min: `Missing libvulkan-dev (only libvulkan1 runtime present)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
