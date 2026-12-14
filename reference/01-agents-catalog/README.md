# Reference: Agents catalog

This is reference material, not a lab — there's no single task to complete or checkpoint to pass. It documents **every agent** visible in this tenant's Perception instance: what each one can access, how it's triggered, and how its permissions are actually implemented under the hood.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Page | Perception > Agents |
| Agents covered | All 8 (7 Active, 1 Ready for setup) |

## The full catalog

<p align="center"><img src="../../assets/screenshots/ref-agents-01-catalog-list.png" alt="Agents catalog list showing Ready for setup section and Agents in use table" width="760"><br><sub><b>Agents catalog</b> — one "Ready for setup" card (AI Risk Investigation Agent) above a searchable, filterable table of agents already in use.</sub></p>

| Agent | Status | Permissions | Plugins | Used by playbooks |
| --- | --- | --- | --- | --- |
| **Attack Investigation Agent** | Active | Security data basics (read); Emails associated with alerts (read); Security Copilot (read) — 3 narrow, all read-only | None | Investigate attack (1 agent) |
| **Detection Authoring Agent** | Active | Raw data - All (read) — one broad permission | None | Protect against a threat (4 agents); Detect emerging threats (2 agents) |
| **Posture Prioritization Agent** | Active | Security data basics (read); Vulnerability management (read); Secure score (read) | None | Protect against a threat (4 agents); Plan for posture remediation (1 agent) |
| **Recon Agent** | Active | Graph API (tenant-wide) + Azure RBAC (subscription-scoped) — see [Lab 5](../../labs/05-identify-attack-paths/README.md) for the two-part model | None | Identify attack paths (1 agent); Assess identity risks (1 agent) |
| **Threat Intelligence Agent** | Active | Security data basics (read) — the simplest footprint of any agent | None | Extract threat intelligence (1 agent); Detect emerging threats (2 agents); Protect against a threat (4 agents) |
| **Web App Pen Test Agent** *(Preview)* | Active | Security Copilot (read) | None | Run web pen test (1 agent); Protect web app (2 agents) — see [Lab 9](../../labs/09-run-web-pen-test/README.md) |
| **Triage Agent** | Active | Security data basics (read); Security Copilot (read); **Alerts (manage)**; emails associated with alerts (read); email metadata (read) — the richest footprint, and the only **write** permission (`manage`) seen on any agent | Microsoft Defender XDR; Microsoft Threat Intelligence — the only agent with actual plugins | Triage alert (1 agent) |
| **AI Risk Investigation Agent** *(Preview)* | Ready for setup | Unknown — no Permissions/Identity panel exists until "Set up" is completed | Unknown | None yet (no playbook can use it until configured) |

## Three worked examples, side by side

<p align="center"><img src="../../assets/screenshots/ref-agents-02-attack-investigation-overview.png" alt="Attack Investigation Agent overview page" width="760"><br><sub><b>Attack Investigation Agent</b> — 3 narrow read permissions, 1 playbook, no plugins.</sub></p>

<p align="center"><img src="../../assets/screenshots/ref-agents-05-posture-prioritization.png" alt="Posture Prioritization Agent overview page" width="760"><br><sub><b>Posture Prioritization Agent</b> — permissions are specifically Vulnerability management and Secure score, matching its job of ranking posture issues by risk.</sub></p>

<p align="center"><img src="../../assets/screenshots/ref-agents-06-threat-intelligence.png" alt="Threat Intelligence Agent overview page" width="760"><br><sub><b>Threat Intelligence Agent</b> — the simplest footprint of all: one read permission, because it mostly reasons over an externally-supplied article rather than tenant data.</sub></p>

## Permissions scale with the job, not with importance

The permission list for each agent is a close match to what it actually needs to do, not a flat default:

- **Threat Intelligence Agent** only reads basic security data — it mostly reasons over an *externally supplied* article, so it doesn't need deep tenant access.
- **Detection Authoring Agent** needs to see raw telemetry across the whole data estate to design a working KQL rule, hence the one broad "Raw data - All (read)" grant.
- **Triage Agent** is the only agent with a **manage**-level permission (`Alerts (manage)`) — because triaging an alert means actually marking it resolved/malicious, not just reading about it.

## The "View access" modal: exact permission strings

Every active agent's Identity section has a **"View access"** link that opens an **Assigned access** panel showing the literal, machine-readable permission strings behind the human-readable list — plus the exact tenant scope they apply to.

<p align="center"><img src="../../assets/screenshots/ref-agents-03-assigned-access-modal.png" alt="Assigned access modal showing exact permission strings and scopes for Attack Investigation Agent" width="760"><br><sub><b>Assigned access, Attack Investigation Agent</b> — scope is a tenant ID with an internal tenant label, permissions are literal strings like <code>microsoft.xdr/secops/securitydata/basics/read</code>.</sub></p>

The permission string format is consistent: **product** (`microsoft.xdr`) / **area** (`secops`) / **resource** / **read or write** (e.g. `read`, `manage`).

## Behind the scenes: every agent is a Unified RBAC role

Clicking **"View role details"** inside the Assigned access modal opens Microsoft Defender's own **Permissions and roles** admin page (`/mtp_roles`) in a new tab — the same screen an admin uses to manage human analyst roles.

<p align="center"><img src="../../assets/screenshots/ref-agents-04-unified-rbac-roles-list.png" alt="Unified RBAC roles list mixing human analyst roles and Perception agent roles, with Detection Authoring Agent role detail panel open" width="760"><br><sub><b>Unified RBAC</b> — 29 roles total in this tenant, mixing ordinary human roles (Super Admin, Tier1 Analysts, EU SOC Analysts, Responder) with one role per Perception agent. The open panel shows Detection Authoring Agent's role: a Role ID, a <b>Security operations: Custom selected</b> permission group, and an Assignments section.</sub></p>

