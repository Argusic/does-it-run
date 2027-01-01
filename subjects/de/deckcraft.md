# deckcraft

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/storytold/deckcraft, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/deckcraft

## Pinned environment

- Project commit: `1dc69720db64323370dda061226becb09ad79fd4`
- Test commit: `1dc69720db64323370dda061226becb09ad79fd4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 12.2 to 56.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 56.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1d7ac880-b238-4f8d-b7ec-8538370f56bb) |
| 2 | fail | 20 | n/a | 12.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d7de7b4c-6683-4e34-9387-ae19996ff5c1) |
| 3 | pass | 100 | 8 | 26.2 | 3 | 3 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/10249063-47b4-4b25-8335-abb9c06537ea) |

## What was observed on a clean machine

Attempt 3:

- `craft-fonts not available: CRAFT_FONTS_DIR=/work/repo/../craft-fonts/fonts/manifest.txt not found. Build emits a warning and uses system fonts instead.`
- `Desktop app (deckcraft) fails to build: pkg-config cannot find alsa (libasound2-dev). Also likely needs libx11-dev, libxkbcommon-dev, libwayland-dev.`
- `deckcraft-render test east_asian_vertical_text_stands_ideographs_upright fails: no CJK fonts on system (only DejaVu). The character 一 renders 39x70 instead of upright wide stroke.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
