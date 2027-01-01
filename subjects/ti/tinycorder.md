# Tinycorder

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/25Dark25/Tinycorder, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/tinycorder

## Pinned environment

- Project commit: `9f0f20a3ca31c6caf109b72c33cb467527b6d9c2`
- Test commit: `9f0f20a3ca31c6caf109b72c33cb467527b6d9c2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.3 to 20.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 20 | 20.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cd9f9084-e708-4e0a-a7ad-7202c6d9200f) |
| 2 | pass | 100 | 12 | 13.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/f39e9697-4d62-471e-a104-aed13692e1b9) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Rust compiler not found in container`
- 3 min: `Missing GStreamer development libraries (glib, gstreamer, gst-plugins-base dev)`
- 3 min: `Missing GStreamer runtime libraries at execution time`
- 3 min: `Segfault on startup due to PipeWire library needing config`
- 2 min: `GStreamer plugin scanner could not find plugins - no element videotestsrc, no element h264parse`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
