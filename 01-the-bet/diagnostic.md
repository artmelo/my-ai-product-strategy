# Three-Axis Vulnerability Diagnostic

**Product** — TeddyAI, an internal enterprise agent platform  
**Role** — AI Product Manager  
**Scale** — 5 is the strongest defensive position.

## Contextual Moat — 4/5

Recurring workflows with custom integrations, permissions, and approvals are costly to move. The reported 1,000+ employee-built apps show builder adoption. Repeat use is the stronger measure of switching cost.

**Named attacker — Microsoft Copilot Studio.** Connectors and publishing inside Microsoft 365 could ease migration for teams already working there. [Microsoft 365 agents admin guide](https://learn.microsoft.com/microsoft-365/copilot/agent-essentials/m365-agents-admin-guide)

## Data Advantage — 3/5

Restricted documents give TeddyAI a head start. The advantage compounds if approved corrections and exceptions reduce errors on later runs.

**Named attacker — Cohere North.** Private deployment gives a competitor a credible route to approved internal sources. Test both agents with the same records and permissions. [Cohere North](https://cohere.com/north)

## Platform Exposure — 3/5

Model portability limits reliance on any single provider. The harder test is moving workflow rules and approvals between runtimes.

**Named attacker — Amazon Bedrock AgentCore.** Managed runtime, identity, policy, and monitoring reduce the work needed to reproduce the infrastructure. [AgentCore FAQs](https://aws.amazon.com/bedrock/agentcore/faqs/)

## Top Vulnerability

A commercial agent could match TeddyAI’s workflow outcomes before TeddyAI shows that prior runs improve future ones. Onboarding is the first test. [The Prototype Bet](The%20Prototype%20Bet.md)

## Confidence — Medium

Validate repeat usage, error reduction across runs, and migration effort before raising confidence.
