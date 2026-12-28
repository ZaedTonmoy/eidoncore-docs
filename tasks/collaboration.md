---
title: "Collaboration & Time"
description: "Track time on tasks, collaborate through comments, and share tasks externally."
---

## Time Tracking

EidonCore provides a unified time tracking system that connects tasks, projects, support tickets, monthly retainer quotas, and client invoices. Time tracking is for agency team members; client users don't log time.

### Global Timer Widget

While a timer is active, the **Global Timer Widget** floats at the bottom right of every page in the workspace:

- **Always Visible** — Monitor elapsed time in real time without keeping a task open. Minimize it to a small pill if it is in the way
- **One Timer at a Time** — You can run one timer at a time. Stop the running timer before you start another
- **Quick Controls** — Pause, resume, or stop and log the time, and add a description of the work
- **Cross-Device Continuity** — Timers derive elapsed duration from server timestamps, so your time remains accurate even if you switch browser tabs, close your laptop, or switch to the [Mobile App](../mobile)
- **Forgotten Timers** — A timer left running for more than 12 hours stops by itself. Its time is saved as non-billable so you can check it, and you are notified

### Live Timer on Tasks

Click **Start timer** in a project's header, or open a task, go to its **Activity** tab and click **Start Timer** under Time Tracking:

- The timer starts immediately and shows in the Global Timer Widget
- You can navigate away to other pages, projects, or documents while the timer runs in the background
- When you click **Stop**, the exact time is logged as a time entry. You can round entries later, when you bill them
- When a task moves to a status that counts as done, any timer running on it stops automatically and the person timing it is notified

### Manual Time Logging

Log work done offline or after the fact:

| Where | What you enter |
|-------|----------------|
| **On a task** — the **Activity** tab, **+ Log Time** | **Date**, **Minutes** and an optional **Note**. Click **Log** to save |
| **On a project** — **New › Log time**, or the **Time & budget** tab | **Hours**, **Minutes**, **Description** and whether it is **Billable** |

- For **usage-based** services, check **Overtime** to explicitly bill hours beyond the monthly included allowance
- Click the pencil on an entry to change it, or delete it, while it isn't billed
- The Agency Owner and Admins see everyone's entries on a task. Other team members see their own
- Logging time on a project needs permission to edit projects. By default the Agency Owner, Admins and Project Managers have it; other team members log their time on tasks
- Assignee Notification: If a team member logs time on a task assigned to someone else, the assignee receives an automatic notification

### Quota & Retainer Deductions

For projects linked to a monthly service retainer:

- Every billable hour you log is automatically deducted from the client's balance: included hours first, then top-ups
- When **80%** of the included hours are used, and again when they are used up, agency owners and the account manager are notified. **The client's contacts are notified too**
- Deleting an unbilled time entry automatically restores the consumed quota hours back to the client's balance

### Billed Entry Protection

<Callout kind="alert">
Once a time entry is on an invoice, it is locked. It displays a 🔒 lock icon and cannot be edited or deleted.
</Callout>

To change it, remove its line from the draft invoice or delete the draft; the entry is then unbilled again. Voiding an invoice that was already sent does not unlock its time.

### Billing and Exporting Time

- **Bill time** on a project (or from the client's organization) turns unbilled time and billable expenses into a draft invoice. See [Projects](../projects#bill-time)
- **Reports** can export every time entry that matches your filters to a spreadsheet. See [Reports](../reports#time-export)

> **See also:** [Projects](../projects#time-budget) for project budgets · [Tickets](../tickets/features#time-tracking-billing) for support ticket billing · [Invoicing](../invoicing/overview#line-items) for generating invoices from time entries · [Services](../services/pricing#hours-credits-tracking) for quota setup · [Reports](../reports) for team utilization reports

---

## Comments & Collaboration

### Adding Comments

Leave comments on tasks to discuss work, ask questions, or share updates.

- **Standard comments** are visible to everyone with access to the task, including the client's portal users. This is the default
- **Internal comments** are only visible to agency staff (not visible to client users in the portal). Turn on **Internal note** below the comment box before you post

You can add images and files to a comment with the paperclip. Deleting a comment needs the **Delete Comments** permission (the Agency Owner and Admins by default) and removes its replies too.

### Threaded Replies

Reply directly to a comment to keep conversations organized in threads. A reply to an internal comment is internal too.

### @Mentions

Type `@` followed by a team member's name to mention them. They'll receive a notification linking directly to the comment.

### Reactions

React to comments with emojis for quick feedback: 👍, ❤️, 😂, 😮, 😢 or 😡.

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

> **See also:** [Keyboard Shortcuts](../keyboard-shortcuts#page-shortcuts) for task keyboard shortcuts

---
