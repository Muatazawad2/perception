# Lab 8 — Assess identity risks

## Goal

Run the Recon Agent against **one specific managed identity** instead of an entire subscription, and read a "nothing alarming found" result just as critically as a scary one.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Assess identity risks |
| Agent | Recon Agent |
| Input | One Azure subscription (name withheld); one managed identity (name withheld) |
| Session | `[session ID redacted]` |

## Before you begin

This is the second of the two "ready to run" playbooks we hadn't covered yet (the other is Lab 9). It reuses the same Recon Agent as [Lab 5](../05-identify-attack-paths/README.md), but the required inputs are different: instead of mapping an entire Azure subscription for attack paths, this playbook needs **both** an Azure subscription **and** a specific managed identity inside it, and it reasons about that one identity's blast radius specifically.

## 1. Open the playbook and pick a subscription

From **Perception > Playbooks > Ready to run**, open **Assess identity risks**. It needs one agent (Recon) and two required inputs.

<p align="center"><img src="../../assets/screenshots/lab-08-step-01-playbook-detail.png" alt="Assess identity risks playbook detail panel" width="760"><br><sub><b>Playbook detail</b> — Recon Agent, required inputs: Azure subscription, Managed identity.</sub></p>

The subscription dropdown listed seven choices in this tenant:

The dropdown offered several subscriptions (names withheld; screenshot omitted).

[Lab 5](../05-identify-attack-paths/README.md) used one subscription and hit `AuthorizationFailed` on every subscription-scoped resource — the Recon Agent's Graph permissions were granted, but its Azure RBAC roles were not. This time we deliberately picked a **different** subscription to see whether the RBAC gap was tenant-wide or specific to that one subscription.

<p align="center"><img src="../../assets/screenshots/lab-08-step-03-subscription-selected-prior-work.png" alt="Subscription selected, showing a prior-work banner" width="760"><br><sub><b>Subscription selected</b> — a green banner reads "Agents completed work on this azure subscription," meaning the Recon Agent already has evidence here from other sessions in this shared tenant.</sub></p>

## 2. Pick a managed identity

With a subscription selected, the **Managed identity** field unlocked. Most entries were AKS system identities (kubelet identities, Azure Policy add-on identities for specific clusters) — the kind of identity that exists to support infrastructure, not a person.

The dropdown listed mostly AKS cluster identities, plus one standout whose name and resource group signal a purpose-built demo identity (names withheld; screenshot omitted).

We picked that standout identity specifically because its naming signals it was purpose-built as a demo example for identity-risk scenarios, rather than a real AKS cluster's incidental support identity.

<p align="center"><img src="../../assets/screenshots/lab-08-step-05-inputs-complete.png" alt="Both required inputs filled in, Start session enabled" width="760"><br><sub><b>Both inputs filled</b> — subscription and managed identity selected, <b>Start session</b> now enabled.</sub></p>

## 3. Start the session and read the stated methodology

Selecting **Start session** launched the Recon Agent, which stated its approach before doing anything:

<p align="center"><img src="../../assets/screenshots/lab-08-step-06-assume-breach-methodology.png" alt="Agent's opening message stating assume-breach, read-only methodology" width="760"><br><sub><b>Stated methodology</b> — "I will analyze one managed identity as the starting point, <b>assuming the identity is fully compromised</b>. This is read-only configuration reasoning... no attacker operations or resource modifications will be performed; this single analysis can take up to about ten minutes."</sub></p>

This is the same **assume-breach, read-only** posture the Recon Agent used in Lab 5 — it reasons about what an already-compromised identity could reach, purely by reading configuration (role assignments, group memberships, permission grants), without ever attempting to actually authenticate as that identity or touch a resource.

## 4. The result: low-impact, not "nothing found"

The run finished in 2 minutes 34 seconds with a **Completed** status that, this time, matched the actual content:

<p align="center"><img src="../../assets/screenshots/lab-08-step-07-completed-low-impact-result.png" alt="Completed session showing low-impact path result and one output file" width="760"><br><sub><b>Completed, badge matches content</b> — <b>Tasks (1/1)</b> green check, <b>Outputs (1)</b>: Reconnaissance Report. Result: "Low-impact path only."</sub></p>

The full result:

> The managed identity was analyzed as one starting point under the assumption that it is fully compromised. **Result: Low-impact path only.** The supported risk is the ability to authenticate as the managed identity, but the analysis found no evidenced downstream Azure, Entra, app, group, OAuth permission, or Key Vault access grants from that identity in the scoped subscription and visible tenant relationships.

Specifically, it found **no**:
- Azure role assignments in the scoped subscription
- Entra app role assignments
- Group or transitive group memberships
- Owned objects
- OAuth2 permission grants
- Matching Key Vault legacy access policies
- Public endpoint or workload exposure on the identity resource itself

## What this does and doesn't establish

| It does establish | It does not establish |
| --- | --- |
| This one identity, in this one subscription, has no evidenced downstream access grants today. | That the identity is permanently safe — role assignments change over time. |
| The agent checked Azure RBAC, Entra app roles, group membership, OAuth grants, and Key Vault access policies. | That reachability was tested end-to-end — the agent's own caveat says attacker operations were not performed. |
| This subscription did not produce an `AuthorizationFailed` error like Lab 5's subscription did. | That the Recon Agent now has RBAC on every subscription — we only confirmed this one. |

A clean result from a security tool is still a result worth trusting critically: this is exactly the kind of low-severity, "nothing to escalate" finding a real identity-risk sweep should sometimes produce. If every identity came back critical, that would be a reason to distrust the tool, not celebrate it.

## Small glossary

| Term | Plain meaning |
| --- | --- |
| Managed identity | An Azure identity automatically bound to a resource (like an AKS cluster) instead of a person — often over-permissioned and rarely audited. |
| Blast radius | Everything an attacker could reach if they fully compromised one specific identity. |
| User-assigned identity | A managed identity created as its own resource and attached to one or more other resources, as opposed to a system-assigned identity tied to the lifecycle of a single resource. |

## Evidence and limits

No credentials were retrieved, no authentication as the managed identity was attempted, and no Azure or Entra resource was modified. We did not independently verify the agent's claim of "no evidenced" grants against the Entra admin center — we read and reported what the agent's own Reconnaissance Report stated.

## Checkpoint

- [x] Opened the Assess identity risks playbook and identified its two required inputs
- [x] Deliberately chose a different Azure subscription than Lab 5's failed attempt, to test whether the RBAC gap was tenant-wide
- [x] Selected a managed identity and explained why we picked that specific one
- [x] Read the agent's stated assume-breach, read-only methodology before it started working
- [x] Correctly interpreted a "low-impact" result as a valid finding, not a failed or empty run
- [x] Confirmed the completed session's status badge matched its actual content this time

---

**Next:** [Lab 9 — Run web pen test](../09-run-web-pen-test/README.md)
