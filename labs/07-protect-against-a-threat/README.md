# Lab 7 — Protect against a threat

## Goal

The capstone lab: chain all four specialist agents used across this repo — Threat Intelligence, Recon, Detection Authoring, and Posture Prioritization — against one threat article in a single session, and watch a session's top-level status badge stay wrong for hours while the real work finishes underneath it.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Protect against a threat |
| Agents | Threat Intelligence, Recon, Detection Authoring, Posture Prioritization (all four, chained) |
| Input | [article title redacted — licensed threat-analytics content] |
| Session | `[session ID redacted]` |

## Before you begin

This playbook picks up the same four specialist agents exercised individually in Labs 1, 4, 5, and 6 and chains them into one pipeline. It started one evening and its reports were last updated the next morning, so the wall-clock span includes an overnight gap. We did not record active time per agent, except that the Recon Agent reported 9 min 9 sec. Treat Lab 7 as the longest-running lab in this repo, but not as a precise duration.

## 1. Pick a threat article relevant to what you've already found

Out of the available threat profiles, we chose one (title redacted) deliberately — it lines up with findings from earlier labs (Lab 5's Recon run showed a large service principal estate; Lab 6's posture run flagged an exposed credential), making it easier to connect this run's results to everything observed so far.

## 2. The task plan, and the first agent's findings

<p align="center"><img src="../../assets/screenshots/lab-07-step-progress-overview-summary.png" alt="Session overview showing the four-agent task plan and Threat Intelligence Agent's key findings" width="760"><br><sub><b>Task plan</b> — Threat Intelligence → Recon → Detection Authoring → Posture Prioritization, all four queued at the start. The Threat Intelligence Agent's key findings were already visible in the summary panel; we black out that text because it derives from licensed threat-analytics content.</sub></p>

The Threat Intelligence Agent's report named four specific suspicious IP addresses (withheld here, since they come from licensed threat-analytics content) and recommended investigating service principal sign-ins from them, rotating exposed credentials, and reviewing Key Vault/storage/Graph access.

## 3. Watching the remaining agents work

<p align="center"><img src="../../assets/screenshots/lab-07-step-progress-recon-agent.png" alt="Recon Agent mid-run, started read-only discovery" width="760"><br><sub><b>Recon Agent</b> — early in its run, having just started read-only discovery across the visible tenant and accessible Azure subscriptions.</sub></p>

<p align="center"><img src="../../assets/screenshots/lab-07-step-progress-detection-authoring-agent.png" alt="Detection Authoring Agent working through its PLAN sub-steps" width="760"><br><sub><b>Detection Authoring Agent</b> — deep in its PLAN stage, visibly working through sub-tasks like reading prioritization/design rubrics, confirming candidate telemetry tables, and resolving event discriminators.</sub></p>

Checking back periodically over an overnight gap, we watched the Detection Authoring Agent's own sub-task list advance in real time — PLAN dispatch, candidate selection, AUTHOR pass writing each candidate's KQL one at a time, manifest materialization, an overlap check, and finally per-candidate noise measurement and tuning, run sequentially for each of its 8 candidates in turn.

## 4. The session badge said "In progress" — even after every agent had finished

<p align="center"><img src="../../assets/screenshots/lab-07-step-final-detection-report.png" alt="Session showing In progress status badge despite all four agents completed" width="760"><br><sub><b>Look closely at the top of this screenshot:</b> the session status badge still reads <b>"In progress,"</b> while <b>Agent activity (4/4)</b> in the right-hand panel shows every one of the four agents completed, and all four output reports — Detection Report, Prioritization Response, Reconnaissance Report, Vulnerability Report — are already present and open. (Report text is blacked out because it derives from licensed threat-analytics content.)</sub></p>

This is the clearest example in this entire repo of why you cannot trust a session's top-level status badge alone. By every meaningful measure — agent completion count, and real report content — this session was done. The badge disagreed. Always check **Agent activity (N/N)** and the actual Outputs list before concluding a session is still running or has failed.

## 5. What each completed agent actually produced

