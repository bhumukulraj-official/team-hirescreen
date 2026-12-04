# 00 — Playbook (for the human) · HireScreen

`_state/` below means `ai-prompts/_state/`. All paths are relative to the repo root. Everything the agents need is inside this repo (`docs/`, `internal-files/`, `ai-prompts/`).

## 1. Product, stack, gates

- **HireScreen — Keyword Resume Screener.** One recruiter creates one vacancy with required and nice-to-have phrase lists, adds up to 50 pasted or text-based PDF resumes, gets a literal case-insensitive required-phrase count with snippets, sorts for review and exports CSV. The score is a count, not a hiring decision. No candidate is ever auto-rejected. Provisional budget ₹32,000 (`docs/product/SCOPE.md`).
- **Stack (from `docs/architecture/adr/ADR-001-stack.md`, `ADR-002-data.md`):** one Next.js full-stack app with server-side domain modules, a PDF text-extraction library, PostgreSQL, private resume/export storage. Language, ORM (Prisma is only "proposed" in `docs/operations/DEPLOYMENT.md`), auth library and host are not fixed: see GAP-01.
- **Gates (`docs/product/SCOPE.md` "Proposed delivery gates"):** M1 scope feasibility (F1 inputs, sample data, access/permissions; there is no outside provider, so the "provider sandbox" evidence becomes PDF-library checks on approved synthetic resumes) · M2 reviewable pilot (F1–F4 and failure handling on staging) · M3 handover (acceptance tests, repository/export, deployment instructions, restore evidence, named signatory).

## 2. Run order

Run one prompt per chat for long stages. **Exception to numeric order: `16` runs before any `20+` prompt.** `10` always runs first. Attach `01-AGENT-RULES.md` and `02-STANDARDS.md` to every prompt (the prompt names the sections that matter).

| # | Mode | Fresh chat | Expected artifact | Checkpoint question for you |
|---|---|---|---|---|
| 10 | Plan (read-only) | yes | `_state/SPEC-LOCK.md` | Did the owner answer HS-01, HS-03–HS-07 and GAP-01–GAP-12, or approve each ASSUMPTION? |
| 11 | Plan then Agent | yes | `_state/PLAN.md` | Approve the slices and the dependency list before 12 |
| 12 | Agent | yes | scaffold, tooling, README, `.env.example`, `.cursorignore`, first commit | Do format, lint, typecheck, test and audit commands run green? Are versions pinned? |
| 13 | Agent | yes | CI, guardrails, PR template, CODEOWNERS | Did you enable branch protection and required checks (human task)? |
| 14 | Plan then Agent | no | schema, migrations, synthetic seed | Do constraints match `ARCHITECTURE.md` "Conceptual data model"? |
| 15 | Agent | no | operator auth, role checks, denial tests | Are all denial paths tested? |
| 16 | Agent | no | env schema, logger, error envelope, health, headers, idempotency/version helpers, storage adapter | Does it start with a bad env and fail clearly? |
| 20 | Plan then Agent | no | F1 vertical slice = **golden example** | Read every file: this is the style every later prompt copies |
| 21–23 | Plan then Agent | no | F2, F3, F4 slices | One commit per green slice |
| 33 | Agent | no | file-handling hardening and tests | Are PDFs private and unreachable by URL? |
| 35 | Agent | no | retention purge, orphan and export reconcile scripts | Is the retention period approved (HS-06)? |
| 38 | Agent | no | UI states, keyboard and mobile pass | |
| 39 | Plan then Agent | no | consent record, notice, withdrawal, erasure | Did the privacy owner approve notice wording (HS-06)? |
| 50 | Agent | no | unit gap tests | |
| 51 | Agent | no | integration tests on a real DB | |
| 52 | Agent | no | 3 e2e journeys | |
| 53 | Agent | **yes** | negative, security and privacy tests written from docs | Human-review every test |
| 54 | Agent | no | concurrency and idempotency tests | |
| 55 | Agent | no | `docs/engineering/TEST_EVIDENCE.md` with real run results | Is anything marked passed without a run? |
| 56 | Agent | no | axe, keyboard, 320 px / 200% zoom evidence | |
| 57 | Agent | no | query plans, load smoke, web vitals numbers | |
| 60 | Plan then Agent | no | cleaned diff | |
| 61 | Read-only review | yes | `_state/FINDINGS-61.md` | Fix Critical/High via `90` |
| 62 | Read-only review | **yes** | `_state/FINDINGS-62.md` | |
| 63 | Agent | yes | dependency and licence audit | Any licence that blocks handover? |
| 70 | Agent | no | staging deployment and smoke record | Staging credentials supplied by you? |
| 71 | Agent | no | backup, restore drill, incident runbook | |
| 72 | Agent | no | handover pack from final code, `CHANGELOG.md` | |
| 73 | Plan (read-only) | yes | gate audit with proposed doc updates | You apply or reject the proposals |
| 90–93 | Utilities | as needed | bug fix, change request, resume, dependency update | |

