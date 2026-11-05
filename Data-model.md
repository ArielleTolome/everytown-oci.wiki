> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

All data is synthetic. `assessments.doc` holds the full rendered document as `jsonb`; normalized tables hold the deterministic results for analytics and are written once at submit, never by the model.

| Table / view | Source | Purpose |
|---|---|---|
| `organizations` | `schema.sql` | One row per organization, matched by normalized name (`name_key`). Later columns: `program_models` (jsonb), `staff_size`, `budget`, `states` (jsonb list, v1.9; the old `state` column is no longer used). |
| `assessments` | `schema.sql` | One per submission: `source` (web, demo, seed), language, status, `doc` (jsonb), `owner` (the sign-in session), `respondent_role`. |
| `answers`, `domain_results`, `gaps` | `schema.sql` | Normalized answers, per-area results (score, stage, High count), ranked growth priorities with band. |
| `latest_assessments` (view) | `schema.sql` | Each organization's most recent assessment: the unit for network analytics. |
| `domain_benchmarks` (view) | `schema.sql` | Peer percentile per organization and area (staff only). |
| `support_requests` | `schema.sql` | Areas an organization asked CSF for training or coaching in. |
| `coach_messages` | `features/coach.sql` | "Chat about your report" questions and validated answers; `cleared` marks turns from before a "New chat". |
| `drafts`, `draft_shares` | `features/drafts.sql` | Server-side questionnaire drafts and per-area teammate links (with the teammate's role). |
| `roadmap_tasks` | `features/milestones.sql` | Ticked roadmap steps with time; points, streaks and badges are computed from it. |
| `peer_requests` | `features/peers_request.sql` | "Connect me with similar groups" requests. |
| `report_feedback`, `report_reviews` | `features/feedback.sql` | "Does this feel right?" answers (one per report section) and staff review status (reviewed or flagged with an issue). |
| `optins` | `features/optin.sql` | Optional sign-up for CSF trainings and updates, with a name and email. |

Migrations are idempotent (`CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`, backfills only where empty): `python3 -m db migrate` runs `schema.sql` then every `features/*.sql`. `python3 -m db seed` replaces the seed rows with 20 synthetic organizations (a few with two assessments, a few across two states) and calls each feature module's `seed(rnd)` hook for synthetic feedback, opt-ins and drafts. Deploys run both.
