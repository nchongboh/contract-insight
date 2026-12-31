# Contract Insight — AI-Powered Contract Understanding & Review

> Business analysis case study documenting a proposed AI-assisted contract understanding and review solution.

**At a glance**

- **Business problem:** Lengthy, complex contracts (NDAs, MSAs, vendor agreements, SOWs, leases, DPAs) make end-to-end review slow, effort-intensive and prone to missed critical clauses; review status is fragmented across email, drives and spreadsheets.
- **Proposed solution:** An AI-assisted solution that summarises contracts, classifies clauses, scores risk and supports collaborative review, with an integrated counterparty portal (including payments).
- **BA focus:** Elicitation and documentation, as-is/to-be process mapping, scope and gap analysis, stakeholder and metric definition, MoSCoW prioritisation, and AI risk governance design.
- **Key skills:** Business analysis, requirements definition, stakeholder management, risk and governance, Agile delivery, AI/LLM product scoping.

**My BA approach**

- Understood the current state and pain points: slow, reviewer-bottlenecked contract review, overlooked risk clauses and a fragmented workflow.
- Identified stakeholders and their interests (CDO sponsor, Product Owner, Business Analyst, Engineering, Data & AI, Legal & Compliance, IT Operations).
- Defined scope with a clear in-scope MVP boundary and explicit out-of-scope exclusions (legal advice, automated negotiation).
- Structured delivery with an indicative timeline (discovery, MVP build, testing & launch) and MoSCoW prioritisation.
- Defined success metrics and acceptance gates as targets only, with AI risk stage gates and governance (RACI, RAID, cadence).
- Planned validation through UAT, accuracy acceptance against an approved threshold, and security/compliance sign-off.

**Key deliverables**

*Available now:*

- `README.md` — this case-study overview and repository index.
- Folder index READMEs: `documentation/`, `requirements/`, `governance/`, `product-design/` — each describes its purpose and the artefacts it will hold.

*Planned artefacts (described but not present as files in this repository):*

- Detailed functional, non-functional, integration and acceptance criteria.
- Information architecture, user journeys, wireframes and portal design.
- AI risk stage gates, RACI matrix, RAID log and communication cadence artefacts.
- Process maps and requirements documentation.

**Detailed case study**

## Problem statement

Organisations process a high volume of contracts — NDAs, MSAs, vendor agreements, SOWs, leases and DPAs — that are lengthy and complex. Three recurring problems:

- **Length and complexity:** contracts routinely run to dozens or hundreds of pages of dense legal language. End-to-end review is slow and effort-intensive and depends on a small number of experienced reviewers, creating a commercial-pipeline bottleneck.
- **Overlooked risk:** under time pressure reviewers can miss critical clauses and obligations (auto-renewal, liability caps, indemnities, termination rights, data-protection and payment terms), translating into legal and financial exposure, unplanned spend and compliance gaps.
- **Fragmented workflow:** review status, versions and approvals are spread across email, shared drives and spreadsheets, with limited traceability and no integrated counterparty portal or payment experience.

## Objectives (project objectives — not achieved results)

- **O1 — Reduce contract review effort:** proposed objective of a 60–80% reduction in contract review time for in-scope contract types via automated summarisation and clause-level triage. This is a design objective/target, not a measured outcome.
- **O2 — Improve contract understanding:** make lengthy, complex contracts easier to read through plain-language summaries and structured clause classification that non-legal stakeholders can act on.
- **O3 — Reduce legal and financial exposure:** surface high-risk clauses early through risk scoring and alerts so exposure is escalated before signature rather than discovered afterwards.
- **O4 — Enable scalable review and a payment portal:** support higher contract volumes without a proportional rise in reviewer headcount, with an integrated portal (including payments) for counterparties.

## Scope

### In scope (proposed)

- **MVP:** a minimum viable product bounded to a defined contract catalogue and a single review workflow, sufficient to validate the review-time and adoption targets before broader rollout.
- **Contract intake:** document upload, OCR/text extraction from scanned and PDF contracts, and integrations with source systems (document stores, email intake, contract repositories).
- **AI processing:** AI summarisation of whole contracts and individual clauses, plus clause classification against a controlled clause taxonomy.
- **Risk:** rule- and model-based risk scoring at contract and clause level, with configurable alerts and escalation routing.
- **Collaboration:** shared review workspaces, comments, assignments, version comparison and an auditable approval trail.
- **Channels:** web application plus a mobile experience covering review, approval and notification use cases.
- **Payment portal:** counterparty onboarding and payment handling integrated with the contract lifecycle (fees, renewals, licence payments).

### Out of scope (explicitly excluded)

- **Legal advice and binding legal interpretation.** Contract Insight is decision support only. It does not provide legal advice, and its output must never be treated as a binding interpretation of any clause. Final legal judgement remains with qualified counsel.
- **Automated negotiation.** The solution does not auto-draft, auto-send, auto-accept or auto-negotiate contract terms or counter-proposals.
- **Deferred beyond MVP:** contract authoring/template generation, legally binding e-signature execution, and post-signature obligations tracking (to be reassessed post-MVP).

## Success metrics — TARGETS ONLY

Every figure below is a success-metric target/acceptance threshold defined during project scoping. None are achieved results. Baselines and measurement windows are to be established in discovery.

