# Lab 6 — Plan for posture remediation

## Goal

Get a risk-ranked, tenant-wide remediation plan from the Posture Prioritization Agent — the one playbook in this repo with no specific input to choose — and learn why a mid-run "failed" status is not always the final answer.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Plan for posture remediation |
| Agent | Posture Prioritization Agent |
| Input | None — this playbook requires no specific input |
| Sessions | `[session ID redacted]` (first run), `[session ID redacted]` (retry) |

> No screenshots were captured for this lab — we were following the session purely through its activity log and output panel in real time, and didn't pause to screenshot checkpoints the way we did in other labs.

## Before you begin

This is the only playbook in this repo you can start without choosing anything first — it simply runs against the tenant's own posture data. The prompt it ran with: *"Analyze my attack surface and prioritize the most critical remediation actions based on risk, asset criticality, exploitability, and reachability."*

## 1. The first run: a misleading mid-flight failure message

We started a session and watched its activity log directly rather than only checking the top status badge. Over roughly 17 minutes, the agent worked through multiple investigation streams in parallel — covering internet-facing cloud/data services; Kubernetes, containers, VMs, and exploitable workloads; and AI-agent ownership, autonomy, secrets, and blast-radius risk — explicitly stating it was waiting on the slowest of those streams ("AI agent identity and secret exposure") before finalizing anything.

At around the 17-minute mark, the session's output panel displayed: *"We couldn't generate Posture Prioritization report. Something went wrong while running the analysis. Try running the playbook again. No tenant posture evidence was collected or interpreted."*

**This message turned out to be wrong.** Checking the same session again later (the next day) showed its status had changed to **Completed**, with a full report actually present: an **Attack Surface Prioritization Report** with 10 ranked remediation actions, led by AI agents whose owners appear compromised and by exposed management/network paths on vulnerable cloud VMs. The agent had kept working in the background the entire time; the "something went wrong" message was a stale or premature UI state, not the agent's actual final outcome.

## 2. The retry: a second, independent, equally valid run

Because we'd already acted on the apparent failure by starting a second session (`[session ID redacted]`) before discovering the first one had actually succeeded, we ended up with two completed runs against the exact same question and tenant state.

The retry also completed successfully, producing its own report — a **"Posture Top Actions"** assessment with **12** prioritized items this time, covering the same broad categories: exposed management access on cloud VMs, exposed credentials, unauthenticated public apps, container and Kubernetes hardening, AI-agent ownership and secret risk, and over-broad DevOps service connections. (Specific findings and counts from the shared demo tenant are intentionally omitted.)

### Comparing the two runs

| | First run | Retry |
| --- | --- | --- |
| Report name | Attack Surface Prioritization Report | Posture Top Actions |
| Item count | 10 | 12 |
| Top priority | AI-agent owner compromise | Internet/management exposure on vulnerable VMs |
| Overlapping themes | Exposed VMs, exposed credentials, AI-agent risk, Kubernetes exposure, public app authentication — present in both |

**This is the central lesson of this lab: two independent runs against identical input produced overlapping but not identical results** — different item counts, different exact wording, a different #1 priority. This is expected behavior for LLM-driven synthesis over the same evidence, not a bug or inconsistency to be alarmed by. It does mean a single run's exact ranking shouldn't be treated as the one true authoritative order — the overlapping themes across runs are the more trustworthy signal than any single run's precise list.

## Small glossary

| Term | Plain meaning |
| --- | --- |
| Investigation stream | One parallel line of evidence-gathering the agent runs before synthesizing a final report. |
| Stale UI state | A displayed status (like "failed") that no longer reflects what's actually happening or has happened server-side. |

## Evidence and limits

We did not act on either report's recommendations — no AI agents were blocked, no VMs were restricted, no credentials were rotated, and no service connections were changed. Both reports explicitly caveat that confirmed recommendation-to-asset matches are not proof of active exploitation.

## Checkpoint

- [x] Started a no-input session and read its activity log in real time rather than only the final status badge
- [x] Observed a mid-run "failed" message and later confirmed, by re-checking, that it was stale/incorrect
- [x] Compared two independent completed runs against the same question and found overlapping but non-identical results
- [x] Did not treat either report's exact ranking as a single authoritative source of truth
- [x] Did not act on any recommendation from either report

Next: [Lab 7 — Protect against a threat](../07-protect-against-a-threat/README.md)
