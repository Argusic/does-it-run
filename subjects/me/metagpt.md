# MetaGPT

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/FoundationAgents/MetaGPT, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/metagpt

## Pinned environment

- Project commit: `11cdf466d042aece04fc6cfd13b28e1a70341b1f`
- Test commit: `11cdf466d042aece04fc6cfd13b28e1a70341b1f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 16.6 to 16.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 16.6 | 9 | 9 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/992b26da-c690-4e5e-a0f0-a75348ea873f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Python 3.12 not supported by metagpt (requires <3.12); loosened constraint to >=3.9`
- 1 min: `click 8.2+ incompatible with typer 0.9.x (Secondary flag error)`
- 1 min: `Missing tree_sitter_languages required by grep_ast`
- 1 min: `Missing pytest, pytest-cov, pytest-timeout`
- 1 min: `Missing NLTK corpora (stopwords) breaking document test`
- 2 min: `lancedb 0.42.x API change: .select() needs list not None, .to_df() deprecated`
- `Missing llm api key in config causing ValidationError`
- 1 min: `numpy 1.26 incompatible with newer pyarrow (lancedb dep); pandas numpy ABI mismatch`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