- **User adoption:** ≥ 70% adoption in 3 months — target, not achieved.
- **Review time:** ≥ 30% reduction in review time — target, not achieved.
- **AI output quality:** AI accuracy at the approved threshold (to be agreed and signed off by Legal, Compliance and Data & AI before release) — target/acceptance gate, not achieved.
- **Compliance:** zero critical compliance breaches — target, not achieved.

Relationship to objectives: the 60–80% review-time reduction is the design objective (O1); the ≥30% reduction above is the success-metric target to be measured and reported.

## Indicative timeline (proposed)

- **Discovery & feasibility — 1 week:** baselines, contract catalogue, draft clause taxonomy, data availability, AI feasibility, target validation.
- **MVP build — 2 weeks:** upload/OCR, summarisation and clause classification, risk scoring and alerts, collaboration, portal and payment integration.
- **Testing & launch — 1 week:** UAT, accuracy acceptance against the approved threshold, security/compliance sign-off, release and adoption rollout.
- **Indicative total — 4 weeks:** excludes post-launch iterative backlog. Durations are indicative planning figures for the case study, not evidence of a delivered schedule.

## Stakeholders

- **Chief Data Officer (CDO):** executive sponsor — funding, strategic alignment, AI risk-appetite decisions.
- **Product Owner:** owns the backlog, MoSCoW prioritisation, acceptance of MVP increments.
- **Business Analyst:** elicitation and documentation, as-is/to-be process mapping, scope and gap analysis, metric definition.
- **Engineering:** solution architecture, build, integration, non-functional requirements.
- **Data & AI:** model/LLM approach, OCR and NLP quality, evaluation and accuracy threshold definition.
- **Legal & Compliance:** clause taxonomy, risk criteria, regulatory controls, approval of the accuracy threshold.
- **IT Operations:** hosting, access management, monitoring, support model and runbook.

## Risks and dependencies

- **R1 — AI inaccuracy giving false assurance (risk):** human-in-the-loop review, confidence scores, accuracy acceptance threshold, staged rollout.
- **R2 — Contract data quality: poor scans, non-standard templates, mixed languages (risk/dependency):** OCR quality gates, template catalogue, documented fallback to manual review.
- **R3 — Confidential contract data processed by AI services (risk):** data classification, residency and retention controls, no-training terms, strict access control.
- **R4 — Regulatory/compliance constraints on automated processing (risk):** Legal & Compliance sign-off at each AI risk stage gate.
- **R5 — Adoption failure; reviewers revert to email and spreadsheets (risk):** change management, champion network, embedded workflow, tracked against the ≥70% adoption target.
- **R6 — Payment portal depends on third-party provider availability (dependency):** early integration spike, sandbox environments, agreed SLAs.
- **R7 — Integrations depend on document store, identity provider and finance/ERP systems (dependency):** interface inventory in discovery, named technical owner per integration.
- **R8 — Scope creep beyond the MVP boundary (risk):** MoSCoW prioritisation, backlog triage, Product Owner change control.
- **R9 — Subject-matter expert availability for taxonomy and UAT (dependency):** committed reviewer capacity agreed at discovery.

## Governance and ways of working

- **Agile delivery:** iterative delivery with a scoped MVP; sprint planning, review and retrospective; backlog prioritised with MoSCoW; epics and WBS breakdown.
- **AI risk stage gates:** each increment passes an explicit AI risk gate before progressing: (1) data readiness and classification, (2) model and evaluation readiness against the approved accuracy threshold, (3) human-in-the-loop and escalation design, (4) compliance and security review, (5) release and adoption readiness. An unmet gate blocks progression rather than being waived informally.
- **RACI:** a single RACI matrix maps every deliverable to Responsible, Accountable, Consulted and Informed roles drawn from the stakeholder list.
- **RAID log:** Risks, Assumptions, Issues and Dependencies logged with owner, rating and review date, reviewed every iteration; high-impact items escalate to the sponsor.
- **Communication cadence:** daily team stand-up; weekly sprint progress report to sponsor and stakeholders; fortnightly steering checkpoint; formal demonstration at each sprint review; release and adoption readout at end of launch.
- **Traceability:** requirements → design → build → test evidence linked through the backlog so each target metric can be traced to the artefact supporting it.

## Repository structure

- `README.md` — this file (case study overview and index).
- `documentation/` — index of project documentation (problem statement, objectives, scope, timeline, stakeholder register).
- `requirements/` — index of requirements material (functional, non-functional, integration and acceptance criteria).
- `governance/` — index of governance artefacts (AI risk stage gates, RACI, RAID log, communication cadence).
- `product-design/` — index of product design material (information architecture, user journeys, wireframes, portal design).

Each folder currently contains an index README only, describing what will be housed there and how it will be organised. Detailed artefacts have not been produced and are not fabricated in this repository.

**Skills demonstrated**

Business Analysis · Requirements Definition · Stakeholder Management · Scope & Gap Analysis · MoSCoW Prioritisation · Agile & Scrum · Risk Management · Governance (RACI, RAID, Stage Gates) · AI/LLM Product Scoping · Acceptance Criteria & Metrics · Process Mapping

**Project status and integrity**

This repository presents a documented case study and proposed solution only. It makes no claim of implementation, deployment, user adoption, time savings, accuracy performance or compliance outcomes. All percentages, thresholds and durations are targets or planning figures agreed for scoping and governance-design purposes — never achieved results. Contract Insight is decision support only: it does not provide legal advice or binding interpretation, and it does not automate negotiation.

🔗 Part of the @nchongboh portfolio — see the profile README.
