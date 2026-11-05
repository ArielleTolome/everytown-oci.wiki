> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

Flask JSON API under `/api`. Sign-in is mocked: `demo` / `demo` (organization), `showcase` / `showcase` (organization; `GET /api/meta` adds a `preset`, sample A's details with a made-up name, so the start page arrives filled in for presentations; a draft on the device is used only if it is the same organization, and each showcase sign-in clears the device draft, so the answer-style choice shows again) and `staff` / `staff` (CSF staff). Every POST must be JSON (blocks cross-site form posts). "Owner" means the sign-in session that submitted the assessment.

| Route | Who | Purpose |
|---|---|---|
| `POST /api/login`, `POST /api/logout`, `GET /api/me` | anyone | Mocked sign-in, signed session cookie. |
| `GET /api/meta`, `GET /api/org-meta` | signed in | Areas and statements; organization detail options (roles, program models, sizes, budgets, states). |
| `POST /api/assessments` | signed in | Validate, score, store, start the AI job. Requires role, job title, name, organization name, areas, every answer. Capped by `OCI_MAX_REPORTS_PER_HOUR` (429). |
| `POST /api/demo` | signed in | Submit one of the three synthetic sample organizations. |
| `GET /api/assessments/<id>`, `/status` | signed in | The document; the job's step-by-step status. |
| `POST /api/assessments/<id>/retry` | signed in | Rerun only the AI steps of a failed report (scores are kept). |
| `GET /api/assessments/<id>/report.pdf` | signed in | The PDF report. |
| `GET, POST /api/assessments/<id>/ask`, `POST …/ask/new` | owner or staff | Chat about your report; start a new chat (section 8). |
| `GET /api/assessments/<id>/audio/<section>` | signed in | Read-aloud MP3 for one section. |
| `POST /api/assessments/<id>/support` | owner | Ask CSF for training or coaching in chosen areas. |
| `POST /api/assessments/<id>/peer-request` | owner | Ask to be connected with similar groups. |
| `GET /api/assessments/<id>/roadmap`, `POST .../roadmap/tasks/<task>`, `GET .../roadmap/week/<n>.pdf` | owner or staff | The 12-week roadmap, ticking steps, weekly PDF. |
| `GET, POST /api/assessments/<id>/feedback` | GET owner or staff; POST owner only | "Does this feel right?" |
| `GET, POST /api/assessments/<id>/optin` | GET owner or staff; POST owner only | Stay connected with CSF. |
| `POST /api/drafts`, `GET, POST /api/drafts/<token>`, `POST /api/drafts/<token>/share` | signed in | Save and resume, teammate area links. |
| `GET /api/staff/bi`, `POST /api/staff/ask`, `GET /api/staff/network-report.pdf` | staff | Network analytics, Ask the data, network PDF. |
| `GET /api/staff/peers/<org>`, `GET /api/staff/roadmaps` | staff | Similar organizations; roadmap progress (current week, points, level, weeks in a row, steps) per organization. |
| `POST /api/staff/briefs` | staff | AI training brief for one network-wide growth priority. |
| `GET /api/staff/quality`, `POST /api/staff/reviews/<id>`, `GET /api/staff/optins`, `GET /api/staff/funnel` | staff | Report quality and review queue, opt-ins, where people stop. |
| `GET /api/healthz` | anyone | Health check. |

Every feature route lists its rules in [`features/README.md`](Every-File-by-Folder#features).
