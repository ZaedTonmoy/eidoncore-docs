---
title: "Automations"
description: "Automate workflows in the automation studio with event triggers, conditions, branches and actions for tasks, tickets, billing, projects and conversations — no coding required."
---

Automate repetitive tasks and workflows in your agency. Build workflows that run automatically when specific events happen — no coding required.

---

## How Automations Work

Each workflow follows a simple pattern:

**When this happens** (trigger) → **Only continue if** (conditions) → **Then do this** (actions)

```mermaid
graph LR
    A[Event Occurs] --> B{Conditions Met?}
    B -->|Yes| C[Run Actions in Order]
    B -->|No| D[Skip]
    C --> E[Log the Run]
    D --> E
```

For example:
> *When a task is completed → only continue if it's in the "Website Redesign" project → then create a review task in the same project.*

---

## The Automations Workspace

Go to **Automations** in the sidebar. The workspace has three views:

| View | What It Shows |
|------|--------------|
| **Workflows** | Every workflow with its status, steps and recent runs. Search, filter by status or module, and sort |
| **Templates** | Ready-made recipes you can use as a starting point, such as "Give urgent tickets a fast lane" or "Welcome a new organization" |
| **Run history** | Every run, step by step, with the event data and run details |

Each workflow's card has buttons to **Open workflow**, **Duplicate**, **Pause** or **Activate**, and **Delete** it (deleting also removes its run history). Click the number of runs to see that workflow's history.

In the [phone app](./mobile) you can see your workflows, and pause or resume them.

### Workflow Status

| Status | Meaning |
|--------|---------|
| **Active** | Runs when a matching event occurs |
| **Paused** | Exists but won't run until you activate it |
| **Paused by plan** | Paused after a plan change. Activate it again once your plan has room for another workflow |

### Templates

Open **Templates** and click **Use template**. It opens as a paused draft: choose your own people and records, adjust the details, and test it before you activate it.

| Template | What it does |
|----------|--------------|
| **Catch an urgent customer reply** | Raises a ticket's priority and tells the assignee when a customer's reply says "urgent" |
| **Turn a handoff note into next steps** | Tags the ticket and creates a follow-up task when an internal note mentions a handoff |
| **Give urgent tickets a fast lane** | Flags new urgent or critical tickets and tells the team |
| **Keep completed work moving** | Creates a review task in the same project when a task is completed |
| **Make every assignment clear** | Tells the new assignee when a task changes hands |
| **Keep overdue invoices in sight** | Tells your team when an invoice is seven days overdue |
| **Welcome a new organization** | Schedules a personal follow-up two days after you add a client |
| **Bring a missed follow-up back** | Reminds the owner of a follow-up one day after its due date |
| **Turn 🎫 into a ticket** | Makes a ticket when someone on your team reacts 🎫 to a client's message |
| **Reply outside office hours** | Posts your away message when a client writes outside office hours, once per conversation per day |

---

## Building a Workflow

Click **Create workflow** to open the **Workflow studio**, or **Build with AI** to describe what should happen and get an editable draft.

<Image src="https://eidoncore.com/images/docs/automation-builder.webp" alt="The Workflow studio with a workflow for new bug reports: a trigger, a condition, an if/else step that is selected, and three actions." width="1600" height="1147" caption="Select a step to change it on the right" />

<Steps>
<Step title="Name it" icon="tag">
Give the workflow a name and, optionally, a description
</Step>
<Step title="Choose a trigger" icon="zap">
Pick the event under **When this happens**, and narrow it with event filters (for example, a specific project or status)
</Step>
<Step title="Add conditions" icon="filter">
Under **Only continue if**, add conditions and groups. Leave them empty to let every matching event continue
</Step>
<Step title="Add actions" icon="play">
Under **Then do this**, click **Add action**. A workflow can have up to **20 steps**. Actions run in order, and a failed action stops the remaining steps. Use **Add if/else** to branch into **If true** and **Otherwise** paths, up to three levels deep. After the branch, both paths join again
</Step>
<Step title="Test and save" icon="check-circle">
Click **Test workflow** to try a sample event, then switch it from **Paused** to **Live** and click **Save workflow** (or press **Ctrl+S**, **⌘+S** on a Mac)
</Step>
</Steps>

