# PROGRESS — HireScreen

Build agents update this file at the end of every stage. Statuses: `NOT STARTED` · `IN PROGRESS` · `DONE (commit <sha>)` · `BLOCKED (<reason>)`. Case status: `NOT RUN` until a recorded run exists; then `PASS` or `FAIL` with the date. Never mark a case `PASS` without a recorded test run.

## Prompts

| Prompt | Stage | Status |
|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED |
| 11-plan | Start | NOT STARTED |
| 12-scaffold | Start | NOT STARTED |
| 13-ci-guardrails | Start | NOT STARTED |
| 14-data-model | Start | NOT STARTED |
| 15-auth-permissions | Start | NOT STARTED |
| 16-cross-cutting-foundations (runs before any 20+) | Start | NOT STARTED |
| 20-feature-F1 | Build | NOT STARTED |
| 21-feature-F2 | Build | NOT STARTED |
| 22-feature-F3 | Build | NOT STARTED |
| 23-feature-F4 | Build | NOT STARTED |
| 33-files-and-storage | Build | NOT STARTED |
| 35-background-work | Build | NOT STARTED |
| 38-ui-states-and-a11y | Build | NOT STARTED |
| 39-privacy-consent-retention | Build | NOT STARTED |
| 50-unit-test-gap-pass | Test | NOT STARTED |
| 51-integration-tests | Test | NOT STARTED |
| 52-e2e-acceptance | Test | NOT STARTED |
| 53-negative-security-privacy-tests | Test | NOT STARTED |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED |
| 55-test-evidence-register | Test | NOT STARTED |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED |
| 57-performance-smoke | Test | NOT STARTED |
| 60-self-review-and-human-pass | Review | NOT STARTED |
| 61-security-review | Review | NOT STARTED |
| 62-independent-review | Review | NOT STARTED |
| 63-supply-chain-and-license-audit | Review | NOT STARTED |
| 70-deployment-staging | Ship | NOT STARTED |
| 71-backup-restore-runbook | Ship | NOT STARTED |
| 72-handover-docs | Ship | NOT STARTED |
| 73-release-gate-audit | Ship | NOT STARTED |
| 90-bugfix, 91-change-request, 92-resume-context, 93-dependency-update | Utility | on demand |

Skipped (not applicable): 30 integrations, 32 payments, 34 LLM, 36 realtime. Reasons are in `00-PLAYBOOK.md` §8.

## Acceptance cases

Sources: `docs/engineering/TESTING_STRATEGY.md` for `HS-F*`, `HS-X-ST*`, `HS-X-SEC*`, `HS-X-OPS1`; the rest are derived from `docs/architecture/ARCHITECTURE.md` and `02-STANDARDS.md`. Levels: U unit, I integration, E e2e, M manual evidence.

| Case | Owning prompt(s): level | Status |
|---|---|---|
| HS-F1-P | 20: U,I · 52: E | NOT RUN |
| HS-F1-F | 20: U,I · 15: I · 53: I | NOT RUN |
| HS-F2-P | 21: U,I · 33: I · 52: E | NOT RUN |
| HS-F2-F | 21: U,I · 33: I · 52: E | NOT RUN |
| HS-F3-P | 22: U,I · 52: E | NOT RUN |
| HS-F3-F | 22: U,I | NOT RUN |
| HS-F4-P | 23: U,I · 52: E | NOT RUN |
| HS-F4-F | 23: U,I · 52: E | NOT RUN |
| HS-X-ST1 | 21: U · 22, 23: I · 50: property | NOT RUN |
| HS-X-ST2 | 22: U · 50: U | NOT RUN |
| HS-X-ST3 | 22: U,I · 51: I | NOT RUN |
| HS-X-ST4 | 21: I · 23: U,I | NOT RUN |
| HS-X-SEC1 | 15: I · 53: I | NOT RUN |
| HS-X-SEC2 | 16: U · 33: I · 53: I | NOT RUN |
| HS-X-SEC3 | 23: U · 39: I · 35: I · 53: I | NOT RUN |
| HS-X-OPS1 | 70: M · 71: M · 55: record | NOT RUN |
| HS-X-AUD1 | 16: U · 20–23: I · 53: I | NOT RUN |
| HS-X-AUTH1 | 15: I · 53: I | NOT RUN |
| HS-X-CON1 | 21: I · 54: I | NOT RUN |
| HS-X-CON2 | 23: I · 54: I | NOT RUN |
| HS-X-CON3 | 22: I · 54: I | NOT RUN |
| HS-X-A11Y1 | 38: M · 56: M | NOT RUN |
| HS-X-PERF1 | 57: M | NOT RUN |

## Decisions and deviations

(empty)
