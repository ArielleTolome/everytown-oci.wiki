> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

![OCI Capacity Coach on AWS: leaders and Everytown staff reach Amazon CloudFront (1), which serves the website from Amazon S3 (2) and sends API calls, signed, to AWS Lambda (3). Lambda scores with Everytown's rules and stores everything in Amazon Aurora PostgreSQL Serverless v2 through the RDS Data API (4). An async run of the same Lambda performs the report pipeline: Claude Haiku on Amazon Bedrock reads the public web (5), Bedrock Knowledge Bases on Amazon S3 Vectors retrieves the 9 CVI field guides (6), Claude Sonnet writes the plan (7), and Bedrock Guardrails plus code checks keep only grounded actions (8), which are saved to Aurora. Amazon Polly reads any part aloud (9); Amazon CloudWatch records every AI step, with alarms and a dashboard (10); Arize Phoenix on EC2 is optional. AWS CloudFormation, AWS IAM and AWS Secrets Manager set it up and secure it.](https://raw.githubusercontent.com/ArielleTolome/everytown-oci/main/docs/img/architecture.png)

1. **Amazon CloudFront** is the one web address for leaders and staff.
2. **Amazon S3** holds the website's pages (Astro static site, private bucket, origin access control).
3. **AWS Lambda** runs the Flask API (Python 3.12) behind an IAM-signed Function URL: sign-in, scoring with Everytown's own rules, drafts, roadmap, chat, staff dashboard.
4. **Amazon Aurora** PostgreSQL Serverless v2 stores answers, scores, reports, roadmaps and chats, reached over the RDS Data API (HTTPS and IAM, no VPC).
5. The report pipeline is an async run of the same Lambda. **Claude Haiku on Amazon Bedrock** first reads the group's public web pages (website, social media, news).
6. **Bedrock Knowledge Bases** on **Amazon S3 Vectors** retrieves passages from the 9 CVI field guides.
7. **Claude Sonnet on Amazon Bedrock** writes the plan through a fixed JSON schema.
8. **Bedrock Guardrails** screens what comes in and goes out; code then keeps only actions tied to the group's own answers and catalog links, and saves the checked report to Aurora.
9. **Amazon Polly** reads any part of the report aloud, in English or Spanish.
10. **Amazon CloudWatch** (with AWS X-Ray traces) records every AI step, with alarms and a dashboard; **Arize Phoenix** on Amazon EC2 is an optional second view of the same traces.

Set up and security: **AWS CloudFormation** (3 stacks, one script), **AWS IAM** (signed requests, least privilege) and **AWS Secrets Manager** (the database credentials). The diagram is `docs/img/architecture.html`, drawn with the official AWS Architecture Icons and rendered by `python3 scripts/build_architecture.py`.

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
