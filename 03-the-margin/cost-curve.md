# Cost Curve & Pricing Strategy

## Cost Model

| Cost Category | Per-User/Month | Notes |
|--------------|----------------|-------|
| Inference (primary model) | $1.62 | Advanced reasoning, complex tasks and enterprise agents |
| Inference (cascading/triage) | $1.26 | Routine requests, summarization and classification |
| Infrastructure | $2.00 | AWS hosting, orchestration, APIs and observability |
| Data/storage | $0.75 | Chat history, document storage, embeddings and retrieval |
| Human-in-the-loop | $1.50 | Allocated operational support, quality assurance and governance |
| **Total AI COGS** | **$7.13** | **Estimated monthly cost per active user** |


## Packaging Decision

| Category | Feature | Rationale | Packaging |
|----------|---------|-----------|-----------|
| **Leader** | Enterprise AI Chat & Agent Builder | Core value proposition driving adoption and employee-led innovation. | Core platform |
| **Filler** | M365 add-ins, image generation, memory, and productivity tools | Enhance everyday productivity, engagement, and retention. | Bundled |
| **Killer** | Dedicated enterprise agents and high-consumption workflow automation | Deliver significant business value but require additional inference, integrations, engineering, and maintenance. | Usage-based add-on |

**Killer usage** — Estimated below 30% of active users.

**Packaging decision** — Bundle core capabilities and productivity
features. Price dedicated enterprise agents and high-consumption
workloads separately based on complexity and consumption.

**70% rule** — Killer usage is expected to remain below 70%,
supporting an add-on pricing model.


### Cost Assumptions

- 200 requests per active user per month.
- Average request: 2,000 input and 500 output tokens.
- 70% of requests handled by a lightweight model.
- 30% of requests routed to an advanced model.
- Costs are expressed in USD.
- Infrastructure, storage and human oversight costs are illustrative estimates.
- Product development and ongoing engineering investment are excluded.

## Cascading Strategy

**Triage model:** Claude Haiku 4.5 or an equivalent lightweight model.

**Frontier model:** Claude Sonnet 4.6 or an equivalent advanced model.

**Routing rule:** Route routine requests to cost-efficient models.
Escalate complex reasoning, multi-step workflows, and tasks requiring
higher accuracy to advanced models. Apply human review where business
risk requires it.

**Expected cascade ratio:** 70% lightweight / 30% advanced.

**Expected inference cost reduction:** Approximately 47% compared
with routing every request to the advanced model, assuming direct
routing without duplicate inference.

TeddyAI's model-agnostic architecture allows models to be replaced
as pricing, performance, and business requirements evolve.

## Pricing Model

**Model:** Centrally funded enterprise platform with usage-based
cost allocation.

TeddyAI is an internal enterprise product, not a commercial SaaS
offering. Employees receive access without individual subscription
fees, reducing barriers to adoption and experimentation.

- **Core functionality:** Centrally funded by AMA.
- **Personal AI applications:** Included within standard usage limits.
- **Enterprise agents:** Costs attributed to the sponsoring business unit.
- **High-consumption workloads:** Dedicated budgets and usage monitoring.
- **Cost transparency:** Business-unit-level showback through observability.

## Economic Strategy

Maximize business value per dollar invested rather than subscription
revenue. Prioritize initiatives that demonstrate measurable time savings,
operational efficiencies, cost avoidance, or improved service quality.

Scale adoption while reducing marginal cost through model routing,
prompt optimization, caching, and reusable enterprise integrations.

## Success Metrics

- Cost per monthly active user.
- Cost per successful task.
- Cost per enterprise agent execution.
- Business value generated per dollar spent.
- Percentage of requests served by cost-efficient models.
- Quality and reliability maintained after model routing.

## Sources

- [Anthropic Model Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Internal AMA cost and usage data — pending validation.

## Confidence Level

**M — Medium**

The economic model is strategically sound but requires validation
against actual inference consumption, infrastructure costs, routing
accuracy, and realized business value.
