# demolab

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/google-gemini/demolab, licensed Apache-2.0, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/demolab

## Pinned environment

- Project commit: `482f4ef68d6faf4daca4443aca7a63d073f8f21d`
- Test commit: `482f4ef68d6faf4daca4443aca7a63d073f8f21d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 1.9 to 9.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 28 | 9.1 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/11aead1c-5d95-4237-a0a4-9ffd13f6de21) |
| 2 | pass with mocks | 92 | 3 | 1.9 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9d7776fc-3f15-4cee-95ef-247af9b22b57) |
| 3 | pass with mocks | 92 | 3 | 2.8 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/491c7879-3d5c-4f21-b8ba-d7ce7e79f954) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `System Node.js v18 is too old for packages requiring >=20/22`
- 2 min: `skills CLI and ctx7 CLI crashed on Node 18 due to missing styleText and RegExp flag features`

Attempt 2:

- 1 min: `sharp 0.35.6 requires Node >=20.9.0 but container has Node 18.19.1. npm install printed EBADENGINE warnings for @google/genai (>=22), playwright (>=20), and sharp (>=20.9.0)`
- 1 min: `playwright 1.65.2 requires Node >=20. Runtime check fails on Node 18`
- `generate subcommand requires GEMINI_API_KEY or GOOGLE_API_KEY`

Attempt 3:

- 1 min: `Node 18 lacks sharp import support (import with { type: json })`
- 1 min: `sharp native linux-x64 binary not included in npm install`
- `GEMINI_API_KEY missing for image generation subcommand`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
