> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

| Path | What it is |
|---|---|
| `app.py` | Flask JSON API: sign-in (mocked roles), validation, scoring at submit, progress comparison, job dispatch, report status, PDF, retry, staff analytics routes. |
| `lambda_handler.py` | Lambda entry point: web requests go to Flask through `apig-wsgi`; `{"oci_sid"}` events run the AI pipeline. |
| `pipeline.py` | The AI steps: research, Knowledge Base retrieval, report writing with a JSON tool schema, validation, reading level and rewrite. |
| `engine/`, `utils/`, `verify_benchmark.py`, `benchmark/` | Everytown's reference scoring engine (unchanged), the data loader, and the answer keys that prove the engine is unchanged. |
| `data/` | `questions.json` (143 statements, stage and domain weights), `domain_info.json` (area descriptions, stage definitions), `samples.json` (three synthetic sample organizations). |
| `features/` | Flask Blueprints, auto-registered: coach, read-aloud, drafts, organization details, roadmap, staff BI, peers, peer requests, training briefs, feedback and review, opt-ins, funnel. Each may ship a `.sql` migration and a `seed()` hook. |
| `db.py`, `schema.sql` | Aurora Data API layer, analytics queries, `python3 -m db migrate` and `python3 -m db seed`. |
| `report.py` | The PDF report (fpdf2, Unicode fonts, bookmarks, language tag). |
| `observability.py` | OpenTelemetry tracing to X-Ray and Phoenix, trace links, online quality checks as CloudWatch metrics. |
| `frontend/` | Astro 5 site: pages, TypeScript modules in `src/lib/`, one stylesheet, fonts, Spanish and glossary content. |
| `resources/` | `catalog.json` (the 19 resources the model may link) and `library/*.md` (9 CVI field guides for the Knowledge Base). |
| `infra/` | CloudFormation: app stack, database stack, optional Phoenix stack. |
| `scripts/` | Build, deploy, teardown, pitch PDF build, content generation. |
| `tests/` | Python unit tests. |
| `evals/` | AI quality evals: datasets, code checks, calibrated judges, runner, results. |
| `qa/` | End-to-end tests and bug-bash charters (e2e.com, Playwright underneath). |
| `docs/` | Vision and tech briefs, pitch deck and demo script, screenshots, next steps, QuickSight assessment, this guide. |
| `serve.py`, `Dockerfile`, `.github/workflows/package.yml` | The container image (API plus site on one port), published to GitHub Packages on every release tag. |
| `AGENTS.md`, `CLAUDE.md`, `PRODUCT.md` | Working rules for people and AI assistants; product context for design work. |
