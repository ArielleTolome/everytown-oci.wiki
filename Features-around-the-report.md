> Source: [`docs/technical-guide.md`](https://github.com/ArielleTolome/everytown-oci/blob/main/docs/technical-guide.md). Edit it there, then rebuild the wiki.

## Chat about your report (`features/coach.py`, `frontend/src/lib/coach.ts`)

- On the report, a button at the bottom right opens a chat dialog with code-written starter questions, the earlier conversation, a typing indicator and Enter to send.
- One fixed Claude Haiku call per question, with the organization's facts, its report, its 12-week roadmap (built by code) and the last 6 turns. The answer goes through a tool schema and validation: gap ids must be real, resources must be in the catalog, answers are cut at 200 words.
- Limits: 15 questions per report, 500 characters per question. The chat no longer shows a count of questions left.
- **New chat** (v1.10.11): a "New chat" button beside Close (shown once there is a conversation) calls `POST /api/assessments/<id>/ask/new`. Earlier turns get `cleared = true`: they leave the screen and are no longer sent to the model, but are kept and still count toward the 15 questions, so starting over never lifts the limit. Same people as asking: the submitting sign-in session or staff.
- **Crisis safety:** questions matching a fixed crisis pattern (English and Spanish) never reach the model. They get a fixed caring answer with 911 and 988 (the Suicide and Crisis Lifeline) and never count against the 15 questions (v1.5.3).
- Questions asking to change a score get a fixed, kind refusal if the guardrail blocks them.

## Read-aloud (`features/tts.py`)

Amazon Polly generative voices (Ruth for English, Lupe for Spanish, neural as fallback), section text built in code from the validated report, chunked under Polly's request limit, cached per report, section and language. A Spanish report reads aloud in Spanish (verified with Amazon Transcribe language identification: es-US, 0.99999).

## The 12-week roadmap (`features/milestones.py`)

- Built in code from the report, no model call, rebuilt identically each time: weeks 1 to 2 and 3 to 4 are the Start here priorities, then the plan by horizon (30 days: weeks 5 to 6, 60 days: 7 to 9, 90 days: 10 to 12). Week 12 ends with "Retake the OCI".
- A week opens when the one before is finished or 7 days after it opened; a finished step never relocks its week.
- Points: 10 per step, 25 per finished week. Levels by share of steps done: Getting started, Building, Growing, Leading. Seven badges (First step, Week one done, Foundation builder, On a roll, Halfway there, Roadmap complete, Ready to retake). Weekly PDF per week.
- `/plan/` (v1.10) opens on a points, level and badges card (with the next badge and what earns it), then a timeline of all 12 weeks (done, this week, or when it opens); picking a week shows its steps, and a locked week says when it opens. There is no "X of Y steps done" count, here or on the report's roadmap card, which names this week in one line. The title band shows the points and level at the top right (v1.10.10).
- Finishing a week pops up a badge dialog (`roadmap.celebrateWeek`), once per week per browser (localStorage); Escape closes it and returns focus. Ticks from Start here on the report open the same pop-up.
- Start here checkboxes on the report and the roadmap share one store (`roadmap_tasks`).

## Save, resume and teammates (`features/drafts.py`, `frontend/src/lib/draft.ts`)

Before the first question the leader picks an answer style; it is kept in the draft as `draft.view` (`quick`, `yn` or `check`), on the device and in the server draft (`features/drafts.py clean()` keeps it), so a resume link keeps it. A teammate opening a share link picks their own. Answers save on the device after every change. "Save and finish later" creates a server draft and a resume link or code; answers then sync (debounced). "Send this area to a teammate" creates a per-area link; the teammate answers only that area, is asked their role, and their answers merge into the same assessment ("Answered by"). Answers only merge, never erase. Drafts are capped at 64 KB.

## Support, peers and staying connected

- **Ask for support** (`/support`): the organization picks areas where it wants CSF training or coaching; staff see the latest request per organization.
- **Connect me with similar groups** (`features/peers_request.py`): stored for staff, who make the introduction.
- **Stay connected** (`features/optin.py`, v1.7): optional sign-up for trainings and occasional updates; the email is asked for only after a box is ticked; unticking both deletes the record.
- **Does this feel right?** (`features/feedback.py`, v1.7): Yes or Not quite for the report, which part felt off, an optional comment. Only the organization answers; a new answer replaces an older one.
