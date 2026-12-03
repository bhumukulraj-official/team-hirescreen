# Architecture — HireScreen

Status: proposed minimal design for the ₹32,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and a PDF text-extraction library.** Modules: recruiter identity → vacancy/phrase-list versioning → pasted/PDF resume intake/private storage → text extraction → literal required-count scoring/snippets → sorted review → CSV export → audit. Every mutation passes server-side validation and recruiter-scope authorization. No OCR, LLM, ranking model, ATS or auto-rejection module exists.

Data flow: vacancy/phrase list → resume intake/extraction → required/nice literal matches → score/snippets → recruiter sort/review → CSV. Extraction and scoring are synchronous at the 50-resume limit and idempotent by resume + phrase-list version. Failed PDFs remain unscored and visible.

## Conceptual data model and access

- `Vacancy(id,businessId,title,status,currentPhraseListVersion)` — Recruiter read/write; Worker read.
- `PhraseList(id,vacancyId,version,createdBy)` and `Phrase(id,phraseListId,kind,value)` — Recruiter read/write; Worker read. Kind is `required` or `nice_to_have`.
- `Resume(id,vacancyId,candidateRef,sourceKey,pastedText,extractedText,consentStatus,status,failureReason)` — Recruiter read/create; Worker read/extract. Unique vacancy + candidate reference where approved. Maximum 50 per vacancy.
- `Score(id,resumeId,phraseListVersion,requiredMatched,requiredTotal,status,createdAt)` — Recruiter read; Worker create. Unique resume + phrase-list version.
- `Finding(id,scoreId,phraseId,matched,snippet,positions)` — Recruiter read; Worker create. Unique score + phrase.
- `ExportBatch(id,vacancyId,phraseListVersion,exportNumber,status,fileKey,createdBy,createdAt)` — Recruiter read/create; Worker render. Unique export ID/number.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Recruiter read; service append. Redact candidate/source data.

All entities carry stable IDs, business scope and created/updated timestamps. Resume sources/PDFs are private. Scores and exports retain phrase-list version. Exact constraints/retention are implemented after HS-01 to HS-07 close.

## State flow and invariants

`added → text_ready → scored → exported`

- Successful paste/extraction: `added → text_ready`; failed/scanned PDF remains `added` with a visible failure and no score.
- Successful scoring: `text_ready → scored`; phrase-list edits create a new version and require explicit re-score, preserving prior scores.
- Recruiter review does not reject a candidate; sorting/filtering only changes the view.
- Successful export: `scored → exported`; failed export leaves `scored` and a retryable export. Re-export uses the same export ID/version and does not duplicate the batch.
- Re-scoring the same resume + phrase-list version is idempotent and does not duplicate findings.

Reject invalid transitions and stale versions. A failed extraction/export leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-recruiter scope. Every vacancy, resume, score and export query checks recruiter ownership; anonymous access is denied.
- Use one maintained operator auth mechanism with secure sessions. Worker may extract/score but cannot change phrases, reject candidates or export.
- Validate PDF type/page/size, pasted-text length, phrase entries and export fields; parameterize database access. Escape snippets and spreadsheet formulas.
- Store PDFs privately and serve authorized downloads. Record audit for vacancy, intake, scoring, export and denied attempts.
- Use synthetic resumes until production approval. Agree candidate consent/notice, retention/deletion and backup before real candidate data.

## Product-specific safety / design decisions

- Matching is literal and case-insensitive with no stemming, synonyms, translation or regex.
- Score is the count of distinct required phrases found; nice-to-have matches are informational and do not change it.
- Failed/scanned PDFs are unscored, never converted into a fabricated zero.
- No candidate is auto-rejected; the recruiter makes all decisions.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
