---
title: "Configuration"
description: "Configure delivery methods, digests, quiet hours, notification categories, scope, smart grouping, and personality settings."
---

Set your preferences in **Settings › Notifications**. Your choices are personal — they don't change anyone else's notifications.

---

## Delivery Methods

| Method | What it does |
|--------|-------------|
| **Email** | Send notifications to your email address |
| **Emails from [workspace]** | Shown if you belong to more than one workspace — turn off email from one workspace without affecting the others |
| **In-App** | Show notifications in your inbox (the bell) |
| **Push Notifications** | Get notified even when the app isn't open. If your browser blocks them, enable them in your browser settings first |

---

## Digest Frequency

Choose **Instant**, **Daily** or **Weekly** email. Daily emails arrive at 08:00 and weekly emails on Mondays at 08:00, in the time zone you set under Quiet Hours. See [Delivery Modes](./overview#delivery-modes) for the defaults per role.

---

## Quiet Hours

Set a **start time**, **end time** and **time zone** for a quiet period:

- Non-critical emails are held and sent afterwards as one **While you were away** summary
- Non-critical push notifications aren't sent during quiet hours
- Critical (P1) notifications **always** get through
- Your inbox still collects everything, so you'll see it when you're back

---

## Notification Categories

Under **Notification Categories**, each category has an **In-App** switch, an **Email** switch and, where it applies, a **Scope**.

<ExpandableGroup>
<Expandable title="Tasks">

| Category | Example events |
|----------|---------------|
| **Task assigned to me** | Task assigned or reassigned to you |
| **Task status changed** | Task completed, subtask done, checklist completed, file uploaded |
| **Comment mentioned me** | New comment, reply or @mention |
| **Time logged** | Time logged on your tasks by others |

</Expandable>
<Expandable title="Invoices">

| Category | Example events |
|----------|---------------|
| **Invoice created** | Invoice sent or updated |
| **Invoice paid** | Payment recorded (partial or full) |
| **Invoice overdue** | Invoice past its due date |
| **Payment failed** | A payment didn't go through |
| **Recurring invoice generated** | A recurring invoice was created |
| **Invoice viewed** | Client opened the invoice |

</Expandable>
<Expandable title="Projects">

| Category | Example events |
|----------|---------------|
| **Project delayed** | Project or milestone past its deadline |
| **Deadline approaching** | Task or project due soon |
| **Project lifecycle** | Project completed or status changed |
| **Milestone completed** | Project milestone reached |
| **Project membership** | Added to or removed from a project |
| **Budget alert** | Project budget at 80% or 100% |
| **Project documents** | Documents created or updated |

</Expandable>
<Expandable title="Clients">

| Category | Example events |
|----------|---------------|
| **Organization message received** | A client wrote in a conversation |
| **Follow-up reminder** | CRM follow-up due or overdue |
| **Contract expiring** | Client contract nearing its end |
| **Client health changed** | Client health score changed significantly |

</Expandable>
<Expandable title="Team, Automations & Services">

| Category | Example events |
|----------|---------------|
| **Team updates** | Role changed, member removed |
| **Automation failed** | An automation couldn't finish |
| **Service purchased** | Client purchased or activated a service; hours or credits used up |
| **Service cancelled** | Client cancelled a subscription |

</Expandable>
<Expandable title="Other">

| Category | Example events |
|----------|---------------|
| **Proposal activity** | Proposal viewed, accepted, declined or countered |
| **Ticket activity** | New tickets, replies, SLA warnings |
| **Plan & subscription** | Trial ending, plan payment issues |
| **Bug reports** | Updates on bug reports |
| **Integrations** | An integration needs attention |
| **Approvals** | Items waiting for approval, and answers to your requests |
| **Client reports** | Client reports ready or viewed |
| **Email integration** | Captured emails and email requests |

</Expandable>
</ExpandableGroup>

Chat notifications (mentions, replies, reactions, direct messages) follow each conversation's own notification level — see [Messaging](../messaging#notification-level-per-conversation).

**Account security** notifications are always on. A few other important notifications, such as role and plan alerts, also arrive even if you turned their category off.

Not every role sees every category — only the ones relevant to you appear.

---

## Notification Scope

For categories that support it, choose how broadly you're notified:

| Scope | What you receive |
|-------|-----------------|
| **All** | Notifications for everything in the workspace you have access to |
| **Only mine** | Only notifications where you're directly involved |
| **My projects** | Notifications for projects you're a member of |

PMs start with **My projects** and Team Members with **Only mine**. Client contacts always see notifications scoped to their organization.

---

## Smart Grouping

To prevent notification overload, similar notifications are grouped:

| Pattern | Instead of... | You see... |
|---------|--------------|------------|
| Same type + same item + same day | 5 separate "time logged" on Task A | One grouped notification for Task A |
| Same type, several items, same day | 3 separate "task due tomorrow" alerts | "3 tasks due tomorrow" |
| Several updates on one project in a day | Member added + File uploaded + Status changed | One "project updated" notification |

Critical (P1) notifications are never grouped. A **23-hour cooldown** also stops the same notification about the same item from repeating.

---

## View History

Click **View History** to see the notifications you've received.

---

## Personality

| Setting | What it does | Default |
|---------|-------------|---------|
| **Workspace voice** | **Professional**, **Friendly** or **Playful** wording for the whole workspace. Only owners and people who manage settings can change it | Professional |
| **Celebrations** | Small celebrations when you finish things | On |
| **Sounds** | A chime for items meant for you and critical alerts, never during quiet hours | Off |
| **Morning brief** | At 08:00 your time: what's due today, what's waiting on you, and follow-ups | Off |
| **Friday wins** | A look back at the week's wins, Fridays at 16:00 your time | Off |

