> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

## Run it locally

```
pip install -r requirements.txt
export AWS_DEFAULT_REGION=us-west-2 OCI_DB_CLUSTER_ARN=... OCI_DB_SECRET_ARN=...   # from the everytown-oci-db stack
python3 -m db migrate && python3 -m db seed
python3 app.py                                   # JSON API on :8000
cd frontend && npm ci && npm run dev             # Astro on :4321, proxies /api to :8000
```

## Checks before a release

| Check | Command |
|---|---|
| Engine unchanged | `python3 verify_benchmark.py` (three PASS) |
| Unit tests | `python3 -m unittest discover -s tests` |
| Types and build | `cd frontend && npx astro check && npm run build` |
| End-to-end (both targets) | `cd qa && APP_URL=<url> npx e2e run --exclude-tag live --exclude-tag demo --action-timeout 8000` |
| AI quality after prompt or pipeline changes | `python3 -m evals.run --suite reports` |
| Demo path (makes one report) | `cd qa && APP_URL=<url> npm run test:demo` |

The e2e agent needs AWS keys in the environment; on an EC2 instance role run `eval "$(aws configure export-credentials --format env)"` first.

## Deploy and tear down

`MONTHLY_BUDGET_USD=0 scripts/deploy.sh` (about 2 minutes; also migrates and re-seeds), `scripts/teardown.sh` after judging. Re-seeding gives seed organizations new ids; the Riverbend sample report (`5c818adc-...`) used by the demo and tests is not a seed row.

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| "We could not finish your recommendations" | One AI step failed (often a one-off model miss); press Try again, which reruns only the AI steps. The trace shows which step. |
| 429 on a new report | The hourly report cap (`OCI_MAX_REPORTS_PER_HOUR`); wait or open an existing report. |
| Staff pages load slowly or throttle | Lambda reserved concurrency (10); a report job and page requests share it. |
| e2e agent: "AWS SigV4 authentication requires AWS credentials" | Export the instance role's keys (see above). |
| The machine slows to a crawl during parallel work | Memory, not CPU (7.8 GB, no swap): limit parallel browsers; check `free -m`. |
| Coach question box closed on the demo report | Its 15 questions were used by testers; delete that report's `coach_messages` rows ("New chat" hides turns but never resets the count). |
