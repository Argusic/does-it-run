# ProxmoxVE

**Verdict: runs.** Argusic Score 76.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/community-scripts/ProxmoxVE, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/proxmoxve

## Pinned environment

- Project commit: `ac446889250b658f0dbe0a8a713962c69ec6d68a`
- Test commit: `ac446889250b658f0dbe0a8a713962c69ec6d68a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 10.4 to 17.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 18 | 17.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/30d1a8a3-af07-4c6d-9d13-85cb4219334e) |
| 2 | fail | 80 | 10 | 10.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c225befd-e9fe-4f28-a6a7-0e1947357511) |
| 3 | pass | 100 | 3 | 10.4 | 6 | 6 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/51003ba6-140a-49bb-a91c-58833dfc2a25) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `8 VM scripts (archlinux-vm, mikrotik-routeros, nextcloud-vm, openwrt-vm, opnsense-vm, owncloud-vm, pimox-haos-vm, umbrel-os-vm) had UTF-8 BOM bytes (EF BB BF) before the shebang line, causing bash -n to reject them as invalid`

Attempt 3:

- 1 min: `install/dotnetaspwebapi-install.sh:57 , Multiple redirections compete for stdout (sed ... >myfile <<'EOF' >/etc/nginx/...)`
- 1 min: `vm/*.sh (8 files: archlinux, mikrotik-routeros, nextcloud, openwrt, opnsense, owncloud, pimox-haos, umbrel-os) , UTF-8 BOM (ef bb bf) at line 1`
- 1 min: `tools/pve/execute.sh:65, update-lxcs.sh:89 , [@] used in [[ ]] array test instead of [*]`
- 1 min: `tools/pve/frigate-support.sh:44, usb-passthrough.sh:24 , Unquoted array expansion in for loop`
- 1 min: `tools/copy-data/*.sh (9 files) , Unquoted ${!CTID_MENU[@]} expansion`
- 1 min: `misc/build.func:6617 , Variable expansion confused with array by shellcheck`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
