# December 1, 2026 price observation

Collected at 2026-12-01 20:58 UTC using the repository monthly collector on main 4fafd79. GitHub returned zero runs for `.github/workflows/monthly-prices.yml`. This is a local fallback collection, not a GitHub Actions run; the lock run_url points to the preserved evidence directory. The promotion tool uses legacy Actions wording in its provenance.

## Review

Azure: reviewed USD eastus, Linux compute SKU, on-demand/Spot/Low Priority/reservation/savings-plan terms; storage first tier GB-month and MGN paid egress tier starting at 100 GB. Checked raw source units before normalization. Provider effective dates are preserved, including historical dates for unchanged prices; retrieval is December 1.

AWS: us-east-1 Linux shared tenancy, no installed software, Used capacity, RunInstances; Hrs and Quantity dimensions combined by offer with 8,760 hours per year. Full catalog publication: December 1, 2026 18:00:56 UTC. Selected raw rows and full response SHA-256 are in candidate.json; full downloaded catalog hash was verified. The 290 MB catalog is not committed.

OpenAI: reviewed Standard short-context per-million-token columns (input, output, cached input), not Batch or long context. GitHub: actions_linux Linux x64 2-core, $0.006/minute. Vercel: iad1 active CPU $0.128/CPU-hour and provisioned memory $0.0106/GB-hour. Full captured pages and their SHA-256 are preserved. Page bytes are archived as UTF-8 content in ASCII-escaped JSON envelopes (*.txt.json); decode the content field before hashing. Page effective dates indicate this observation, not a claimed provider announcement date.

## Results

78 matched rates. Only Azure T4 Spot changed: $0.164059 to $0.180418 per hour (+$0.016359, about 9.97%). Other 77 rates unchanged. Both effective-dated source rows remain preserved where the provider returned them.

Frozen portfolio: 1,376 matched rows, $32.652000 before and after, $0.000000 difference. 410 rows remain unpriced, not zero. This is a list-price counterfactual, not an invoice or paid savings. Portfolio usage SHA-256: 9bf1c41faccc34fc5163f2e9d581dd7f8480a379ff98c3908d67908ae17d9cce.

Original price books/locks, evaluation registrations and frozen usage files are byte-identical to main. No early snapshot was relabeled. New book: data/prices/monthly-2026-12-01. Comparison: results/stretch/price-comparison.json.

## Validation

13 targeted price/stretch/source tests pass. Full Python suite: 98 pass, 5 database tests skipped (no database URL), 1 failure from existing RESULTS.md renderer drift, reproduced in a clean baseline worktree. Coverage is recorded in the test log. Ruff on packages/scripts/tests and mypy on 63 files pass. Whole-repository Ruff reports six existing notebook import errors. Two stretch builds are byte-identical and the generated-claims check passes.

Next static build succeeds on retry. First build reports a Next.js security advisory; dependencies are unchanged. Browser execution is blocked because the installed Chromium launcher has no browser binary and the Playwright download returns HTTP 403. A December comparison browser assertion is included for CI; no browser pass is claimed. No complete release or live deployment is claimed.
