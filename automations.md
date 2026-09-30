---
title: "Automations"
description: "Automate workflows with event triggers, conditions, and actions for tasks, invoices, projects, and notifications — no coding required."
---

Automate repetitive tasks and workflows in your agency. Set up rules that trigger automatically when specific events happen — no coding required.

---

## How Automations Work

Each automation follows a simple pattern:

**When** something happens (trigger) → **If** conditions are met → **Then** do something (action)

```mermaid
graph LR
    A[Event Occurs] --> B{Conditions Met?}
    B -->|Yes| C[Execute Actions]
    B -->|No| D[Skip]
    C --> E[Log Result]
    D --> E
```

For example:
> *When a task status changes to "Done" → If the project is "Website Redesign" → Then send a notification to the project lead.*

---

## Creating an Automation

Navigate to **Automations** in the sidebar and click **"New Automation"**.

The visual builder lets you configure:

<Steps>
<Step title="Name your automation" icon="tag">
Give your automation a descriptive name
</Step>
<Step title="Choose a trigger" icon="zap">
Select what event starts it
</Step>
<Step title="Set conditions" icon="filter">
Optionally narrow down when it runs
</Step>
<Step title="Define actions" icon="play">
Configure what happens when it fires
</Step>
</Steps>

### Automation Status

| Status | Meaning |
|--------|---------|
| **Active** | Running and monitoring for trigger events |
| **Paused** | Exists but won't fire until reactivated |

Toggle automations on/off at any time without deleting them.

---

## Available Triggers

EidonCore's automation engine monitors events across 10 distinct workspace domains:

| Category | Trigger | Fires When |
|----------|---------|-----------|
| **Tasks** | `task_created` | A new task is created |
| | `task_status_changed` | A task moves to a new status |
| | `task_completed` | A task is marked as Done |
| **Invoices** | `invoice_created` | A new invoice is issued |
| | `invoice_paid` | An invoice receives full payment |
| | `invoice_overdue` | An invoice passes its due date (daily scan) |
| **Projects** | `project_created` | A new project is created |
| | `project_completed` | A project status changes to Completed |
| **CRM & Clients** | `client_created` | A new client organization is added |
| | `client_status_changed` | A client moves stages in your CRM pipeline |
| | `deal_value_above` | Client expected value exceeds a configured threshold |
| | `health_changed_to_churn_risk` | Health score drops into Churn Risk |
| | `followup_overdue` | Scheduled CRM follow-up passes its due date |
| | `contract_expiring_soon` | Client contract approaches expiry (e.g. 30 days left) |
| | `client_inactive_30d` | No client activity recorded for 30 consecutive days |
| **Tickets** | `ticket_created` | A client or staff member opens a support ticket |
| | `ticket_status_changed` | Ticket moves status (e.g. to Waiting on Client) |
| | `ticket_assigned` | Ticket assigned or reassigned to a team member |
| | `ticket_resolved` | Ticket marked as Resolved |
| | `ticket_sla_breached` | First response or resolution SLA target breached |
| **Proposals** | `proposal_sent` | Proposal delivered to client contacts |
| | `proposal_accepted` | Client digitally signs and accepts a proposal |
| | `proposal_declined` | Client formally declines proposal |
| | `proposal_expired` | Proposal validity deadline passes |
| **Email** | `email_linked` | Inbound or Gmail add-on email converted to a record |
| | `email_received` | Inbound email arrives at a support mailbox |
| **Commerce** | `digital_product_purchased` | Successful payment for a digital product |
| **Team & Chat** | `comment_added` | Comment or internal note posted |
| | `member_joined` | New team member joins workspace |

---

## Conditions

Conditions filter when your automation executes. Rules support nested boolean groups (**ALL**, **ANY**, and **NOT**):

### Supported Operators

| Operator | What It Does | Example |
|----------|-------------|---------|
| `equals` / `not_equals` | Exact match on a field value | `priority equals URGENT` |
| `contains` / `not_contains` | Substring match or array membership | `subject contains "Billing"` |
| `starts_with` / `ends_with` | String prefix or suffix | `email ends_with "@acme.com"` |
| `in` / `not_in` | Value exists inside a configured list | `type in [BUG, INCIDENT]` |
| `gt` / `gte` / `lt` / `lte` | Numerical or ISO date comparison | `dealValue gte 5000` |
| `exists` / `is_empty` | Field presence check | `assigneeId is_empty` |

