# ADR-004 — Deterministic required-count scoring and synchronous CSV export

- **Status:** Accepted
- **Context:** The score must be a transparent count, not a hiring decision. Nice-to-have phrases must not silently change the required score, and failed PDFs must not become zero scores.
- **Decision:** Use trimmed literal case-insensitive matching with no stemming, synonyms, translation or regex. Score is the count of distinct required phrases found; nice-to-have matches are shown separately and do not change the score. Store matched phrases/snippets and phrase-list version. Generate the approved CSV synchronously with an export ID, deterministic sort/tie rule and spreadsheet-formula escaping. Failed extraction remains unscored.
- **Consequences:** Results are explainable and testable, but semantic equivalence is missed and disclosed. The recruiter makes all decisions. Semantic/model ranking, auto-rejection or ATS export requires new scope and privacy review.
