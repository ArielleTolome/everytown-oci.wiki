> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

`app.run_job` runs one trace, `oci.report`, with these fixed steps (`pipeline.py`):

| # | Step | Code | Model | What code enforces |
|---|---|---|---|---|
| 1 | Score | `engine/scoring.py` (at submit) | none | Stages and scores are final before any model runs. |
| 2 | Research | `pipeline.research` (website, up to 5 social links, Google News RSS) then a summary | Claude Haiku (`OCI_FAST_MODEL_ID`) | http(s) only; every host and redirect must resolve to a public IP (SSRF guard); 500 KB page cap; the text is passed as untrusted data and screened by the guardrail; a blocked profile is dropped and the report continues without it. |
| 3 | Retrieve | `pipeline.gather_library`: one Knowledge Base query per assessed area, built from its top growth priorities | Titan Text Embeddings v2 | Without a Knowledge Base, the whole field-guide library (about 6,500 tokens) is sent and cached. |
| 4 | Write | `pipeline.write_report`: Bedrock Converse with a JSON tool schema (`REPORT_TOOL`) | Claude Sonnet (`OCI_MODEL_ID`) | The static system prompt and library are cached (prompt caching). `stopReason` is checked for truncation or refusal before parsing. |
| 5 | Validate | `pipeline.validate_report` | none | Keeps only actions that cite real gap ids of this organization and resources from `resources/catalog.json`; keeps only allowed plan horizons (30, 60, 90 days) and the code-chosen focus; records how many items were dropped and why. |
| 6 | Reading level | `pipeline.plain_language` | Claude Haiku | Flesch-Kincaid grade measured in code; above 8.5, one rewrite; the rewrite is rejected if any id or link changes. |

**The report prompt's rules** (`pipeline.SYSTEM`) include: write as a coach in plain words, strengths first; never call the organization weak (say "room to grow"); never mention the scoring engine; tie every action to the organization's answers; use only catalog links; fit the plan to the organization's staff size and budget (very small teams get smaller first steps, free tools, one owner per step; never assume a finance or HR department; assume a small team when size is unknown); write in the report's language (English, or neutral Latin American Spanish).

**Report language.** One language switch on the start page and questionnaire (v1.9) sets both the question language and the report language (`draft.language`). The report, the PDF, and Polly's voice follow it.

**Bedrock Guardrails** (`Guardrail` in `infra/template.yaml`) apply to every Claude call: content filters (hate, insults, sexual at medium; violence on output only, since the subject is gun violence prevention), prompt-attack blocking on input at high, and anonymization of emails, phone numbers, US Social Security numbers and card numbers. Only untrusted text (website content, user questions) is sent as guarded content, so the app's own facts are not mistaken for an attack (a bug the evals caught in v1.1).

**Failure handling.** Any step error marks the report `error` and keeps the scores; "Try again" (`/retry`) reruns only the AI steps. A one-off model miss (for example no grounded action in a very short assessment) is handled the same way.

**Cost.** About $0.11 of Bedrock per report, measured from the traces' token counts; the whole 140-organization network twice a year is under $50 of AI cost.
