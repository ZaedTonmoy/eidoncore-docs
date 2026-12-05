---
title: "Collaboration & Time"
description: "Track time on tasks, collaborate through comments, and share tasks externally."
---

## Time Tracking

EidonCore provides a unified time tracking system that connects tasks, projects, support tickets, monthly retainer quotas, and client invoices. Time tracking is for agency team members; client users don't log time.

### Global Timer Widget

The **Global Timer Widget** lives persistently in the top navigation bar across every page in the workspace:

- **Always Visible** — Monitor elapsed time in real time without keeping a task open
- **One Timer at a Time** — You can run one timer at a time. Stop the running timer before you start another
- **Quick Controls** — Pause, resume, discard, or stop and log with an optional work description directly from the header pill
- **Cross-Device Continuity** — Timers derive elapsed duration from server timestamps, so your time remains accurate even if you switch browser tabs, close your laptop, or switch to the [Mobile App](../mobile)

### Live Timer on Tasks

Click **Start timer** in any task panel, or in a project's header:

- The timer starts immediately and docks into the Global Timer Widget
- You can navigate away to other pages, projects, or documents while the timer runs in the background
- When you click **Stop**, the duration is rounded to the nearest minute and logged to the task's time entries list
- When a task moves to a status that counts as done, any timer running on it stops automatically and the person timing it is notified

### Manual Time Logging

Log work done offline or after the fact by clicking **"Log Time"** on any task or project:

- Enter **Duration** (e.g. `1h 30m` or decimal hours)
- Add a **Work Description** explaining what was done
- Toggle **"Billable"** (defaults to true for client projects)
- For **usage-based** services, check **Overtime** to explicitly bill hours beyond the monthly included allowance
- Assignee Notification: If a team member logs time on a task assigned to someone else, the assignee receives an automatic notification

### Quota & Retainer Deductions

For projects linked to a monthly service retainer:

- Every logged hour is automatically deducted from the organization's monthly quota balance
- When the monthly balance reaches **80% and 100% utilization**, agency owners and account managers receive proactive alerts
- Deleting an unbilled time entry automatically restores the consumed quota hours back to the client's balance

### Billed Entry Protection

<Callout kind="alert">
Once a time entry is imported into an invoice and billed to a client, it becomes **permanently immutable**. It displays a 🔒 lock icon and cannot be edited or deleted.
</Callout>

To modify a billed entry, the associated invoice line item must first be voided or unlinked.

### Billing and Exporting Time

- **Bill time** on a project (or from the client's organization) turns unbilled time and billable expenses into a draft invoice. See [Projects](../projects#bill-time)
- **Reports** can export every time entry that matches your filters to a spreadsheet. See [Reports](../reports#time-export)

> **See also:** [Projects](../projects#time--budget) for project budgets · [Tickets](../tickets/features#time-tracking--billing) for support ticket billing · [Invoicing](../invoicing/overview#line-items) for generating invoices from time entries · [Services](../services/pricing#hours--credits-tracking) for quota setup · [Reports](../reports) for team utilization reports

---

## Comments & Collaboration

### Adding Comments

Leave comments on tasks to discuss work, ask questions, or share updates.

- **Internal comments** are only visible to agency staff (not visible to client users in the portal)
- **Standard comments** are visible to everyone with access to the task

### Threaded Replies

Reply directly to a comment to keep conversations organized in threads.

### @Mentions

Type `@` followed by a team member's name to mention them. They'll receive a notification linking directly to the comment.

### Reactions

React to comments with emojis for quick feedback — 👍, ❤️, 😂, 🎉, 🤔, 👀, 🚀, and more.

The comment author is notified when someone reacts to their comment.

> **See also:** [Notifications](../notifications/overview) for comment and mention notifications

---

## Task Sharing

Share a task externally using a **public share link** — anyone with the link can view the task details without logging in.

Agency staff can turn the share link on or off from the task panel. Turning it off stops the link from working.

### Sharing a Task by Link

1. Open the task and click **Share** at the top of the task panel.
2. The public link is created and copied to your clipboard (**Public link copied**). The button now reads **Public link on**.
3. Paste the link wherever you need it — an email, a chat, a document.

To stop sharing, click **Public link on** again. The old link stops working at once; if you share again later, a new link is created. Sharing and unsharing are recorded in the task's activity log.

Only agency team members who can edit the task, and can open it, can share it. Clients can't create public links.

### What the Link Shows

The shared page is read-only and shows:

- Title, status, priority, project, assignee and due date (marked overdue when it has passed)
- Who created the task and when
- The description, labels and checklist
- Subtasks, except private ones
- The latest 100 comments, **without internal comments**

Time entries, the task's attachments list and the rest of your workspace are not shown (pictures placed inside the description or a comment do show). If the task is archived, or its project is archived or deleted, the link stops working. A link opened very many times in a short while is paused for a few minutes.

<Callout kind="alert">
Anyone with the link can read what's listed above. Check the description and comments before sharing, and turn the link off when it's no longer needed.
</Callout>

> **See also:** [Keyboard Shortcuts](../keyboard-shortcuts#task-drawer) for task keyboard shortcuts

---
