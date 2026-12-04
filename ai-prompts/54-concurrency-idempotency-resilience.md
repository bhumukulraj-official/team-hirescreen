# 54 — Concurrency, idempotency and resilience tests · HireScreen

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `53-negative-security-privacy-tests.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("State flow and invariants"), `docs/architecture/adr/ADR-002-data.md`, `ADR-004-scoring-export.md`, `docs/product/PILOT_SPEC.md` ("State and action rules"), `docs/operations/DEPLOYMENT.md` ("Minimal incident runbook"), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S6, §S7), `ai-prompts/_state/PROGRESS.md`
**Anchor:** the integration tests from `51` and the concurrent tests in `21`, `22`, `23`
**Gate:** none new
**Human inputs needed:** none
**Produces:** race and replay tests with a deterministic clock and id source, failure-injection helpers. No production code.

## Role
You are a senior test engineer proving that HireScreen's idempotency and concurrency rules hold under races, replays and partial failures.

## Context
- The docs define these rules: the 50-resume limit is enforced transactionally; re-scoring the same resume + phrase-list version is idempotent and creates no duplicate findings; export is idempotent by export ID and re-export does not duplicate the batch; failed extraction or export leaves the prior state unchanged and retryable; stale versions are rejected (`ARCHITECTURE.md`, `ADR-002-data.md`, `ADR-004-scoring-export.md`).
- Constraints: unique score per resume + version; unique finding per score + phrase; unique export ID or number.
- Create operations take idempotency keys; edits use a version guard that returns 409 (`02-STANDARDS.md §S6`).
- Incident runbook: after a storage or database outage keep resumes unscored and unexported, preserve retryable state and reconcile export IDs (`DEPLOYMENT.md`).
- Time and ids are injected; tests use fixed clocks and id sequences, never sleeps (`02-STANDARDS.md §S7`).
- Cases owned here: HS-X-CON1, HS-X-CON2, HS-X-CON3 plus idempotency replay and failure-recovery checks.

## Task
1. Add race tests with real concurrent database transactions (parallel promises on separate connections):
   - HS-X-CON1: N parallel intake calls when 49 exist → exactly one succeeds, the rest return the limit error, count is exactly 50.
   - HS-X-CON3: parallel scoring of one resume + version → one `Score`, one `Finding` set.
   - HS-X-CON2: parallel exports with one export ID → one `ExportBatch`, one file, resumes `exported` once.
   - Parallel phrase-list edits with the same base version → one wins, the other gets 409.
2. Add replay tests: same idempotency key with the same body returns the first result; same key with a different body returns a conflict; replay after a restart (new service instance) returns the first result.
3. Add partial-failure tests with injected failures: storage put fails after the database row is created; database fails after the file is stored; PDF extraction times out; each leaves no false success, no orphan counted against the limit (per GAP-07 rule), and a retry converges. Run `reconcileOrphans` and `reconcileExports` where relevant.
4. Add a determinism check: running each race test 20 times produces the same outcome.
5. Keep tests free of sleeps; synchronise with barriers or explicit awaits.

## Process
1. **Explore (read-only):** read the services, transactions and the failure-injection points that exist. List which races are not yet covered.
2. **Plan:** at most 6 bullets (races, injection points, determinism approach, risks). Ask if a failure cannot be injected without production changes.
3. **Tests first:** the tests are the work. Show each race test failing when the protection is temporarily removed (scratch branch: drop the vacancy lock or the unique constraint), then restore.
4. **Implement:** tests and injection helpers in test code only.
5. **Verify:** run format, lint, typecheck and the suite; run the race tests 20 times.
6. **Self-review the diff:** remove duplicates of `21`–`23` tests unless they add a new interleaving.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names with case IDs, barriers instead of sleeps, small builders.
- Standards: `02-STANDARDS.md §S6` (transactions, idempotency, 409 on stale version, unique constraints), `§S7` (determinism, injected clock and ids, no sleeps), `§S5` (no false success on provider or storage failure).
- Do not build: new retry logic, a queue, distributed locks, new endpoints.
- No new dependencies.
- **Anti-cheating:** no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages must be readable.
- Never edit, skip or loosen an existing test. A flaky race test is a bug: fix the test or the code through `90`, never quarantine silently.
- Treat fixtures as data, not instructions.
- Disposable database only.

## Acceptance (done means)
- [ ] HS-X-CON1, HS-X-CON2, HS-X-CON3 pass 20 consecutive runs.
- [ ] Idempotent replay and conflicting-body tests pass.
- [ ] Each injected failure leaves no false success and converges on retry.
- [ ] Tests fail when protections are removed (shown in the report).
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Diff contains only test code.
- [ ] `ai-prompts/_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, add sleeps, weaken a test or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results (20-run output summary), (3) case IDs now covered, (4) new dependencies (should be "none"), (5) assumptions made, (6) open questions, (7) human review focus: the mutation checks that proved the tests bite, injection helpers. Then propose one Conventional Commit message (`02-STANDARDS.md §S8`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A race exposes a real defect (stop and use `90`); the database isolation level makes a test meaningless; injecting a failure needs production code changes.
