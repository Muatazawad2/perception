# Lab 3 — Triage alert

## Goal

Get a verdict on one specific alert from the Triage Agent, then learn why an inconclusive sub-check ("no evidence was found") is not the same as a clean result.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Triage alert |
| Agent | Triage Agent |
| Input | Alert `[alert ID redacted]` — "Email reported by user as malware or phish" |
| Session | `[session ID redacted]` |

## Before you begin

The alert picker showed ten alerts of the same type ("Email reported by user as malware or phish"). We selected the first one in the list — there was nothing that distinguished it as a "right" choice; any of the ten would exercise the same workflow.

## 1. Open the playbook

<p align="center"><img src="../../assets/screenshots/lab-03-step-01-triage-alert-playbook.png" alt="Triage alert playbook details" width="760"><br><sub><b>Playbook details</b> — one agent, an alert required.</sub></p>

## 2. Open a new session and pick an alert

The new session form starts empty. The picker listed ten "Email reported by user as malware or phish" alerts, and we selected the first.

<p align="center"><img src="../../assets/screenshots/lab-03-step-04-alert-selected.png" alt="First alert selected before starting" width="760"><br><sub><b>Alert selected</b> — input chosen, nothing started yet.</sub></p>

## 3. Start once and read the verdict

<p align="center"><img src="../../assets/screenshots/lab-03-step-06-triage-report.png" alt="Triage report with verdict" width="760"><br><sub><b>Triage report</b> — classification and reasoning.</sub></p>

The Triage Agent classified the alert as **False Positive / Non-malicious**, describing a benign corporate demo invitation email with no attachments, where the links resolved to safe 404 pages.

## 4. Expand the activity map and check every sub-task — not just the headline verdict

<p align="center"><img src="../../assets/screenshots/lab-03-step-07-expanded-triage-activity.png" alt="Expanded activity map showing email and IP investigation tasks" width="760"><br><sub><b>Expanded activity</b> — individual investigation tasks behind the verdict.</sub></p>

The activity map showed separate email-investigation and IP-investigation tasks. The email checks supported the benign verdict directly (no attachments, links resolved to 404s). The **IP investigation result said "No evidence was found"** — and the agent's own output explicitly warned that this did **not** prove the entity was benign; the lookup might simply not have run successfully or returned results.

### What this does and does not establish

| Sub-task result | What it actually tells you | What it does not tell you |
| --- | --- | --- |
| Email links resolved to 404 pages | At the time of the check, those specific URLs were not actively serving content. | That the URLs were never malicious, or won't be reactivated later. |
| No attachments found | There was nothing to scan in this message. | Anything about sender reputation or the IP involved. |
| IP investigation: "No evidence was found" | The lookup did not surface a match in whatever source it checked. | That the IP has a clean reputation. A failed, incomplete, or empty lookup looks identical to a genuinely clean result in the output. |

**Key takeaway:** it's easy to misread "no evidence was found" as "this IP has no malicious history." The agent's own caveat says otherwise — treat an inconclusive sub-check as **unknown**, not as a point in favor of the overall verdict. In this run, IP reputation remained genuinely unresolved even though the overall alert verdict was False Positive based on the email evidence alone.

## 5. Understanding "Manual, Event" triggering

A natural follow-up question: does triage ever run automatically, or only when a person starts it?

The playbook list showed the trigger type **"Manual, Event"** for Triage alert. In practice this means: a configured event in the tenant *can* launch this playbook and supply it an alert automatically — but that does **not** mean the Triage Agent continuously monitors or automatically processes every alert that comes in. It only runs when either a person manually starts a session, or a specific pre-configured event condition fires. We did not inspect what event conditions (if any) were actually configured in this tenant, so we can't say how often automatic triggering actually happens here versus in your own environment.

## Small glossary

| Term | Plain meaning |
| --- | --- |
| False positive | The alert was raised, but the activity turned out not to be malicious. |
| Sub-task / activity map | The individual investigation steps an agent performs on the way to a final verdict. |
| Trigger type | What can start a playbook session — manual (a person), event (an automated condition), or both. |

## Evidence and limits

We reviewed the activity map in detail rather than only reading the top-line verdict, which is what surfaced the inconclusive IP result. We did not independently check the IP's reputation through another tool, and we did not inspect the tenant's actual automation rules to see what, if anything, is configured to auto-trigger this playbook.

## Checkpoint

- [x] Selected one alert from a list of ten equivalent choices
- [x] Started exactly one session and let it run to completion
- [x] Read the top-line verdict (False Positive / Non-malicious)
- [x] Expanded the activity map and found the IP investigation returned "No evidence was found"
- [x] Correctly interpreted that result as inconclusive, not as proof the IP is clean
- [x] Checked the playbook list's trigger column and read "Manual, Event" without assuming it means automatic processing

Next: [Lab 4 — Detect emerging threats](../04-detect-emerging-threats/README.md)
