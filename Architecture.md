> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

```mermaid
flowchart LR
  U[Browser: phone or laptop] --> CF[Amazon CloudFront]
  CF -->|default| S3S[(Amazon S3: Astro static site)]
  CF -->|/api/*, IAM-signed| FU[Lambda Function URL]
  FU --> L["AWS Lambda: Flask JSON API (Python 3.12)"]
  L -->|RDS Data API| DB[(Aurora PostgreSQL Serverless v2)]
  L -.->|async self-invoke| W["Same Lambda: AI pipeline"]
  W --> R[Website, social, news research]
  W --> H[Claude Haiku on Bedrock]
  W --> KB[Bedrock Knowledge Base on S3 Vectors]
  W --> S[Claude Sonnet on Bedrock]
  W --> G[Bedrock Guardrails]
  W --> DB
  L --> P[Amazon Polly]
  L --> OT[OpenTelemetry spans]
  OT --> CW[Amazon CloudWatch and X-Ray]
  OT --> PX[Arize Phoenix, optional]
```

**How a report is made, end to end.**

1. The leader fills the start page (role, job title, name, organization, optional details, areas, language). It is saved as a draft on the device (and on the server once they ask for a resume link).
2. They answer every statement in the chosen areas. The questionnaire saves after each answer.
3. Submit (`POST /api/assessments`): the server validates, runs the scoring engine, stores the scores and the full document, and returns at once. The results page shows stages and scores immediately.
4. The same Lambda invokes itself asynchronously with `{"oci_sid": <id>}` (`app.start_job`, `lambda_handler.handler`). That run executes the fixed AI steps (section 7) and writes the report into the document.
5. The results page polls `/api/assessments/<id>/status`, shows each step's progress, then renders the report.

**Why these choices.**

| Choice | Why |
|---|---|
| One Lambda behind CloudFront (not Fargate or App Runner) | CloudFront cannot reach a Fargate task without a load balancer, and App Runner is closed to new customers. One Lambda scales to zero, needs no VPC or NAT, and serves both web requests and the AI job. |
| Async self-invoke for the AI job | A report takes about 40 seconds. The web request returns at once; the job runs in its own invocation with a 300-second timeout. Locally it runs in a background thread. |
| Aurora PostgreSQL Serverless v2 via the RDS Data API | The interview with CSF asked for network analytics over time, which is relational work. The Data API is HTTPS with IAM, so the Lambda needs no VPC access and the database has no network ingress. Serverless v2 scales and can auto-pause. |
| Astro static site, no UI framework | Fast pages on slow phones, tiny JavaScript, served from S3. TypeScript modules do the interactive parts. |
| Fixed AI steps, not an agent | Every step is predictable, testable and auditable. The model writes words; code decides everything else. |
| Bedrock Knowledge Base on S3 Vectors | A managed retrieval service over the CVI field guides with no vector database to run. |
| CloudFormation | Everytown can deploy the same stacks in its own AWS account with one script. |
