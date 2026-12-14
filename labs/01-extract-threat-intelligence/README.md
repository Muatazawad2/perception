# Lab 1 — Extract threat intelligence

> [!NOTE]
> **These are generic, repeatable steps — follow them in your own authorized Perception tenant.**
> Article titles, screenshots, and specific findings below came from one illustrative run in a prepared demo tenant. Running the same playbook in *your* tenant will surface different articles, indicators, and agent output — only the sequence of steps and the questions you should ask of the output are what should match.

## Goal

Analyze an existing threat article with one agent, then learn how to read its output without confusing intelligence with a confirmed incident.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Extract threat intelligence |
| Agent | Threat Intelligence Agent |
| Input | A ransomware tool profile (title redacted) |

## Before you begin

You need authorized Defender and Perception access, a configured Threat Intelligence Agent, permission to run it, and access to the selected article. Confirm the environment's session-creation rules and usage/billing terms.

The agent was already configured in this environment. We did not enable agents, grant permissions, create detections, apply fixes, or execute hunting queries.

## 1. Find the agent

In Microsoft Defender, open **Perception > Agents**.

Our environment showed seven agents marked **Active**. This is an observation about this tenant, not a fixed product-wide catalog.

**Active means configured and available, not currently running.**

<p align="center"><img src="../../assets/screenshots/lab-01-step-01-agents-list.png" alt="Configured agents in the lab tenant" width="760"><br><sub><b>Agents list</b> — seven agents marked Active in this tenant.</sub></p>

Open **Threat Intelligence Agent**. Read **About this agent**, **Playbooks**, **Permissions**, and **Identity**.

Checkpoint: explain its job in one sentence. Example: *"It analyzes supported threat intelligence content and extracts useful security details."*

## 2. Choose the task

From the agent's playbooks, open **Extract threat intelligence**.

This Microsoft-provided workflow uses one agent. The other workflows shown for this specialist use additional agents to perform additional tasks.

<p align="center"><img src="../../assets/screenshots/lab-01-step-02-extract-threat-intelligence-playbook.png" alt="Extract threat intelligence playbook details" width="760"><br><sub><b>Playbook details</b> — required input and the single agent involved.</sub></p>

Check the required input and agent before continuing.

## 3. Open a new session form

Select **New session** inside the playbook details. No analysis starts just by opening this form.

<p align="center"><img src="../../assets/screenshots/lab-01-step-03-new-session-input.png" alt="New session form before selecting an input" width="760"><br><sub><b>New session form</b> — empty, before any input is selected.</sub></p>

## 4. Select the article

Open the **Threat intelligence article** dropdown.

The normal product integration uses threat articles available through Defender. Threat analytics includes Microsoft research and curated open-source intelligence (OSINT). We did not independently establish whether this demo tenant's entries were live, seeded, or a mixture.

<p align="center"><img src="../../assets/screenshots/lab-01-step-04-threat-article-choices.png" alt="Available article choices" width="760"><br><sub><b>Article choices</b> — the dropdown of available threat intelligence articles.</sub></p>

Select **a ransomware tool profile**. If this article is unavailable, do not expect an alternative article to produce the same findings.

<p align="center"><img src="../../assets/screenshots/lab-01-step-05-article-selected.png" alt="Article selected before starting" width="760"><br><sub><b>Article selected</b> — input chosen, nothing started yet.</sub></p>

Checkpoint: input is the chosen article, task is extract threat intelligence, agent count is one.

## 5. Start once and monitor

Select **Start session** once. This creates a shared session in the tenant.

If the agent requests approval, read the proposed plan and its scope before deciding. Do not approve consequential actions merely to move the exercise forward.

<p align="center"><img src="../../assets/screenshots/lab-01-step-06-session-started.png" alt="Session started" width="760"><br><sub><b>Session started</b> — activity, inputs, and outputs panels begin populating.</sub></p>

| Section | Meaning |
| --- | --- |
| Session activity | Messages and progress. |
| Inputs | The material supplied for this run. |
| Outputs | Files produced during the run. |

Wait for **Completed** or an input request. Do not create duplicate sessions while waiting.

