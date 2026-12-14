# Reference: New Chat

Reference material, not a lab. "New Chat" is a conversational entry point we'd seen in the left nav throughout every lab in this repo, but never actually explored — this covers what it does and how it differs from the Playbooks catalog.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Page | Perception > New Chat |

## A conversational front door, with proactive suggestions

<p align="center"><img src="../../assets/screenshots/ref-newchat-01-interface.png" alt="New Chat landing page showing a free-text message box, What's happening suggestions, and Start from a playbook cards" width="900"><br><sub><b>New Chat</b> — a free-text <b>"Message Perception"</b> box, a <b>"What's happening"</b> panel that proactively surfaces real current tenant events (a new alert, a new incident) with one-click playbook suggestions, and a <b>"Start from a playbook"</b> row of quick-launch cards.</sub></p>

Asking it a generic question gets a generic, honest answer about its own scope:

<p align="center"><img src="../../assets/screenshots/ref-newchat-02-response.png" alt="Response to a generic question about what Perception can help with" width="900"><br><sub><b>"What can you help me with?"</b> — "I can help with Project Perception, including understanding, starting, and tracking agentic playbooks... In addition, I can assist with Microsoft Defender XDR investigations, including incident and alert analysis, triage summaries, affected entities, and security context for users, devices, and IPs."</sub></p>

## It routes you into the same playbooks — it doesn't replace them

We tested whether Chat could answer a real security question directly, using the exact alert its own "What's happening" panel had just surfaced: *"Tell me about the new alert for unfamiliar sign-in properties — what's the risk, and should I investigate further?"*

<p align="center"><img src="../../assets/screenshots/ref-newchat-03-routed-to-playbook.png" alt="Chat response embedding a pre-filled Triage alert playbook card inside the conversation" width="900"><br><sub><b>It reasoned for 1 second, then embedded a live, pre-filled playbook card right inside the chat</b> — "Recommend alert triage," the <b>Triage alert</b> playbook with its Alert dropdown already set to "unfamiliar sign-in properties," and its own <b>Start session</b> button. Its own explanation: "'Triage alert' is the best fit... The confirmation card is waiting for you to choose the exact alert because the alert title was ambiguous."</sub></p>

This settles the practical question of when to use which entry point:

| Entry point | Use it when |
| --- | --- |
| **Playbooks page** | You already know exactly which structured task you want (used throughout every lab in this repo). |
| **New Chat** | You're not sure which playbook fits, or want the system to suggest work based on what's actually happening in the tenant right now. |
| **Agents / Sessions pages** | Neither starts new work — they're for reviewing what's configured or what's already run. |

New Chat never bypasses the approval-conscious design documented throughout this repo: it still hands you a playbook card with a **Start session** button you have to click yourself. It's a smarter front door, not a shortcut around the structured flow.

We also noticed the chat session itself gets added to Sessions/Recents, titled by your own message — confirming it's tracked the same way as any other session in [Reference: Sessions](../02-sessions/README.md).

## Evidence and limits

We asked two short, harmless questions and did not click "Start session" on the routed playbook card, since doing so would have simply re-run [Lab 3](../../labs/03-triage-alert/README.md) against a different alert. We did not test whether a genuinely custom, non-playbook-shaped request (something with no matching structured workflow at all) produces a different kind of response.

---

**Next:** [Reference — Billing and usage](../06-billing-and-usage/README.md)
