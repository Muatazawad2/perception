# Lab 2 — Investigate attack

## Goal

Hand one selected incident to a single agent, get back a full attack story and verdict, then learn exactly which parts of that verdict came from re-run evidence versus retrieved/delegated evidence.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Investigate attack |
| Agent | Attack Investigation Agent |
| Input | Incident (ID redacted) — "Malicious Domain linked to _ detected in Proxy logs" |
| Session | `[session ID redacted]` |

## Before you begin

A commonly-referenced training incident for this playbook was not available in this tenant. The incident picker is tenant-specific — don't expect a specific example incident ID to exist in your own environment. We selected whatever real incident the picker actually offered.

## 1. Open the playbook

From Perception, open **Investigate attack**. This playbook uses one agent — the Attack Investigation Agent — and requires an incident or alert as input.

<p align="center"><img src="../../assets/screenshots/lab-02-step-01-investigate-attack-playbook.png" alt="Investigate attack playbook details" width="760"><br><sub><b>Playbook details</b> — one agent, incident/alert required.</sub></p>

## 2. Open a new session and pick an incident

The picker showed whatever incidents actually existed in this tenant at the time — not a fixed training catalog.

We selected **one incident ("Malicious Domain linked to … detected in Proxy logs")**.

<p align="center"><img src="../../assets/screenshots/lab-02-step-04-incident-selected.png" alt="Incident selected before starting" width="760"><br><sub><b>Incident selected</b> — input chosen, nothing started yet.</sub></p>

## 3. Start once and monitor

Select **Start session** once.

<p align="center"><img src="../../assets/screenshots/lab-02-step-06-agent-triage-progress.png" alt="Attack Investigation Agent progress during the run" width="760"><br><sub><b>Agent progress</b> — triage running for representative incident alerts before the final report drafts.</sub></p>

<p align="center"><img src="../../assets/screenshots/lab-02-step-07-session-completed.png" alt="Session completed with one agent and outputs" width="760"><br><sub><b>Session completed</b> — Attack Investigation Agent finished, Summary and Report outputs produced.</sub></p>

## 4. Read the verdict

<p align="center"><img src="../../assets/screenshots/lab-02-step-08-report-verdict.png" alt="Investigation report verdict" width="760"><br><sub><b>Report verdict</b> — Incident Classification: False Positive, Not malicious, High confidence.</sub></p>

The report's verdict and summary:

| Field | Value |
| --- | --- |
| Incident Classification | False Positive |
| Incident Determination | Not malicious |
| Confidence | High |
| Trigger | Repeated Microsoft Sentinel proxy threat-intelligence match alerts for HTTPS traffic to `ecs[.]office[.]com:443` |
| Why classified malicious originally | The triggering threat-intelligence indicator had **null confidence** and a raw name suggesting it was erroneous or test-like, causing benign Microsoft service traffic to be classified as malicious |

### What this does and does not establish

| What we observed | What it does not establish |
| --- | --- |
| The report attributes the false trigger to a specific, named indicator with null confidence. | That this indicator has actually been reviewed, disabled, or removed from the tenant's threat-intelligence platform. |
| The report describes the destination traffic as going to a legitimate Microsoft service endpoint. | That every historical alert referencing this indicator was equally benign. |
| The agent reached a High-confidence verdict. | That "High confidence" from the agent is equivalent to independently re-verified ground truth. |

## 5. Expand the investigation activity

Opening the full activity log shows what evidence the agent actually used.

<p align="center"><img src="../../assets/screenshots/lab-02-step-09-expanded-investigation-activity.png" alt="Expanded investigation activity showing agent tool calls" width="760"><br><sub><b>Expanded activity</b> — the agent's step-by-step evidence gathering.</sub></p>

**Important finding: this run did not execute fresh Advanced Hunting/KQL queries.** On follow-up, the agent confirmed it retrieved incident evidence using `get_incident`, reviewed the Sentinel scheduled-rule query and results already embedded in the alert telemetry, and used delegated triage findings — without producing raw query output of its own. No tenant-wide hunt was run as part of reaching this verdict.

This matters because "the agent investigated and found no malicious activity" can mean two different things: *it ran queries across the tenant and found nothing*, or *it reviewed evidence that was already attached to the incident*. This run was the second kind.

## Small glossary

| Term | Plain meaning |
| --- | --- |
| Incident | A grouped set of related alerts Microsoft Defender correlates together. |
| Threat-intelligence match alert | An alert fired because observed traffic matched an indicator on a watchlist, not because of behavioral analysis. |
| Null confidence (on an indicator) | The indicator's reliability/confidence score was never set — not the same as a confirmed-low-risk score. |
| Delegated triage findings | Evidence summarized by another process or sub-agent, reused here rather than independently re-derived. |

## Evidence and limits

The agent's own activity log is the most reliable record of what it actually did — read it, don't just read the final verdict summary. A clean-looking verdict can still be built entirely from retrieved evidence rather than a fresh, independent hunt.

We did not independently verify the indicator's current status in the tenant's threat-intelligence platform, did not disable or modify the indicator, and did not run our own hunting query to confirm the traffic pattern described in the report.

## Checkpoint

- [x] Selected one real incident from the tenant's own picker (not a fixed training ID)
- [x] Started exactly one session and let it run to completion
- [x] Read the verdict, classification, and confidence level
- [x] Expanded the full activity log and identified that no fresh hunting query was run
- [x] Distinguished "retrieved/delegated evidence" from "independently re-verified evidence"
- [x] Did not disable, modify, or act on the named indicator based on this report alone

Next: [Lab 3 — Triage alert](../03-triage-alert/README.md)
