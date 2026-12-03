# Pilot specification — HireScreen

Status: **Proposed for client confirmation**. Price: **₹32,000**. Buyer: recruiter / small hiring team. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Recruiters manually scan stacks of resumes for required phrases before a human review. The buyer is one recruiter/operator; the buyer pays the studio **₹32,000** and pays hosting/storage directly. Today the recruiter searches each pasted/PDF resume, counts required phrases and copies snippets into a spreadsheet. The job is to create one vacancy with required/nice-to-have phrase lists, add up to 50 pasted or text-based PDF resumes, count required-phrase matches with snippets, sort for review and export CSV. The buyer can show a transparent review queue and the exact matched text. Success means F1–F4 pass, scores match the literal rule, failed/scanned PDFs are handled honestly and no candidate is auto-rejected or ranked by a model.

Current cost baseline to confirm before M1: resumes per vacancy, recruiter screening minutes, current ATS/spreadsheet spend and external review effort. No numeric screening-time saving or hiring-quality claim is made.

### Constraints and assumptions

One recruiter, one vacancy, up to 50 resumes, one phrase-list version and one production environment. No autonomous rejection, background checks, ATS integrations or production 500-resume SLA. PDF extraction is a library, not a live provider. The client supplies file/page limits, snippet length, CSV columns and candidate consent/retention. Matching is literal and case-insensitive with no synonyms; required count is the score and nice-to-have matches are informational only.

## 2. FRD-level behavior

### Roles and permissions

- **Recruiter/operator:** the only human role. Creates the vacancy/phrase lists, adds resumes, reviews sorted results and exports CSV.
- **Worker/service:** extracts PDF text and computes literal matches/snippets/scores; cannot change phrases, reject candidates or export without operator action.
- **Anonymous/public:** no access to vacancies, resumes, scores or exports.

### F1 — Create one vacancy with phrase lists

- **Actor:** Recruiter.
- **Input:** vacancy title, required-phrase list and nice-to-have list.
- **Output:** `Vacancy` with versioned required/nice phrase lists.
- **Validation:** required title, non-empty bounded phrases, list count limits and duplicate handling; matching semantics are HS-02.
- **Empty state:** no vacancy shows a create action and no resume intake/scoring.
- **Error state:** invalid/duplicate phrases leave the prior vacancy/list unchanged and show field errors.
- **Permission failure:** worker/anonymous cannot edit the vacancy or read another recruiter's lists.

### F2 — Add up to 50 pasted or PDF resumes

- **Actor:** Recruiter; worker extracts.
- **Input:** pasted resume text or one text-based PDF per candidate, optional candidate reference and consent status.
- **Output:** `Resume` in `added`/`text_ready` with private source, extracted text and candidate reference.
- **Validation:** maximum 50 per vacancy, PDF type/page/size limits, text presence and consent; scanned/image-only/encrypted/corrupt PDFs are rejected with a clear reason.
- **Empty state:** no resumes shows an empty intake list and add/paste actions.
- **Error state:** failed extraction or limit exceeded leaves the resume unscored and shows a retryable error; no fabricated text/score.
- **Permission failure:** worker cannot alter source text; anonymous/cross-recruiter resume access is denied.

### F3 — Score required phrases and show snippets

- **Actor:** Worker computes; recruiter reviews.
- **Input:** resume text, required/nice phrase-list version and snippet length rule.
- **Output:** `Score` with required matched count, required total, nice-to-have matches, matched phrases and snippets.
- **Validation:** literal case-insensitive matching, no stemming/synonyms/regex; one count per required phrase under HS-02; snippets are escaped and bounded.
- **Empty state:** no text-ready resumes shows no scores and a true empty review list.
- **Error state:** extraction/scoring failure leaves the resume unscored and retryable; no zero score is invented for failed text.
- **Permission failure:** worker cannot change lists or reject; anonymous/cross-recruiter scores are denied.

### F4 — Sort review and export CSV

- **Actor:** Recruiter.
- **Input:** sort by required score/tie rule, review filter and CSV export action.
- **Output:** sorted review list and `ExportBatch` CSV with approved candidate/score/snippet columns and phrase-list version.
- **Validation:** only the recruiter's vacancy is included; sort/tie rule is deterministic; CSV fields are bounded and formula-escaped; export is idempotent by export ID.
- **Empty state:** no scored resumes produces a true empty export state.
- **Error state:** export failure is visible/retryable and does not alter scores; failed resumes are labelled, not silently omitted.
- **Permission failure:** anonymous/cross-recruiter export is denied; no auto-reject action exists.

### State and action rules

`added → text_ready → scored → exported`

- Successful paste/extraction: `added → text_ready`; failed/scanned PDF remains `added` with a visible failure and no score.
- Successful scoring: `text_ready → scored`; phrase-list edits create a new version and require explicit re-score, preserving prior scores.
- Recruiter review does not reject a candidate; sorting/filtering only changes the view.
- Successful export: `scored → exported`; failed export leaves `scored` and a retryable export. Re-export uses the same export ID/version and does not duplicate the batch.
- Re-scoring the same resume + phrase-list version is idempotent and does not duplicate findings.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| HS-01 | 50-resume limit, PDF page/file-size limits and pasted-text length | Client recruiter + Studio lead | **Open — blocker** | M1; blocks F2 |
| HS-02 | Literal case-insensitive matching, no synonyms; required count is score and nice-to-have is informational | Studio lead + Client recruiter | **Resolved for this pilot** | Written in PRD/SCOPE; blocks F3 acceptance |
| HS-03 | Scanned/encrypted/corrupt PDF rejection and retry behavior | Client recruiter + Studio lead | **Open — blocker** | M1; blocks F2/F3 |
| HS-04 | Snippet length/boundaries and safe highlighting | Client recruiter + Studio lead | **Open — blocker** | M1; blocks F3 |
| HS-05 | Sort/tie rule, CSV columns, formula escaping and export retention | Client recruiter | **Open — blocker** | M2; blocks F4 |
| HS-06 | Candidate consent/notice, retention/deletion and representative fixtures | Client recruiter + privacy owner | **Open — blocker** | M2/M3; blocks acceptance |
| HS-07 | Named acceptance signatory and recruiter review protocol | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| HS-08 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved limits, PDF handling, snippets, export, consent/retention and acceptance-owner items must be closed before a development prompt is treated as build-ready.
