# spider_collection

**Verdict: not yet verified.** Argusic Score 50 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/srx-2000/spider_collection, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/spider-collection

## Pinned environment

- Project commit: `d8e3e979b13cbaef81042b5f7767586c216dd315`
- Test commit: `d8e3e979b13cbaef81042b5f7767586c216dd315`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 1; wall time 3.4 to 3.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 4 | 3.4 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/42ce0496-fc2e-4072-9a06-c7687353341a) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `anjuke_room_rent_info/Proxy_pool.py used os.getcwd()+\\config.yaml instead of dirname(__file__), causing FileNotFoundError on import`
- 1 min: `bilibiliSP/spiders/ThreadPool.py had module-level test code that executed on every import, printing 50 lines of debug output`
- 0.5 min: `weibo_user_info/spider.py had SyntaxWarning for invalid escape sequence \d in re.compile`
- `zhihuEncrypt/zhihu_encrypt_js.py references hardcoded Windows node_modules path (C:\Users\TRS\Desktop\spider\node_modules) and won't work on Linux`
- `zhihu_user_info_spider uses package-relative imports (from data_analysis.util.Util import Util) that fail when not in the Python path; zhihuAnswerSpider has similar relative-import issues`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
