# ADR-001 — Next.js full-stack application with library PDF extraction

- **Status:** Accepted
- **Context:** HireScreen needs one recruiter UI for vacancy phrases, up to 50 resumes, scoring and CSV export. PDF extraction is a library concern and no AI/ATS provider is in scope.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a maintained PDF text-extraction library. Perform deterministic literal matching and CSV generation server-side. Do not add OCR, an LLM, resume ranking model or ATS connector.
- **Consequences:** One deployment fits ₹32,000 and resume text stays in the application database. The client must approve runtime/library compatibility and limits. OCR, semantic matching or ATS integration requires a new ADR and scope/price review.
