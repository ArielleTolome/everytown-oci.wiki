> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

## Unit tests (`tests/`, 150)

`python3 -m unittest discover -s tests`: grounding and Start here selection, reading level and rewrite checks, guardrail handling, coach validation, crisis handling and limits, drafts merge rules, intake validation (required fields, social links, states), re-assessment comparison, BI filters and analyses, roadmap rules, feedback and opt-in permissions, the PDF, observability. Tests that need Aurora skip without `OCI_DB_CLUSTER_ARN`.

## AI evals (`evals/`)

Real AI steps on synthetic datasets, scored by deterministic code checks and calibrated Claude Haiku judges.

| | |
|---|---|
| Suites | reports (16: samples in English and Spanish, seeded organizations, edge cases including a prompt injection in a website profile), coach (21: how-to, change my score, crisis, off-topic, injection), staff_ask (15, including SQL and delete requests that must be refused) |
| Gate checks (a failure fails the run) | grounded, focus matches code, catalog links only, no em dash, crisis answer without the model, score-change refusal, unsafe staff questions rejected |
| Other code checks | 30 / 60 / 90 horizons, plan size, reading grade, language, stages consistent with the facts, no invented numbers, raw drop rate |
| Judges | personalization, actionability, plain language and tone, faithfulness, coach helpfulness, each calibrated on 20 good and deliberately bad cases |
| Latest full reports run (v1.7) | actionability 0.88, personalization 0.87, plain language 0.73, faithfulness 0.72, plan size 100%; one run of the "almost no growth priorities" edge case returned no grounded action (gate failed once), and a rerun passed 3 of 3 |

`python3 -m evals.run --suite reports` (about $3), `--limit 4` for a quick check, `--compare <model>` for an A/B. Results land in `evals/results/`, CloudWatch and Phoenix. The evals caught three real bugs before any grantee did (v1.1): the guardrail blocked a normal Spanish report, "change my score" returned an error, and tracing was silently off after a deploy.

## End-to-end tests (`qa/`, e2e.com)

- Every test runs on two targets: `web` (1280×720) and `phone` (390×664 with an iPhone Safari agent). 49 tests: sign-in setups, smoke tests, one regression per fixed GitHub issue, phone promises (`tests/mobile/phone-flow.e2e.ts`), v1.7 quality tab permissions, and the on-stage demo path (`npm run test:demo`, tag `demo`, desktop only).
- Regression tests use exact locators and no model, so they cost nothing; each failed on the build before its fix.
- **Bug bashes:** `e2e explore` agents (Claude on Bedrock) with charters per area and personas (a skeptic that cross-checks numbers, a fuzzer that tries bad input first). Every finding is a claim until reproduced; confirmed bugs become GitHub issues with a regression. Four bug bashes: v1.3 (19 findings, 9 bugs), v1.5.3 (15 findings, 9 bugs), v1.8 phone (18 findings, 8 bugs), v1.8.1 full process (38 findings, 7 bugs, plus 6 known bugs filed first).

## Accessibility and phone audits

axe-core 4.10.2 (WCAG 2.0, 2.1, 2.2 A and AA) on every page and staff tab at 320, 390 and 1280 px; a phone audit script measures screens of scrolling, first-screen answers, tap targets under 44 px, fields under 16 px and text under 14 px on three phone sizes.
