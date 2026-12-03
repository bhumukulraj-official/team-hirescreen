# ADR-003 — Single-recruiter authorization

- **Status:** Accepted
- **Context:** The pilot has one recruiter/operator and no candidate portal, public job page or client sharing. Resumes are sensitive personal data.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and recruiter-scoped authorization. Worker may extract/score but cannot change phrases, reject candidates or export. Every vacancy, resume, score and export query checks recruiter ownership; anonymous access is denied.
- **Consequences:** No public links or multi-user roles are built. The client must own offboarding and candidate retention. Multi-recruiter or candidate-facing access needs a new ADR and price.
