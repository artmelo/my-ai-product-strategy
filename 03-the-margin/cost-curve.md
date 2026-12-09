# Cost Curve & Pricing Strategy

**Product** — TeddyAI, AMA's enterprise agentic AI platform,
designed for expansion across CAA clubs and other enterprises.

**Business model** — Internal value creation, enterprise licensing,
and usage-based monetization.

## Packaging Decision

| Category | Feature | Rationale | Packaging |
|----------|---------|-----------|-----------|
| Leader | Enterprise AI Chat & Agent Builder | Drives adoption and employee-led innovation. | Core platform |
| Filler | M365 add-ins, image generation, memory, productivity tools | Increases engagement and everyday productivity. | Bundled |
| Killer | Dedicated enterprise agents and high-consumption automation | High business value but higher operational and implementation costs. | Paid add-on |

**Killer usage** — Estimated below 30% of active users.

**70% rule** — Expected Killer usage below 70% supports
separate pricing rather than universal bundling.

## Cost Model

| Cost Category | Per-User/Month | Notes |
|--------------|----------------|-------|
| Inference (primary model) | $1.62 | Advanced reasoning and complex tasks |
| Inference (triage model) | $1.26 | Routine requests and summarization |
| Infrastructure | $2.00 | Hosting, orchestration, APIs and observability |
| Data/storage | $0.75 | Documents, history, embeddings and retrieval |
| Human-in-the-loop | $1.50 | Operational support, QA and governance |
| **Total Baseline AI COGS** | **$7.13** | **Estimated cost per active user** |

### Cost Assumptions

- 200 requests per active user per month.
- 2,000 input and 500 output tokens per request.
- 70% lightweight / 30% advanced model usage.
- All financial figures are in USD.
- Costs are illustrative, pending production validation.
- Dedicated enterprise agents are costed separately.
- Product development and ongoing engineering are excluded.
- Incremental customer support, isolated environments,
  and contractual SLA costs require additional validation.

## Cascading Strategy

**Triage model** — Claude Haiku 4.5 or equivalent.

**Frontier model** — Claude Sonnet 4.6 or equivalent.

**Routing rule** — Use lightweight models for routine tasks.
Route complex reasoning and higher-risk workflows to advanced
models. Apply human review where required.

**Expected cascade ratio** — 70% lightweight / 30% advanced.

**Expected inference savings** — Approximately 47% compared
with advanced-model-only usage, assuming direct routing
without duplicate inference.

**Vendor independence** — Each organization can configure
approved models independently based on cost, quality,
security, and governance requirements.

## Pricing Model

| Revenue Stream | AMA Internal | CAA Partner | External Enterprise |
|----------------|--------------|-------------|---------------------|
| Core platform | Centrally funded | $15/user/month | $25/user/month |
| Productivity features | Included | Included | Included |
| Personal agent builder | Included | Included | Included |
| Implementation | Internal investment | $15K–$30K | $25K–$50K |
| Dedicated enterprise agents | Business-unit funded | Custom pricing | Custom pricing |
| Excess consumption | Internal allocation | Usage-based | Usage-based |
| Standard support | Internal AI CoE | Included | Included |
| Dedicated support and SLA | Internal | Custom pricing | Custom pricing |

### Commercial Terms

- Annual licensing agreements.
- Monthly billing based on contracted licensed users.
- Defined fair-use allowance for standard AI consumption.
- Minimum annual commitment based on deployment costs.
- Custom pricing for dedicated infrastructure requirements.
- Separate pricing for enterprise integrations and automation.

Each organization retains independent ownership of its data,
users, agents, permissions, and governance controls.

## Unit Economics

| Metric | CAA Partner | External Enterprise |
|--------|------------|---------------------|
| Monthly revenue per user | $15.00 | $25.00 |
| Baseline AI COGS | $7.13 | $7.13 |
| Baseline gross profit | $7.87 | $17.87 |
| Illustrative gross margin | 52.5% | 71.5% |
| Annual revenue per user | $180.00 | $300.00 |
| Annual baseline COGS | $85.56 | $85.56 |
| Annual baseline gross profit | $94.44 | $214.44 |

Margins assume every licensed user is active and follows
the baseline consumption model. Incremental customer-specific
delivery costs may reduce actual margins.

## Scale Scenario

Illustrative deployment of 1,000 licensed and active users.

| Metric | CAA Partner | External Enterprise |
|--------|------------|---------------------|
| Monthly recurring revenue | $15,000 | $25,000 |
| Annual recurring revenue | $180,000 | $300,000 |
| Annual baseline COGS | $85,560 | $85,560 |
| Annual baseline gross profit | $94,440 | $214,440 |

Implementation fees and enterprise agent revenue are excluded.

## Cost Curve Strategy

Reduce marginal cost as adoption grows through:

- Intelligent model routing and prompt caching.
- Reusable enterprise agents and integrations.
- Standardized deployment across CAA clubs.
- Shared platform development and maintenance.
- Automated evaluations and governance controls.
- Approved cross-club learning without sharing proprietary data.

Each additional organization should reduce the average
implementation effort and improve the shared platform.

## Economic Strategy

**AMA** — Maximize internal business value and operational ROI.

**CAA clubs** — Offer preferential pricing to accelerate adoption,
share platform investment, and strengthen network effects.

**External enterprises** — Generate sustainable recurring revenue
through licensing, implementation, and specialized AI solutions.

The objective is to turn an internal AI capability into a
financially sustainable enterprise platform without compromising
data sovereignty or independent governance.

## Success Metrics

- Cost per monthly active user.
- Cost per successful task and agent execution.
- Gross margin by customer and workload.
- Annual recurring revenue (ARR).
- Deployment cost and time per organization.
- Cross-club agent reuse rate.
- Business value generated per dollar spent.
- Quality maintained after model routing.

## Sources

- [Anthropic Model Pricing](https://claude.com/pricing)
- [Microsoft Copilot Pricing](https://www.microsoft.com/en-us/copilot/pricing/business)
- Internal AMA cost and usage data — pending validation.

## Confidence — Medium

The pricing model is a strategic hypothesis. Actual COGS,
customer willingness to pay, deployment costs, consumption
patterns, and cross-club scalability require validation.
