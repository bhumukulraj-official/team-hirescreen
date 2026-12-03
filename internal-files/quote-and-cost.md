# Cost — HireScreen

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹32,000
- Total in paise for payment APIs: 3200000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,400 | 640000 |
| Implement the approved pilot workflow | ₹17,600 | 1760000 |
| Acceptance tests and defect corrections | ₹4,800 | 480000 |
| Deployment instructions and handover | ₹3,200 | 320000 |
| **Total** | **₹32,000** | **3200000** |

## Payment schedule
- Advance, on accepted quote: ₹16,000 (1600000 paise)
- Final, on the agreed review gate: ₹16,000 (1600000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Autonomous rejection, background checks, ATS integrations, production 500-resume SLA. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| HS-01 resume limit/PDF page/file-size/pasted-text limits | Client recruiter + Studio lead | Open — blocker | M1; blocks intake |
| HS-03 scanned/encrypted/corrupt PDF rejection | Client recruiter + Studio lead | Open — blocker | M1; blocks intake/scoring |
| HS-04 snippet length/boundaries/safe highlighting | Client recruiter + Studio lead | Open — blocker | M1; blocks review |
| HS-05 sort/tie rule/CSV columns/formula escaping/retention | Client recruiter | Open — blocker | M2; blocks export |
| HS-06 candidate consent/notice/retention/deletion/fixtures | Client recruiter + privacy owner | Open — blocker | M2/M3; blocks acceptance |
| HS-07 acceptance signatory and recruiter review protocol | Client owner | Open — blocker | M2/M3; blocks acceptance |
| HS-02 literal case-insensitive matching, no synonyms; required count is score and nice-to-have is informational | Studio lead + Client recruiter | Resolved for this pilot | Written in PRD/SCOPE; blocks F3 acceptance |
| HS-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
