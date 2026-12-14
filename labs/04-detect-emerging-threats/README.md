# Lab 4 — Detect emerging threats

## Goal

Chain two agents — Threat Intelligence, then Detection Authoring — to turn one threat article into a package of proposed KQL detection rules, then manually test two of those rules against real tenant telemetry before deciding whether they're actually ready to deploy.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Detect emerging threats |
| Agents | Threat Intelligence Agent, Detection Authoring Agent |
| Final input used | [article title redacted — licensed threat-analytics content] |
| Final session | `[session ID redacted]` |

## Before you begin

This lab took three attempts to get a usable result. We're documenting all three, because the failure modes are as instructive as the eventual success.

## 1. Open the playbook

This playbook chains two agents against one article.

<p align="center"><img src="../../assets/screenshots/lab-04-step-01-threat-article-options.png" alt="Detect emerging threats new session form with two agents" width="760"><br><sub><b>New session form</b> — Threat Intelligence Agent and Detection Authoring Agent, one threat intelligence article required.</sub></p>

## 2. First attempt: a ransomware tool profile (failed)

We selected **a ransomware tool profile** and started a session (`[session ID redacted]`). The Threat Intelligence Agent **failed to produce its required report**, and Detection Authoring could not proceed as a result. The troubleshooting note that came back speculated about a shared-file-path issue, but never confirmed a root cause. We retried rather than investigate further.

## 3. Second attempt: retry — the agent badge said "completed," but the task still failed

We started a fresh session against the same article (`[session ID redacted]`).

<p align="center"><img src="../../assets/screenshots/lab-04-step-02-retry-session-result.png" alt="Retry session showing both agents completed but Detection Authoring produced no report" width="760"><br><sub><b>Agent activity (2/2)</b> — both agents show a green completed checkmark, yet the summary itself says the Detection Authoring Agent did not produce the expected detection report.</sub></p>

This time the Threat Intelligence Agent succeeded — it analyzed the profile and documented the threat's behavior (details redacted, since they come from licensed threat-analytics content).

<p align="center"><img src="../../assets/screenshots/lab-04-step-03-threat-report.png" alt="Threat Intelligence Agent's own report output" width="760"><br><sub><b>Threat Intelligence Agent's output</b> — labeled "Vulnerability Report" even though its content is a threat intelligence profile, not a vulnerability disclosure. This mislabeling turned out to be consistent across every run in this lab.</sub></p>

But **Detection Authoring completed without producing the expected artifacts.** On follow-up, the agent confirmed the expected pipeline files (`input_summary.json`, `coverage_plan.json`, `package_manifest.json`, a `designs/` folder, a `rules/` folder, and `shared/outputs/detection_report.md`) were missing — meaning its plan/author stages never actually ran, even though the task showed as completed. No detection rules were created in this run.

**Lesson:** a green "completed" checkmark on an agent in the activity panel means the agent's turn finished, not that it accomplished its goal. Always check for the actual expected output artifact, not just the status badge.

## 4. Third attempt: a different threat article — success

We switched to a different article (title redacted; session `[session ID redacted]`). This time both agents genuinely completed.

<p align="center"><img src="../../assets/screenshots/lab-04-step-final-detection-report.png" alt="Successful Detection Proposal Report with both agents completed" width="760"><br><sub><b>Successful run</b> — Tasks (2/2), both agents completed, Detection Report and Vulnerability Report outputs both present.</sub></p>

The Detection Authoring Agent's executive summary described an intrusion path from the article, from initial access through to ransomware encryption (details redacted — licensed threat-analytics content).

The agent organized this into **15 behavior clusters** and proposed **11 non-redundant detection candidates**, explicitly explaining why it went above a round number of 10 (several clusters represent materially different analyst workflows that would leave a distinct technique uncovered if dropped) and why **2 candidates were deferred** (external scanning lacked confirmed edge/perimeter service predicates; email/HTML-smuggling delivery-to-execution lacked concrete attachment traits and a defensible recipient-to-device key).

### Coverage summary

