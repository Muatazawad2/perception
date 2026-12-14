# Reference: Playbooks catalog

Reference material, not a lab. This documents **every playbook** in this tenant's Perception instance — both the 10 "Ready to run" ones (7 of which already have dedicated labs in this repo) and the 18 "Requires setup" governance playbooks we chose not to run. It also captures something we didn't expect: **this catalog genuinely changes over time**, including while we were working on this repo.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Page | Perception > Playbooks |
| Snapshot taken | Two points in time, roughly a week apart — see "The catalog actually changes" below |

## Ready to run: 10 playbooks (was 9)

| Playbook | Required inputs | Trigger | Covered by |
| --- | --- | --- | --- |
| Triage alert | Alert | Manual, Event | [Lab 3](../../labs/03-triage-alert/README.md) |
| Protect against a threat | Threat intelligence article (+3 agents) | Manual | [Lab 7](../../labs/07-protect-against-a-threat/README.md) |
| Detect emerging threats | Threat intelligence article | Manual | [Lab 4](../../labs/04-detect-emerging-threats/README.md) |
| Investigate attack | Incident or alert | Manual | [Lab 2](../../labs/02-investigate-attack/README.md) |
| Extract threat intelligence | Threat intelligence article | Manual | [Lab 1](../../labs/01-extract-threat-intelligence/README.md) |
| Identify attack paths | Azure subscription | Manual | [Lab 5](../../labs/05-identify-attack-paths/README.md) |
| Plan for posture remediation | *(none)* | Manual | [Lab 6](../../labs/06-plan-for-posture-remediation/README.md) |
| Assess identity risks | Azure subscription, Managed identity | Manual | [Lab 8](../../labs/08-assess-identity-risks/README.md) |
| Run web pen test | Target domain | Manual | [Lab 9](../../labs/09-run-web-pen-test/README.md) |
| **Protect web app** *(new)* | Target domain | Manual | Not yet — candidate for a future lab |

<p align="center"><img src="../../assets/screenshots/ref-playbooks-03-requires-setup-and-ready-to-run.png" alt="Playbooks page showing the Requires setup card grid and the Ready to run table with Agents, Required inputs, and Trigger columns" width="900"><br><sub><b>The Playbooks page</b> — "Requires setup" cards at top, "Ready to run" table below with an <b>Agents</b> icon column alongside Required inputs and Trigger.</sub></p>

## Requires setup: 18 governance playbooks (was 20)

All 18 remaining playbooks are AI-agent-governance themed — a different focus entirely from the SOC threat-response playbooks above. Grouped by what they actually assess:

| Theme | Playbooks |
| --- | --- |
| Conditional Access readiness | Phishing-resistant authentication (Dev Assessment); Endpoint-agent Conditional Access (Assessment, Dev Assessment); Control high-risk agent access |
| Global Secure Access / network | Block agents from risky networks (Assessment, Dev Assessment); Restrict agent network access |
| Device & runtime protection | Limit local agent access on devices; Assess agent runtime protection |
| Data protection | Assess agent access to sensitive data |
| Discovery & lifecycle | Discover and inventory agents; Evaluate policies for dynamic agent permissions; Identify agent governance gaps |
| Launchers for outcome specifications | Phishing-resistant MFA; Threat-Informed Posture Hardening |
| Guidance-only (no inspection) | AI Protection Setup Guidance |
| AI-specific risk investigation | Investigate & Remediate AI posture risk; Investigate and Fix Anomalous Agent Behaviour |

Every one of these describes itself as read-only by default ("without making changes to your tenant," "the agents do not execute changes") with an optional, explicitly-approved step to actually deploy a policy. We did not run any of them.

## Not all of them are blocked the same way

We found two very different experiences trying to open a "Requires setup" playbook, weeks apart:

<p align="center"><img src="../../assets/screenshots/ref-playbooks-02-discover-inventory-setup-disabled.png" alt="Discover and inventory agents panel showing a disabled Set up button and Unknown agent status" width="900"><br><sub><b>"Discover and inventory agents"</b> — "Set up required," agent status <b>Unknown</b>, and a <b>disabled</b> Set up button (tooltip: "You need admin permissions to manage this agent"). This is the experience we had with most governance playbooks.</sub></p>

