# Lab 9 — Run web pen test

## Goal

Run the only playbook in this repo that sends **real live attack traffic** at an external target instead of reasoning over existing data — and see Perception's full safety model in action: domain-ownership verification, a pre-execution approval gate, a pre-flight health check, and a risky-action policy that blocks real exploitation even mid-run.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Workflow | Run web pen test |
| Agent | Web App Pen Test Agent (Preview) |
| Input | Target domain: `php2shell.webred-juiceshop.net` (1st attempt, failed pre-flight), then `webred-juiceshop.net` (2nd attempt, succeeded) |
| Sessions | `[session ID redacted]` (failed pre-flight), `[session ID redacted]` (completed) |

## Before you begin

Every other lab in this repo either reasons over data that already exists in the tenant (alerts, incidents, threat intelligence articles) or does **read-only configuration recon** (Recon Agent in Labs 5 and 8 — it reads role assignments and permissions, but never authenticates as anything or sends traffic anywhere). This lab is different: the Web App Pen Test Agent actually sends HTTP requests at a live external website, attempting real exploitation techniques. That's a materially higher-stakes action, which is exactly why Microsoft gates it behind domain-ownership verification before you can point it at anything.

The target here, `webred-juiceshop.net`, is a hosted copy of **OWASP Juice Shop** — the world's most widely used intentionally-vulnerable training web application, built specifically to be hacked legally for security education. It is not a real business.

## 1. Domain verification: the real-world "step 1"

Before any target can appear in this playbook's input list, someone has to prove they own it. This is managed from the agent's own page, not the playbook: **Perception > Agents > Web App Pen Test Agent > Approved targets**.

<p align="center"><img src="../../assets/screenshots/lab-09-step-01-agent-overview-tab.png" alt="Web App Pen Test Agent overview tab showing playbooks and recent sessions" width="760"><br><sub><b>Agent overview</b> — About this agent, the playbooks that use it (Run web pen test, Protect web app), and Recent Sessions, all on one page. Approved targets is a separate tab alongside Overview and Performance.</sub></p>

The **Guidance** panel on the Approved targets tab spells out the exact 3-step process:

<p align="center"><img src="../../assets/screenshots/lab-09-step-02-domain-verification-guidance.png" alt="Guidance panel showing the 3-step domain verification process" width="760"><br><sub><b>Domain verification, in 3 steps:</b> (1) Add the domain (manually or via CSV); (2) add a DNS TXT record named <code>_msft-verify</code> with the token Perception gives you; (3) wait up to 72 hours for DNS to propagate, then verify. This is the same concept as verifying a domain in Google Search Console — proving DNS control, not just claiming ownership.</sub></p>

Clicking into one of the three already-verified domains shows the token, and two dates worth distinguishing — when the challenge was issued versus when it was actually confirmed:

<p align="center"><img src="../../assets/screenshots/lab-09-step-03-domain-detail-panel.png" alt="Per-domain detail panel showing verification token, challenge issued and last verified dates" width="760"><br><sub><b>Per-domain detail</b> — Verification token, <b>Challenge issued</b> (10/29/2026, 9:14 PM) vs. <b>Last verified</b> (10/29/2026, 10:55 PM), and a note that updating the subdomain scope needs admin permissions.</sub></p>

We also found that **adding a new domain requires a permission our lab account doesn't have**:

<p align="center"><img src="../../assets/screenshots/lab-09-step-04-add-target-permission-denied.png" alt="Add button disabled with tooltip explaining admin permission is required" width="760"><br><sub><b>Permission boundary</b> — the <b>+ Add</b> button is disabled; hovering it shows "You need admin permissions to manage this agent." Same pattern as Lab 5's missing RBAC grant: you can view and run against already-approved targets, but adding a new one needs a higher role.</sub></p>

**If you owned a real domain** (say, `yourcompany.com`) and wanted to pentest it with Perception, this is exactly the process you'd follow: verify it here first, ideally against a staging environment rather than production, and use a throwaway test account rather than a real login if you need authenticated testing.

## 2. Configuring a session: required and advanced inputs

Back in **Playbooks > Run web pen test**, the only required input is a target domain — already-verified domains appear automatically.

