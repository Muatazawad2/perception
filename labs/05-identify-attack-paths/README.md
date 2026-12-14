# Lab 5 — Identify attack paths

## Goal

Run the Recon Agent's read-only, attacker-perspective scouting against an Azure subscription, then learn to tell a genuine "no attack paths found" apart from "the agent's identity was never granted the Azure RBAC it needs to see anything here."

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Identify attack paths |
| Agent | Recon Agent |
| Subscription reviewed | One Azure subscription (name and ID withheld) |
| Session reviewed | `[session ID redacted]` (pre-existing, completed — reviewed, not started by us) |

## Before you begin

This playbook requires an Azure subscription as input. Our tenant offered several.

## 1. Pick a subscription — and notice the "agents are already working here" status

Selecting one subscription showed a banner: *"Agents are actively working on this azure subscription."* — an existing in-progress session we hadn't started. We backed off that one rather than starting a competing session on top of it.

Selecting another subscription instead showed: *"Agents completed work on this azure subscription."* We opened that existing completed session rather than starting a fresh run.

## 2. The Recon Agent's own scope and constraints

The session's goal statement was explicit about what it would and would not do: run **read-only** reconnaissance focused on internet-accessible assets, server vulnerability-relevant configuration, identity exposure, and password-spray-relevant Entra configuration signals — with no modification of Azure or Entra resources, no vulnerability scans, no authentication attempts, and no secret retrieval.

## 3. The result: subscription access was denied

The headline finding: **subscription asset visibility was denied for this subscription.** The agent could not read subscription resources, role assignments, or Azure Resource Graph results — so internet-facing assets, servers, network security groups, public IPs, Key Vaults, storage, databases, managed identities, and subscription RBAC could not be assessed at all.

The report itself was explicit that this is **a coverage gap, not evidence that no exposed assets exist** — an important distinction, since a quiet report can otherwise look identical to a genuinely clean one.

### What tenant-level evidence was still collected

Even with subscription access denied, the agent's Microsoft Graph permissions were clearly working — it pulled hundreds of tenant-level Entra records. The pattern, with the tenant's specific counts deliberately left out:

| Signal | Pattern |
| --- | --- |
| Conditional Access | Policies present, a meaningful share in report-only mode |
| Security Defaults | Reported |
| Users, applications, service principals | Counted tenant-wide |
| Privileged directory role assignments | Listed by role |
| SSPR | Reported, with registration counts |
| MFA aggregate counts | Unavailable — Graph queries for these returned errors |
| Risky users | Access denied (missing Graph scope) |

**No password-spray attempts, sign-ins, or authentication of any kind were performed** — these are configuration signals only, retrieved read-only.

## 4. Why: two separate permission grants, and only one was in place

We looked up the Recon Agent's official prerequisites ([Microsoft Learn: Use the Recon Agent in Project Perception](https://learn.microsoft.com/en-us/security/agentic-security/recon-agent)) to understand the denial rather than guess at it.

The Recon Agent runs as its own **agent identity**, which needs two independently-granted permission sets:

| Permission set | Who grants it | Status in this run |
| --- | --- | --- |
| Microsoft Graph API permissions (tenant-wide reads: `User.Read.All`, `Organization.Read.All`, `Policy.Read.All`, etc.) | A Privileged Role Administrator | **Granted** — this is why the 572-record tenant-level pull above succeeded |
| Azure RBAC roles at subscription scope (Reader, Key Vault Reader, Log Analytics Reader, Security Reader) | An RBAC Administrator on that subscription | **Not granted** for this subscription — this is why subscription resources were denied |

## 5. Trying to fix it ourselves — and confirming we couldn't

Before concluding this was unfixable in this session, we checked whether the signed-in account actually held either admin role needed to grant the missing permission.

**Entra:** the existing **Privileged Role Administrator** assignments in this tenant belonged to a service principal, not to our user account.

**Azure (subscription IAM, Check access):** our account held only **Reader** role assignments — no RBAC Administrator, Owner, or User Access Administrator role. (We omit the screenshot, since it shows an account name and group names.)

With only Reader access ourselves, and no Privileged Role Administrator role in Entra, **we did not hold the rights to grant the Recon Agent's identity the missing RBAC role** — so we stopped rather than attempt an unauthorized grant. This is the correct outcome for a least-privilege environment, not a failure of the lab.

The Recon Agent's identity may hold Azure RBAC on some subscriptions and not others. [Lab 7](../07-protect-against-a-threat/README.md) saw the same agent read two subscriptions, and [Lab 8](../08-assess-identity-risks/README.md) used a different subscription without an `AuthorizationFailed`. So the missing grant here is likely specific to this subscription, not tenant-wide. We did not check the agent identity's own role assignments, so even that is inferred.

## Small glossary

| Term | Plain meaning |
| --- | --- |
| Agent identity | A service identity the agent runs as, separate from any human user's account. |
| RBAC Administrator | The Azure role needed to grant other identities access roles on a subscription (Owner and User Access Administrator can also do this). |
| Coverage gap | Something the agent could not see or check — not the same as confirming there's nothing there. |

## Evidence and limits

No Azure or Entra resources were modified, no RBAC roles were granted, and no password-spray or authentication attempt of any kind was performed in this lab. We reviewed a pre-existing session rather than starting one, and we did not check the agent identity's own role assignments, so the missing-grant root cause is inferred from the denial and the official prerequisites, not confirmed.

## Checkpoint

- [x] Observed and correctly interpreted an "agents already working here" status before starting a competing session
- [x] Read a completed Recon Agent report and identified subscription access as denied, not clean
- [x] Distinguished "coverage gap" from "no attack paths exist"
- [x] Looked up the agent's actual permission prerequisites instead of guessing at the cause
- [x] Verified our own Azure and Entra roles via Check access and the role assignment lists before attempting any fix
- [x] Did not attempt to grant a permission we didn't hold the rights to grant

Next: [Lab 6 — Plan for posture remediation](../06-plan-for-posture-remediation/README.md)