**Recon Agent** (completed in 9 min 9 sec): scope covered the visible Entra tenant plus **2 accessible Azure subscriptions** — notably more than Lab 5's single-subscription attempt, where subscription access had been denied entirely (see the note in [Lab 5](../05-identify-attack-paths/README.md) on why this is likely subscription-specific). It collected thousands of evidence records, found hundreds of applications with credential metadata (**no credential values retrieved**), and captured app-role assignments, OAuth grants, and Azure RBAC assignments, and inventoried Key Vaults, Storage Accounts, AI/Cognitive accounts, container apps, and VMs. It also found resources with attached identities but explicitly did **not** launch path analysis, because this unattended run had more than 20 possible starting points and no single confirmed anchor to analyze from. (Exact counts from the shared demo tenant are omitted.) It stated plainly that the threat-intelligence report was used only as optional context, not as evidence of compromise — and that no secrets, sign-in events, PIM eligibility data, or object values were collected, and nothing was modified.

**Detection Authoring Agent**: organized the findings into **8 behavior clusters** and proposed **8 detections** — explicitly explaining why some clusters needed two or three separate candidates each (for example, one cluster needed both a failure-to-success credential-guessing candidate and a separate successful sensitive-resource fan-out candidate, because they cover genuinely different attack patterns). The final package covered **12 of 17 identified MITRE ATT&CK techniques (71%)** and fully addressed 4 of 5 kill-chain phases. It explained, technique by technique, why the other 5 weren't tagged — mostly because the required source telemetry or join key wasn't confirmed — and explicitly deferred one technique as "too low-confidence to action."

<p align="center"><img src="../../assets/screenshots/lab-07-step-final-prioritization-response.png" alt="Posture Prioritization Agent's final report, Prioritization Response" width="760"><br><sub><b>Posture Prioritization Agent's output</b> — a threat-specific posture assessment, not the generic tenant-wide sweep from Lab 6.</sub></p>

**Posture Prioritization Agent**: unlike Lab 6's generic, no-input sweep, this run's posture assessment was scoped specifically to the stolen-credential threat just analyzed. Its top priority: a storage access-method weakness exposing sensitive data after an application credential compromise — recommending the weaker access method be disabled in favor of Microsoft Entra-authenticated, role-based access. It explicitly caveated that the evidence verifies current recommendation-to-asset membership, but does **not** prove every selected asset was actually accessed by the threat actor, or that every backend app has the inferred downstream permission.

## Small glossary

| Term | Plain meaning |
| --- | --- |
| Path analysis | The Recon Agent's deeper attack-path mapping from a specific starting identity or asset — skipped here because no single confirmed anchor existed. |
| Behavior cluster | A grouping of related attacker techniques the Detection Authoring Agent treats as one detection-design unit. |
| Kill-chain phase | A stage in an attack's overall progression (for example Initial Access, Execution, Discovery, Collection). |

## Evidence and limits

No detection rule was saved or enabled, no Azure or Entra resource was modified, and no recommendation from either the Detection Authoring or Posture Prioritization output was acted on. The four suspicious IP addresses named in the Threat Intelligence report were not independently investigated outside this session.

## Checkpoint

- [x] Selected a threat article that connected to findings from earlier labs rather than an arbitrary one
- [x] Watched the four-agent chain progress through its task plan over several hours
- [x] Found and correctly interpreted a session whose top status badge said "In progress" while Agent activity showed 4/4 complete with all four outputs present
- [x] Read what each of the four agents actually produced, and what each one explicitly said it did not do or could not confirm
- [x] Compared this run's threat-specific posture assessment against Lab 6's generic one
- [x] Did not save, enable, or act on any proposed detection rule or remediation recommendation

---

This completes the core four-agent SOC workflow arc. Two more labs cover the remaining ready-to-run playbooks this repo hadn't exercised yet: [Lab 8 — Assess identity risks](../08-assess-identity-risks/README.md) and [Lab 9 — Run web pen test](../09-run-web-pen-test/README.md).
