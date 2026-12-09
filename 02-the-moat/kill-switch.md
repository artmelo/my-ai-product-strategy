# Kill Switch Audit

**Product** — TeddyAI, AMA's model-agnostic enterprise agentic
AI platform, designed for expansion across CAA clubs.

## Vendor Dependency Assessment

| Dimension | Current State | Risk | 48-Hour Action |
|---|---|---|---|
| Provider | Multiple LLM providers supported. Cost concentration unverified. | M | Identify highest-spend provider and approved alternatives. |
| Abstraction | Model-agnostic architecture. End-to-end workflow portability requires validation. | M | Switch providers and verify workflows, permissions, and approvals. |
| Routing | Multiple models available. Automated failover unverified. | M | Test fallback routing and rollback. |
| Eval | Cross-provider evaluation baseline unverified. | H | Compare quality, latency, and cost across approved models. |
| Infrastructure | AWS infrastructure dependency. | M | Assess critical service dependencies and recovery options. |
| Club Independence | Independent data, users, and governance controls are the target operating model. | M | Validate isolated provider switching and recovery. |

## Portability Score

**Strong at the model level; partial at the infrastructure level.**

TeddyAI supports multiple model providers, reducing vendor lock-in.
End-to-end workflow portability and club-level resilience require
further validation.

## If the primary vendor doubles pricing tomorrow

Within 48 hours, evaluate approved alternative models against
cost, quality, latency, and security requirements.

Switch affected workloads if at least 9 of 10 test cases pass
without material edits and all governance controls remain intact.

Each club should be able to make this decision independently.

## If the primary vendor ships a competing product

Evaluate the competing product against the same business workflows,
authorized data sources, governance requirements, and total cost
of ownership.

TeddyAI's competitive advantage is its CAA-specific expertise,
reusable enterprise agents, independent governance, and established
business integrations.

## Strategic Principle

AI models are replaceable components. Industry-specific workflows,
organizational knowledge, governance, and cross-club innovation
are the strategic assets.
