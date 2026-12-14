# Reference: Sessions

Reference material, not a lab. This documents the Sessions page — where every playbook run, by every user in the tenant, is tracked — and the mechanics behind its status labels, filters, and stop behavior.

| Item | Value |
| --- | --- |
| Environment | Prepared demo tenant (Limited Public Preview) |
| Page | Perception > Sessions |

## Two views of the same data

Sessions defaults to a **Kanban board**, one column per status:

<p align="center"><img src="../../assets/screenshots/ref-sessions-01-kanban-board.png" alt="Sessions Kanban board with five status columns" width="900"><br><sub><b>Kanban board</b> — In progress, Waiting for input, Completed, Ended with failures, Stopped. Note "Waiting for input" showing "No sessions yet" — this column is often empty; it fills only when an agent genuinely needs a human decision.</sub></p>

A **"View as list"** toggle switches to a flat, sortable table instead:

<p align="center"><img src="../../assets/screenshots/ref-sessions-02-list-view-table.png" alt="Sessions list view with columns for status, started by, last activity, playbook, and agents" width="900"><br><sub><b>List view</b> — Session title, Status, Started on, <b>Started by</b>, Last activity, Playbook, and Agents (shown as small colored icons matching each agent's catalog tile).</sub></p>

## The 5 statuses are exhaustive — and only one of them is actionable

The **Status** filter confirms there are exactly 5 possible values, matching the 5 Kanban columns one-to-one — nothing hidden:

<p align="center"><img src="../../assets/screenshots/ref-sessions-03-status-filter.png" alt="Status filter dropdown showing five checkboxes" width="500"><br><sub><b>Status filter</b> — In progress, Waiting for input, Completed, Ended with failures, Stopped. No sixth option exists.</sub></p>

| Status | Supposed meaning | What we've actually proven about it, across every lab |
| --- | --- | --- |
| In progress | Agent is still actively working. | Can be stale — [Lab 7](../../labs/07-protect-against-a-threat/README.md#4-the-session-badge-said-in-progress--even-after-every-agent-had-finished) showed this for hours after every agent had genuinely finished. |
| Waiting for input | Paused, needs a human decision before continuing. | The only status that's genuinely actionable — something needs your click, such as the approval gate in [Lab 9](../../labs/09-run-web-pen-test/README.md#4-second-attempt-a-different-verified-domain). |
| Completed | Finished successfully, no errors. | Usually accurate, but not a guarantee of real output — [Lab 4](../../labs/04-detect-emerging-threats/README.md#3-second-attempt-retry--the-agent-badge-said-completed-but-the-task-still-failed)'s retry showed "Completed" with zero usable artifacts. |
| Ended with failures | Something genuinely errored. | Can be wrong the other way — [Lab 9](../../labs/09-run-web-pen-test/README.md#5-the-results-36-vulnerabilities-one-critical)'s completed, 36-finding engagement still showed this label. |
| Stopped | A human manually ended the session before it finished. | A deliberate interruption, not a failure — see below for what "Stopped" actually looks like mid-transition. |

## Filters: a tenant-wide activity feed, not just "your" sessions

Sessions is shared tenant-wide — the **"Initiated by"** filter lists every person who has ever started a session in this tenant (a long list of real names in this shared training environment). We're not reproducing that list or its screenshot here, consistent with keeping other users' activity out of this repo — but the mechanism itself is simple: a people-picker, same as any other multi-user activity log.

The **"Agents"** filter is more interesting, because it doesn't match either list we'd built up from the Agents catalog or Unified RBAC:

<p align="center"><img src="../../assets/screenshots/ref-sessions-04-agents-filter.png" alt="Agents filter dropdown listing nine agent names including a new one never seen before" width="500"><br><sub><b>Agents filter</b> — 9 names. Includes <code>Web App Risk Reduction Agent</code> (the "ghost" agent from <a href="../01-agents-catalog/README.md">Reference: Agents catalog</a>) and, for the first time anywhere, <b>"Security Analyst Agent"</b> — a name that appears in none of the Agents catalog's 8 entries nor the Unified RBAC roles list.</sub></p>

Between the Agents catalog page, the Unified RBAC roles list, and this filter, we now have **three different, overlapping-but-inconsistent lists of agent names** from the same product. None of them is the complete picture on its own. We did not chase down what "Security Analyst Agent" actually is or whether any session used it in this date range — reported as found, not resolved.

## Stopping a session is not instant

Opening another user's in-progress "Run web pen test" session (same target domain as [Lab 9](../../labs/09-run-web-pen-test/README.md), different session) caught it mid-stop:

<p align="center"><img src="../../assets/screenshots/ref-sessions-05-stopping-session-banner.png" alt="Session showing a Stopping session banner after Stop session was clicked" width="900"><br><sub><b>"Stopping session... [user] has requested to end this session. Some agent tasks might continue until the session is fully stopped."</b> Clicking Stop doesn't instantly kill the run — it's a request, and in-flight work can keep going briefly afterward.</sub></p>

## Evidence and limits

We did not click "Stop session" on any session ourselves — this banner was observed on another user's already-stopping session. We did not resolve what "Security Analyst Agent" is, whether it has ever actually run, or why it doesn't appear in either the Agents catalog or Unified RBAC under that exact name.

---

**Next:** [Reference — Playbooks catalog](../03-playbooks-catalog/README.md)
