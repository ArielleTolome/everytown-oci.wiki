> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

Every AI step is traced with OpenTelemetry (`observability.py` signs OTLP requests with SigV4 itself; no collector or layer).

- **One trace per report** (`session.id` = assessment id): `oci.report` → `score` → `research.website` / `research.social` / `research.news` / `research.summarize` → `library.kb_retrieve` → `report.write` (prompts, raw tool output before validation, token and cache counts, stop reason, guardrail action) → `report.validate` (items dropped and why) → `report.plain_language` (grade before and after) → `online_checks`. Coach questions, Ask the data, briefs and read-aloud are traced too.
- **Amazon CloudWatch:** Transaction Search (spans), generative AI observability (OpenInference and `gen_ai.*` attributes), Bedrock model invocation logging (every Claude input and output, 14 days), metrics `AWS/Bedrock`, `EverytownOCI/Quality` (the code checks run on every live report) and `EverytownOCI/Evals`, the `everytown-oci` dashboard, and alarms for an ungrounded live report and app errors.
- **Arize Phoenix** (optional): the same spans, online checks as annotations, eval datasets and experiments.
- Staff open any report's trace from the dashboard drawer.