The studio shows the workflow as a canvas: select a step to configure it, drag to move around, and use the zoom and fullscreen buttons for bigger workflows. A workflow can't be saved until every step is complete; the studio lists what still **Needs setup**.

### Test Workflow

**Test workflow** opens a sample event you can edit. Click **Run preview**. It shows whether the trigger filters and conditions match, which branch would be taken, and what each action would do. **No actions run, no messages are sent and no records change.**

### AI Drafts

**AI draft** in the studio, or **Build with AI** on the Automations page, turns a plain description into a workflow. Type what should happen under **What should happen?** and click **Create draft**. An AI draft always starts **paused**, so you can review its trigger, conditions and actions and test it before you activate it.

---

## Available Triggers

| Category | Triggers |
|----------|---------|
| **Tasks** | New task created, Task status changed, Task completed, Task assignee changed, Task priority changed, Task due date changed |
| **Projects** | New project created, Project status changed, Project completed |
| **Billing** | Invoice created, Invoice sent, Invoice viewed by the client, Invoice due soon, Invoice becomes overdue, Invoice partly paid, Invoice paid, Invoice voided, Invoice disputed, Payment failed, Client says they paid, Promised payment date passed, Refund issued, Credit note issued, Late fee applied |
| **Organizations** | New client added, Client status changed, Deal value exceeds threshold, Client health changed to Churn Risk, Follow-up is overdue, Follow-up completed, Contract approaching expiry, Client inactive for 30+ days |
| **Tickets** | Ticket created, Ticket status changed, Ticket assigned, Ticket resolved, Ticket SLA breached, Public ticket reply added, Internal ticket note added, Customer replied to a ticket, Team member replied to a ticket, Ticket priority changed, Ticket type changed, Ticket tags changed |
| **Proposals** | Proposal submitted for review, Proposal sent to client, Proposal opened by the client, Client asked about a proposal, Client requested changes to a proposal, Proposal accepted by client, Proposal declined by client, Proposal expired, Proposal withdrawn, Proposal replaced by a new version, Proposal converted |
| **Email** | Email linked to a record, Email received on a capture address |
| **Conversations** | Client sent a message, Client waiting too long, Team reacted to a message |
| **Collaboration** | Comment added, Team member joined, Digital product purchased |

Some triggers let you set the timing:

| Trigger | You set | Default |
|---------|---------|---------|
| **Invoice becomes overdue**, **Follow-up is overdue** | **Days overdue** | 1 day |
| **Invoice due soon** | **Days before the due date**, 1 to 14 | 3 days |
| **Contract approaching expiry** | **Days before expiry** | 30 days |
| **Client inactive for 30+ days** | **Days without activity**, 30 or more | 30 days |
| **Deal value exceeds threshold** | **Value threshold** | Any increase |
| **Client waiting too long** | **Office hours waiting**, 1 to 168 | 4 hours |

Triggers that wait for a date (overdue invoices and follow-ups, expiring contracts, inactive clients) are checked once a day.

---

## Conditions

Conditions filter which events reach your actions. Group them with **All match**, **Any match** or **None match**, and nest groups for more complex logic.

| Comparison | Example |
|----------|---------|
| **is** / **is not** (optionally ignoring case) | Priority is Urgent |
| **contains** / **does not contain**, **contains any of** / **contains all of** | Subject contains "Billing" |
| **starts with** / **ends with** | Email ends with "@acme.com" |
| **is one of** / **is not one of** | Type is one of Bug, Incident |
| **greater than** / **at least** / **less than** / **at most** | Deal value at least 5000 |
| **exists** / **is missing or empty** / **is not empty** | Assigned to is missing or empty |

For ticket replies and comments, you can also **match reply or comment text** to continue only when the text contains a phrase.

---

## Available Actions