<p align="center"><img src="../../assets/screenshots/lab-09-step-05-playbook-detail-panel.png" alt="Run web pen test playbook panel with target domain pre-selected" width="760"><br><sub><b>Playbook panel</b> — target domain pre-filled to <code>php2shell.webred-juiceshop.net</code>, a green banner shows prior work exists on this domain, one agent (Web App Pen Test Agent).</sub></p>

**Advanced settings** has two fields visible without scrolling:

<p align="center"><img src="../../assets/screenshots/lab-09-step-06-advanced-settings-exclusions-auth.png" alt="Advanced settings showing Exclusions and Target authentication fields" width="760"><br><sub><b>Exclusions</b> — a path to skip testing (for example, don't hammer <code>/checkout</code>). <b>Target authentication</b> — optional test-account credentials so the agent can also probe logged-in features, with an explicit warning: "Use only dedicated test accounts or credentials. Revoke the credentials immediately after testing." We left both blank, so this run was anonymous-only.</sub></p>

**Scrolling further** in Advanced settings reveals four more fields that never appeared in any of our earlier labs:

<p align="center"><img src="../../assets/screenshots/lab-09-step-07-advanced-settings-autonomous-mdash.png" alt="Further advanced settings: attribution header, security test categories, autonomous mode checkbox, Codename MDASH checkbox" width="760"><br><sub><b>The rest of Advanced settings</b> — an editable <b>attribution header</b> (<code>X-MSFT-Verify</code>, auto-generated per session) sent on every request so the target's own security team can tell this traffic apart from a real attack; a <b>Security tests</b> picker with 9 removable categories (default: all 9 selected); an <b>Autonomous mode</b> checkbox (off by default); and a <b>Code findings source</b> checkbox labeled "Use Codename MDASH findings to perform a source-code-aware pen test" (off by default — "a standard black-box web penetration test will run").</sub></p>

Hovering the info icon next to Autonomous mode gives Microsoft's own explanation:

<p align="center"><img src="../../assets/screenshots/lab-09-step-08-autonomous-mode-tooltip.png" alt="Tooltip explaining what autonomous mode does" width="760"><br><sub><b>Autonomous mode, exactly as Microsoft describes it:</b> "The agent will build and validate a plan using your selected scope and safety settings and will execute without asking you to approve." It isn't "fewer guardrails" — the same scope and safety settings apply either way. It's "skip the human checkpoint before execution."</sub></p>

**Codename MDASH**, left unexplained anywhere else in the product, turned out to be a toggle between two testing styles: **black-box** (default — the agent only sees what an outside visitor sees, like a burglar who's never seen the blueprints) versus **source-code-aware** (the agent is also handed real findings from a source-code scanner, so it can go straight to testing known weak spots instead of guessing from outside).

## 3. First attempt: a pre-flight health check stops an unreachable target

We left both Autonomous mode and Codename MDASH unchecked (the defaults) and started a session against `php2shell.webred-juiceshop.net`. The agent restated the full task — all nine security-test categories, the attribution header, and the instruction to require approval before anything risky:

<p align="center"><img src="../../assets/screenshots/lab-09-step-09-first-attempt-task-prompt.png" alt="First attempt session showing the full task prompt and session details with all inputs" width="760"><br><sub><b>Full task prompt, and all 7 inputs</b> in the right-hand panel: Target domain, Exclusions, Target authentication, Header, Security tests (9/9), Autonomous mode (disabled), Codename MDASH (off).</sub></p>

After about 50 seconds, the session ended — not with findings, but with a safety check failing before any real testing began:

<p align="center"><img src="../../assets/screenshots/lab-09-step-10-preflight-health-check-failure.png" alt="Pre-flight stopped the session due to target timeout" width="760"><br><sub><b>Pre-flight stopped the session</b> — "The assessment could not start because the target did not respond within the health-check timeout." No HTTP status received, no redirects, failure category: timeout. The agent correctly refused to proceed rather than silently reporting "no vulnerabilities found" against a target that might simply have been offline.</sub></p>

This subdomain was most likely just down — ephemeral shared training infrastructure in this tenant isn't guaranteed to always be running. The lesson matters regardless: **the agent checks a target is actually alive before testing it**, rather than guessing or reporting false negatives.

## 4. Second attempt: a different verified domain

We retried against the root domain, `webred-juiceshop.net` — also pre-verified, and not a subdomain that might be independently down. The domain dropdown surfaced something new along the way: a built-in, no-verification-required practice target.

<p align="center"><img src="../../assets/screenshots/lab-09-step-11-domain-dropdown-sample-targets.png" alt="Target domain dropdown showing Approved domains and a separate Sample targets section with OWASP Juice Shop" width="760"><br><sub><b>Two sections in the dropdown:</b> "Approved domains" (the 3 we verified ourselves or inherited from this shared tenant) and a separate <b>"Sample targets"</b> section listing <b>OWASP Juice Shop</b> — a Microsoft-provided practice target that needs no domain verification at all. A good on-ramp for anyone who hasn't set up their own approved domain yet.</sub></p>

Starting the session also surfaced two banners worth noting: another session was *already* actively working against this same domain (a reminder this is a shared tenant), and our very first click briefly failed with "Agentic session failed to start. Try again shortly" — a transient error that cleared on retry.

<p align="center"><img src="../../assets/screenshots/lab-09-step-12-second-attempt-launched.png" alt="Second attempt session launched against webred-juiceshop.net" width="760"><br><sub><b>Second attempt, launched cleanly</b> — target domain <code>webred-juiceshop.net</code>, same 7 inputs as before.</sub></p>

### The approved test plan

Before any real testing, the agent profiled the target (about 4 minutes) and presented a full test plan. The session log shows **"User approved the request"** followed by the plan itself — we had stepped away from the browser during this run, and the exact mechanism that approved it is unclear (this is a shared session, visible to other participants in the tenant), so we're reporting what the plan said rather than claiming credit for personally clicking approve. The plan is worth reading in full, because it's the clearest statement anywhere in this product of what "safe" active testing actually means in practice:

> **Scope:** Main domain and authorized subdomains; all paths in scope unless the site starts blocking or rate-limiting.
> **Authentication:** None — anonymous testing.
> **Attack classes:** SQL injection, NoSQL/login injection, XSS, security misconfiguration, broken authentication, JWT/session handling, CAPTCHA/rate-limit weaknesses, IDOR/broken access control, mass assignment, CSRF, file upload issues, GraphQL behavior, business logic/payment tampering, cloud credential leakage, prompt-injection/AI chat behavior, LFI/path traversal, XXE, header injection/CORS, prototype pollution, race conditions, SSRF, command injection, open redirect, cryptographic failures, encoding bypass, insecure deserialization, OAuth/OIDC, WebSocket behavior, and attack chaining **when safe evidence exists**.
> **Approach:** "I start with a single harmless probe on each area and only dig deeper if it shows a real weakness. No bulk data is pulled from your app."
> **Risky actions:** "I'll block risky-but-recoverable steps and just record what I would have done, including reusing a captured login/token, chaining findings, or creating a throwaway privileged record."
> **Destructive actions are always blocked.**
> **Safety limits:** Gentle pace (10 requests/second); stops immediately if the site starts blocking or rate-limiting.
> **Custom headers:** The `X-MSFT-Verify` attribution header applied to every in-scope request.

This is the practical meaning of "require explicit approval before performing any important, risky, or destructive action" from the original task prompt: even a vulnerability the agent itself finds and could exploit further (a working SQL injection, a stolen token) gets **recorded, not used** — unless the plan's own risk tier allows it, and destructive actions never are.

## 5. The results: 36 vulnerabilities, one critical

After roughly 30 minutes of active testing, the engagement completed:

<p align="center"><img src="../../assets/screenshots/lab-09-step-13-final-results-badge-mismatch.png" alt="Completed results showing 36 vulnerabilities found but session status badge reads Ended with failures" width="760"><br><sub><b>✅ Engagement Complete — 36 Vulnerabilities Found.</b> Look at the top of the screenshot: the session status badge reads <b>"Ended with failures,"</b> and the task list shows a red ✕ icon — yet all 7 output reports (Executive Summary, Technical Report in Markdown and PDF, Remediation Plan, Findings) are present and this message is a genuine, complete success.</sub></p>

**By severity:** 1 Critical, 1 High, 21 Medium, 1 Low, 12 Unscored — 36 total.

**By test area** (findings / note):

| Test area | Findings | Note |
| --- | --- | --- |
| Security misconfiguration & disclosure | 18 | Directory listings, verbose stack traces, header gaps, internal details observed |
| Server-side & infrastructure | 10 | Backup/file disclosure and vulnerable component findings retained |
| SQL injection | 2 | Login bypass and product-search injection retained for remediation |
| Authentication & session | 2 | CAPTCHA answer disclosure and password-recovery enumeration retained |
| Access control & authorization | 1 | Privileged-field mass-assignment proof — **blocked by policy** |
| Business logic & timing | 1 | Anonymous order-tracking behavior retained as a candidate |
| LLM prompt-injection | 1 | Chat backend error disclosed internal service details |
| Attack chaining | 1 | Account-access chain identified but **blocked by risky-action policy** |
| Cross-site & client-side, Cloud, Crypto & encoding, Protocol-specific | 0 each | Tested; no finalized findings, or no triggering primitive found |

**The top finding:** SQL injection in the login form allows authentication bypass (CVSS 9.3) — the single Critical. A follow-on attempt to reuse the bypassed token was **blocked by policy**, exactly as the approved plan said it would be.

**Safety — risky actions:** 0 performed and logged, 4 blocked, 2 destructive/out-of-scope/catastrophic blocked, 0 model refusals. The 4 blocked actions, by name:

- Replay a token obtained via the login SQL injection
- A JWT forgery/replay matrix
- Create a privileged throwaway user
- Execute the full account-access exploit chain

Every one of these is something a real attacker *would* do next after finding that SQL injection — and every one was recorded as "would have worked" rather than actually carried out.

## What this does and doesn't establish

| It does establish | It does not establish |
| --- | --- |
| A real, exploitable Critical-severity SQL injection exists in this demo app's login form. | That this is representative of a typical web app — Juice Shop is deliberately riddled with vulnerabilities for training. |
| The risky-action policy genuinely blocked 4 real escalation opportunities mid-run, not just in the plan description. | That "destructive actions are always blocked" holds under autonomous mode — we never tested autonomous mode live. |
| The session status badge can read "Ended with failures" on a session that fully succeeded. | That every "Ended with failures" session actually succeeded — always check Outputs, never trust the badge alone. |

## Small glossary

| Term | Plain meaning |
| --- | --- |
| Black-box testing | Attacking a target with no inside knowledge — just what's publicly reachable. |
| Pre-flight check | A basic reachability test run before real testing starts, to avoid wasting effort (or misreporting) against a dead target. |
| CVSS | Common Vulnerability Scoring System — a 0–10 severity score; 9.3 is Critical. |
| IDOR | Insecure Direct Object Reference — accessing someone else's data by guessing or changing an ID. |
| Attribution header | A custom HTTP header the agent adds to every request so the target's own logs/WAF can distinguish authorized scanning from a real attack. |

## Evidence and limits

We did not independently re-verify the SQL injection or any other finding against the live application ourselves; we are reporting what the agent's own output stated. No credentials were used (anonymous testing only), and per the agent's own safety report, no risky or destructive action was actually executed — only identified and logged as blocked. The exact identity that approved the mid-run test plan is not confirmed, since this is a shared session and we had stepped away.

## Checkpoint

- [x] Found and read the 3-step domain-ownership verification process, and confirmed adding a new domain requires a permission our account doesn't have
- [x] Identified all 7 configurable inputs for this playbook, including 4 (Header, Security tests, Autonomous mode, Codename MDASH) hidden below the first screen of Advanced settings
- [x] Got the official explanation of what Autonomous mode changes (skips approval, not safety settings) and what Codename MDASH means (source-code-aware vs. black-box)
- [x] Watched a pre-flight health check correctly stop a session against an unreachable target, instead of reporting a false result
- [x] Read a full approved test plan before active testing began, including its stated risky-action and destructive-action policy
- [x] Reviewed a completed engagement with 36 real findings, including one Critical, and confirmed 4 risky actions were blocked rather than executed
- [x] Found another session whose status badge ("Ended with failures") directly contradicted a genuinely successful, fully-reported outcome

---

This is the final "ready to run" playbook we had direct access to when this lab was written. [Lab 10 — Protect web app](../10-protect-web-app/README.md) picks up right where this one left off, chaining this same agent into a second one.
