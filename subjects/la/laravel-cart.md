# laravel-cart

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/binafy/laravel-cart, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/subject/laravel-cart

## Pinned environment

- Project commit: `c6b2acec2277817a1cc80097daeca718d1a1c9a0`
- Test commit: `c6b2acec2277817a1cc80097daeca718d1a1c9a0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.5 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.8 | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/be2292c3-eb92-4259-af4f-87dfea524086) |
| 2 | pass | 100 | 1.2 | 1.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/86d18233-d68b-4009-8fb2-d5f30661abeb) |

## What was observed on a clean machine

Attempt 2:

- 1.2 min: `PHP and Composer not present in the container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
