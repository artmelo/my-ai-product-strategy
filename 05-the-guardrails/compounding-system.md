# Compounding System Design

## Feedback Loops

| Loop | Input | Output | Compounds? | Status |
|------|-------|--------|-----------|--------|
| Correction | User feedback and reviewer corrections | Improved rules and evaluation datasets | N | broken |
| Domain Context | Business knowledge and validated workflows | Reusable domain-specific agents and capabilities | Y | active |
| Network | Cross-club agent templates and implementation learnings | Shared capabilities and faster deployment | Y | missing |

**Broken loop identified by partner:** Pending partner validation; reviewer corrections are not systematically reused.

**Fix plan:** Capture, validate, and incorporate corrections into evaluation datasets and agent instructions.

## Context Connectivity

Enterprise connectors enable knowledge retrieval across authorized
business domains. Approved agent templates, integration patterns,
and non-sensitive learnings can be shared across CAA clubs.
Proprietary data, users, permissions, and governance remain isolated
within each organization.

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
|------|-------|-----------|----------|
| TeddyAI | AI CoE | L | keep |
| Public AI assistants | Employees | H | govern |
| Unapproved AI browser extensions | Employees | H | kill |

**Total tools found:** Unverified; 3 illustrative tool categories.

**Tools after triage:** 2 proposed categories retained.

**Estimated hidden spend:** TBD, pending software inventory,
expense review, and employee usage assessment.
