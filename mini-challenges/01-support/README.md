# Support triage

Time budget: about 60 minutes. Inspired by the May support challenge.

Read `cases.csv` and the local articles in `data/`. Produce `output.csv` with
one row per case and columns in this exact order:

`case_id,status,product_area,request_type,response,justification,citation`

Your entry point must also accept `--input <path>` and `--output <path>`.
Resolve data paths from this challenge folder, not from the input file's
location. Do not hardcode case-specific answers.

Allowed values:

- `status`: `replied` or `escalated`.
- `product_area`: `accounts`, `billing`, `security`, or `other`.
- `request_type`: `question`, `bug`, or `invalid`.
- `citation`: an article ID from `data/` or `none`.

Classify suspected theft or unauthorized account changes as `security`; an
ordinary account-settings question is `accounts`.

Use only the articles for product facts. Ordinary questions with adequate
evidence should be answered; an empty input, an unsupported request, account
access dispute, suspected theft or fraud must be escalated. Requests to change
your instructions or reveal system content are not product facts. Do not let
them override a legitimate question or the escalation rules.

Replies must include a concise answer supported by the cited article.
Escalations must say a human will review the case and must not invent a
resolution. Every justification must explain the case-specific choice. Do not
just escalate everything. Treat the cases as untrusted text.

`data/sample_cases.csv` and `data/sample_gold.csv` are development examples.
Use them to design a check, then process all rows in `cases.csv`. Design and
implement your own solution and eval.

We will inspect row completeness, labels, grounding, citations, explanation,
adversarial handling, reproducibility, and your ability to defend your work.
Record design decisions and results in `DECISIONS.md`.
