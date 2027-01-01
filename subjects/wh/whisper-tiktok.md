# Whisper-TikTok

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MatteoFasulo/Whisper-TikTok, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/whisper-tiktok

## Pinned environment

- Project commit: `5a0cdeef5262238bd90430ddd4a30eaaec73d4d3`
- Test commit: `5a0cdeef5262238bd90430ddd4a30eaaec73d4d3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 7 to 11.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5.9 | 7 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/58ebf6f3-2c64-4be5-bdf9-5b5b503f2231) |
| 2 | pass with mocks | 92 | 2 | 11.5 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e101459e-2ca2-446e-8663-b62361850701) |

## What was observed on a clean machine

Attempt 1:

- 0.3 min: `subprocess.Popen in command_executor.py passed command string without shell=True, treating entire string as executable name`
- 0.5 min: `yt-dlp -o '%(id)s.%(ext)s' format string unquoted in video_downloader.py; shell interpreted %(id)s as subshell syntax`
- 0.7 min: `Edge TTS streaming API returned 403 (WSS handshake rejected) from container, blocking TTS synthesis step`

Attempt 2:

- 3 min: `CommandExecutor passes raw string to subprocess.Popen without splitting`
- 2 min: `edge-tts external API returned 403 (Microsoft cloud auth)`
- 2 min: `yt-dlp YouTube download requires bot auth`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
