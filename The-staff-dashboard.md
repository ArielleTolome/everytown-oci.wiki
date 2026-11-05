> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

`/staff/` (staff only) loads `GET /api/staff/bi` once and renders tabs in the order the CSF director asked for, with filters (program model, staff size, budget, state, who answered) that apply across tabs:

| Tab | What staff see |
|---|---|
| Training needs | Which organizations need which training (asked for help, or Seeding / Emerging with a High priority), a matrix, and an AI training brief per growth priority (counts only, never organization names). |
| Gaps by area | Per area: organizations, share with a High priority, most common growth priority, grouped by any filter dimension. |
| Most common gaps | The growth priorities most organizations share. |
| Change over time | Organizations assessed more than once: areas that moved, priorities closed, "Did support help?". |
| Ask the data | A plain-English question; Claude only picks one of eight fixed analyses (`features/bi.py ANALYSES`: training needs, gaps by area, common gaps, compare program models, change over time, support requests, one organization, peers of one organization) and its filters; code runs it; a second call words a two to three sentence summary of the table. The model never writes SQL or computes a number. Unsafe questions (SQL text, "delete all data", off-topic) are rejected. |
| Peers | Peer groups (same main program model and staff size) and connect requests. Similarity = 0.4 program-model overlap + 0.3 size match + 0.3 shared priorities. Percentiles only with 3 or more peers. |
| Quality and follow-through (v1.7) | Report quality (what organizations said, a review queue, Mark reviewed / Flag with a reason such as "Too big for their size"), roadmap follow-through (the week each organization is on, its points and level, from the same `milestones.progress` as its own roadmap page; on track, stalled 14+ days, not started, with a copyable check-in note), opted-in organizations, and where people stop the assessment (from saved drafts). |

Each organization opens a drawer: details, stages, top growth priorities, support request, roadmap progress, similar groups, the full report, and staff-only links to the report's AI trace in CloudWatch and Phoenix. Any table downloads as CSV; the network report is a PDF.

**Why not QuickSight.** Assessed in [`quicksight-assessment.md`](QuickSight-Assessment): not subscribed in the account, per-user cost, no RDS Data API support (it needs a network path into the database), a second sign-in. The in-app dashboard covers the director's questions; revisit if Everytown already uses a BI tool or the network grows to hundreds of organizations (a self-hosted Metabase on ECS Fargate is the cheaper option then).
