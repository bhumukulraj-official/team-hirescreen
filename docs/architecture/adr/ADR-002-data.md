# ADR-002 — PostgreSQL and private resume storage

- **Status:** Accepted
- **Context:** Resume sources, phrase-list versions, scores and exports must be reproducible and private. Re-scoring the same version must not duplicate findings.
- **Decision:** Use PostgreSQL for `Vacancy`, `PhraseList`, `Phrase`, `Resume`, `Score`, `Finding`, `ExportBatch` and `AuditEntry`. Store PDFs privately by key and extracted text in the database. Store phrase-list version with each score/export and enforce unique resume + phrase-list version scoring and unique export IDs. Enforce the 50-resume limit transactionally.
- **Consequences:** Scores can be reproduced and old exports remain auditable. The client must approve candidate retention and limits. Exact indexes/constraints are set after HS-01 to HS-06 close.
