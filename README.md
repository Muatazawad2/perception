# Project Perception Labs

Hands-on study notes from running every ready-to-run Microsoft Project Perception playbook in a prepared demo tenant (Limited Public Preview), and reading each output critically instead of trusting it.

**The thesis: when a Perception agent finishes, your job starts. Completed does not mean verified, a status badge is not the state of the work, and a quiet result is not a clean one.**

Ten labs build that case one failure mode at a time, from a miscounted indicator list to an agent hand-off that breaks outright. Every lab separates *what we observed* from *what that does not establish*.

## Start here

- **Day-one lab:** [Lab 9 — Run web pen test](labs/09-run-web-pen-test/README.md). Its sample targets (OWASP Juice Shop) need no domain verification, so you can run it in any tenant with the agent active.
- **Core path:** Labs 1, 3, 4, 5, then 9. Together they cover the main ideas: reading a report critically, inconclusive vs. clean, a human check on proposed detections, permission boundaries, and live safety controls.
- **The rest is depth:** Labs 2, 6, 7, 8 and 10 apply the same ideas to other playbooks.
- **Run times:** we did not time every lab consistently. Each lab records what we observed, and longer runs (Labs 7 and 10) are noted there.

## The labs

| Lab | Agents | Key lesson |
| --- | --- | --- |
| [1 — Extract threat intelligence](labs/01-extract-threat-intelligence/README.md) | Threat Intelligence | A completed report still needs review; its own indicator count was wrong. |
| [2 — Investigate attack](labs/02-investigate-attack/README.md) | Attack Investigation | Retrieved evidence is not freshly-run hunting. |
| [3 — Triage alert](labs/03-triage-alert/README.md) | Triage | An inconclusive lookup is not a clean one. |
| [4 — Detect emerging threats](labs/04-detect-emerging-threats/README.md) | Threat Intelligence + Detection Authoring | A "completed" check hid a task that produced nothing; "ready to deploy" rules still needed manual testing. |
| [5 — Identify attack paths](labs/05-identify-attack-paths/README.md) | Recon | A coverage gap (missing Azure RBAC) is not "no attack paths." |
| [6 — Plan for posture remediation](labs/06-plan-for-posture-remediation/README.md) | Posture Prioritization | A false failure message; two runs gave overlapping but different rankings. |
| [7 — Protect against a threat](labs/07-protect-against-a-threat/README.md) | All four, chained | The four-agent chain held together while the badge stayed "In progress." |
| [8 — Assess identity risks](labs/08-assess-identity-risks/README.md) | Recon, one identity | A narrow scope can give a believable "low impact" result. |
| [9 — Run web pen test](labs/09-run-web-pen-test/README.md) | Web App Pen Test | The safety model: verification, approval gate, risky-action policy. |
| [10 — Protect web app](labs/10-protect-web-app/README.md) | Pen Test + Risk Reduction | A hand-off between two agents failed outright. |

## Lessons index

The same lessons recur across labs. Use this to jump to the evidence, or see [Findings for the product team](FINDINGS.md) for the product behaviors in one place.

| Lesson | Where it shows up |
| --- | --- |
| Completed does not mean verified | Labs [1](labs/01-extract-threat-intelligence/README.md), [2](labs/02-investigate-attack/README.md), [3](labs/03-triage-alert/README.md), [4](labs/04-detect-emerging-threats/README.md) |
| The status badge is not the state of the work | Labs [4](labs/04-detect-emerging-threats/README.md), [6](labs/06-plan-for-posture-remediation/README.md), [7](labs/07-protect-against-a-threat/README.md), [9](labs/09-run-web-pen-test/README.md), [10](labs/10-protect-web-app/README.md) |
| A coverage gap or inconclusive lookup is not a clean result | Labs [3](labs/03-triage-alert/README.md), [5](labs/05-identify-attack-paths/README.md) |
| Agent identities need their own grants | Labs [5](labs/05-identify-attack-paths/README.md), [8](labs/08-assess-identity-risks/README.md), [Agents catalog](reference/01-agents-catalog/README.md) |
| Results vary between runs | Labs [6](labs/06-plan-for-posture-remediation/README.md), [10](labs/10-protect-web-app/README.md) |
| Agent hand-off failure | Lab [10](labs/10-protect-web-app/README.md) |
| Safety controls under live traffic | Lab [9](labs/09-run-web-pen-test/README.md) |

## Reference

Documents that go beyond a single lab: no checkpoint, just documented findings from our own exploration.

| Document | Covers |
| --- | --- |
| [Agents catalog](reference/01-agents-catalog/README.md) | The agents' permissions and plugins, and the Unified RBAC roles behind them. |
| [Sessions](reference/02-sessions/README.md) | Kanban and list views, the five status values, and a session caught mid-"Stop." |
| [Playbooks catalog](reference/03-playbooks-catalog/README.md) | Ready-to-run and Requires-setup playbooks, and how the catalog changes over time. |
| [Insights and governance](reference/04-insights-and-governance/README.md) | The AI estate & risk page and the agent/playbook performance tables. |
| [New Chat](reference/05-new-chat/README.md) | The conversational entry point and how it routes into playbooks. |
| [Billing and usage](reference/06-billing-and-usage/README.md) | What the free-preview banner means and the access walls behind its links. |

## Prerequisites

- Authorized access to a Microsoft Defender tenant with **Project Perception** enabled (Limited Public Preview).
- At least one configured agent, and permission to start playbook sessions.
- Awareness of the tenant's session-creation rules and usage/billing terms.
- Labs 5 and 8 also depend on the Recon Agent's identity holding Azure RBAC on the subscription you pick, so they may behave differently in your tenant.
- Labs 1, 4 and 7 use threat articles that may not exist in your tenant. Expect a different article and different output.

## Safety notes

- A shared Perception session can be visible to other users in the tenant. No secrets or private customer data went into any session here.
- A private repo does not preserve Microsoft sensitivity labels or authorize sharing internal material on its own. Screenshots were redacted, but some still contain licensed threat-intelligence content; get sharing review before this goes beyond the author.
- "Completed" means the agent finished executing, not that every finding was verified. Each lab says what it did and did not confirm.
- The labs do not deploy detection rules, block indicators, run reconnaissance against production systems, or change tenant settings. **The exceptions are [Lab 9](labs/09-run-web-pen-test/README.md) and [Lab 10](labs/10-protect-web-app/README.md)**, which send real attack traffic, but only at an intentionally vulnerable training target (OWASP Juice Shop).

## Repo layout

```
labs/                 One folder per lab, each with its own README
reference/            Platform deep-dives that aren't labs
assets/screenshots/   Screenshots, redacted before commit
```

## Public references

- [Introduction to Project Perception](https://learn.microsoft.com/en-us/training/modules/project-perception-agentic-security-introduction/)
- [Get started](https://learn.microsoft.com/en-us/security/agentic-security/agentic-security-get-started)
- [Threat Intelligence Agent](https://learn.microsoft.com/en-us/security/agentic-security/threat-intelligence-agent)
- [Recon Agent](https://learn.microsoft.com/en-us/security/agentic-security/recon-agent)
- [Threat analytics](https://learn.microsoft.com/en-us/defender-xdr/threat-analytics)

## Disclaimer

This is a personal project I maintain in an individual capacity. It is **not an official Microsoft product** and is not endorsed, reviewed, or supported by Microsoft. All opinions, code, and content here are my own and do not represent the views of my employer. Provided **"as-is"**, with no warranty — use at your own risk.
