# Contract Insight — AI-Powered Contract Understanding & Review

Documented business analysis case study and **proposed solution**.

> ⚠️ **Please note:** This repository is a documented case study / proposed solution. It does **not** claim system implementation, deployment, or measured business outcomes. **All metrics and figures in this README are targets or project objectives only — never achieved results.**

---

## 1. Problem statement

Organisations process a high volume of contracts — NDAs, MSAs, vendor agreements, SOWs, leases and DPAs — that are lengthy and complex. Two recurring problems:

- **Length and complexity.** Contracts routinely run to dozens or hundreds of pages of dense legal language. End-to-end review is slow and effort-intensive, and depends on a small number of experienced reviewers, which becomes a bottleneck in the commercial pipeline.
- **Overlooked risk.** Under time pressure, reviewers can miss critical clauses and obligations — auto-renewal, liability caps, indemnities, termination rights, data-protection and payment terms. Missed clauses translate into legal and financial exposure, unplanned spend and compliance gaps.
- **Fragmented workflow.** Review status, versions and approvals are spread across email, shared drives and spreadsheets, with limited traceability and no integrated counterparty portal or payment experience.

---

## 2. Objectives (project objectives — not achieved results)

| # | Objective | Description |
|---|---|---|
| O1 | Reduce contract review effort | **Proposed project objective: 60–80% reduction in contract review time** for in-scope contract types via automated summarisation and clause-level triage. *This is a design objective / target, not a measured outcome.* |
| O2 | Improve contract understanding | Make lengthy, complex contracts easier to read through plain-language summaries and structured clause classification that non-legal stakeholders can act on. |
| O3 | Reduce legal and financial exposure | Surface high-risk clauses early through risk scoring and alerts so exposure is escalated before signature rather than discovered afterwards. |
| O4 | Enable scalable review and a payment portal | Support higher contract volumes without a proportional rise in reviewer headcount, with an integrated portal (including payments) for counterparties. |

---

## 3. Scope

### 3.1 In scope (proposed)

| Area | Scope description |
|---|---|
| MVP | A minimum viable product bounded to a defined contract catalogue and a single review workflow, sufficient to validate the review-time and adoption targets before broader rollout. |
| Contract intake | Document upload, OCR / text extraction from scanned and PDF contracts, and integrations with source systems (document stores, email intake, contract repositories). |
| AI processing | AI summarisation of whole contracts and of individual clauses, plus clause classification against a controlled clause taxonomy. |
| Risk | Rule- and model-based risk scoring at contract and clause level, with configurable alerts and escalation routing. |
| Collaboration | Shared review workspaces, comments, assignments, version comparison and an auditable approval trail. |
| Channels | Web application plus a mobile experience covering review, approval and notification use cases. |
| Payment portal | Counterparty onboarding and payment handling integrated with the contract lifecycle (fees, renewals, licence payments). |

### 3.2 Out of scope (explicitly excluded)

- **Legal advice and binding legal interpretation.** Contract Insight is decision support only. It does not provide legal advice, and its output must never be treated as a binding interpretation of any clause. Final legal judgement remains with qualified counsel.
- **Automated negotiation.** The solution does not auto-draft, auto-send, auto-accept or auto-negotiate contract terms or counter-proposals.
- Also deferred beyond MVP: contract authoring / template generation, legally binding e-signature execution, and post-signature obligations tracking (to be reassessed post-MVP).

---

## 4. Success metrics — TARGETS ONLY

> Every figure below is a **success-metric target / acceptance threshold** defined during project scoping. **None of them are achieved results.** Baselines and measurement windows are to be established in discovery.

| Metric | Target | Status |
|---|---|---|
| User adoption | **≥ 70% adoption in 3 months** | Target — not achieved |
| Review time | **≥ 30% reduction in review time** | Target — not achieved |
| AI output quality | **AI accuracy at the approved threshold** (threshold to be agreed and signed off by Legal, Compliance and Data & AI before release) | Target / acceptance gate — not achieved |
| Compliance | **Zero critical compliance breaches** | Target — not achieved |

Relationship to §2: the 60–80% review-time reduction is the **design objective** (O1); the ≥30% reduction above is the **success-metric target** to be measured and reported.

---

## 5. Indicative timeline (proposed)

| Phase | Duration | Focus |
|---|---|---|
| Discovery & feasibility | **1 week** | Baselines, contract catalogue, draft clause taxonomy, data availability, AI feasibility, target validation |
| MVP build | **2 weeks** | Upload/OCR, summarisation and clause classification, risk scoring and alerts, collaboration, portal and payment integration |
| Testing & launch | **1 week** | UAT, accuracy acceptance against the approved threshold, security/compliance sign-off, release and adoption rollout |
| **Indicative total** | **4 weeks** | Excludes post-launch iterative backlog |

