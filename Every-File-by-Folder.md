One section per folder, from each folder's own `README.md`: every file and what it does, and how to change it safely. The `evals/` and `qa/` folders have their own pages: [Evals](Evals) and [End to End Tests](End-to-End-Tests).

## `data/`

Source: [`data/README.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/data/README.md)

The fixed OCI content: the 143 statements and how they are weighted, area descriptions, and the three synthetic sample organizations. Read at startup by `app.py` (and `utils/data_loader.py`).

### Files

| File | What it does |
|---|---|
| `questions.json` | `domains` (8 areas, each `id`, `name`, `weight`, `questions`; each statement has `id`, `text`, `stage`, `trigger_on`, `next_steps`), `stage_names`, `stage_weights`. Input to the scoring engine. |
| `domain_info.json` | `stage_descriptions` (one per stage, Seeding to Transformational) and `domains` keyed by area id, each with `about` and `connects` text. Also read by `scripts/gen_content.py`. |
| `samples.json` | Sample organizations `A`, `B`, `C`: `file` (answer key in `../benchmark/`), `name`, `summary`, `profile`, `org_meta`, `respondent`. |

### Changing it safely

- Never edit statement texts, stage names or weights: they come from Everytown's questionnaires and the benchmark depends on them. Run `python3 verify_benchmark.py` after any change here.
- `frontend/public/content/questions_es.json` is a reviewed Spanish copy of the statements; keep ids in step.

## `engine/`

Source: [`engine/README.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/engine/README.md)

