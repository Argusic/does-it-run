# windows-pdf-editor

**Verdict: runs with mocks.** Argusic Score 71 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/quartzdev666/windows-pdf-editor, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/windows-pdf-editor

## Pinned environment

- Project commit: `b366d75c80f8bd9001187cfbbe19e5d7b2be2988`
- Test commit: `b366d75c80f8bd9001187cfbbe19e5d7b2be2988`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 8.8 to 10.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 9 | 8.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/eed26b21-29cc-4da7-8a5b-f080d68e388f) |
| 2 | pass with mocks | 92 | 10 | 10.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/3c5aa49d-0e6f-45b4-9437-2bf235e74120) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Package directory/module/class named 'windows-pdf-editor' with hyphens , syntactically invalid Python`
- 1 min: `msgfmt (gettext) not found , build_i18n command failed during pip install`
- 2 min: `PyGObject (gi) and system GTK libraries not installed , requires root or dev packages (libcairo-dev, libgirepository-dev, etc.)`
- 1 min: `Externally-managed Python environment prevented pip install system-wide`

Attempt 2:

- 2 min: `Package directory named 'windows-pdf-editor' (hyphens) breaks Python import syntax - 'import windows-pdf-editor.core' is a SyntaxError`
- `setup.py entry_point 'windows-pdf-editor.windows-pdf-editor:main' invalid due to hyphens in dotted name`
- 1 min: `'msgfmt' build tool missing for i18n (no root to install gettext dev packages)`
- 5 min: `pygobject and pycairo cannot be built from source - missing python3-dev, libcairo2-dev, pkg-config files (no root)`
- `tests/test.py has class names with hyphens (e.g. 'class windows-pdf-editorManager:') that prevent Python parsing; this test also requires dogtail and a real GTK environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
