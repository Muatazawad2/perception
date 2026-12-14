# Reference: Billing and usage

Reference material, not a lab. Every single screenshot in this entire repo — all 10 labs, all 5 other reference docs — carries the same banner across the top: *"Perception includes free usage during preview. Set up a pay-as-you-go billing policy to continue without interruption."* We never explored what that actually meant until now.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Pages | Usage & costs (`/costs-and-usage`), Pay as you go (`/pay-as-you-go`) |

## The banner, and what's behind its two links

<p align="center"><img src="../../assets/screenshots/ref-billing-01-banner-in-context.png" alt="The Perception free-usage-during-preview banner with Set up pay-as-you-go and View usage buttons" width="900"><br><sub><b>The banner that appeared on every page of every lab in this repo</b> — "Learn about billing," "Set up pay-as-you-go," and "View usage."</sub></p>

Both action links turned out to be blocked for our lab account — a fitting, final example of the permission-boundary pattern that has run through this entire project.

<p align="center"><img src="../../assets/screenshots/ref-billing-02-usage-access-needed.png" alt="Usage and costs page showing Access needed, missing permissions to view license usage" width="900"><br><sub><b>"View usage"</b> — "You don't have the required permissions to view license usage."</sub></p>

<p align="center"><img src="../../assets/screenshots/ref-billing-03-payg-access-denied.png" alt="Pay as you go page showing access denied, requires Security Administrator or Global Administrator role" width="900"><br><sub><b>"Set up pay-as-you-go"</b> — more specific this time: "You need the <b>Security Administrator or Global Administrator role</b> to access this page."</sub></p>

## What we inferred from public documentation (not confirmed for Perception)

The product blocked us from seeing real usage numbers, so everything in this section is **inference from public Security Copilot documentation**, not an observed Perception billing rule. Perception may run on the **Security Copilot** platform and may inherit its billing model, but we could not confirm that. Every session detail page throughout every lab in this repo showed an **"SCU consumed"** column — always a dash (`-`) for us, most likely because we're inside the free preview period described in the banner, or because that column isn't the unit Perception bills in.

Per Microsoft's own documentation ([Security Compute Units and capacity](https://learn.microsoft.com/en-us/copilot/security/security-compute-units-capacity)):

- **SCUs are the compute resource that powers all Security Copilot experiences** — including "invoking Security Copilot through Microsoft-developed agents," which is exactly what every Perception playbook session in this repo does.
- There are two ways to pay for them:

| Capacity type | How it works | Key detail |
| --- | --- | --- |
| **Provisioned** | A pre-purchased baseline (minimum 1 SCU), refreshed every full clock hour (e.g., 9:00–10:00, not a rolling window) | Unused SCUs **expire at the end of the hour and don't roll over** — billed whether you use them or not. |
| **Overage** | Extra SCUs consumed on demand beyond your provisioned baseline | Can be capped or unlimited; billed precisely to one decimal place, never rounded up. |

- **Pricing** (per [Microsoft's public pricing page](https://www.microsoft.com/en-us/security/pricing/microsoft-security-copilot/)): **$4/SCU-hour provisioned**, **$6/SCU-hour overage**.
- **Microsoft 365 E5/E7 customers** get an auto-provisioned "Default Security Copilot Capacity" inclusion — **400 SCUs/month per 1,000 user licenses, capped at 10,000 SCUs/month** — before any of the above pricing applies.
- Microsoft's own worked example: a hands-on hour that consumes 3.5 SCUs across a provisioned allotment gets billed as whole provisioned SCUs for that hour (rounded up to the provisioned tier), plus any further overage billed to the decimal — e.g., 4 provisioned SCUs ($16) plus 3.2 overage SCUs ($19.20) = $35.20 for that single hour.

## A discrepancy worth flagging

The banner's **"Learn about billing"** link doesn't actually go to a Perception-specific or even a Security-Copilot-specific page — it routes to a **generic Microsoft 365 commerce doc** about pay-as-you-go billing for Backup, OneDrive storage, SharePoint storage, and High Volume Email. That generic doc lists **four possible roles** that can complete setup (SharePoint Administrator, Billing Administrator, AI Administrator, or Global Administrator) — but Perception's own "Pay as you go" page only accepted **two** of those (Security Administrator or Global Administrator). The public documentation and the product's actual access check don't match. That generic doc does, helpfully, point toward the real relevant source for Copilot-based products ("Looking for information on Copilot Cowork or Work IQ API billing?"), which is how we found the SCU capacity article above.

## What this means for everything in this repo

**All 10 labs and every reference-doc exploration in this repository were free** — the banner states that Perception includes free usage during preview, so none of these playbook runs were billed to us. What an organization would pay after preview is not something these labs establish; check Microsoft's current public Perception pricing and licensing documentation rather than relying on the Security Copilot figures above.

## Evidence and limits

We could not view actual usage numbers for any session we ran — every "SCU consumed" column showed a dash throughout this entire project, and the Usage & costs page itself was inaccessible to our account. The SCU material above comes from public Security Copilot documentation and may not describe how Perception itself is billed; treat it as background, not as Perception pricing.

---

**Back to:** [Repository index](../../README.md#reference)
