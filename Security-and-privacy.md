> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

- **Mocked sign-in, synthetic data only.** Anyone signed in can open a report by id: acceptable only because every organization is made up. Real sign-in (Amazon Cognito) is the first step before a pilot with real data.
- **Sessions:** signed, `HttpOnly`, `SameSite=Lax`, `Secure` on AWS. POSTs must be JSON. The sign-in `?next=` accepts only same-site paths.
- **Network:** the Lambda Function URL accepts only IAM-signed requests from this CloudFront distribution (the browser sends `x-amz-content-sha256`); the database has no network ingress (IAM-authorized Data API, RDS-managed secret).
- **Untrusted input:** website text and user questions are data, never instructions; the guardrail screens them; the website fetcher blocks private addresses on every redirect; model output is validated before anyone sees it.
- **Ownership:** only the organization can answer "Does this feel right?" or change its opt-in (staff read them); staff routes return 403 to organizations.
- **Privacy:** the respondent's name is shown only on the organization's own report and never sent to the AI; traces carry a role and a hashed session id, never a name; training briefs get only counts.
- **Spend guards:** reserved concurrency, an hourly report cap, an optional AWS Budget, 15 coach questions per report.
- **Secrets** stay out of git: `infra/.secret`, `infra/.phoenix.env`, `api.md` are ignored.
- **Before production:** real sign-in, CloudWatch Logs data protection on traces and model logs, an Everytown retention policy, CSF review of the field guides.