| Category | Actions |
|----------|---------|
| **Tasks** | Create a task, Update task status, Assign a task, Update task priority, Set a task due date, Add a task tag |
| **Tickets** | Create a ticket, Assign ticket, Update ticket status, Update ticket priority, Change ticket type, Add or remove a ticket tag, Add an internal ticket note, AI ticket triage & diagnostic note |
| **Projects & Organizations** | Update project status, Update organization status, Schedule a follow-up, Complete a follow-up |
| **Billing** | Draft a payment reminder for review, Send an approved payment reminder |
| **Conversations** | Post in the conversation, Turn the message into a ticket |
| **Communication** | Send notification, Send email, Send Slack message, Add a comment, Log activity |
| **Flow** | If / else |

A few things to know:

- **Send email** only goes to people your workspace already deals with: team members, client contacts, billing addresses and invoice recipients. There is a daily limit on automation emails, and Owners can turn them off for a client or for everyone. See [Emails your workspace sends](./notifications/config#emails-your-workspace-sends)
- **Post in the conversation** adds an internal note for your team, or posts your approved away message for the client
- **Payment reminder** drafts go to a review queue and are never sent automatically. The send action only uses wording that was approved
- An automation never sets off another automation

### Event Variables

Action text fields can include data from the event. Use **Insert variable** next to a field to pick from the event's available data (for example the task or ticket title, organization name, priority or status).

---

## Automations Act With Their Author's Permissions

A workflow runs unattended, so it can only do what the person who created it can do:

- **Saving**: you can't save a workflow with an action you aren't allowed to do yourself. The studio tells you which action
- **Activating**: the author must still be an active member with those permissions
- **Each run**: if the author has left or lost a permission a step needs, the workflow is switched off, the run is logged with the reason, and the workspace owners are told once. A step that touches a record outside the author's access is skipped and logged, while the workflow keeps running for records they can change

---

## Run History

Every run is recorded in **Run history**:

| Each run shows | Details |
|--------|-------|
| **Workflow** | Which workflow ran |
| **Status** | Succeeded, Failed, Running or Skipped |
| **Time** | When it ran |
| **Event data** and **Run details** | Open the run to see what set it off, and what each step did or why it stopped |

Search the runs, or filter by status or workflow. Review runs to troubleshoot failures or confirm that workflows behave as expected. An event that doesn't match the conditions isn't listed.

---

## Plan Limits

| Plan | Workflows | Runs per month |
|------|:---------:|:--------------:|
| **Free** | Not available | — |
| **Pro** | 20 | 10,000 |
| **Enterprise** | Unlimited | 100,000 |

When the month's runs are used up, workflows don't run until the month turns (UTC). Each refused run is noted in the run history with the reset date, and the people who manage your plan are told. Steps that need a feature your plan doesn't include, or a used-up AI allowance, are skipped with a note rather than failing.

> **See also:** [Settings](./settings/billing#plans-billing) for plan limits

---

## Troubleshooting

### Failed Automations

When a workflow fails, the owners and staff who can view automations get an alert that links to the workflow. To avoid noise, the alert is sent on the first failure, again after 5 failures in a row, and then at most once a day while it keeps failing. Check **Run history** for error details.

### Common Issues

| Problem | Solution |
|---------|----------|
| Workflow doesn't run | Check that it's **Active**, that the trigger and event filters match, and run **Test workflow** with a sample event |
| A step is skipped | Open the run in **Run history**: the author may lack access to that record, or the plan may not include the step |
| Workflow switched off on its own | Its author left or lost a permission. Activate it again once the author has the permission back, or create a new workflow |
| Too many notifications | Add more specific conditions to reduce matches |
| Duplicate actions | Look for overlapping workflows with similar triggers |

---

## Permissions

| Permission | What It Allows |
|-----------|---------------|
| **View Automations** | See workflows and run history |
| **Create Automations** | Create new workflows |
| **Edit Automations** | Change existing workflows |
| **Delete Automations** | Remove workflows |

Available to the Owner and Admin by default. Other roles can be given these permissions in a custom role.

> **See also:** [Tasks](./tasks/overview) for task events that trigger automations · [Tickets](./tickets/features#automation-integration) for ticket automations · [Notifications](./notifications/overview) for notification delivery
