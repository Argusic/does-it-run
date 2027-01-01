# ecommerce-template

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MarcosCamara01/ecommerce-template, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/ecommerce-template

## Pinned environment

- Project commit: `3971973750d293747969e57759252b8f1b298b0c`
- Test commit: `3971973750d293747969e57759252b8f1b298b0c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 12.8 to 13.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.25 | 13.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a5775c28-d9ea-4a25-9c28-fc7640550c5f) |
| 2 | pass with mocks | 92 | 12 | 12.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/1902eb20-d9fa-4569-8b30-c3d448562672) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `create-validation.test.mjs fails: tsx --eval wraps .ts exports under .default key`

Attempt 2:

- 2 min: `Production build failed because STRIPE_EMULATOR_URL set in .env.local is rejected in NODE_ENV=production`
- 3 min: `Stripe webhook handler test failed: StripeSignatureVerificationError instanceof check returned false under tsx/ESM because the Stripe module loaded in separate contexts`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
