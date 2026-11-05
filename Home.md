[![OCI Capacity Coach](https://raw.githubusercontent.com/ArielleTolome/everytown-oci/main/docs/img/banner.png)](https://github.com/ArielleTolome/everytown-oci)

The Organizational Capacity Index (OCI) for community violence intervention (CVI) nonprofits in Everytown's Community Safety Fund network. An organization's leader signs in, answers a Yes/No self-assessment, and gets a plain-language report: what is true about the organization today, the one or two priorities to start with, and a 30 / 60 / 90 day plan, on screen and as a PDF. Everytown staff get a network dashboard that shows which training and services grantees need and which grantees share the same problems, so they can be connected.

- Deterministic Python code computes every score. The engine is the reference implementation, unchanged, and `verify_benchmark.py` proves it against the answer key.
- Claude on Amazon Bedrock writes the coaching narrative around those fixed scores. The server then validates the output: every action must cite real growth priorities from this submission, and every link must come from the curated resource catalog.

[![Demo of the live app](https://raw.githubusercontent.com/ArielleTolome/everytown-oci/main/docs/demo/oci-capacity-coach-demo.gif)](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/demo/oci-capacity-coach-demo.mp4)

## Try it live

| | |
|---|---|
| Web app | https://d2mi2h3eu8y69s.cloudfront.net |
| Organization leader | `demo` / `demo` |
| Everytown staff | `staff` / `staff` |

Everything in the app is synthetic and the login is mocked. Start with [Features and Benefits](Features-and-Benefits) for what the app does, or the [Technical Guide](Technical-Guide) for how it works.

## Every page

### Using the app

- [Features and Benefits](Features-and-Benefits)
- [Live Demo and Presentation](Live-Demo-and-Presentation)

### Technical guide

- [Technical Guide](Technical-Guide)
- [The project in one page](The-project-in-one-page)
- [Architecture](Architecture)
- [Repository map](Repository-map)
- [The assessment and the scoring engine](The-assessment-and-the-scoring-engine)
- [Data model](Data-model)
- [The API](The-API)
- [The AI report pipeline](The-AI-report-pipeline)
- [Features around the report](Features-around-the-report)
- [The staff dashboard](The-staff-dashboard)
- [The frontend](The-frontend)
- [Infrastructure and deployment](Infrastructure-and-deployment)
- [Security and privacy](Security-and-privacy)
- [Observability](Observability)
- [Quality tests evals and end to end checks](Quality-tests-evals-and-end-to-end-checks)
- [How we built it](How-we-built-it)
- [Release history](Release-history)
- [Operating the system](Operating-the-system)
- [Known limits and next steps](Known-limits-and-next-steps)
- [Glossary](Glossary)

### Deep dives

- [Every File by Folder](Every-File-by-Folder)
- [Evals](Evals)
- [End to End Tests](End-to-End-Tests)

### Background

- [Vision](Vision)
- [Tech Brief](Tech-Brief)
- [Next Steps](Next-Steps)
- [QuickSight Assessment](QuickSight-Assessment)
- [Changelog](Changelog)

## About this wiki

The wiki is built from the repository's own documents by [`scripts/build_wiki.py`](https://github.com/ArielleTolome/everytown-oci/blob/main/scripts/build_wiki.py) (this build: commit [`ffef090`](https://github.com/ArielleTolome/everytown-oci/commit/ffef090)). Each page names its source file at the top. To change a page, edit that file in the repository and rebuild the wiki; edits made here are overwritten. The repository [README](https://github.com/ArielleTolome/everytown-oci#readme) stays the short version.
