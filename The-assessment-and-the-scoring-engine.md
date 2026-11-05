> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

## The questionnaire content

- **8 areas (domains):** Planning (PL), Fundraising (FR), Governance (GV), Human Resources (HR), Financial Management (FM), Monitoring, Learning and Evaluation (ML), Community Engagement and Partnerships (CE), Technology and Infrastructure (TI). The four priority areas (PL, FR, FM, ML) are pre-selected (`OCI_DOMAINS`), because the 2025 pilot showed they move together with overall capacity.
- **143 statements**, each tied to one of **5 stages**: Seeding, Emerging, Developing, Strengthening, Transformational. The statement texts and stage names are Everytown's and are never changed.
- **Spanish** (`frontend/public/content/questions_es.json`), a plain-language **glossary** (`glossary.json`), both generated once offline by `scripts/gen_content.py` and then reviewed by hand.
- **Ladders** (`frontend/public/content/ladders.json`): groups of statements that describe steps of the same thing (for example the funding horizon). In the one-at-a-time view a ladder is asked as one multiple-choice question; the choice records a Yes or No for each statement, and the next card shows what was recorded so the person can change any of it.

## Scoring (`engine/scoring.py`)

A statement is a **growth priority** (a "gap") when `answer == trigger_on` (most statements trigger on No; `PL1` is reverse-coded and triggers on Yes).

```
gap_density_bonus = 1 + gaps_in_domain / statements_in_domain     # 1.0 .. 2.0
priority_score    = stage_weight * domain_weight * gap_density_bonus
```

- Stage weight runs from 5 (Seeding) down to 1 (Transformational); domain weight from 0.7 to 1.0.
- Priority bands (High, Medium, Low) are percentile thirds of all gaps in this submission.
- Each area gets a capacity percentage and an estimated stage.
- An unanswered statement would score as favorable, so every statement must be answered (the API rejects missing answers).
- `python3 verify_benchmark.py` checks the engine against three answer keys in `benchmark/` (expect three PASS lines). The engine is Everytown's reference implementation and is not modified.

## Start here (code-chosen focus)

`pipeline.choose_focus(gaps)` picks at most two first priorities from the scored gaps. The model writes the words for them, but the choice is code. An eval gate (`focus_matches_code`) fails if the report's focus differs.

## Re-assessment

`app.compare` compares a new assessment with the same organization's previous one (within the same sign-in session, since login is mocked): stages that moved, growth priorities closed. The 12-week roadmap ends with "Retake the OCI".
