> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

## Stacks

| Stack | Template | Main resources |
|---|---|---|
| `everytown-oci-db` | `infra/database.yaml` | Aurora PostgreSQL 17.9 Serverless v2 (0.5 to 2 ACU by default, up to 16 as a parameter; 0 enables auto-pause), RDS Data API, RDS-managed secret, encrypted storage, no public access. Its data lifecycle is independent of the app. |
| `everytown-oci` | `infra/template.yaml` | CloudFront (S3 site with origin access control, `/api/*` to the Lambda Function URL with Lambda origin access control, a directory-index function and a 404-status function); the site and docs buckets; S3 Vectors bucket and index (1024 dimensions, cosine); Bedrock Knowledge Base and data source (fixed 400-token chunks, 15% overlap, Titan v2); Bedrock Guardrail and version; the Lambda (Python 3.12, 1024 MB, 300 s, reserved concurrency 10) with its role, log group and async config; Bedrock invocation log group and role; CloudWatch dashboard and alarms; an optional AWS Budget. |
| `everytown-oci-obs` (optional) | `infra/observability.yaml` | Arize Phoenix on one t3.small EC2 instance, data on an encrypted EBS volume (restorable from a snapshot), behind its own CloudFront distribution. About $22 a month. |

## Deploy (`scripts/deploy.sh`)

One idempotent script: database stack, frontend build, Lambda zip (uploaded under a content hash), app stack, CloudWatch Transaction Search and Bedrock invocation logging (account settings CloudFormation cannot set), site upload (fingerprinted assets cached a year, HTML always revalidated, the 404 page tagged for status 404), CloudFront invalidation, `db migrate` and `db seed`, Knowledge Base sync and ingestion. Options: `MONTHLY_BUDGET_USD=0` (this sandbox denies budgets), `DB_MIN_CAPACITY=0` (auto-pause), `RESERVED_CONCURRENCY`, `EXTRA_DOCS`. The session secret is generated once into `infra/.secret` (git-ignored). `scripts/teardown.sh` deletes every stack after typing "delete" (Phoenix keeps a final snapshot).

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `OCI_DB_CLUSTER_ARN`, `OCI_DB_SECRET_ARN`, `OCI_DB_NAME` | required, required, `oci` | Aurora through the Data API. |
| `OCI_MODEL_ID`, `OCI_FAST_MODEL_ID` | `us.anthropic.claude-sonnet-5-5`, `us.anthropic.claude-haiku-5-5` | Report writer; research, rewrite, coach, staff summaries, judges. |
| `OCI_KB_ID`, `OCI_GUARDRAIL_ID`, `OCI_GUARDRAIL_VERSION` | set by the stack | Knowledge Base and guardrail. |
| `OCI_WORKER_FN` | unset | Lambda to invoke for the AI job (unset: a background thread). |
| `OCI_MAX_REPORTS_PER_HOUR` | 30 | Spend cap across all visitors. |
| `OCI_DOMAINS` | `PL,FR,FM,ML` | Pre-selected areas. |
| `OCI_SECRET_KEY` | random | Flask session key. |
| `OCI_TRACES`, `OCI_PHOENIX_ENDPOINT`, `OCI_PHOENIX_API_KEY`, `OCI_TRACE_SERVICE` | unset, unset, unset, `everytown-oci` | Tracing to X-Ray and Phoenix. |

## Container

Every release tag publishes `ghcr.io/arielletolome/everytown-oci` (GitHub Actions, `package.yml`): the API and the built site on one port under gunicorn (`serve.py`). It needs AWS credentials with Bedrock access and the database stack; the AI job runs in a background thread.

## Cost (live)

About $0.11 of Bedrock per report; hosting $1 to $3 a month with auto-pause (about $45 kept warm at 0.5 ACU for judging); CloudWatch a few dollars a month; Phoenix about $22 a month if deployed; a full eval run about $3.

## Scale

Bedrock quotas in this account allow more than 100 reports a minute (6M tokens a minute for Sonnet, 10M for Haiku; about 31,000 Sonnet tokens per report, output counted 5×). Lambda allows 1,000 concurrent runs (the demo reserves 10 to bound spend; this shared account cannot reserve more while keeping 100 unreserved). Aurora scales to the ACU ceiling set at deploy. Cost grows in a straight line with use.
