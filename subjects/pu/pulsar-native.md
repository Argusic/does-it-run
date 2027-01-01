# Pulsar-Native

**Verdict: could not verify.** Argusic Score 34.2 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Far-Beyond-Pulsar/Pulsar-Native, licensed MPL-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/pulsar-native

## Pinned environment

- Project commit: `3186dc0f1359cd756db41ff2d0935dc4aa286844`
- Test commit: `3186dc0f1359cd756db41ff2d0935dc4aa286844`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 2; wall time 62.3 to 62.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 62.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e06577ff-1438-4976-ac0d-c3ece643bd94) |
| 2 | fail | 48.33 | 62 | 62.5 | 12 | 11 | standard | not yet reviewed | [run](https://argusic.com/run/d0ff744c-7d21-4af8-8998-23a2000e53cd) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Git submodule shader_editor requires authentication (private repo)`
- 10 min: `Pinned git revisions no longer exist (force-pushed repos: SceneDB, Pulsar-Reflection, ToolbeltRS, Pulsar-Profiling)`
- 5 min: `SceneDB renamed crate pulsar_scenedb -> scenedb_api`
- 8 min: `Missing workspace dependencies (graphy-blueprint, pulsar_script_math, pulsar_plugins, pulsar_traits, editor_task_queue, pulsar_language, pulsar_script_codegen)`
- 5 min: `Missing helio-* crates moved out of Helio submodule (helio_component, helio-asset-compat, helio-default-graphs, helio-voxel-data, helio-pass-*) pip`
- 3 min: `Plugins excluded from workspace but use { workspace = true } deps`
- 1 min: `plugin_editor_api missing editor and shared-dylibs features`
- 3 min: `Missing system -dev packages (libfontconfig-dev, libx11-dev) - no root access`
- 1 min: `xattr crate v0.2.3 uses ENOATTR not in libc crate (compat issue)`
- 5 min: `pulsar_boundary crate required by profiling_api and SceneDB but no real implementation exists`
- 2 min: `pbgc vendored crate references broken git rev for pulsar_std and graphy`
- 5 min: `Workspace/patch conflicts from vendored crates with their own [workspace] sections (graphy, graphy-gpui, scenedb)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