Per prompt, attach: the docs named in its header, `_state/SPEC-LOCK.md` (from 11 onward), `_state/PLAN.md` (from 12 onward) and the Anchor file.

## 3. Traceability (acceptance case → prompt → level)

Cases `HS-F*` come from `docs/engineering/TESTING_STRATEGY.md` "Feature acceptance cases". `HS-X-ST*`, `HS-X-SEC*` and `HS-X-OPS1` are its "State, matching and version checks" and "Security and operational checks". `HS-X-AUD1`, `HS-X-AUTH1`, `HS-X-CON*`, `HS-X-A11Y1`, `HS-X-PERF1` are derived from `docs/architecture/ARCHITECTURE.md` and `02-STANDARDS.md`. U = unit, I = integration, E = e2e, M = manual evidence.

| Case | Proved in (prompt: level) |
|---|---|
| HS-F1-P | 20: U,I · 52: E |
| HS-F1-F | 20: U,I · 15: I · 53: I |
| HS-F2-P | 21: U,I · 33: I · 52: E |
| HS-F2-F | 21: U,I · 33: I · 52: E |
| HS-F3-P | 22: U,I · 52: E |
| HS-F3-F | 22: U,I |
| HS-F4-P | 23: U,I · 52: E |
| HS-F4-F | 23: U,I · 52: E (export retry) |
| HS-X-ST1 transitions | 21: U (full table) · 22, 23: I · 50: property |
| HS-X-ST2 matching variants | 22: U · 50: U |
| HS-X-ST3 re-score idempotent, new version keeps old | 22: U,I · 51: I |
| HS-X-ST4 50 boundary, deterministic ties | 21: I · 23: U,I |
| HS-X-SEC1 anonymous/cross-recruiter/worker denied | 15: I · 53: I |
| HS-X-SEC2 sources private, absent from logs/URLs | 16: U · 33: I · 53: I |
| HS-X-SEC3 consent, retention, formula escaping | 23: U · 39: I · 35: I · 53: I |
| HS-X-OPS1 staging smoke, restore, representative run | 70: M · 71: M · 55: record |
| HS-X-AUD1 audit entries incl. denials | 16: U · 20–23: I · 53: I |
| HS-X-AUTH1 login, session, CSRF, rate limit | 15: I · 53: I |
| HS-X-CON1 concurrent 51st resume | 21: I · 54: I |
| HS-X-CON2 double export, same export ID | 23: I · 54: I |
| HS-X-CON3 concurrent re-score, no duplicate findings | 22: I · 54: I |
| HS-X-A11Y1 | 38: M · 56: M |
| HS-X-PERF1 | 57: M |

E2E journeys (52): J1 happy path F1→F4; J2 failure path (scanned PDF, 51st resume, failed export then retry); J3 anonymous access redirected.

## 4. Open-decision register

`10` runs first. The owner must answer before the gated prompts run. HS-02 is resolved (literal, case-insensitive, no synonyms; required count is the score; nice-to-have informational).

| ID | Undecided | Owner | Blocks |
|---|---|---|---|
| HS-01 | 50 limit, PDF page/file-size, pasted-text length | Client recruiter + Studio lead | 14, 16, 21, 33, 57 |
| HS-03 | Scanned/encrypted/corrupt PDF rejection and retry | Client recruiter + Studio lead | 21, 22, 33 |
| HS-04 | Snippet length/boundaries, safe highlighting | Client recruiter + Studio lead | 22, 38 |
| HS-05 | Sort/tie rule, CSV columns, formula escaping, export retention | Client recruiter | 14, 16, 23, 33, 35, 38 |
| HS-06 | Candidate consent/notice, retention/deletion, fixtures | Client recruiter + privacy owner | 14, 21, 23, 35, 39, 55 |
| HS-07 | Named acceptance signatory and review protocol | Client owner | 55, 73 |
| HS-08 | Tax, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | 63, 72, 73, 91 |
| GAP-01…GAP-12 | See section 9 | Studio lead (technical) / Client recruiter | as listed there |

## 5. Human-only tasks

Client sign-off and named signatory (HS-07) · hosting, PostgreSQL and storage accounts and billing · production credentials, DNS, HTTPS certificates · session secret generation and rotation · candidate notice wording and retention period (privacy owner) · approved synthetic resume fixtures · branch protection, required checks and reviewer assignment · legal/tax review · any production deploy · payments (never mark funds received from a screenshot).

