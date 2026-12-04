# Data Flywheel Map

**Product** — TeddyAI, an internal enterprise agent platform. **Starting workflow** — employee onboarding.

Scores reflect the current prototype. The improvements below are pilot hypotheses.

## Flywheel Loops

| Loop | What It Measures | Score 1 | Score 5 | Score |
|------|------------------|---------|---------|-------|
| **Correction** | Do reviewer edits improve future runs? | No capture | Automated improvement | **2/5** |
| **Preference** | Does the agent learn team preferences? | Stateless | Deep personalization | **2/5** |
| **Domain Context** | Does one workflow improve adjacent workflows? | Siloed | Cross-domain transfer | **2/5** |
| **Network** | Does one team’s usage improve outcomes for another? | Isolated | Strong network effects | **1/5** |

### Correction Loop — 2/5

**What we capture today** — Approve or decline decisions in the browser’s run history. Reviewer edits and reasons are not collected in a reusable form.

**How it compounds** — Record why a reviewer corrects a task, owner, or due date. Turn validated corrections into rules or test cases and measure repeat errors on fresh hires.

### Preference Loop — 2/5

**What we capture today** — Explicit app settings, including delivery audience and local instructions.

**How it compounds** — Let teams adopt recurring reviewer choices as editable defaults, such as who receives a plan or when a check-in is due.

### Domain Context Loop — 2/5

**What we capture today** — The onboarding run draws on fictional People Ops, IT, and Learning records. Run outcomes do not update those sources.

**How it compounds** — Reuse an approved rule for role-based access in onboarding and internal transfers. Test both workflows with the same policy change.

### Network Loop — 1/5

**What we capture today** — Custom apps and runs stay in the current browser. Another team cannot benefit from those runs.

**How it compounds** — Publish approved templates and rules to a permissioned catalog so a second team can reuse them without seeing the first team’s employee records.

**Total Flywheel Score** — **7/20**  
**Weakest Loop** — Network.  
**Fix for weakest loop** — Pilot one shared onboarding template with two teams. Track whether the second team needs less setup and makes fewer repeat corrections after adopting the first team’s approved rules.

---

## Encroachment Threat Assessment

Time and percentages are scenario estimates. Each percentage is the share of onboarding coordination time savings a competitor could capture on its own. The estimates overlap.

### 1. Platform Encroachment

**Attacker** — Microsoft Copilot Studio.  
**Vector** — A reusable onboarding agent published through an existing Microsoft 365 catalog could spread quickly across teams. [Microsoft 365 agents admin guide](https://learn.microsoft.com/microsoft-365/copilot/agent-essentials/m365-agents-admin-guide)  
**Time-to-threat** — 0–6 months for a team already using Microsoft 365.  
**Value at risk** — **40%**, mainly routine coordination and plan drafting.

### 2. Vertical Competitor

**Attacker** — ServiceNow HR Service Delivery.  
**Vector** — Run onboarding directly through HR cases and cross-department lifecycle workflows. [ServiceNow Lifecycle Events](https://www.servicenow.com/docs/r/employee-service-management/lifecycle-events/using-lifecycle-events.html)  
**Time-to-threat** — 3–9 months if the organization already uses the HR platform.  
**Value at risk** — **30%**, mainly task routing, status tracking, and approvals.

### 3. Adjacent Expansion

**Attacker** — Cohere North.  
**Vector** — Extend private enterprise search into onboarding agents that use approved internal sources. [Cohere North](https://cohere.com/north)  
**Time-to-threat** — 6–12 months, subject to deployment and source access.  
**Value at risk** — **25%**, mainly finding policies and drafting plans from them.

---

## 90-Day Encroachment Plan

*Simulated attacker scenario for the partner exercise.*

**Attacker** — Microsoft Copilot Studio.  
**Attack vector** — Exploit TeddyAI’s weak network loop by giving teams an onboarding template they can share and adapt through a catalog they already use.  
**Weeks 1–4** — Release a template that drafts a first-week plan using approved Microsoft 365 sources and routes it to a manager for review.  
**Weeks 5–8** — Recruit one People Ops team to pilot it and share its template with hiring managers in Teams.  
**Weeks 9–12** — Make the template part of standard onboarding and let other teams adopt it with their existing permissions and approvers.  
**Defense** — Publish TeddyAI’s approved onboarding template to two teams and reuse validated exceptions across their runs. Compare both agents on 10 matched cases using the same approved sources and permissions. Require at least 30% less prep and review time against the manual baseline, at least 9 of 10 plans ready without material edits, and zero approval bypasses. Test whether the shared rules reduce repeat errors for the second team.
