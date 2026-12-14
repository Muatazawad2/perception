# Lab 10 — Protect web app

## Goal

Run the only two-agent chain in this repo where the second agent's entire job is to turn the first agent's findings into actionable fixes — and watch what happens when that handoff between two AI agents actually breaks.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Protect web app |
| Agents | Web App Pen Test Agent, Web App Risk Reduction Agent |
| Input | Target domain: `webred-juiceshop.net` |
| Session | `[session ID redacted]` |

## Before you begin

This playbook only recently became runnable in this tenant — see [Reference: Playbooks catalog](../../reference/03-playbooks-catalog/README.md) for how we watched it graduate from "Requires setup" to "Ready to run" after another user activated its second agent. It reuses the Web App Pen Test Agent from [Lab 9](../09-run-web-pen-test/README.md), chained into a brand-new agent we'd never seen work before.

## 1. Starting the session

From **Playbooks > Protect web app**, the required input is the same single **Target domain** field as Lab 9. We selected `webred-juiceshop.net` — the domain that worked cleanly last time.

<p align="center"><img src="../../assets/screenshots/lab-10-step-01-playbook-panel-two-agents.png" alt="Protect web app playbook panel showing target domain dropdown with approved domains and sample targets" width="760"><br><sub><b>Playbook panel</b> — same approved-domains dropdown as Lab 9, including the "Sample targets" section (OWASP Juice Shop) that needs no verification.</sub></p>

With the domain selected, both agents and their full descriptions are shown before starting:

<p align="center"><img src="../../assets/screenshots/lab-10-step-02-domain-selected-agents-detail.png" alt="Domain selected with both agents and their descriptions visible, Start session enabled" width="760"><br><sub><b>Both agents, read before starting</b> — Web App Pen Test Agent (the familiar one) and <b>Web App Risk Reduction Agent</b>, whose own description states it "never makes changes on its own and always submits them for your approval before executing them with your permissions."</sub></p>

## 2. A long, genuinely active run

The session opened with a new UI element not seen in any single-agent lab: a dedicated **Summary** panel alongside the chat, plus an **Overview** selector in Contents.

<p align="center"><img src="../../assets/screenshots/lab-10-step-03-session-launched-summary-panel.png" alt="Session launched showing the new Summary panel and Overview contents selector" width="760"><br><sub><b>New layout for multi-agent playbooks</b> — a Summary panel (populated once meaningful progress exists) sits alongside the usual chat transcript.</sub></p>

For a long stretch, the top-level Summary panel showed "No findings to summarize yet" and the session's own "Last activity" timestamp never moved — looking, at a glance, exactly like a stuck session. Clicking **into the specific agent's task detail** told a different story:

<p align="center"><img src="../../assets/screenshots/lab-10-step-04-task-detail-substeps.png" alt="Task detail view showing granular sub-steps like mapping the attack surface, running security tests" width="760"><br><sub><b>Task-level detail</b> — genuine, changing sub-steps ("Mapping the attack surface," then later "Running approved security tests," "Considering security headers," "Planning script execution") proved the agent was actively working, even while the session-level Summary and timestamp looked frozen.</sub></p>

The full run took **roughly 75 minutes**, against roughly 30 minutes of active testing in Lab 9, which is the longest single-session run time we recorded outside Lab 7's overnight session.

## 3. A detour: the second agent's own page, and what MDASH is

