> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

**The problem.** Everytown's Community Safety Fund (CSF) funds and supports community violence intervention (CVI) organizations: the people who stop shootings in their own neighborhoods. In 2025, 45 organizations took the Organizational Capacity Index (OCI), a self-assessment of 143 Yes / No statements across 8 areas, and two CSF staff wrote every individualized report by hand. The network is more than 140 organizations, and CSF plans to open the tool to any CVI group.

**What we built.** The OCI Capacity Coach:

- **For the organization's leader:** a short start page, the 143 statements in three answer styles (one at a time, Yes / No list, checklist), in English or Spanish, on a laptop or a phone. Scores and stages appear at once from Everytown's own scoring rules. About 40 seconds later, an AI-written report reads like a letter from a coach: what is true about you, one or two things to start with, a 30 / 60 / 90 day plan, a 12-week roadmap with weekly steps, a PDF for the board, read-aloud, and questions about the report.
- **For CSF staff:** a network dashboard: who needs which training, gaps by area, change over time, plain-English questions answered from fixed analyses ("Ask the data"), similar organizations to connect, report quality and follow-through, opt-ins, and where people stop.

**The rules that never bend.**

- Code computes every score and stage. The AI never scores, never picks the priorities, never writes SQL and never computes a number staff see.
- Every recommended action must cite the organization's own answers, and links come only from a vetted catalog. Anything else is removed before anyone sees it.
- Fixed AI steps, not agents. AWS only, Claude on Amazon Bedrock only, synthetic data only.
- Plain language (reading grade 8.5 or below, measured in code), WCAG 2.2 AA, English and Spanish.

**By the numbers (v1.9.0).**

| | |
|---|---|
| Statements / areas / stages | 143 / 8 / 5 |
| Python (API, pipeline, features, scripts, tests, evals) | about 8,900 lines |
| Frontend (TypeScript, Astro, CSS) | about 7,300 lines |
| Unit tests | 150 |
| End-to-end tests | 49 tests, each run on desktop and phone (98 runs) |
| AI eval cases | 52 (16 reports, 21 coach questions, 15 staff questions) plus 20 judge calibration cases |
| Releases | 27 tags, v0.1.0 to v1.9.0 |
| GitHub issues filed and fixed | 27 |
| Cost per AI report | about $0.11 of Bedrock |
| Hosting | $1 to $3 a month with the database on auto-pause (about $45 kept always on) |
