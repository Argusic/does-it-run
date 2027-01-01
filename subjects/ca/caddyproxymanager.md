# CaddyProxyManager

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Pacerino/CaddyProxyManager, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/caddyproxymanager

## Pinned environment

- Project commit: `52cf246adeece9145512816cfb83ed4a101f00dc`
- Test commit: `52cf246adeece9145512816cfb83ed4a101f00dc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6.5 to 12.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 6.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/05414b07-cac1-4717-a638-70535be860c3) |
| 2 | pass | 100 | 12 | 12.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b62ca3d1-153f-442c-9b8b-d459eace317b) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `no Go toolchain and go.mod requires go 1.25.0`
- 2 min: `npm install skipped @tailwindcss/oxide native binding; vite build failed with 'Cannot find native binding'`
- 1 min: `go build failed: embed pattern all:assets/** matched nothing until frontend was built`
- 2 min: `caddy binary missing so GET /api/caddy/modules returned 500`
- 1 min: `restart attempt failed with bind: address already in use`

Attempt 2:

- 3 min: `go: not found (go.mod requires Go 1.25; no Go installed)`
- 6 min: `Frontend build failed: @tailwindcss/oxide 'Cannot find native binding' (npm optional-dependency bug on Node 18.19.1; package requires Node>=20)`
- 2 min: `First npm test reported 15 failed files from a stale node_modules backup dir left inside frontend/`
- 4 min: `API mode proxy failed: CPM_CADDY_LISTEN=:8080 made Caddy auto-enable HTTPS (400 Client sent an HTTP request to an HTTPS server); http://:8080 gave 'listen http:: unknown network http:'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