---

## Available Actions

Configure up to 20 sequential actions per automation rule:

| Action | What It Does | Key Configuration |
|--------|-------------|-------------------|
| **Send Notification** | In-app bell notification (mandatory system tier) | Message, optional Title and Recipient |
| **Send Email** | Branded email delivery to specified address | To, Subject, HTML Body |
| **Create Task** | Generates a new task in a project | Title, Description, Project, Assignee, Priority |
| **Update Task Status** | Moves the event task to a new status | Target Status |
| **Update Project Status** | Updates the event project phase | Target Status |
| **Create Comment** | Adds a comment or internal note to the record | Content, Internal Only flag |
| **Log Activity** | Posts an entry to the workspace activity audit feed | Message |
| **Send Slack** | Sends a Block Kit card to a Slack webhook | Webhook Target, Message |
| **Create Ticket** | Opens a client support ticket | Organization, Subject, Priority, Type |
| **Assign Ticket** | Assigns ticket to a specific team member | Target Assignee |
| **Update Ticket Status** | Moves ticket status | Target Status |
| **✨ AI Triage Ticket** | Runs AI sentiment analysis and auto-escalates urgent issues | Auto-Escalate flag, Diagnostic Note |
| **Update Client Status** | Moves organization to a new CRM pipeline stage | Target Status |
| **Create Follow-Up** | Schedules a CRM follow-up with due date | Title, Notes, Days from now, Assignee |

### Dynamic Variables

Action text fields support `{{variable}}` interpolation directly from the event payload:

| Variable | Inserts |
|----------|---------|
| `{{title}}` / `{{subject}}` | Name of the task, project, or ticket |
| `{{companyName}}` | Client organization name |
| `{{priority}}` | Priority level (Low, Medium, High, Urgent, Critical) |
| `{{status}}` | Current status label |
| `{{invoiceNumber}}` | Invoice identifier (e.g. `INV-00104`) |
| `{{fromEmail}}` | Inbound email sender address |
| `{{assigneeName}}` | Assigned team member's full name |

Dot-notation is also supported (e.g. `{{client.name}}`, `{{project.budget}}`).

---

## Execution Logs

Every automation run is recorded in the execution log:

| Column | Shows |
|--------|-------|
| **Trigger** | What event fired the automation |
| **Status** | Success or Failed |
| **Timestamp** | When it ran |
| **Details** | What conditions were checked and what actions were taken |

Review logs to troubleshoot failed automations or verify that rules are working correctly.

---

## Deferred Triggers

Some actions use **deferred triggers** to handle placeholder data:

- When a **Create Task** action creates a task, the task is initially a placeholder (e.g., title might contain `{{variable}}` syntax)
- Once the triggering event provides the full data, the task is updated with the resolved values
- This ensures tasks created by automations always have accurate, complete information

---

## Plan Limits

Automation counts are governed by your subscription plan:

| Plan | Maximum Automations |
|------|:------------------:|
| **Free** | 0 (not available) |
| **Pro** | 20 |
| **Enterprise** | Unlimited |

<Callout kind="info">
When a **Create Task** action fires, the system also checks your task quota. If your plan's task limit has been reached, the action will fail and the execution log will record the reason.
</Callout>

> **See also:** [Settings](./settings/billing#plans--billing) for plan limits

---

## Troubleshooting

### Failed Automations

When an automation fails:
- A **critical notification** is sent to agency owners immediately (bypasses digest and quiet hours)
- The notification is clickable and links directly to the automation editor
- Check the execution log for error details

### Common Issues

| Problem | Solution |
|---------|----------|
| Automation doesn't trigger | Verify the trigger type matches the event, check conditions |
| Action fails | Check that referenced users/projects still exist |
| Too many notifications | Add more specific conditions to reduce false matches |
| Duplicate actions | Review for overlapping automations with similar triggers |

---

## Permissions

| Permission | What It Allows |
|-----------|---------------|
| **View Automations** | See automation list and execution logs |
| **Create Automations** | Create new automation rules |
| **Edit Automations** | Modify existing automations |
| **Delete Automations** | Remove automations |

Available to: Owner, Admin, and Project Manager by default.

> **See also:** [Tasks](./tasks/overview) for task events that trigger automations · [Notifications](./notifications/overview) for notification delivery · [Projects](./projects) for project events
