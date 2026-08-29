# Validation Gate 1

Status: **AWAITING_FOUNDER_APPROVAL**

Evidence cut-off: **29 August 2026**

Test window: **31 July to 29 August 2026 inclusive**

Scope: **England Environment Agency permit events; manual validation only**

This directory executes Gate A from `workflows/mvp_build.md`. It does not build the SaaS, configure a CRM, collect personal contact data, or send outreach.

## Gate outputs

| Requirement | Output | Current result |
|---|---|---|
| Curate 30 days of England permit events | `evidence/source-register.md` | 21 in-window primary-source events recorded |
| Produce at least 20 high-confidence opportunities | `evidence/opportunities.json` | 20 evidence-backed opportunity hypotheses; commercial buyability still needs founder/expert review |
| Build profiles for the first 20 suppliers | `evidence/supplier-profiles.json` | 20 records; 17 legal identities verified, 3 held for identity review, 1 acquisition duplicate flagged |
| Produce prospect-specific sample briefs | `samples/prospect-briefs.md` | 20 private internal samples |
| Preserve false-positive evidence | `evidence/rejected-candidates.md` | Named-provider, internal-delivery, outside-window, and weak-inference controls recorded |
| Apply QA and compliance controls | `qa-review.md`, `evidence/compliance-and-qa.md` | Desk QA complete; founder/expert precision review pending |

## Current decision

Gate 1 is **not passed**. The desk work demonstrates enough raw event volume and creates 20 reviewable opportunities, but the inception document requires a human to judge at least 80% of the top-ranked signals relevant. Eight of the 20 opportunities come from one Drax permit, so event concentration is also a material uncertainty.

The next permitted action is founder review of the opportunity set and sample briefs. Stop here until that approval is recorded in `qa-review.md`.

## Hard boundary

Do not queue, upload, sequence, enrich, or contact any email address. Do not publish the private sample briefs. After founder approval, compliance controls for sender identity, opt-out, suppression, privacy notice, lawful basis where personal data is used, and corporate-subscriber verification must still be completed before any send.
