# excalidraw-rs

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Venom-a/excalidraw-rs, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/excalidraw-rs

## Pinned environment

- Project commit: `00a4aa46693f709842a367cb7060f3c3a5f8d539`
- Test commit: `00a4aa46693f709842a367cb7060f3c3a5f8d539`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 19.8 to 25.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 28 | 25.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b05f1f1d-7c53-45a9-9791-145ad3bacf2f) |
| 2 | pass | 100 | 10 | 19.8 | 4 | 4 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/1a80179d-6049-4742-bd3a-7d75e9597e6b) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Unit test ai::tests::keys_are_kept_apart_and_only_sent_safely failed: secret::lock() returned None on Linux because without_keychain() was only available on macOS and the secret-service (D-Bus keyring) is not running in the container`
- 5 min: `Unit tests text::tests::missing_characters_come_from_system_fonts and spaces_are_never_boxes failed: No CJK font found for 漢字 glyphs, only DejaVu fonts are available`
- 5 min: `UI tests every_language_has_all_pages, hints_show_keys_in_boxes, other_scripts_are_drawn, preferences_are_kept, the_home_page_fits_in_every_language failed: No Devanagari font for Hindi glyphs like ए, फा, न, हि`
- `UI test a_description_becomes_a_diagram failed: required without_keychain() on Linux (same root cause as secret issue)`

Attempt 2:

- 1 min: `Rust toolchain not installed (rustc: not found)`
- 3 min: `Secret service (D-Bus keyring) not available on Linux, causing 'set_key()' to fail because 'secret::lock()' returns None`
- 2 min: `Missing CJK fonts: '漢字 has no outlines' in text::tests::missing_characters_come_from_system_fonts`
- 1 min: `Missing Devanagari fonts: 'No glyph for ए (U+090F)' in multiple UI tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