The reference OCI scoring engine, kept unchanged from Everytown. It turns Yes/No answers into gaps, priority scores and a stage per area. No AI is involved. See [Scoring](https://github.com/ArielleTolome/everytown-oci/blob/main/README.md#scoring).

### Files

| File | What it does |
|---|---|
| `__init__.py` | Empty package marker. |
| `scoring.py` | `calculate_recommendations(answers, domains, stage_weights, stage_names)`: input is `{question_id: "yes"/"no"}` plus the data from `utils/data_loader.py`; output is a list of `ScoredRecommendation` (gaps with score and High/Medium/Low band) and a list of `DomainSummary` (gap count, `score_pct`, `estimated_stage`) per area. |
| `recommendations.py` | `format_for_display(all_recs, domain_summaries)`: shapes the results into overall stats plus per-domain dicts. Not called by the app today. |

### Changing it safely

- Do not edit this folder. Its output must match the answer keys in `../benchmark/`.
- Run `python3 verify_benchmark.py` from the repo root: expect three PASS lines.

## `resources/`

Source: [`resources/README.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/resources/README.md)

Vetted CVI content the AI report steps may use. `pipeline.py` reads both parts at import time, and `scripts/build.sh` copies the folder into the Lambda package.

### Files

| File | What it does |
|---|---|
| `catalog.json` | List of 19 vetted resources, each with `id`, `title`, `url`, `publisher`, `domains` (OCI area codes such as `PL`, `ML`) and `use_for`. These are the only links the model may recommend: the prompt passes `id`, `title`, `domains` and `use_for`, the model answers with a `resource_id`, and the URL comes from this file. |
| `library/*.md` | One field guide per OCI area (`community-engagement`, `financial-management`, `fundraising`, `governance`, `human-resources`, `mle`, `planning`, `technology`) plus `cvi-principles.md`. Plain Markdown with sources cited inline. |

### How it connects

- `pipeline.py` sends the whole library in every report prompt (about 6.5k tokens, cached by Bedrock).
- `scripts/deploy.sh` syncs `library/*.md` to the stack's docs bucket and runs a Bedrock Knowledge Base ingestion job. When `OCI_KB_ID` is set, `pipeline.gather_library` adds retrieved passages for the organization's top priorities, including any `EXTRA_DOCS` uploaded at deploy.

### Changing it safely

- Add a link only by adding a catalog entry with a stable `id`; never put raw URLs in the library for the model to copy.
- After editing the library, redeploy (or rerun the ingestion step) so the Knowledge Base matches the files.

## `frontend/`

Source: [`frontend/README.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/frontend/README.md)

The Astro 5 static site (TypeScript, no UI framework) that organization leaders and CSF staff use. Every page is static HTML plus a client script that calls the Flask JSON API under `/api/*` on the same domain (CloudFront routes it in production). See the root [Layout](https://github.com/ArielleTolome/everytown-oci/blob/main/README.md#layout).

### Files

| File | What it does |
|---|---|
| `astro.config.mjs` | `output: "static"`, `trailingSlash: "always"`, directory build format. Adds a dev-only middleware that proxies `/api/*` to `OCI_API` (default `http://127.0.0.1:8000`), because Vite's `server.proxy` loses to Astro's trailing-slash 404. |
| `package.json`, `package-lock.json` | Scripts `dev` (`astro dev`), `build` (`astro build`, output in `dist/`), `preview`, `check` (`astro check`). Only runtime dependency: `astro`. |
| `tsconfig.json` | Extends `astro/tsconfigs/strict`. |
| `.gitignore` | Ignores `node_modules/`, `dist/`, `.astro/`. |
| `src/pages/index.astro` | `/`: organization leader start page. Respondent role, organization name, website, social links and areas to assess; saves `/api/org-meta`, sample organizations via `/api/demo`. Uses `api`, `dom`, `draft`, `icons`. |
| `src/pages/questionnaire.astro` | `/questionnaire/`: first an answer-style chooser (one sample statement in all three styles, kept as `draft.view`, "Change how I answer" to switch), then the statements for the chosen areas, as a checklist, Yes / No for each or one at a time (`quick`), with Spanish text and glossary help from `public/content/`. Submits `POST /api/assessments`. `?area=` answers one shared area, `?demo=1` preloads `sample_answers.json`. Uses `api`, `dom`, `draft`, `icons`, `quick`. |
| `src/pages/results.astro` | `/results/?id=`: the report for the organization (and staff, who get extra views). Polls `/api/assessments/<id>/status`, offers `/retry`. Uses `results`, `coach`, `listen`, `roadmap`, `toc`, `report-ui`. |
| `src/pages/plan.astro` | `/plan/?id=`: the 12-week roadmap page, rendered by `roadmap.mountPlan`. |
| `src/pages/resume.astro` | `/resume/`: paste a resume link or code (`?d=` token) to continue a saved draft, via `draft`. |
| `src/pages/staff.astro` | `/staff/`: CSF staff network dashboard (non-staff are turned away). Filters and tabs from `/api/staff/bi`, `/api/staff/roadmaps`, network PDF `/api/staff/network-report.pdf`; the "Quality and follow-through" tab (`/staff/#quality`) from `/api/staff/quality`, `/api/staff/optins`, `/api/staff/funnel`. Uses `staff-bi`, `staff-ask`, `staff-brief`, `staff-quality`. |
| `src/pages/login.astro` | `/login/`: mocked sign-in (`POST /api/login`), then goes to `?next=` or `/staff/` or `/` by role. |
| `src/pages/404.astro` | Not-found page. |
| `src/layouts/Base.astro` | Shared page shell: imports `global.css`, header (reads `/api/me`, sign-out via `/api/logout`), `title` / `width` / `public` props. |
| `src/components/Icon.astro` | Renders one inline icon from `lib/icons.ts` at build time. |
| `src/lib/*.ts` | Client modules (API client, DOM helpers, report, roadmap, staff dashboard). Per-file table in [src/lib/README.md](https://github.com/ArielleTolome/everytown-oci/blob/main/frontend/src/lib/README.md). |
| `src/styles/global.css` | All styles in one file. Later passes are in sections marked `/* == v1.5 intake == */`, `/* == v1.5 staff == */`, `/* == v1.5 results == */` and the matching `v1.7` sections. |
| `public/content/glossary.json`, `public/content/questions_es.json` | Plain-language glossary and Spanish statement text, generated by `scripts/gen_content.py` then hand-fixed (see root Layout). |
| `public/content/ladders.json` | Groups of laddered statements asked as one multiple-choice question in the one-at-a-time view. |
| `public/content/sample_answers.json` | Synthetic sample B answers for the demo preload. Not real data. |
| `public/favicon.svg` | Site icon. |
| `public/fonts/*` | Atkinson Hyperlegible (4 styles), Noto Sans Math, Source Serif 4 variable, and their OFL licence files. Also used by the PDF report. |

### How it connects

- Dev: run the API on :8000, then `npm run dev` here. Set `OCI_API=http://127.0.0.1:<port>` to point at another API.
- All API calls go through `lib/api.ts` (`/api` prefix, same-origin cookies); a 401 sends the user to `/login/?next=`.
- `npm run build` writes `dist/`, which the deploy scripts publish to S3/CloudFront.

### Changing it safely

- Design rules live outside the repo in `/workshop/design-system/everytown-oci/MASTER.md` (plus page overrides). Put new CSS in the matching `v1.5` section of `global.css` and grep for an existing class name first.
- Escape every API string with `esc()` and URLs with `safeUrl()` (`lib/dom.ts`).
- Run `npm run check` for types.

## `features/`

Source: [`features/README.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/features/README.md)

Optional feature modules for the Flask API. Each `<name>.py` defines a Flask Blueprint named `bp`, which `app.py` registers at startup through `features.blueprints()`. A matching `<name>.sql` holds idempotent schema, applied by `python3 -m db migrate` after `schema.sql`.

### Files

| File | What it does |
|---|---|
| `__init__.py` | `blueprints()`: imports every module in this folder (sorted by name) and yields its `bp`. |
| `bi.py` | Staff BI from stored engine results: training needs, gaps by domain, common gaps, change over time. `GET /api/staff/bi`, `POST /api/staff/ask` ("Ask the data": one Claude call picks a pre-built analysis from fixed lists, code runs it, a second call words the answer), `GET /api/staff/network-report.pdf`. |
| `coach.py` | "Chat about your report": one fixed Claude call per question with the report and the 12-week roadmap, answer ids checked against the report's priorities and the resource catalog. `GET, POST /api/assessments/<sid>/ask`. `POST /api/assessments/<sid>/ask/new` starts a new chat (earlier turns hidden from the chat and the model, still counted toward the limit). |
| `coach.sql` | Table `coach_messages` (questions and answers per assessment). |
| `drafts.py` | Save and resume, and "send this area to a teammate" via random capability tokens. Answers only merge. `POST /api/drafts`, `GET /api/drafts/<token>`, `POST /api/drafts/<token>`, `POST /api/drafts/<token>/share`. |
| `drafts.sql` | Tables `drafts` and `draft_shares`. |
| `feedback.py` | "Does this feel right?" and the staff review queue: one helpful / not quite answer (with an optional comment) per report section, staff mark a report reviewed or flag it with an issue from a fixed list, and a network quality summary. `GET /api/assessments/<sid>/feedback` (owner or staff), `POST` (owner only: staff get 403 and use Mark reviewed / Flag, so they never overwrite an organization's answer), `POST /api/staff/reviews/<sid>`, `GET /api/staff/quality`. |
| `feedback.sql` | Tables `report_feedback` (one row per assessment and section) and `report_reviews` (one per assessment). |
| `funnel.py` | Staff-only drop-off: started, submitted and abandoned (3+ days unsaved, never submitted) server-side drafts, started vs finished per area, and the area where abandoned drafts stopped. `GET /api/staff/funnel`. |
| `milestones.py` | 12-week roadmap built in code from the report (no model call), with progress, points and badges. `GET /api/assessments/<sid>/roadmap`, `POST /api/assessments/<sid>/roadmap/tasks/<task_id>`, `GET /api/assessments/<sid>/roadmap/week/<n>.pdf`, `GET /api/staff/roadmaps`. `GET /api/staff/roadmaps` gives staff each organization's current week, points and level from the same `progress()`. |
| `milestones.sql` | Table `roadmap_tasks` (progress only; the roadmap itself is rebuilt each time). |
| `orgmeta.py` | Fixed lists for organization details (program model, staff size, budget, states or territories: up to 10), respondent role and public links, plus the `clean_*` validators `app.py` uses. `GET /api/org-meta`. |
| `orgmeta.sql` | Adds `program_models`, `staff_size`, `state` columns to `organizations`, then `states jsonb` (v1.9, backfilled from `state`, which is no longer read or written). |
| `optin.py` | "Sign me up": optional opt-in to CSF trainings and updates with a name and email; ticking neither withdraws it. `GET /api/assessments/<sid>/optin` (owner or staff), `POST` (owner only), `GET /api/staff/optins`. |
| `optin.sql` | Table `optins` (one row per assessment). |
| `peers.py` | Staff-only peer matching: similarity = 0.4 program model overlap + 0.3 size match + 0.3 shared priorities; percentile within the primary program model. `GET /api/staff/peers/<org_id>`. |
| `peers_request.py` | "Connect me with similar groups": stores the request for staff. `POST /api/assessments/<sid>/peer-request`. |
| `peers_request.sql` | Table `peer_requests` (one row per assessment). |
| `respondent.sql` | Adds `assessments.respondent_role`, `organizations.budget`, `draft_shares.role`. |
| `staff_ai.py` | Training brief for one network-wide growth priority: code counts, one Converse call writes the session, resources kept only from the catalog. `POST /api/staff/briefs`. |
| `tts.py` | Read-aloud with Amazon Polly: one report section as MP3, text built in code from the validated report. `GET /api/assessments/<sid>/audio/<section>`. |

### How it connects

- Modules import `app` helpers lazily inside functions (`app.py` also imports from `orgmeta` and `drafts`).
- Data goes through `db.py` (Aurora Data API). Model calls go through `pipeline.py`.
- Staff routes (`/api/staff/...`) are for CSF staff only; organizations never see other organizations' data.

### Changing it safely

- New feature: add `<name>.py` with a `bp` and, if needed, `<name>.sql` using `IF NOT EXISTS`. No registration code needed.
- `scripts/build.sh` copies this folder into the Lambda zip.
- Tests in `../tests/` cover coach validation and drafts merge rules.

## `infra/`

Source: [`infra/README.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/infra/README.md)

CloudFormation templates for the deployed app. Deploy them with the scripts in [`../scripts/`](Every-File-by-Folder#scripts), not by hand: the scripts look up network values, pass secrets and keep earlier parameter values. See the root [Layout](https://github.com/ArielleTolome/everytown-oci/blob/main/README.md#layout).

### Files

| File | What it does |
|---|---|
| `template.yaml` | App stack (`everytown-oci`, `STACK`). CloudFront in front of an S3 site bucket and `/api/*` to one Lambda (Function URL with `AWS_IAM`, signed by an origin access control), the docs bucket plus S3 Vectors index and Bedrock Knowledge Base with its data source, a Bedrock Guardrail and version, the Lambda role and log group, Bedrock invocation log group and role, CloudWatch dashboard, `GroundingAlarm` and `ErrorsAlarm`, and an optional `MonthlyBudget`. Key parameters: `ReservedConcurrency` (default 10, caps concurrent web and AI worker runs, so it bounds Bedrock spend; 5 throttled during v1.5 testing, and AWS keeps 100 of the account's concurrency unreserved, so a shared account may not allow more), `MonthlyBudgetUsd` (default 100, 0 skips the budget), `ModelId`, `FastModelId`, `DbClusterArn`/`DbSecretArn`/`DbName` (from the database stack), `SecretKey`, `PhoenixEndpoint`/`PhoenixApiKey` (empty sends traces to CloudWatch only). Outputs include `AppUrl`, `KnowledgeBaseId`, `DataSourceId`, `DashboardUrl`, `TracesUrl`. |
| `database.yaml` | Database stack (`everytown-oci-db`, `DB_STACK`). Aurora PostgreSQL Serverless v2 with the RDS Data API, so the app needs no VPC access: subnet group, security group, cluster, one instance. Parameters: `MinCapacity` (default 0.5 ACU, 0 turns on auto-pause after `SecondsUntilAutoPause`, default 3600), `MaxCapacity` (default 2), `EngineVersion`, `VpcId`, `SubnetIds`. Outputs `DbClusterArn`, `DbSecretArn`, `DbName`. |
| `observability.yaml` | Phoenix stack (`everytown-oci-obs`, `OBS_STACK`). Arize Phoenix on one EC2 instance with its data on a separate encrypted EBS volume, reachable only through CloudFront (HTTPS): security group, instance role and profile, data volume, instance, Elastic IP, distribution. Parameters: `InstanceType`, `PhoenixImage`, `DataVolumeSize`, `DataSnapshotId` (restore from an earlier snapshot), `PhoenixSecret`, `PhoenixAdminSecret`, `AdminInitialPassword`. Output `PhoenixUrl`. |

### How it connects

- `scripts/deploy.sh` deploys `database.yaml`, then `template.yaml` with the database outputs, then uploads the site, runs `python3 -m db migrate` and `seed`, and starts Knowledge Base ingestion.
- `scripts/deploy_observability.sh` deploys `observability.yaml`; `scripts/teardown.sh` deletes all three stacks (Aurora and the Phoenix volume keep a final snapshot).
- The app stack keeps its data in the separate database stack, so app redeploys never touch assessments.

### Changing it safely

- `infra/.secret` and `infra/.phoenix.env` (`infra/.phoenix*`) hold live secrets. They are git-ignored and must never be committed, copied into docs or printed.
- Keep data on its own stack and volume: replacing the app stack or the Phoenix instance must not delete assessments or traces.
- `AWS::Bedrock::GuardrailVersion` only publishes a new version when its `Description` changes.

## `scripts/`

Source: [`scripts/README.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/scripts/README.md)

Build, deploy and one-off content scripts. Run them from anywhere; each shell script `cd`s to the repo root. The shell scripts expect AWS credentials in the environment and default to `AWS_REGION` `us-west-2`. Templates are in [`../infra/`](Every-File-by-Folder#infra).

### Files

| File | What it does |
|---|---|
| `build.sh` | Builds the Lambda package `build/oci.zip` (python3.12, x86_64): downloads Linux wheels from `requirements.txt`, copies the Python app, `features/`, `engine/`, `utils/`, `data/`, `benchmark/`, `resources/`, `evals/checks.py` and the PDF fonts, and zips with fixed mtimes so identical builds give the same hash. Usage: `scripts/build.sh`. |
| `deploy.sh` | Deploys everything: database stack, Astro site build, Lambda package, app stack, CloudWatch Transaction Search and Bedrock invocation logging, S3 site upload (cache headers per file type), `python3 -m db migrate` and `seed`, then syncs `resources/library/*.md` (and `EXTRA_DOCS`) to the docs bucket and runs a Knowledge Base ingestion job. Last, when `gh` is signed in, records the deploy as a GitHub Deployment (environment = stack name, commit, live URL; push the commit first, a failure only warns). Optional env: `STACK`, `DB_STACK`, `AWS_REGION`, `DB_MIN_CAPACITY`, `EXTRA_DOCS`, `RESERVED_CONCURRENCY`, `MONTHLY_BUDGET_USD`; unset values keep the stack's previous setting. Reads `PHOENIX_URL` and `PHOENIX_API_KEY` from `infra/.phoenix.env` when it exists. Usage: `scripts/deploy.sh`. |
| `deploy_observability.sh` | Deploys the Phoenix stack (`infra/observability.yaml`). Generates secrets once into `infra/.phoenix.env` (mode 600, never printed), waits for Phoenix through CloudFront, then creates the app's API key and the Phoenix projects. Optional env: `OBS_STACK`, `AWS_REGION`, `PHOENIX_INSTANCE_TYPE`, `PHOENIX_SNAPSHOT_ID` (first deploy only). Run it before `deploy.sh` if you want Phoenix traces. |
| `teardown.sh` | Removes the deployment: turns off Bedrock invocation logging, empties the app buckets, deletes the app, database and Phoenix stacks (final snapshots kept), then the artifact bucket. Asks you to type `delete` unless given `--yes`. Optional env: `STACK`, `DB_STACK`, `OBS_STACK`, `AWS_REGION`. Usage: `scripts/teardown.sh [--yes]`. |
| `gen_content.py` | Offline content step: asks Claude (through `pipeline._converse`) for a plain-language glossary and a Spanish questionnaire, written to `frontend/public/content/glossary.json` and `questions_es.json`. Answers stay keyed by statement id, so scoring is untouched. Usage: `python3 scripts/gen_content.py` with AWS credentials. |
| `build_pitch_pdf.py` | Renders `docs/pitch/index.html` to `docs/pitch/OCI-Capacity-Coach-pitch.pdf`, one 1920x1080 page per slide, with Playwright Chromium. Usage: `python3 scripts/build_pitch_pdf.py`. |
| `build_architecture.py` | Renders `docs/img/architecture.html` to `docs/img/architecture.png` (2x, the AWS-style diagram in the README, the technical guide and the wiki), with Playwright Chromium. Rebuild after editing the HTML. |
| `build_guide_pdf.py` | Renders `docs/technical-guide.md` (Markdown and Mermaid, through marked and mermaid from the jsDelivr CDN) to `docs/OCI-Capacity-Coach-technical-guide.pdf`, A4 with the app's fonts and page numbers, with Playwright Chromium. Needs network. Usage: `python3 scripts/build_guide_pdf.py`. |
| `build_script_docx.py` | Renders `docs/pitch/demo-script.md` to `docs/pitch/OCI-Capacity-Coach-script.docx` (Word) in the app's colours: headings, tables, lists, links. Needs python-docx. Rebuild it after editing the script. |
| `build_readme_media.py` | Builds the README media with Playwright Chromium and the ffmpeg from `imageio-ffmpeg`. `banner` renders `docs/img/banner.html` to `banner.png`. `demo` drives the live site (`APP_URL`) through the demo path with captions and a visible cursor, records it with a DevTools screencast, speeds up the AI waits and writes `docs/demo/oci-capacity-coach-demo.mp4` and `.gif`. The demo makes one Southside sample report and one chat question (about $0.11, counts against the hourly cap). Usage: `python3 scripts/build_readme_media.py banner\|demo`. |
| `build_wiki.py` | Builds the [GitHub wiki](https://github.com/ArielleTolome/everytown-oci/wiki) from the repo docs: the technical guide split into one page per section, every folder README on one page, the evals, qa, features, demo script, background docs and changelog, plus Home, sidebar and footer. Links between these docs become wiki links; other files link to GitHub. It replaces every `*.md` in the target folder. Usage: `git clone https://github.com/ArielleTolome/everytown-oci.wiki.git /tmp/oci-wiki`, `python3 scripts/build_wiki.py /tmp/oci-wiki`, then commit and push in that folder. Run it from a clean checkout so the wiki matches a commit. |

### Changing it safely

- The generated content files were reviewed and fixed by hand: re-running `gen_content.py` overwrites those fixes.
- `build.sh` decides what ships to Lambda. A new top-level module or folder the API imports must be added to its copy list.
- Never print or commit `infra/.secret` or `infra/.phoenix.env`.
- `teardown.sh` deletes all assessments and traces (only snapshots remain).

## `tests/`

Source: [`tests/README.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/tests/README.md)

Python unit tests for the API, the AI pipeline's validation and the feature modules. They use fake Bedrock
clients and Flask's test client, so most run with no network and no AWS credentials.

Run from the repo root:

```bash
python3 -m unittest discover -s tests
```

Tests that need Aurora are marked `skipUnless(OCI_DB_CLUSTER_ARN)`: they are skipped without the Data API
environment (`OCI_DB_CLUSTER_ARN`, `OCI_DB_SECRET_ARN`) and run against the shared dev database with it.

### Files

| File | What it does |
|---|---|
| `test_bi.py` | Staff BI (`features/bi.py`, `features/peers.py`): training-needs matrix, change over time, peer similarity and benchmarks, "Ask the data" router rejects unknown analyses and its answer may only use numbers from the table, every staff endpoint refuses organizations and anonymous users. |
| `test_checks.py` | The eval package (`evals/checks.py`, `build_datasets.py`, `run.py`): every code check passes a good output and fails a bad one, the committed datasets match the builder, `run.pick` covers every case type, CloudWatch metric shape, CLI flags. Base report comes from `evals/datasets/coach_bases.json`. |
| `test_coach.py` | "Ask about your report" (`features/coach.py`): only the submitting session or staff may ask, length and rate limits, answers keep only real gap ids and catalog links, crisis questions get the fixed answer with no model call, guardrail blocks and plain-text declines get fixed answers. Also Polly text chunking (`features/tts.py`). |
| `test_drafts.py` | Save and resume, teammate area links, organization details (`features/drafts.py`, `features/orgmeta.py`) and the staff training brief (`features/staff_ai.py`). Draft storage tests need Aurora. |
| `test_feedback.py` | v1.7 human in the loop (`features/feedback.py`, `optin.py`, `funnel.py`): only the submitting session or staff give feedback or opt in, staff-only review, quality, opt-in and funnel routes, section, issue, length and email validation, withdrawing an opt-in deletes it, and the funnel's started, submitted, abandoned and last-area counts. |
| `test_guard.py` | `pipeline.py` guardrail use: only untrusted text is sent as `guardContent`, a blocked website profile is dropped and the report is still written, a block without a profile still fails. |
| `test_intake.py` | v1.0 intake: respondent role and social link validation, non-object JSON bodies are a 4xx, the org name never reaches the report prompt, public research never fetches private addresses, teammate answer attribution (needs Aurora). |
| `test_ladders.py` | `frontend/public/content/ladders.json` maps to real statements by the cumulative rule, no statement is in two groups, demo sample answers cover every statement. |
| `test_milestones.py` | 12-week roadmap (`features/milestones.py`): deterministic build, week unlock rules (finish or 7 days, never relock), points, badges, streaks, owner/staff-only API, locked weeks hide tasks. Storage test needs Aurora. |
| `test_observability.py` | `observability.py`: tracing is a silent no-op without `OCI_TRACES=xray`; with it, one `run_job` is one trace with the agreed span tree and attributes, the staff-only trace link, online-check metrics. |
| `test_progress.py` | `app.compare`: re-assessment progress counts closed and new gaps and stage moves only over areas both assessments covered. |
| `test_report_layers.py` | `report.py` PDF: the letter comes before the detailed results, Spanish frame, a roadmap failure only skips the weeks, the research line counts used sources. Peer requests (`features/peers_request.py`) are owner-only. |
| `test_validate_report.py` | `pipeline.py` report validation: only grounded actions and catalog links survive, Start here follows `choose_focus`, reading-level rewrite keeps ids, truncated, refused or guardrail-blocked model answers raise readable errors. |

### Changing it safely

- New code check in `evals/checks.py` needs a pass and a fail test in `test_checks.py` (see [evals/README.md](Evals#adding-a-case)).
- `test_checks.py` fails while a committed eval dataset is stale: run `python3 -m evals.build_datasets`.
- Playwright and browser tests are not here: see [qa/](End-to-End-Tests).

## `docs/`

Source: [`docs/README.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/README.md)

Project documents: the hackathon vision and technical write-ups, the pitch deck with its demo script, and app screenshots. Nothing here is loaded by the app.

### Files

| File | What it does |
|---|---|
| `vision.md` | Vision document from the OCI scoping session: problem, users, goals and the AI recommendation layer on top of the deterministic scoring. |
| `tech.md` | Technical document: stack, which AWS service runs what, and the planned multi-step Bedrock pipeline. |
| `technical-guide.md` | The technical guide to the whole system: architecture, scoring, data model, API, AI pipeline, features, staff dashboard, frontend, infrastructure, security, observability, testing, how it was built, release history, operations and glossary. |
| `OCI-Capacity-Coach-technical-guide.pdf` | The same guide as a PDF, built by `python3 scripts/build_guide_pdf.py`. Rebuild it after editing `technical-guide.md`. |
| `features-and-benefits.md` | Every feature we added for Everytown and what it gives organization leaders, Everytown staff and Everytown itself, checked on the live site (Nov 5) and compared with Everytown's OCI package. |
| `next-steps.md` | What the CSF director raised in the 2026-11-04 walkthrough, what v1.7 built for each point, and the remaining tasks (L1 to L10), each sized for one person or agent. |
| `quicksight-assessment.md` | Whether staff BI should move to Amazon QuickSight: not now, with costs, data-access limits, revisit triggers and the low-risk path if it is ever needed. |
| `pitch/index.html` | The pitch deck as one HTML page. Open it in a browser: arrows or space to move, `N` for speaker notes (the script's words, per speaker). |
| `pitch/OCI-Capacity-Coach-pitch.pdf` | PDF export of the deck, built by `python3 scripts/build_pitch_pdf.py`. Rebuild it after editing `index.html`. |
| `pitch/demo-script.md` | The 10-minute presentation in the judges' required order (team, overview and architecture, live demo, industry impact, questions): who says what, word for word in plain English, the demo click by click, likely questions, preparation and offline backup. |
| `pitch/OCI-Capacity-Coach-script.docx` | The same script as a Word document, built by `python3 scripts/build_script_docx.py`. Rebuild it after editing `demo-script.md`. |
| `pitch/sample-report.pdf` | A sample generated report, the offline backup if the live demo fails. |
| `pitch/img/report-start.jpg` | The screenshot on the deck's live demo slide (Start here, two priorities side by side). |
| `screenshots/*.jpg` | Numbered app screenshots (1 to 10) in demo order, from the start page to the CloudWatch trace and dashboard. |
| `img/banner.html`, `img/banner.png` | The README banner: the HTML source (app fonts and colours, the deck's Start here screenshot) and its 2560x800 render, built by `python3 scripts/build_readme_media.py banner`. |
| `img/architecture.html`, `img/architecture.png`, `img/aws-icons/` | The AWS architecture diagram: HTML source with the official AWS Architecture Icons (release 07312026; AWS allows them in architecture diagrams), rendered to PNG by `scripts/build_architecture.py`. |
| `demo/oci-capacity-coach-demo.mp4`, `.gif` | The README demo video (about 1:45, 1280x720) recorded on the live site, and the 2x-speed GIF the README shows (GitHub plays only videos uploaded through its web editor inline). Built by `python3 scripts/build_readme_media.py demo`. |

### Changing it safely

- `vision.md` and `tech.md` describe the hackathon plan; the root [README](https://github.com/ArielleTolome/everytown-oci/blob/main/README.md) is the source of truth for what was built.
