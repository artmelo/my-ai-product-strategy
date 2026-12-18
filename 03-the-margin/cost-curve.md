# Cost Curve & Pricing Strategy

**Product** — TeddyAI, AMA's enterprise agentic AI platform,
designed for expansion across CAA clubs and other enterprises.

**Business model** — Internal value creation, enterprise licensing,
and usage-based monetization.

**Strategic objective** — Build a financially sustainable AI
platform while preserving organizational independence, data
sovereignty, and shared innovation.

## Packaging Decision

| Category | Feature | Rationale | Packaging |
|----------|---------|-----------|-----------|
| Leader | Enterprise AI Chat & Agent Builder | Drives adoption and employee-led innovation. | Core platform |
| Filler | M365 add-ins, image generation, memory, productivity tools | Increases engagement and retention. | Bundled |
| Killer | Dedicated enterprise agents and high-consumption automation | High business value but higher delivery costs. | Paid add-on |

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
| **Total Baseline COGS** | **$7.13** | **Estimated monthly cost per active user** |

### Cost Assumptions

- 200 requests per active user per month.
- 2,000 input and 500 output tokens per request.
- 70% lightweight / 30% advanced model usage.
- Blended inference cost: $0.0144 per request.
- Monthly inference cost: $2.88 per active user.
- Other operating costs: $4.25 per active user.
- All financial figures are in USD.
- Dedicated enterprise agents are costed separately.
- Product development, sales, and general administration are excluded.
- Incremental customer support, isolated infrastructure,
  and contractual SLA costs require validation.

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

**Vendor independence** — Each organization can independently
configure approved models based on cost, quality, security,
and governance requirements.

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
- Monthly billing per contracted licensed user.
- Fair-use allowance for standard AI consumption.
- Minimum annual commitment based on deployment costs.
- Usage-based charges for consumption above contracted limits.
- Separate pricing for dedicated infrastructure and integrations.
- Periodic pricing reviews based on provider costs.

Each organization retains independent ownership and control
of its data, users, agents, permissions, and governance.

## Unit Economics

| Metric | CAA Partner | External Enterprise |
|--------|------------|---------------------|
| Monthly revenue per user | $15.00 | $25.00 |
| Monthly baseline COGS | $7.13 | $7.13 |
| Monthly baseline gross profit | $7.87 | $17.87 |
| Illustrative gross margin | 52.5% | 71.5% |
| Annual revenue per user | $180.00 | $300.00 |
| Annual baseline COGS | $85.56 | $85.56 |
| Annual baseline gross profit | $94.44 | $214.44 |

Margins assume every licensed user is active and follows
the baseline consumption model. Additional customer-specific
delivery costs may reduce actual commercial margins.

## Margin Stress Test

| Scenario | Monthly COGS/User | CAA Partner Margin | External Enterprise Margin |
|----------|-------------------|--------------------|----------------------------|
| Baseline | $7.13 | 52.5% | 71.5% |
| 2x usage volume | $10.01 | 33.3% | 60.0% |
| 3x inference cost | $12.89 | 14.1% | 48.4% |
| Combined shock (3x cost, 2x usage) | $21.53 | -43.5% | 13.9% |

**Finding** — Both pricing tiers remain profitable under
individual stress scenarios. CAA partner pricing becomes
unprofitable under a combined cost and usage shock.

**Break-even inference multiplier:**

- CAA Partner — approximately 3.73x baseline inference spending.
- External Enterprise — approximately 7.20x baseline inference spending.

**Assumption** — Other operating costs remain constant at
$4.25 per user/month. Actual stress costs may be higher.

## Margin Protection Strategy

| Guardrail | Proposed Threshold | Action |
|-----------|-------------------|--------|
| CAA partner gross margin | Below 40% | Review consumption, routing and pricing |
| External enterprise gross margin | Below 60% | Optimize costs and commercial terms |
| Monthly standard consumption | Above 200 requests/user equivalent | Review fair-use allowance and overage charges |
| Provider pricing shock | 2x baseline inference price | Evaluate approved alternative providers |
| Negative customer margin | Below 0% | Immediate commercial and operational review |

**Decision** — Maintain preferential CAA pricing with
consumption guardrails. Monetize high-consumption workloads
separately and preserve model portability.

## Scale Scenario

Illustrative deployment of 1,000 licensed and active users.

| Metric | CAA Partner | External Enterprise |
|--------|------------|---------------------|
| Monthly recurring revenue | $15,000 | $25,000 |
| Annual recurring revenue | $180,000 | $300,000 |
| Annual baseline COGS | $85,560 | $85,560 |
| Annual baseline gross profit | $94,440 | $214,440 |

Implementation fees and dedicated enterprise agent revenue
are excluded.

## Cost Curve Strategy

Reduce marginal costs and implementation effort through:

- Intelligent model routing and prompt caching.
- Reusable enterprise agents and integrations.
- Standardized deployment across CAA clubs.
- Shared platform development and maintenance.
- Automated evaluations and governance controls.
- Approved cross-club learning without sharing proprietary data.

Each additional organization should strengthen the shared
platform while reducing average deployment effort.

## Economic Strategy

**AMA** — Maximize internal business value and operational ROI.

**CAA clubs** — Offer preferential pricing to accelerate
adoption, share platform investment, and strengthen the
domain context and network flywheels.

**External enterprises** — Generate sustainable recurring
revenue through licensing, implementation, and specialized
AI solutions.

The platform compounds value through shared capabilities,
industry expertise, and reusable solutions rather than
shared proprietary data.

## Success Metrics

| Dimension | Metric |
|-----------|--------|
| Profitability | Gross margin by customer and workload |
| Growth | Annual recurring revenue (ARR) |
| Efficiency | Cost per active user and successful task |
| AI optimization | Lightweight model routing ratio |
| Scalability | Deployment cost and time per organization |
| Network effects | Cross-club agent reuse rate |
| Business value | Value generated per dollar spent |
| Reliability | Quality maintained across model providers |

## Sources

- [Anthropic Model Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Microsoft Copilot Pricing](https://www.microsoft.com/en-us/copilot/pricing/business)
- Internal AMA cost and usage data — pending validation.
- Module 3 Margin Calculator — illustrative stress-test results.

## Confidence — Medium

Pricing, consumption, and cost assumptions remain strategic
hypotheses. Fully loaded commercial COGS, willingness to pay,
cross-club deployment economics, and margin resilience
require validation through pilot deployments.

## Commercial Viability Gate

CAA partner pricing allows $1.87 in additional monthly delivery
costs per user while maintaining a 40% gross margin.

External enterprise pricing allows $2.87 while maintaining
a 60% gross margin.

Validate customer-specific infrastructure, support, security,
and SLA costs before committing to commercial pricing.
