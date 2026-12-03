# Scope and commercial plan — HireScreen

**Proposed bounded pilot, pending client acceptance.** The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review. Price: **₹32,000**. Scope changes need a written change request.

## Included pilot
1. **F1:** Create one vacancy with a required-phrase list and a nice-to-have list.
2. **F2:** Add up to 50 resumes by pasted text or by PDF text extraction.
3. **F3:** Score each resume by how many required phrases appear, and show the matching snippet.
4. **F4:** Sort by that score for recruiter review and CSV export. Do not reject a candidate.

One business, one operator unless a requirement explicitly needs branch/staff/end-user roles; one production environment; only the connectors and limits stated above. Where SCOPE differs from the broad portfolio tagline, this bounded pilot governs the proposal.

## Explicitly excluded / later phase
Autonomous rejection, background checks, ATS integrations, production 500-resume SLA, OCR and semantic/synonym/model ranking. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation
| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹6,400 |
| Implement the approved pilot workflow | ₹17,600 |
| Acceptance tests and defect corrections | ₹4,800 |
| Deployment instructions and handover | ₹3,200 |
| **Total** | **₹32,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are **excluded provisionally and paid directly by the client**. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates
| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures |
| M2 — reviewable pilot | Demonstrate F1–F4 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions and restore evidence | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹16,000 upon accepted quote/agreement; 50% ₹16,000 upon agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies
No delivery date is promised without provider approval and samples. Estimate duration after M1. New connectors, extra roles/branches, larger batch sizes or previously excluded promises require written change request with revised price/date; do not absorb them into this budget. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions
- Score only the phrases the recruiter listed.
- The score is a keyword count, not a hiring decision.
- The preview batch limit is 50 resumes.

If provider access is denied, stop and obtain approval for a manual/import fallback or re-quote; do not substitute unauthorized scraping, fabricated responses, fake paid transactions or an undocumented connector.
