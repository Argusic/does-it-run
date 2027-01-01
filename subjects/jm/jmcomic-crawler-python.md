# JMComic-Crawler-Python

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hect0x7/JMComic-Crawler-Python, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/jmcomic-crawler-python

## Pinned environment

- Project commit: `2838d116de31d6253f4a05d19a5f82fec5f9c83f`
- Test commit: `2838d116de31d6253f4a05d19a5f82fec5f9c83f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 7.1 to 9.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 9.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/87b6b167-5ad1-424f-8e72-8cdf697db21f) |
| 2 | fail | 20 | n/a | 8.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f06e2282-8ff2-4fc2-b674-2419fc47f7a7) |
| 3 | pass | 100 | 1.5 | 7.1 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/7e254429-88c4-4f48-9094-8d6186bb6ade) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing option_test.yml (no option_test.yml in assets/option/, only option_test_api.yml and option_test_html.yml existed)`
- `test_sync_progress_is_rendered_before_download_finishes: assertIn('本子-JM123456', '') , rendered output empty at time of assertion, a timing race in rich console rendering`
- `test_plugin_uses_real_scheduler_without_stdout_or_image_io: assertIn('album.before', rendered) , 'album.before' not found in rendered rich output (only image.after/photo.after/album.after present), a rendering-order timing issue`

Attempt 3:

- 0.5 min: `Externally-managed Python environment blocked system-wide pip install`
- 0.5 min: `Test option file option_test.yml does not exist in repo`
- 0.5 min: `Missing optional plugin deps (psutil, etc.)`
- 5 min: `test_album_pagination fails: HTML domains behind Cloudflare, challenge page returned`
- 2 min: `test_sync_progress_is_rendered_before_download_finishes fails: Rich rendering timing in non-TTY`
- 2 min: `test_plugin_uses_real_scheduler_without_stdout_or_image_io fails: 'album.before' not found in rendered Rich output`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
