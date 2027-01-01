# paperbat

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/TargetZero1/paperbat, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/paperbat

## Pinned environment

- Project commit: `cf70a77e05f71fd6a8aaa61c01ea67e76f35a37e`
- Test commit: `cf70a77e05f71fd6a8aaa61c01ea67e76f35a37e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.6 to 8.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 8.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/afa1f8c0-c866-411b-a5b3-1fe4eaa917d0) |
| 2 | pass | 100 | 6 | 4.6 | 2 | 2 | standard | reviewed on 2026-12-29 | [run](https://argusic.com/run/3b44f85c-4077-4e34-b358-cbf4be800930) |

## What was observed on a clean machine

Attempt 1:

- `offline_ocr_makes_image_only_pdf_searchable test failed , requires Tesseract or Windows OCR`

Attempt 2:

- `offline_ocr_makes_image_only_pdf_searchable test fails , needs Tesseract or Windows OCR engine not available in container`
- `skips_existing_text_page_when_force_is_false test fails , same OCR dependency`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