| Metric | Value |
| --- | --- |
| Proposed detections | 11 total — **7 ready to deploy**, **4 requires tuning** |
| Validation | All 11 shipping rules passed the authoring pipeline's own validation |
| Noise measurement | Unavailable — tenant alert volume/risk for each rule remained an estimate, not a measured result |
| MITRE technique coverage | 12 of 17 identified techniques |

The 7 "ready to deploy" candidates: ransomware-like rapid file modification/note creation, service-stop burst, RDP lateral logon fan-out, suspicious child process from a public-facing service, failed-then-successful external identity logons, suspicious PowerShell context, and bulk local mailbox archive access. The 4 "requires tuning" candidates: proxy-like outbound aggregation, Python execution contexts, deployment-tool fan-out, and sensitive/archive staging.

## 5. "Open in Wizard" links: they prefill the Defender wizard, but didn't reliably work on the first click

Each proposed detection includes an **Open in Wizard** link containing a `#customDetectionRule=<encoded-payload>` fragment meant to prefill Defender's custom-detection rule wizard.

**The first click did not work as expected:** it opened a new tab at the general custom-detection management page, without the fragment — just a blank rule list, not a prefilled editor. We were not able to confirm the exact cause (whether the link opened a fresh tab and dropped the fragment, whether the single-page app stripped it after a failed parse, or something else).

**Retrying the same link later did work:** it opened the wizard with the rule name, KQL query, schedule, severity, and MITRE mapping all correctly prefilled. So the mechanism itself is real — we just can't fully explain the first failure.

**What "ready to deploy" actually means:** it is the authoring pipeline's own validation label (the rule's syntax and schema passed), not a recommendation to deploy immediately, and not a statement about tenant noise — which was explicitly unmeasured for every candidate in this run.

## 6. Manually testing two "ready to deploy" rules against real telemetry

We opened the wizard for two of the seven "ready" candidates and ran their embedded KQL against real tenant data before deciding whether to trust the "ready" label.

### Ransomware-like rapid file modification and note creation

The query's first test match (1-hour lookback) was 185 file events across 180 distinct files, 0 of them ransom-note-like, from `svchost.exe` running the Windows Store's `AppXSvc` — ordinary Windows Store activity, not ransomware. The rule's file-burst condition alone is broad enough to fire on legitimate bulk file operations.

### Service-stop burst before impact

The 1-hour test returned 0 matches. Widening to 7 days returned 68 matches — almost all legitimate Linux `systemctl stop`/`disable` commands against monitoring-agent and patch-assessment services (`azuremonitoragentmgr`, `MsftLinuxPatchAutoAssess`), which look identical to the rule's service-stop pattern without being malicious.

**Conclusion: neither rule was deployed.** Both would need meaningful exclusion tuning before being trustworthy in this tenant — exactly the kind of gap the "ready to deploy" label doesn't surface on its own.

## Small glossary

| Term | Plain meaning |
| --- | --- |
| Behavior cluster | A grouping of related attacker techniques the authoring agent treats as one detection-design unit. |
| Ready to deploy (agent label) | The rule passed the authoring pipeline's own syntax/schema validation — not a noise or efficacy guarantee. |
| Noise measurement | Checking how often a rule would actually fire against real tenant data, to estimate false-positive rate. This was unavailable for this package. |

## Evidence and limits

We did not save, enable, or deploy any custom detection rule in Defender. Both manually tested rules matched ordinary, non-malicious activity in their raw proposed form, which is why we stopped short of deployment — this is a demonstration of why manual validation against real telemetry matters, not a general claim that Perception's detection proposals are unreliable.

We could not fully root-cause either agent failure (the first Threat Intelligence failure, or the first wizard-link fragment drop) — both are documented as observed, unresolved anomalies rather than explained bugs.

## Checkpoint

- [x] Observed and documented two separate run failures before reaching a working result
- [x] Distinguished an agent's "completed" status badge from it actually having produced its expected output
- [x] Read the full Detection Proposal Report's coverage summary and cluster/deferral reasoning
- [x] Opened the Defender wizard via an "Open in Wizard" link and confirmed what it does and does not prefill
- [x] Manually ran two "ready to deploy" rules' KQL against real telemetry before trusting the label
- [x] Did not save, enable, or deploy any detection rule

Next: [Lab 5 — Identify attack paths](../05-identify-attack-paths/README.md)