*Durations are indicative planning figures for the case study, not evidence of a delivered schedule.*

---

## 6. Stakeholders

| Role | Interest / responsibility |
|---|---|
| Chief Data Officer (CDO) | Executive sponsor — funding, strategic alignment, AI risk-appetite decisions |
| Product Owner | Owns the backlog, MoSCoW prioritisation, acceptance of MVP increments |
| Business Analyst | Elicitation and documentation, as-is/to-be process mapping, scope and gap analysis, metric definition |
| Engineering | Solution architecture, build, integration, non-functional requirements |
| Data & AI | Model/LLM approach, OCR and NLP quality, evaluation and accuracy threshold definition |
| Legal & Compliance | Clause taxonomy, risk criteria, regulatory controls, approval of the accuracy threshold |
| IT Operations | Hosting, access management, monitoring, support model and runbook |

---

## 7. Risks and dependencies

| # | Risk / dependency | Type | Proposed mitigation |
|---|---|---|---|
| R1 | AI summarisation or clause classification is inaccurate, giving false assurance | Risk | Human-in-the-loop review, confidence scores, accuracy acceptance threshold, staged rollout |
| R2 | Contract data quality — poor scans, non-standard templates, mixed languages | Risk / dependency | OCR quality gates, template catalogue, documented fallback to manual review |
| R3 | Confidential contract data processed by AI services | Risk | Data classification, residency and retention controls, no-training terms, strict access control |
| R4 | Regulatory / compliance constraints on automated processing | Risk | Legal & Compliance sign-off at each AI risk stage gate |
| R5 | Adoption failure — reviewers revert to email and spreadsheets | Risk | Change management, champion network, embedded workflow, tracked against the ≥70% adoption target |
| R6 | Payment portal depends on third-party provider availability | Dependency | Early integration spike, sandbox environments, agreed SLAs |
| R7 | Integrations depend on document store, identity provider and finance/ERP systems | Dependency | Interface inventory in discovery, named technical owner per integration |
| R8 | Scope creep beyond the MVP boundary | Risk | MoSCoW prioritisation, backlog triage, Product Owner change control |
| R9 | Subject-matter expert availability for taxonomy and UAT | Dependency | Committed reviewer capacity agreed at discovery |

---

## 8. Governance and ways of working

- **Agile delivery.** Iterative delivery with a scoped MVP; sprint planning, review and retrospective; backlog prioritised with MoSCoW; epics and WBS breakdown.
- **AI risk stage gates.** Each increment passes an explicit AI risk gate before progressing: (1) data readiness and classification, (2) model and evaluation readiness against the approved accuracy threshold, (3) human-in-the-loop and escalation design, (4) compliance and security review, (5) release and adoption readiness. An unmet gate blocks progression rather than being waived informally.
- **RACI.** A single RACI matrix maps every deliverable to Responsible, Accountable, Consulted and Informed roles drawn from §6 (CDO sponsor, Product Owner, Business Analyst, Engineering, Data & AI, Legal & Compliance, IT Operations).
- **RAID log.** Risks, Assumptions, Issues and Dependencies are logged with owner, rating and review date, and are reviewed every iteration; high-impact items escalate to the sponsor.
- **Communication cadence.** Daily team stand-up; weekly sprint progress report to sponsor and stakeholders; fortnightly steering checkpoint; formal demonstration at each sprint review; release and adoption readout at end of launch.
- **Traceability.** Requirements → design → build → test evidence is linked through the backlog so each target metric in §4 can be traced to the artefact supporting it.

---

## 9. Repository structure

| Folder | Purpose (index only) |
|---|---|
| `documentation/` | Index of project documentation — problem statement, objectives, scope, timeline, stakeholder register. |
| `requirements/` | Index of requirements material — functional, non-functional, integration and acceptance criteria. |
| `governance/` | Index of governance artefacts — AI risk stage gates, RACI, RAID log, communication cadence. |
| `product-design/` | Index of product design material — information architecture, user journeys, wireframes, portal design. |

> Each folder currently contains an **index README only**, describing what will be housed there and how it will be organised. Detailed artefacts have not been produced and are not fabricated in this repository.

---

## 10. Honesty statement

This repository presents a documented case study and proposed solution only. It makes no claim of implementation, deployment, user adoption, time savings, accuracy performance or compliance outcomes. All percentages, thresholds and durations are **targets or planning figures** agreed for scoping and governance-design purposes.

---

🔗 Part of the @nchongboh portfolio — see the [profile README](https://github.com/nchongboh/nchongboh).