<p align="center"><img src="../../assets/screenshots/ref-playbooks-04-anomalous-behaviour-setup-enabled.png" alt="Investigate and Fix Anomalous Agent Behaviour panel showing an enabled Set up button" width="900"><br><sub><b>"Investigate and Fix Anomalous Agent Behaviour"</b> — same "Set up required" banner, but this time the <b>Set up</b> button is <b>enabled</b> for our account (it needs the AI Risk Investigation Agent, the same one marked "Ready for setup" on the main Agents catalog). We deliberately chose not to click it — see below.</sub></p>

Whether "Set up" is clickable depends entirely on which specific agent a playbook needs and whether our account happens to have rights over that particular agent's role — not on the "Requires setup" category as a whole. We left this one alone on purpose: clicking it would likely provision a new agent **tenant-wide** in this shared environment, not just for our account, which is a bigger and less reversible action than running a read-only session.

## The catalog actually changes over time

Comparing our first full catalog read against a second pass roughly a week later, in the same tenant, with no action taken by us in between:

- **"Protect web app" moved from Requires setup to Ready to run.** Its second required agent, **Web App Risk Reduction Agent**, went from "Unknown" status (the ghost role we found with 0 users/groups in [Reference: Agents catalog](../01-agents-catalog/README.md)) to fully active — almost certainly set up by another user sharing this tenant, not by us.
- **"Phishing-resistant authentication (Assessment)"** (the non-Dev variant) disappeared from the catalog entirely — not moved, just gone.
- Net effect: total playbook count went from **29 to 28**, even though Ready to run grew by one.

<p align="center"><img src="../../assets/screenshots/ref-playbooks-05-protect-web-app-fully-enabled.png" alt="Protect web app playbook panel with a fully enabled New session button and full descriptions of both agents" width="900"><br><sub><b>"Protect web app," now fully unlocked</b> — a real, clickable <b>New session</b> button, no setup banner at all. This also gave us the <b>Web App Risk Reduction Agent</b>'s full description for the first time: it turns Pen Test Agent findings into prioritized fixes — code/config changes and WAF rule changes — but "the agent never makes changes on its own and always submits them for your approval before executing them with your permissions." It also "does not support custom input or triggers and works only as part of the 'Protect web app' playbook" — it cannot be invoked standalone.</sub></p>

This is the clearest evidence in this entire repo that Perception's catalog is not a fixed, static product surface — it's live, shared, and changes based on what other people in the tenant (or Microsoft itself, during Public Preview) do, independent of anything we did ourselves.

## Supporting context: the Overview page's own view of playbook usage

The **Perception overview** page (its on-screen title — shown as "Agent HQ" in some internal naming, another instance of this product's naming inconsistency) tracks playbook usage tenant-wide with its own stats and a Sankey diagram:

<p align="center"><img src="../../assets/screenshots/ref-playbooks-01-overview-sankey-waiting-queue.png" alt="Perception overview page showing Waiting for input queue, usage stats, and a Sankey diagram of inputs to playbooks to agents" width="900"><br><sub><b>Perception overview</b> — a "Waiting for input" queue (other users' pending sessions, including one with a Japanese title), usage stats (Sessions 2.58k, Agents used 6/7, <b>Playbooks used 9/29</b> at the time this was captured — matching the original, pre-change catalog count), and a <b>Sankey diagram</b> visualizing which inputs feed which playbooks feed which agents.</sub></p>

## Evidence and limits

We did not run any "Requires setup" playbook, and did not click "Set up" on any agent ourselves. We don't know exactly when "Protect web app" was unlocked or by whom — only that it changed between our two visits. The Overview page's "9/29" stat reflects the catalog's state at an earlier point in time than the "10/28" state documented above.

---

**Next:** [Reference — Insights and governance](../04-insights-and-governance/README.md)
