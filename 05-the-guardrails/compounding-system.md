## Feedback Loops

| Loop | Input | Output | Compounds? | Status |
|------|-------|--------|-----------|--------|
| Recursive Learning | User feedback and reviewer corrections | Improved rules and evaluation datasets | N | missing |
| Cross-Domain Transfer | Business knowledge and validated workflows | Reusable domain-specific agents and capabilities | Y | active |
| Network Intelligence | Cross-club agent templates and implementation learnings | Shared capabilities and faster deployment | Y | missing |
| Cost & Performance Optimization | Model consumption, execution costs, latency, and evaluation results | Optimized model routing, lower cost per execution, and improved performance | Y | active |

**Broken loop identified by partner:** Recursive Learning — user feedback and reviewer corrections are captured but do not systematically improve agent instructions or evaluation datasets.
**Fix plan:** Establish a weekly AI CoE review process to convert validated corrections into updated agent instructions, business rules, and golden dataset entries.

## Context Connectivity
<!-- How does knowledge flow across teams and domains? Where does it silo? -->

**How knowledge flows:** Enterprise connectors, shared agents, and reusable workflows enable knowledge transfer across business domains. Approved templates and non-sensitive learnings can be shared across CAA clubs.

**Where it silos:** Reviewer corrections and workflow learnings remain within individual agents and teams. Cross-club knowledge sharing is not yet formalized, while proprietary data remains intentionally isolated within each organization.


## Governance Policy

**Scope:** All personal and enterprise agents, models, connectors,
and automated workflows.

**Autonomy boundaries:** Agents operate within assigned permissions.
Sensitive or consequential actions require human approval.

**Escalation triggers:** Low confidence, conflicting evidence,
security violations, approval failures, or unauthorized access.

**Audit cadence:** Continuous monitoring, monthly operational
reviews, and quarterly governance assessments.

**Regulatory exposure (EU AI Act / other):** Applicable Canadian
privacy legislation, including Alberta PIPA and PIPEDA where
applicable. Assess EU AI Act exposure before international expansion.

## Agent Topology

| Agent | Allowed Actions | Restrictions | Approval Owner |
|-------|-----------------|--------------|----------------|
| Orchestrator | Route requests and coordinate agents | Cannot bypass governance | Platform administrator |
| Knowledge Agent | Retrieve authorized enterprise data | No unauthorized cross-club access | Data owner |
| Onboarding Agent | Generate plans and coordinate tasks | Cannot provision access independently | Hiring manager |
| Execution Agent | Execute approved workflow actions | No unapproved or irreversible actions | Business owner |

## Shadow AI Audit

## Shadow AI Audit

| Tool | Owner | Risk Level | Decision |
|------|-------|------------|----------|
| ChatGPT | Individual employees | H | Build |
| Microsoft Copilot | Employees / IT | M | Partner |
| Google Gemini | Individual employees | H | Ignore + Monitor |
| Claude | Individual employees | H | Build |
| Perplexity | Individual employees | M | Build |

**Total tools found:** 5 external AI tools.

**Tools after triage:** 3 build candidates, 1 partner candidate,
and 1 ignore and monitor decision.

**Estimated hidden spend:** $1,000/month ($12,000 annually).

**Decision rationale:** Capability gaps are the dominant signal.
Improve TeddyAI's native document analysis, advanced reasoning,
and research capabilities with verifiable citations. Expand
Microsoft 365 integrations through approved APIs and centralized
governance. Allow approved external multimedia tools for
non-sensitive content where internal development is not justified.

Prioritize development by usage frequency and strategic relevance.
Reassess external tool usage, spending, and security risks quarterly.

All usage and spending estimates remain subject to internal validation.


## Pattern Assessment
- Workarounds found: 5
- Build candidates: 3
- Partner candidates: 1
- Ignore decisions: 1
- Adjacent spend: $1000/mo
- Dominant signal: Capability gap

## Action Plan
### Build
Improve TeddyAI's existing document analysis, advanced reasoning, and research capabilities with verifiable citations. Prioritize research accuracy first, followed by document analysis and complex reasoning based on employee demand.

### Partner
Expand existing Microsoft 365 add-ins and enterprise connectors through approved APIs, corporate authentication, permission-aware data access, and centralized governance.

### Ignore + Monitor
Allow approved external multimedia tools for non-sensitive content where specialized capabilities do not justify internal development. Reassess based on adoption, recurring costs, security risks, and employee demand.

## Roadmap Brief
Based on your audit: 5 user-side workarounds discovered.
Decisions: 3 build · 1 partner · 1 ignore · 0 TBD.
Estimated adjacent spend: $1000/mo across surveyed users.
Dominant signal: Capability gap.

Recommended next step: Capability gaps dominate, users want something your product does not do. Strongest near-term move is building one or two of these natively before a competitor does.

Sequence the Build column by frequency × strategic relevance. Confirm Partner candidates with the external tools' partnership teams. Re-run this audit each quarter, workarounds shift fast.

**Governance ownership:** Each participating organization
independently governs its data, users, agents, model providers,
permissions, and risk acceptance. Shared platform capabilities
do not imply shared access to proprietary data.
