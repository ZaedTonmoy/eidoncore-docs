---
title: "Advanced Features"
description: "Explore advanced ticketing features — SLA tracking, CSAT ratings, canned templates, AI reply drafts, ticket merging, auto-assignment, custom statuses, forms and automation integration."
---

# Advanced Features

Beyond core ticket handling, the ticketing system offers powerful features for agencies that handle high-volume client support.

## SLA tracking

Service Level Agreements define your first-response and resolution commitments per priority level. Set targets and business hours with **SLA** on the **Tickets** page (see [Ticket Basics](./overview#priority-levels)). It needs the **Manage SLA** permission, which Owners, Admins and Project Managers have by default.

<Image src="https://eidoncore.com/images/docs/tickets-sla-targets.webp" alt="The SLA Targets panel with first response, resolution and escalation times for low, medium, high and urgent tickets." width="1600" height="1018" />

### How SLA time is counted

<Callout kind="alert">
  Simple "resolved minus created" math is **wrong** for SLA. If a ticket bounces between "In Progress" and "Waiting on Client" — paused for 4 days out of 5 — the actual active time is 1 day, not 5.
</Callout>

The system accumulates **active time** only:

1. Every status change logs the time spent in the previous status
2. Time in an active status (e.g., Open, In Progress) counts toward the target
3. Time in a status that **pauses SLA** (e.g., Waiting on Client), or while the ticket is resolved or closed, does not count
4. With saved **business hours**, only time inside your working hours counts

### SLA alerts

- **Warning at 80%** of the target — the assignee is notified (or the default responders, usually owners and admins, when the ticket is unassigned)
- **Breach at 100%** — the same people are notified and the ticket is flagged as breached
- **First response** — tickets nobody on your side has answered yet get their own warning and breach alerts
- **Optional escalation** — fill in **Escalate after** for a priority to alert your owners and admins when a breached ticket stays open that long. You can also use the **SLA breached** automation trigger to reassign breached tickets

Only **public replies** by your team count as a first response (not internal notes).

<Callout kind="info">
  SLA tracking requires the **Pro plan** or higher. Free plan users see an upgrade prompt.
</Callout>

## CSAT ratings

When a ticket is resolved, the client can rate their experience:

- **1–5 star rating** with optional text comment
- Prompted via the resolution notification email and in the portal, with one reminder 48 hours later if they haven't rated
- Org Owners and Org Admins can rate any of their organization's tickets; Org Members can rate tickets they reported or watch
- Feeds into the **Support** report, client health scoring and the client's activity timeline

<Callout kind="info">
  CSAT ratings require the **Pro plan** or higher.
</Callout>

## Canned response templates

Save frequently used responses as reusable templates:

- **Title and content** — a title, a rich text body and an optional category
- **Template management** — under **Settings › Tickets › Templates**, for people who can manage tickets
- **Quick insert** — click **Templates** above the reply box and pick one

<Callout kind="info">
  Canned templates require the **Pro plan** or higher.
</Callout>

## AI reply drafts

In a ticket, AI can draft your next message so you start from more than a blank box:

- Tick **Internal note** first if you want a note for your team
- **Draft reply** writes a reply to the client's latest message, grounded in the ticket's conversation and the client's record
- **Draft internal note** (shown while **Internal note** is ticked) writes a note for your team instead
- The draft is added to your editor. Review and edit it, then send it yourself. AI never sends anything on its own
- If AI is unavailable, an offline draft (written without AI) is added and labelled as such

AI drafting uses your workspace's monthly AI allowance and follows your agency's AI settings.

## Ticket merging

When duplicate tickets arrive, merge them:

1. Open the duplicate ticket, go to **Details** and click **Merge into…**
2. Search for the target ticket. It must belong to the same organization
3. Replies and time entries move to the target, watchers are combined, an internal note is added, the duplicate is marked as merged, and the reporter is notified

Triage also flags likely duplicates and offers **Merge into** for them.

<Callout kind="alert">
  A ticket can't be merged into itself, and an already-merged ticket can't be merged again. Merging needs permission to manage tickets and the **Pro plan** or higher.
</Callout>

## Auto-assignment rules

Route tickets automatically (Enterprise plan) under **Settings › Tickets › Assignment Rules**:

| Method | Description |
|--------|-------------|
| **Specific User** | Assign to a named team member |
| **Round Robin** | Rotate across a pool of team members |
| **Least Busy** | Assign to the member with fewest open tickets |

**Conditions** (optional): ticket type and priority. When you set both, a ticket must match both. Rules with a higher priority number are checked first, and the first match wins.

## Custom statuses

Create statuses beyond the 6 defaults under **Settings › Tickets › Statuses**. Give each one a name and a color, tick **Resolved**, **Closed** or **Pauses SLA** where it applies, and drag to reorder.

<Callout kind="info">
  Custom statuses require the **Pro plan** or higher.
</Callout>

## Convert to task

When internal work is needed:

1. Click **Convert to Task** in the ticket's **Details** tab (or **Convert** in Triage, where you can also pick a list)
2. Select a project of the ticket's organization
3. A linked task is created with the ticket subject and description
4. The ticket tracks the client conversation; the task tracks the work

## Convert to proposal

Turn **Feature Request** and **Change Request** tickets into proposals (**Pro plan** or higher):

1. Click **Convert to Proposal** in the ticket's **Details** tab (or **Convert › Proposal** in Triage)
2. A new proposal is created with pre-filled subject and description
3. Creates a natural pipeline: **support request → proposal → billable project**

## Time tracking & billing

### Manual time entry and live timer

Open the ticket's **Time** tab. Click **Start Timer** to run a live timer, or **Log time manually** to enter hours, minutes, a date and a description. Tick **Billable** for time you'll charge for. Logging time on a ticket needs permission to manage tickets.

### Billing pathways

| Path | When | How |
|------|------|-----|
| **Service deduction** | Ticket linked to a support retainer | Logged hours are deducted from the service's remaining balance |
| **Invoice** | No service link | Unbilled ticket time appears in the client organization's time list and can be billed with **Bill time** |

<Callout kind="alert">
  Ticket time entries do **not** count toward project budgets. Support and project billing stay separate.
</Callout>

> **See also:** [Tasks](../tasks/collaboration#time-tracking) for task-level time tracking · [Projects](../projects#time-budget) for project-level time tracking · [Clients](../clients/contracts#time-billing) for organization-level time billing · [Services](../services/pricing#hours-credits-tracking) for service hour deductions · [Reports](../reports#time-export) for time export

## Inbound Email Replies

Clients and stakeholders can collaborate on tickets directly from their email inboxes:

- On plans with email-to-ticket (Pro and Enterprise), notification emails carry a reply address unique to the ticket
- Clients simply hit **Reply** in Outlook, Gmail, Apple Mail, or any standard mail app
- The reply is checked for spoofing and added to the ticket as a public reply
- Email signatures and quoted reply chains are stripped automatically to keep threads clean

## Ticket forms

Ask clients the right questions for each kind of request (**Pro plan** or higher):

- Build and publish the form under **Intake Forms** in the sidebar, then link it to a ticket **Type** under **Settings › Tickets › Forms**
- When a client picks that type in the **New request** sheet, the form's extra questions appear
- Answers are saved on the ticket, so your team has what it needs without a back-and-forth

## Automation integration

Tickets work with the [automation studio](../automations):

**Triggers:** ticket created, status changed, assigned, resolved, SLA breached, reply added, client replied, agent replied, internal note added, priority changed, type changed, tags changed.

**Actions:** assign ticket, change status, change priority, change type, add or remove a tag, add an internal note, create a ticket, and **AI triage**.

<Callout kind="tip">
  **AI triage** reads the ticket and adds an internal note with its sentiment, key issues, suggested priority and a draft reply. With escalation turned on, it can raise a Low or Medium ticket to High, but never to Urgent; that stays a person's call.
</Callout>

## Notifications

Ticket notifications cover the full lifecycle: created, assigned, status changed, client replied, agent replied, resolved, reopened, CSAT received, SLA warning, SLA breached, and escalated. They support bell, email and Slack delivery.

## Plan availability

| Feature | Free | Pro | Enterprise |
|---------|:----:|:---:|:----------:|
| Core ticketing and Triage | ✅ (100 open) | ✅ (500 open) | ✅ (unlimited) |
| SLA tracking | ❌ | ✅ | ✅ |
| CSAT ratings | ❌ | ✅ | ✅ |
| Canned templates | ❌ | ✅ | ✅ |
| Ticket forms | ❌ | ✅ | ✅ |
| Ticket merging | ❌ | ✅ | ✅ |
| Custom statuses | ❌ | ✅ | ✅ |
| Convert to proposal | ❌ | ✅ | ✅ |
| Email-to-ticket | ❌ | ✅ (1 mailbox) | ✅ (unlimited mailboxes) |
| Auto-assignment | ❌ | ❌ | ✅ |