This single list surfaced things the Perception UI itself never showed us:

- **Agents get a role automatically**, before anyone clicks "Set up." We found `Web App Risk Reduction Agent`'s role already present with **0 users, 0 groups** assigned — matching its "Unknown" status and disabled Set up button we found in [Lab 9](../../labs/09-run-web-pen-test/README.md#1-domain-verification-the-real-world-step-1).
- **Perception re-provisions roles over time.** We found multiple separate role entries named `Detection Authoring Agent` and `Threat Intelligence Agent`, dated from September through November 2026 — each a leftover from an earlier reconfiguration, not actively used.
- **Three agent names exist in this RBAC list that never appear anywhere in the Perception app we used:** `Phishing Triage Agent`, `Threat Intelligence Briefing Agent`, and `Security Copilot Playbook Orchestrator Role`. The first mystery resolved itself once we opened the **Triage Agent**'s own Identity section — its Agent ID is literally labeled **"Phishing Triage Agent Agent ID."** Perception's "Triage Agent" display name and its backend "Phishing Triage Agent" identity are the same thing; the other two names remain unexplained, and may belong to a different product surface or an unreleased capability.
- **"MdashAdmins"** exists as a formal role, confirming **Codename MDASH** (the "source-code-aware pen test" option from [Lab 9](../../labs/09-run-web-pen-test/README.md#2-configuring-a-session-required-and-advanced-inputs)) is a real internal initiative with its own admin group, not just a throwaway playbook option.

### The likely (but unconfirmed) setup flow

We never actually clicked "Set up" ourselves — every one we encountered was either disabled for us (no admin permission) or deliberately left alone (to avoid provisioning something real in a shared tenant). Based on the evidence above, the likely flow is:

1. Microsoft ships the agent definition, and Perception **auto-creates its RBAC role shell** in the background — this already exists for `Web App Risk Reduction Agent`, despite it never being set up.
2. An admin clicks **"Set up"**, which assigns that pre-existing role to the agent's own Agentic User identity.
3. The agent's status flips from "Unknown"/"Ready for setup" to **Active**.

This is inference from indirect evidence, not something we watched happen directly.

## Triage Agent: structurally different from every other agent

Every other agent in this tenant is **invoked on demand** — a playbook session starts it, and it stops when the session ends. **Triage Agent is not.**

<p align="center"><img src="../../assets/screenshots/ref-agents-07-triage-agent-top.png" alt="Triage Agent overview showing Pause button, Try it badge, 5 task pills, and automatic session history" width="760"><br><sub><b>Triage Agent's overview</b> — a <b>Pause</b> button instead of the usual "Edit agent," a <b>"Try it"</b> badge, 5 independent task domains (Phishing, Cloud, Identity, Cloud app, Endpoint triage), and a <b>Sessions</b> panel split into <b>Automatic</b> / <b>Manual</b> tabs. The Automatic tab shows dozens of unattended "Completed" runs going back to October — this agent has been triaging alerts on its own the entire time we were running every other lab.</sub></p>

Its **"Supported alerts for automatic runs"** section lets an admin toggle which of the 5 alert categories (email/phishing, cloud, identity, cloud app, endpoint) trigger it automatically — independent of whether it's ever invoked manually through the "Triage alert" playbook we used in [Lab 3](../../labs/03-triage-alert/README.md).

<p align="center"><img src="../../assets/screenshots/ref-agents-08-triage-agent-identity-permissions.png" alt="Triage Agent Identity, Permissions, and Plugins sections" width="760"><br><sub><b>Identity, Permissions, Plugins</b> — Identity is literally labeled "Phishing Triage Agent Agent ID." 5 permissions including the only <b>manage</b>-level grant (<code>Alerts (manage)</code>) of any agent, and the only two actual <b>Plugins</b> (Microsoft Defender XDR, Microsoft Threat Intelligence) we found anywhere in this catalog.</sub></p>

## Three separate permission layers, not one

Putting this together with what [Lab 5](../../labs/05-identify-attack-paths/README.md) found about the Recon Agent, a fully functional Perception agent actually depends on **three independent permission systems**, each granted by a different kind of administrator:

| Layer | Controls access to | Granted by | Where we saw it |
| --- | --- | --- | --- |
| Microsoft Defender Unified RBAC | Alerts, incidents, emails, raw security telemetry | A Defender role admin, via Permissions & roles (`/mtp_roles`) | This document |
| Microsoft Graph API | Entra tenant directory data (service principals, app registrations) | A Privileged Role Administrator, tenant-wide | [Lab 5](../../labs/05-identify-attack-paths/README.md) |
| Azure RBAC | Azure resources (Key Vaults, subscriptions, storage) | An RBAC Administrator, at subscription scope | [Lab 5](../../labs/05-identify-attack-paths/README.md), [Lab 8](../../labs/08-assess-identity-risks/README.md) |

Missing any one of the three produces a different, specific failure — a `AuthorizationFailed` on Azure resources (Lab 5), a disabled "Set up" button (Lab 9's `Web App Risk Reduction Agent`), or an agent that never leaves "Ready for setup" (`AI Risk Investigation Agent`, this document).

## Evidence and limits

We read every active agent's own Overview tab and the Unified RBAC page; we did not independently verify the RBAC role's actual effective permissions against Entra, and we did not click "Set up" on any not-yet-configured agent. The "ghost" agent names (`Threat Intelligence Briefing Agent`, `Security Copilot Playbook Orchestrator Role`) are reported as found, not explained — we could not locate either one anywhere in the Perception UI itself.

---

**Next:** [Reference — Sessions](../02-sessions/README.md)
