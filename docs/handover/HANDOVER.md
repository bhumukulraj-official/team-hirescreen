# Handover — HireScreen

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹32,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for vacancy phrases, resume intake, literal scoring/review and CSV export |
| Live/staging application | Not deployed | HTTPS URL, recruiter access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private resume/export storage | Not configured | Access policy, candidate retention and recruiter-only download evidence |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no OCR/LLM/ATS provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named recruiter/owner signatory and approval date |

## Product-specific artifacts to verify

- Vacancy phrase list with required versus nice-to-have entries and versioned literal matching.
- Up to 50 pasted/PDF resumes with page/file/text limits and scanned/encrypted/corrupt rejection evidence.
- Hand-checked required-count scores and informational nice-to-have matches with safe snippets; no synonyms or model ranking.
- Deterministic sorted review/tie behavior and CSV export with approved columns, formula escaping and retention.
- Candidate consent/notice, deletion and permission evidence: no auto-rejection or cross-recruiter access.

## Open integration/compliance gates

- HS-01: 50-resume limit, PDF page/file-size limits and pasted-text length — Client recruiter + Studio lead — **Open — blocker**.
- HS-02: literal case-insensitive matching, required count score and nice-to-have informational display — Studio lead + Client recruiter — **Resolved for this pilot**.
- HS-03: scanned/encrypted/corrupt PDF rejection and retry behavior — Client recruiter + Studio lead — **Open — blocker**.
- HS-04: snippet length/boundaries and safe highlighting — Client recruiter + Studio lead — **Open — blocker**.
- HS-05: sort/tie rule, CSV columns, formula escaping and export retention — Client recruiter — **Open — blocker**.
- HS-06: candidate consent/notice, retention/deletion and representative fixtures — Client recruiter + privacy owner — **Open — blocker**.
- HS-07: named acceptance signatory and recruiter review protocol — Client owner — **Open — blocker**.
- HS-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, PDF-library version, vacancy/phrase/scoring versions, synthetic fixtures, CSV samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies intake, scoring, review/export and restore. Confirm resume/score/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, vacancy/scoring versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed HireScreen literal-review pilot for one recruiter**. Do not call it built, AI-ranked or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed resumes/candidate data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm resume limits/matching/snippets/sort/export, candidate consent/retention/review protocol, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
