# Findings for the product team

Product behaviors we hit while running the labs, each linked to the lab that shows the evidence. These are observations from one preview tenant, not confirmed defects. Reproduce them before filing.

| # | Finding | What we saw | Evidence | Not established |
| --- | --- | --- | --- | --- |
| 1 | Report counts can be wrong | The Threat Intelligence Agent counted two indicators; they were one SHA-256 in upper and lower case. | [Lab 1](labs/01-extract-threat-intelligence/README.md) | That the count error is common across articles. |
| 2 | A "completed" check can hide an empty result | Both agents showed a green check, but Detection Authoring produced no report. | [Lab 4](labs/04-detect-emerging-threats/README.md) | Why it happened, or how often. |
| 3 | The Threat Intelligence output is labeled "Vulnerability Report" | The content is a threat intelligence profile. The label was consistent across runs in Lab 4. | [Lab 4](labs/04-detect-emerging-threats/README.md) | Whether the label is intentional. |
| 4 | A failure message asserted something false | The session said no posture evidence was collected, then later completed with a full report. | [Lab 6](labs/06-plan-for-posture-remediation/README.md) | That the message is always stale; we saw it once and re-checked the next day, when the session showed Completed with a report. |
| 5 | The session status badge disagreed with the work | "In progress" after full completion (Lab 7); "Ended with failures" after a successful run (Lab 9); "In progress" after a partial failure (Lab 10). | Labs [7](labs/07-protect-against-a-threat/README.md), [9](labs/09-run-web-pen-test/README.md), [10](labs/10-protect-web-app/README.md) | The trigger for each mismatch. |
| 6 | A pen test approval was satisfied without us | The log showed "User approved the request" while we were away from the browser. | [Lab 9](labs/09-run-web-pen-test/README.md) | Who or what approved it. Worth an answer before anyone enables live attack testing. |
| 7 | An agent with execute permissions is hard to find | Web App Risk Reduction Agent holds soft and hard execute actions but was not in the main Agents list. | [Lab 10](labs/10-protect-web-app/README.md), [Agents catalog](reference/01-agents-catalog/README.md) | That it executed anything; our run never reached that step. |
| 8 | An agent hand-off failed at intake | The Risk Reduction Agent rejected the pen test report as "not readable text" after 13 seconds. | [Lab 10](labs/10-protect-web-app/README.md) | The root cause. We did not inspect which output file was passed. |
| 9 | An output file existed despite a stated failure | A remediation plan file was present although the agent said it rendered nothing. | [Lab 10](labs/10-protect-web-app/README.md) | The file's contents or validity. |
| 10 | Rankings varied between identical runs | Two posture runs gave different item counts and a different top item, with overlapping themes. | [Lab 6](labs/06-plan-for-posture-remediation/README.md) | How much of the variation is ordering versus content. |

## Not product defects, but worth knowing

- An inconclusive lookup reads like a clean one ([Lab 3](labs/03-triage-alert/README.md)).
- A missing Azure RBAC grant looks like "no attack paths" ([Lab 5](labs/05-identify-attack-paths/README.md)).
- "Ready to deploy" detection rules still needed manual testing ([Lab 4](labs/04-detect-emerging-threats/README.md)).
