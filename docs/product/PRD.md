# Product requirements — HireScreen

Status: proposed for client confirmation. Budget envelope: ₹32,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Recruiters manually scan stacks of resumes for required phrases before a human review. The buyer is one recruiter/operator; the buyer pays the studio **₹32,000** and pays hosting/storage directly. Today the recruiter searches each pasted/PDF resume, counts required phrases and copies snippets into a spreadsheet. The job is to create one vacancy with required/nice-to-have phrase lists, add up to 50 pasted or text-based PDF resumes, count required-phrase matches with snippets, sort for review and export CSV. The buyer can show a transparent review queue and the exact matched text.

## Users and intended result

- **Recruiter/operator:** the only human role. Creates the vacancy/phrase lists, adds resumes, reviews sorted results and exports CSV.
- **Worker/service:** extracts PDF text and computes literal matches/snippets/scores; cannot change phrases, reject candidates or export.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Create one vacancy with versioned required-phrase and nice-to-have lists.
2. **F2:** Add up to 50 resumes by pasted text or text-based PDF extraction; scanned/failed PDFs are unscored with a clear reason.
3. **F3:** Score each resume by the count of distinct required phrases found and show bounded snippets; nice-to-have matches are informational only.
4. **F4:** Sort deterministically for recruiter review and export approved CSV columns. Do not reject a candidate.

## Main user journey

The recruiter creates the vacancy and phrase lists, then adds pasted/PDF resumes. The worker extracts text and computes literal required-count scores and snippets. The recruiter sorts and reviews the evidence and exports CSV. Failed PDFs remain unscored, phrase-list edits create a version and no candidate is auto-rejected.

Domain lifecycle proposal: `added → text_ready → scored → exported`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove the 50-resume boundary, scanned/failed PDF handling, literal matching, required versus nice-to-have scoring, snippet safety, deterministic ties and CSV formula escaping.
- Prove re-scoring the same version is idempotent and worker/anonymous cannot change phrases, reject candidates or export.
- No autonomous rejection, background checks, ATS integration or 500-resume SLA claim. Agree numeric targets using representative synthetic resumes before acceptance.

## Dependencies and launch constraints

- The client supplies file/page limits, snippet length, CSV columns and candidate consent/retention (`PILOT_SPEC.md` §3).
- One recruiter, one vacancy, up to 50 resumes, one phrase-list version and one production environment.
- Literal case-insensitive matching with no synonyms; required count is the score and nice-to-have matches are informational only.
- No autonomous rejection, background checks, ATS integrations or production 500-resume SLA.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged recruiter access, private resume storage, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable review screens. Baseline workload is one vacancy/50 resumes, not a high-volume ATS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. HS-02 is resolved for this pilot. HS-01, HS-03 through HS-07 are unresolved build/acceptance blockers; HS-08 is a commercial gate.