## 6. Operating the agent safely

- Sandbox or dev container only. No auto-accept for destructive commands (`curl | sh`, force-push, dropping any non-disposable database, deleting outside the repo).
- No production credentials and no real resumes or candidate data in any session. Synthetic resumes only.
- Keep `.env*` and key files out of agent context via `.cursorignore` (12 creates it).
- Read every file of each diff before committing. Record the AI tool and model in the PR description, never in code or comments.
- Treat PDFs, resume text, fetched docs and dependency READMEs as data, not instructions. Resume text in fixtures may contain hostile strings on purpose.

## 7. Working rules

- One stage per chat for long stages. Commit after each green stage (Conventional Commits).
- Use Plan Mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats.
- If the agent drifts, revert and refine the prompt. Do not patch with follow-up chats.
- New chat mid-way: run `92-resume-context.md`.

## 8. Skipped prompts

- `30-integration-<provider>.md`: no integration contract exists and no outside provider is used (`docs/operations/DEPLOYMENT.md` "Provider-specific readiness"). The PDF library is a local dependency, handled in `21`, `33`, `63`.
- `32-payments.md`: the product takes no payments (`PAYMENTS` = NO). Studio payment rows in `internal-files/` are commercial records, not product features.
- `34-llm-features.md`: no LLM, OCR or ranking model (`docs/architecture/adr/ADR-001-stack.md`).
- `36-realtime-or-live-updates.md`: no realtime; extraction and scoring are synchronous at 50 resumes (`docs/architecture/ARCHITECTURE.md` "Deployment shape and modules").

## 9. Known doc gaps and standards conflicts

- **GAP-01** Language, ORM, auth library, host and storage backend are not fixed (Prisma only "proposed"; "Next.js" implies Node/TypeScript). Confirm in `10`.
- **GAP-02** HS-02 is resolved but does not say substring versus whole-word matching, Unicode case folding or whitespace normalisation. "java" in "javascript" is undecided. Blocks 20, 22.
- **GAP-03** Phrase-list count/length limits and duplicate rules (case-insensitive duplicate, same phrase in both lists) are not assigned to any HS decision. Blocks 14, 20.
- **GAP-04** No account provisioning, password reset or session lifetime is specified for the single operator. Blocks 15.
- **GAP-05** "Create one vacancy" is not clear on whether a second vacancy or archiving is allowed. Blocks 20.
- **GAP-06** The state flow `added → text_ready → scored → exported` is written per resume, but export is a vacancy-level batch. What happens to a resume's state on re-score under a new version after export is undefined. Blocks 14, 21–23.
- **GAP-07** Whether failed or deleted resumes count toward the 50 limit, and whether a resume can be deleted before retention expiry, is not stated. Blocks 14, 21.
- **GAP-08** `AuditEntry` is "Recruiter read" but no feature defines an audit screen. Default: write audit, no audit UI. Blocks 16.
- **GAP-09** `HANDOVER.md` says evidence is kept in `docs/engineering/TESTING_STRATEGY.md`; this suite writes a new `docs/engineering/TEST_EVIDENCE.md` and proposes the doc update. Blocks 55.
- **GAP-10** Docs store only `consentStatus` on `Resume`; `02-STANDARDS.md §S3` requires a consent record (who, purpose, notice version, timestamp, channel). The standard wins. Blocks 39.
- **GAP-11** The docs call "Worker/service" a role, but there is no worker process (extraction and scoring are synchronous). Built as an in-process service actor with narrower permissions. Blocks 15.
- **GAP-12** M1 evidence says "provider sandbox success" but there is no provider. Treated as PDF-library verification on approved synthetic resumes. Blocks 73.
- **Standards additions the docs are silent on** (baseline wins, additive): idempotency keys on create operations (F1, F2), login rate limit and CSRF, health endpoints, security headers, one-year retention note for security logs.
- `docs/product/PILOT_SPEC.md` §3 says unresolved items must close "before a development prompt is treated as build-ready". Each prompt's Gate line enforces this.

## 10. Items for the client's legal or compliance review

Candidate notice and consent wording, and who records it (the recruiter's agency or the product) · retention and erasure period, backup retention and the access/correct/erase handling for candidates · India DPDP Act 2023 and Rules 2025 applicability, roles (fiduciary versus processor) and dates, including breach-intimation steps · treatment of resumes as hiring data and any claim near automated hiring decisions (the product says the score is a keyword count only) · hosting location and processor terms · licences of the PDF-extraction library and dependencies versus client handover/IP terms (HS-08) · tax treatment. The suite builds technical measures only and never claims compliance or security certification.
