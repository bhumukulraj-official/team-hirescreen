# Deployment, integrations and operations — HireScreen

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, resume storage or production URL exists yet. Runtime: one Next.js full-stack application with server-side modules, a PDF text-extraction library and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private resume/export storage.
- Client recruiter/privacy owner supplies the 50-resume limit, PDF page/file-size limits and pasted-text length (HS-01), scanned/encrypted/corrupt rejection (HS-03), snippet length/boundaries (HS-04), sort/tie rule and CSV columns/retention (HS-05), candidate consent/notice/retention/deletion and representative fixtures (HS-06), acceptance signatory and review protocol.
- No OCR, LLM, ranking model, ATS or auto-rejection provider account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify PDF extraction against approved synthetic resumes and confirm scanned/encrypted/corrupt files are rejected honestly. Verify literal case-insensitive required-count scoring, nice-to-have informational display, snippet escaping, deterministic sort/ties and CSV formula escaping. Any future OCR, AI ranking, ATS or auto-rejection needs a new ADR, privacy review, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production recruiters, databases and resume/export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and recruiter session.
- `RESUME_LIMIT=50`, `RESUME_MAX_BYTES`, `RESUME_MAX_PAGES`, `PASTED_TEXT_MAX_CHARS` — approved intake bounds.
- `MATCHING_MODE=literal_case_insensitive`, `REQUIRED_SCORE_MODE=count`, `NICE_TO_HAVE_MODE=informational` — approved scoring boundary.
- `SNIPPET_MAX_CHARS`, `SORT_TIE_BREAK`, `CSV_COLUMNS`, `CSV_FORMULA_ESCAPE=true` — review/export behavior.
- `RESUME_STORAGE_DIR` or `RESUME_BUCKET`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `CANDIDATE_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private storage, retention and sanitized logging.

Never commit real resumes, candidate contact data, credentials or session secrets. Use synthetic resumes until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, the PDF library and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private resume/export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: over-limit/scanned/encrypted/corrupt resume, invalid vacancy phrases, no matches, deterministic sort and unauthorized/failed export.
4. Verify hand-counted required/nice-to-have matches and snippets for synthetic resumes, sorted review/tie behavior, CSV columns/formula escaping and candidate consent/retention. Confirm no synonym/model ranking or auto-rejection occurs.
5. Deploy production only after client approval. Record version, migration, vacancy/phrase/scoring versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client recruiter/privacy owner owns candidate retention and the client technical contact owns database/resume backups. Proposed baseline until HS-06/HS-07 close: daily encrypted PostgreSQL and private-resume/export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Resume/score/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe extraction failures, over-limit uploads, scoring/sort errors, export failures, resume/storage growth, database health and backup age. Alert through one client-approved channel without resume text/candidate data or secrets. No external per-resume provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect extraction/score/sort:** stop review/export, preserve vacancy/phrase/scoring versions, obtain recruiter correction and identify affected candidates; never present the score as an automated hiring decision.
- **Candidate/resume exposure:** revoke affected sessions/storage access, stop public sharing, preserve sanitized evidence and notify the recruiter/privacy owner under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.
- **Storage/database outage:** keep resumes unscored/unexported, preserve retryable state and reconcile export IDs after recovery.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
