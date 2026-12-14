# Reference: Insights and governance

Reference material, not a lab. "Insights" has two sub-pages with completely different characters: **"AI estate & risk"**, which is still blocked in this tenant, and **"Agent activity"**, which is fully populated with genuinely useful tenant-wide performance data we hadn't fully explored until now.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Pages | Perception > Insights > AI estate & risk; Perception > Insights > Agent activity |

## AI estate & risk: still blocked, and now simpler

<p align="center"><img src="../../assets/screenshots/ref-insights-01-ai-estate-risk-blocked.png" alt="AI estate and risk page showing only a Tenant is not onboarded banner" width="900"><br><sub><b>AI estate & risk (Preview)</b> — unchanged in substance from our first visit weeks earlier: <b>"Tenant is not onboarded."</b> What <i>has</i> changed is the page itself — it used to render a full dashboard skeleton (Estate snapshot, Agent protections, Risks across agents, Agent lifecycle risks cards) underneath this banner; now it shows nothing but the banner. Another small sign this product is actively being simplified during Public Preview.</sub></p>

In plain terms, this page is meant to be a governance dashboard tracking an organization's entire AI agent inventory and risk posture — not just Perception's own agents. It requires a separate "AI estate" onboarding step this tenant has never completed, which is also why none of the 18 governance playbooks in [Reference: Playbooks catalog](../03-playbooks-catalog/README.md) can fully run here.

## Agent activity: the performance table we'd only glimpsed before

Clicking **"Agent activity"** actually navigates to the same page we call **"Perception overview"** on-screen — its browser tab title is literally **"Agent HQ,"** yet another instance of this product using different names for the same page depending on where you look. Scrolling down from the top stats reveals a table we'd only seen a corner of, right back when we first started exploring beyond the 7 core labs.

<p align="center"><img src="../../assets/screenshots/ref-insights-02-agent-performance-table.png" alt="Agent and playbook performance table, Agents tab, showing Task success, Approvals granted, and Automatic start columns" width="900"><br><sub><b>Agent and playbook performance — Agents tab.</b> Task success ranges from 93.2% (Threat Intelligence Agent) down to 28.6% (<b>Web App Risk Reduction Agent</b>, which already has real data despite being newly activated per <a href="../03-playbooks-catalog/README.md">Reference: Playbooks catalog</a>). <b>Approvals granted</b> shows directional trend arrows — Recon Agent trending down (74% ↓), Web App Pen Test Agent trending up (86% ↑). Triage Agent shows all dashes, consistent with its fundamentally different always-on operating model documented in <a href="../01-agents-catalog/README.md">Reference: Agents catalog</a>.</sub></p>

A **Playbooks** tab shows the same three metrics, grouped by playbook instead of agent:

<p align="center"><img src="../../assets/screenshots/ref-insights-03-playbook-performance-table.png" alt="Playbook performance table showing Session success, Approvals granted, and Automatic start per playbook" width="900"><br><sub><b>Playbook performance.</b> Most playbooks sit between 58% and 100% session success. <b>"Plan for posture remediation" shows exactly 0%</b> — tenant-wide, not just in our own run.</sub></p>

### What "0%" on Plan for posture remediation actually confirms

We clicked each column's info icon to get Microsoft's own definitions, rather than guess:

<p align="center"><img src="../../assets/screenshots/ref-insights-04-session-success-tooltip.png" alt="Tooltip defining Session success as percent of sessions that completed successfully or was manually stopped" width="500"><br><sub><b>Session success:</b> "% of sessions that completed successfully <b>or was manually stopped</b>."</sub></p>

<p align="center"><img src="../../assets/screenshots/ref-insights-05-approvals-granted-tooltip.png" alt="Tooltip defining Approvals granted as in-session requests for approvals that were granted by users" width="500"><br><sub><b>Approvals granted:</b> "In-session requests for approvals that were granted by users" — this is the tenant-wide aggregate of the exact approval gate documented in <a href="../../labs/09-run-web-pen-test/README.md">Lab 9</a>.</sub></p>

<p align="center"><img src="../../assets/screenshots/ref-insights-06-automatic-start-tooltip.png" alt="Tooltip defining Automatic start as percent of sessions that were started automatically" width="500"><br><sub><b>Automatic start:</b> "% of sessions that were started automatically."</sub></p>

This makes the 0% far more telling than it first appears. "Session success" is a generous metric — it counts a session as a success even if a human simply gave up and stopped it manually. For "Plan for posture remediation" to still show **0%** means that, across every single recorded session of this playbook in the entire tenant, not one was ever recorded as completed *or* manually stopped. This independently corroborates, at full tenant scale, exactly what [Lab 6](../../labs/06-plan-for-posture-remediation/README.md) found with a single run: a stale "failed" message on a playbook that was, in our own case, actually still working underneath.

## Evidence and limits

We did not verify these percentages against raw session counts ourselves — we're reporting the aggregate stats and their official definitions as displayed. We don't know how many total sessions of "Plan for posture remediation" these statistics are drawn from, only that none of them registered as success by Microsoft's own definition.

---

**Next:** [Reference — New Chat](../05-new-chat/README.md)
