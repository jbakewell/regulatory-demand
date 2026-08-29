# Programme Record

## Objective

Execute Validation Gate 1 as a manual evidence test. Determine whether a 30-day England permit-event window can support a useful weekly brief for the initial supplier cohort without building the full SaaS.

The coordinator read `INCEPTION.md`, all 15 `agents/<agent>/skills.md` files, all workflows, and both schemas before execution.

## Specialist handoffs

| Workstream | Specialist role | Completed | Material result |
|---|---|---:|---|
| Source discovery | Regulatory Source Scout | 29 Aug 2026 | 21 in-window Environment Agency events and supporting-document clusters |
| Supplier verification | Supplier and Prospect Intelligence | 29 Aug 2026 | 20 profiles; legal/name changes, one acquisition duplicate, and contact-route holds identified |
| Compliance and QA | Privacy/Compliance plus QA/Evaluation | 29 Aug 2026 | Licence, evidence, privacy, appointment, outbound, and founder-approval controls defined |
| Coordination and synthesis | Venture Coordinator | 29 Aug 2026 | Opportunity records, sample briefs, exclusions, gate assessment, and approval stop assembled |

## Observed evidence

- The Environment Agency published 21 relevant permit consultations or decisions in the test window.
- Seven events contain sufficiently explicit monitoring, testing, instrumentation, or analysis language to support the 20 top opportunity hypotheses.
- Perenco names an existing laboratory and adsorber supplier; Donald Ward names its stack-testing provider. These were rejected rather than counted.
- The first 20 supplier names do not form 20 clean independent prospects: Atesta was acquired into the Envirocare/Cura Terrae group.
- IRIS Emissions Services and Gasmet Technologies (UK) still require a Companies House identity check. CODEL requires its overview page to be pinned even though active-company evidence was found.
- Environment Agency public-register material is not uniformly reusable under OGL. The applicable dataset abstract and supporting information must be checked; third-party applicant reports are cite/view-only in this pack.

## Assumptions

- "Rolling 30 days ending 29 August 2026" means 31 July through 29 August inclusive.
- A high-confidence opportunity means the regulated activity or monitoring task is explicit in a primary source. It does not mean procurement intent or supplier vacancy is proven.
- Where no provider is named, buyability is labelled `likely_unappointed`, `recurring`, or `uncertain`; it is never silently upgraded to `unappointed`.
- Supporting-document PDF page references are PDF page indices as rendered by the source viewer. Printed page numbers may differ.
- Sample briefs are private evaluation artefacts, not marketing copy, and contain no personal data.
- Supplier capability claims are limited to supplier-owned pages or authoritative company/trade evidence checked on 29 August 2026.

## Decisions

1. Use regulator-owned Citizen Space and GOV.UK pages as the primary event sources.
2. Store citations and concise paraphrases only; do not commit third-party PDFs, plans, spreadsheets, or consultant reports.
3. Count distinct purchasable tasks within a permit as separate opportunities only when the task, method, analyte, frequency, or equipment class is materially different.
4. Keep all supplier `automated_outbound_allowed` values false.
5. Treat the 20 records as a founder-review set, not as a passed precision gate.
6. Preserve concentration risk: eight Drax opportunities remain visible rather than manufacturing weaker event diversity.
7. Stop before any address collection, CRM import, outbound tooling, or send.

## Outputs

- `evidence/source-register.md`: event corpus and source rights notes.
- `evidence/opportunities.json`: 20 schema-compatible opportunity records.
- `evidence/supplier-profiles.json`: 20 schema-compatible supplier records.
- `evidence/rejected-candidates.md`: negative controls and rejection reasons.
- `evidence/compliance-and-qa.md`: operational compliance controls and authoritative sources.
- `samples/prospect-briefs.md`: 20 private supplier-specific samples.
- `qa-review.md`: desk QA, precision worksheet, and approval record.

## Next actions

1. Founder or nominated domain expert reviews all 20 opportunities in `qa-review.md` and records relevant/not relevant plus comments.
2. Recalculate top-ranked precision. Proceed only if at least 16 of 20 are judged relevant and no unsupported or already-appointed item remains accepted.
3. Founder decides whether the Drax concentration is acceptable evidence of weekly usefulness for at least 10 target suppliers.
4. Resolve the Atesta/Envirocare duplicate and verify IRIS, Gasmet, CODEL, Alkali, and Operational identity/domain questions.
5. If approved, prepare a separate outbound-readiness gate. Do not infer that Gate 1 approval itself authorises sending.

## Approval boundary

No approval has been recorded. The programme is stopped at founder review as required by `INCEPTION.md`.
