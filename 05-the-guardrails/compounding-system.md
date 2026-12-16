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

| Tool | Owner | Risk Level | Decision |
|------|-------|------------|----------|
| ChatGPT | Individual employees | H | govern |
| Microsoft Copilot | Employees / IT | M | govern |
| Google Gemini | Individual employees | H | govern |
| Claude | Individual employees | H | govern |
| Perplexity | Individual employees | M | govern |

**Total tools found:** 5 potential alternatives; actual usage pending validation.

**Tools after triage:** Retain approved enterprise versions.
Restrict unauthorized personal accounts and redirect users to
TeddyAI where equivalent capabilities exist.

**Estimated hidden spend:** $1,000/month, assuming 50 employees
with individual AI subscriptions averaging $20/month (USD).

**Decision rationale:** Consolidate AI usage within TeddyAI to reduce
duplicate spending, prevent unauthorized data exposure, and maintain
centralized governance without limiting employee innovation.
