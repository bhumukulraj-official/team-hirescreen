# Testing and acceptance — HireScreen

Status: **cases defined; execution not yet recorded**. Use approved synthetic resumes and phrase lists. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| HS-F1-P / HS-F1-F | Vacancy/phrase lists | **Pass:** the recruiter creates one vacancy with valid required and nice-to-have lists and a version. | **Fail:** empty/overlong/duplicate phrases leave the prior list unchanged; worker/anonymous cannot edit; cross-recruiter access is denied. |
| HS-F2-P / HS-F2-F | Resume intake | **Pass:** pasted text or a text-based PDF within limits creates a private text-ready resume; the 50-resume limit is enforced. | **Fail:** the 51st resume, scanned/image-only/encrypted/corrupt/oversize PDF is rejected with a clear reason and no fabricated text/score; worker cannot alter source; cross-recruiter access is denied. |
| HS-F3-P / HS-F3-F | Required-count score/snippets | **Pass:** required matches produce the expected count/total and snippets; nice-to-have matches are separate and do not change the score. | **Fail:** no stemming/synonym/regex match occurs; failed extraction remains unscored rather than zero; snippet is escaped/bounded; worker cannot reject; cross-recruiter scores are denied. |
| HS-F4-P / HS-F4-F | Sorted review/CSV | **Pass:** the deterministic sort/tie rule orders results and CSV contains approved candidate/score/snippet/version columns with formula escaping. | **Fail:** empty results are a true empty state; failed resumes are labelled; export failure is retryable and leaves scores unchanged; anonymous/cross-recruiter export is denied; no auto-reject occurs. |

## State, matching and version checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including failed extraction, re-score after phrase edits and failed export.
- Test case changes, punctuation/whitespace, repeated phrases, required versus nice-to-have and snippet boundaries.
- Re-score the same resume + phrase-list version and confirm no duplicate findings; a new version preserves prior scores/exports.
- Verify the 50-resume boundary and deterministic sort/ties with equal scores and failed resumes.

## Security and operational checks

- Anonymous/cross-recruiter users cannot read vacancies, resumes, scores or exports; worker cannot change phrases/reject/export.
- Resume sources/text/PDFs are private and absent from logs/public URLs; consent, retention and formula escaping are verified.
- Staging smoke, backup restore and one representative vacancy/resume/score/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, candidate-privacy, scoring-integrity or data-loss defect is accepted. The recruiter approves F1–F4, matching/PDF/snippet/CSV/consent rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Scoring evidence | Resume/phrase-list version, expected vs actual required count, nice matches and snippets |
| Export evidence | Export ID, sort/tie rule, columns, formula escaping and retry result |
| Handover | Accepted limitations, consent/retention owner and client signatory |