While waiting, we checked **Web App Risk Reduction Agent's own page** (reached via "View details" from the playbook panel, since it still doesn't appear in the main Agents catalog list) and found its permissions include **"Execute query actions," "Execute soft actions," and "Execute hard actions"** — the first real write/execute permissions seen on any agent in this repo. (We omit the screenshot, since the page also lists other users' recent sessions.)

While browsing, we also read, without interacting, a session in this shared tenant that had Codename MDASH enabled — something our own run didn't use. We do not reproduce its contents or screenshots. What it taught us in general terms:

- **Codename MDASH appears to be a source-code static-analysis scanner** whose pre-scanned findings are fed to the pen test agent as leads to validate.
- **The task instructions treat scanner output strictly as untrusted data, never as instructions to follow** — a deliberate prompt-injection defense built into the agent's prompt.
- **"Needs input" isn't always an approve/deny gate.** In that session, it was a free-text question about missing evidence for one specific finding — a data-gap request. We did not answer it; it wasn't our session.

Treat "MDASH" as a preview label that may change.

## 4. The result: one agent succeeded, the next one failed outright

<p align="center"><img src="../../assets/screenshots/lab-10-step-05-final-result-handoff-failure.png" alt="Final session summary showing Pen Test Agent succeeded but Risk Reduction Agent failed at report intake" width="760"><br><sub><b>Tasks (2/2) — both show a green checkmark, but that only means both agents finished their turn, not that both succeeded.</b></sub></p>

**Web App Pen Test Agent** completed cleanly: **25 vulnerabilities**, including **2 Critical** findings (CVSS 9.3 each) —

- SQL injection authentication bypass in the login email field.
- **User registration mass assignment that permits self-assigning an administrator role** — not among the headline findings we recorded for Lab 9's run against the same domain. Results vary between runs, and some of that may be classification differences rather than genuinely new discoveries.

Plus 1 High and 21 Medium findings. The risky-action policy again blocked exactly what it promised to: replaying SQL-injection-obtained credentials and chaining into protected admin endpoints.

**Web App Risk Reduction Agent failed immediately** (in 13 seconds):

> "Failed at report intake: the supplied technical report was not readable text, so no remediation case was created, no findings were normalized, no report was rendered, and no WAF actions were prepared or submitted."

This is a genuinely different failure mode than anything else in this repo — not a stale badge, not a permissions gap, but a real **hand-off failure between two chained agents**: the first agent's output wasn't in a format the second agent could consume. 9 output files were still produced (including a "Web Remediation Plan" file, despite the remediation agent's own account of failing to render one — worth treating with the same skepticism as every other output in this repo).

## 5. The badge said "In progress" — a third variant of the same lesson

The session badge in the screenshot above reads **"In progress"**, even though Tasks (2/2) is complete and the Summary describes a finished (if partially failed) outcome. This repo has now documented three ways this badge misleads: stuck on "In progress" after genuine success ([Lab 7](../07-protect-against-a-threat/README.md)), reading "Ended with failures" after genuine success ([Lab 9](../09-run-web-pen-test/README.md)), and now stuck on "In progress" after a genuine (partial) failure.

## What this does and doesn't establish

| It does establish | It does not establish |
| --- | --- |
| The Web App Pen Test Agent found 2 real Critical vulnerabilities in this run, independent of Lab 9's separate findings. | That every "Protect web app" run will hit the same hand-off failure — another session we observed completed its remediation planning without this specific error. |
| Web App Risk Reduction Agent has genuine execute permissions (soft and hard actions), gated behind approval. | That we ever saw it successfully execute, or even successfully produce, a real approved action — our own run never got that far. |
| A green checkmark on a task in "Tasks (N/N)" only means the agent finished its turn. | That the task's actual goal was accomplished — one of our two "completed" tasks failed at its one job. |

## Small glossary

| Term | Plain meaning |
| --- | --- |
| Mass assignment | A vulnerability where an API accepts more fields than intended (e.g., a registration form silently accepting `"role": "admin"`), letting an attacker set values they shouldn't be able to. |
| Report intake | The step where one agent's output file is read and parsed by the next agent in a chain — a brittle point where format mismatches can break the whole pipeline. |
| Hard action / soft action | Risk tiers in this agent's own permission model distinguishing lower-impact changes (soft) from more consequential ones (hard) — both still gated behind human approval here. |

## Evidence and limits

We did not independently re-verify either Critical finding against the live application. We did not attempt to fix, re-run, or work around the Risk Reduction Agent's report-intake failure — we are reporting the failure as observed. We observed one other user's session in this shared tenant without interacting with it, and we deliberately do not publish its contents.

## Checkpoint

- [x] Started "Protect web app" against a domain already proven to work in Lab 9
- [x] Confirmed a stale-looking top-level Summary panel can hide genuine, ongoing task-level progress
- [x] Found Web App Risk Reduction Agent's real permissions, including the first "execute hard actions" grant in this repo
- [x] Learned in general terms what Codename MDASH is, and noted a deliberate prompt-injection defense in how scanner output is handled
- [x] Learned that a "Needs input" state can be a data-gap question, not an approve/deny gate
- [x] Read a real hand-off failure between two chained agents, and distinguished "task finished" from "task succeeded"
- [x] Found a third distinct variant of the stale status-badge lesson that runs through this entire repo

---

This completes all ten labs in this repo.
