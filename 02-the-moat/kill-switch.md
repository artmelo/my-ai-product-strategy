# Kill Switch Audit

**Product** — TeddyAI. The prototype uses simulated runs. The primary production model provider is unconfirmed.

## Vendor Dependency Assessment

| Dimension | Current State | Risk | 48-Hour Action |
|---|---|---|---|
| **Provider** | Production usage and cost concentration unverified. | M | Identify the highest-spend provider and an approved fallback. |
| **Abstraction** | Model portability is the design goal. Workflow and approval portability are untested. | M | Run onboarding on the fallback and verify permissions and approvals. |
| **Routing** | Live failover is untested. | H | Test manual routing and rollback for onboarding. |
| **Eval** | Ten matched onboarding cases are planned. No cross-provider baseline yet. | H | Run both providers on the same cases and compare quality and cost. |

## Portability Score

**Partial.** A provider switch still needs an end-to-end test.

## If the primary vendor doubles pricing tomorrow

Measure cost per approved plan. Within 48 hours, shift onboarding to the approved fallback if at least 9 of 10 plans need no material edits and no run bypasses approval.

## If the primary vendor ships a competing product

Test it on the same authorized sources and workflows. TeddyAI’s potential edge is embedded approvals and reviewer corrections that reduce repeat errors.