**Lesson (confirmed in later labs):** the status badge at the top of a session can show a stale "failed" or "in progress" state while the agent is still genuinely working underneath, or while it has actually already finished (successfully or not). Always re-check the actual output artifacts and per-agent task panels before concluding a run failed — see [Lab 4](../04-detect-emerging-threats/README.md#3-second-attempt-retry--the-agent-badge-said-completed-but-the-task-still-failed), [Lab 7](../07-protect-against-a-threat/README.md#4-the-session-badge-said-in-progress--even-after-every-agent-had-finished), [Lab 9](../09-run-web-pen-test/README.md#5-the-results-36-vulnerabilities-one-critical) (a session badge reading "Ended with failures" on a fully successful, 36-finding engagement), and [Lab 10](../10-protect-web-app/README.md#5-the-badge-said-in-progress--a-third-variant-of-the-same-lesson) (a badge stuck on "In progress" after both agents had finished — one successfully, one not) for real examples of this happening.

## 6. Open the output

Our completed session showed **Agent activity (1/1)** and two outputs: **Summary** and **Threat Intelligence Report 2026 10 25**.

<p align="center"><img src="../../assets/screenshots/lab-01-step-07-session-completed.png" alt="Completed session with two outputs" width="760"><br><sub><b>Completed session</b> — one agent finished, two outputs produced.</sub></p>

Open the report under **Outputs**.

<p align="center"><img src="../../assets/screenshots/lab-01-step-08-report-opened.png" alt="Generated report opened" width="760"><br><sub><b>Generated report</b> — opened for review.</sub></p>

Completed means execution finished. It does not establish that every finding is correct.

## 7. Read and question the findings

These are observations from this run, not universal results or independently verified source facts.

| Report section | What we observed | What it does not establish |
| --- | --- | --- |
| Threat Summary | The report describes the ransomware family and behaviors including shadow copy deletion. | That the threat ran in this tenant. |
| CVEs | No specific CVEs were extracted; the source was described as not naming them. | That the threat never exploits vulnerabilities. |
| Indicators | A SHA-256 associated by the report with a Windows encryptor. | That the file exists on a tenant device. |
| Hunting Queries | No hunting queries were provided in the source article. | That a search ran and found no matches. |
| Recommended Actions | Protect recovery with tested offline/immutable backups and monitor recovery-inhibition activity. | That backups were assessed or a fix was applied. |
| TIP Recommendations | The report says the hash is already active in TIP and recommends no additional action for that entry. | That endpoint blocking is configured or effective. |

### Review finding: duplicate indicator counting

The report's coverage summary counted: 2 total indicators extracted, 2 already in TIP (Active), 0 in TIP (Expired), 0 missing from TIP.

The two rows were uppercase and lowercase representations of the same SHA-256 value. They represent **two entries but one unique file hash** — the report itself described one as the same hash as the other. This is why we review generated reports instead of accepting counts at face value.

### Small glossary

| Term | Plain meaning |
| --- | --- |
| CVE | An identifier for a particular disclosed security vulnerability. |
| TTPs | Attacker tactics, techniques, and procedures. |
| IOC | An indicator of compromise, such as a malicious file hash or domain; context matters. |
| SHA-256 | A hash algorithm used to fingerprint file contents. |
| OSINT | Intelligence derived from publicly available information, not necessarily open-source software. |
| Shadow copy | A point-in-time snapshot that may support recovery; not a substitute for separate backups. |
| TIP | Threat Intelligence Platform. The report's claimed TIP status was not independently checked here. |

## 8. Finish the review

Return to the top of the report and confirm the input, title, and completed session status.

<p align="center"><img src="../../assets/screenshots/lab-01-step-09-final-report-review.png" alt="Final report review" width="760"><br><sub><b>Final review</b> — input, title, and status confirmed before closing out.</sub></p>

## Evidence and limits

The screenshots capture the UI at selected checkpoints, not every interaction. The Lab 1, 4 and 7 report screenshots have their report text blacked out, because it derives from licensed threat-analytics content.

The source attribution inside the report is generated output, not independent verification of the demo data's origin. We did not independently validate actor attribution, intelligence dates, TIP records, or all extracted techniques against the original article.

The exercise ends with reading the report. It does not authorize deploying rules, blocking indicators, running reconnaissance, or changing shared tenant settings.

## Checkpoint

- [x] Found and opened the Threat Intelligence Agent and read its permissions/identity
- [x] Started exactly one session against the chosen article and let it run to completion
- [x] Opened the generated report and distinguished its findings from independently verified facts
- [x] Identified the duplicate-indicator counting issue in the report's own coverage summary
- [x] Confirmed the exercise did not deploy rules, block indicators, or change tenant settings

Next: [Lab 2 — Investigate attack](../02-investigate-attack/README.md)
