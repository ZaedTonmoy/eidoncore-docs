---
title: "Configuration"
description: "Configure delivery methods, digests, quiet hours, notification categories, scope, smart grouping, personality settings, and the emails your workspace sends."
---

Set your preferences in **Settings › Notifications**. Your choices are personal — they don't change anyone else's notifications.

Click **Save Preferences** when you're done. The switches under **Personality** save on their own.

---

## Delivery Methods

| Method | What it does |
|--------|-------------|
| **Email Notifications** | Send notifications to your email address |
| **Emails from [workspace]** | Shown if you belong to more than one workspace — turn off email from one workspace without affecting the others |
| **In-App Notifications** | Show notifications in your inbox (the bell) |
| **Push Notifications** | Get notified even when the app isn't open. If your browser blocks them, enable them in your browser settings first |

---

## Digest Frequency

Choose **Instant**, **Daily** or **Weekly** email. Daily emails arrive at 08:00 and weekly emails on Mondays at 08:00, in the time zone you set under **Quiet Hours**. See [Delivery Modes](./overview#delivery-modes) for the defaults per role.

---

## Quiet Hours

Under **Quiet Hours**, set a **Start Time**, an **End Time** and a **Timezone** (**Auto-detect** picks the one your device uses). To stop using quiet hours, clear the two times.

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

To keep your mailbox calm, email starts off for these: **Task status changed**, **Time logged**, **Invoice created**, **Invoice viewed**, **Recurring invoice generated**, **Organization message received**, **Project lifecycle**, **Milestone completed**, **Project membership**, **Project documents** and **Team updates**. You still see them in your inbox. Turn on their **Email** switch if you want them by email too.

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

The scope applies to **Task assigned to me**, **Task status changed**, **Time logged**, **Project delayed**, **Deadline approaching**, **Project lifecycle**, **Milestone completed**, **Budget alert**, **Project documents**, **Ticket activity** and **Approvals**.

PMs start with **My projects** and Agency Members with **Only mine**. Client contacts always see notifications scoped to their organization.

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

These switches save as soon as you change them.

| Setting | What it does | Default |
|---------|-------------|---------|
| **Workspace voice** | **Professional**, **Friendly** or **Playful** wording for good news and routine work, for your whole team. Alerts, money, security and everything clients read stay professional. Only owners and people who manage settings can change it | Professional |
| **Celebrations** | Small celebrations when you finish things | On |
| **Sounds** | A chime for items meant for you and critical alerts, never during quiet hours | Off |
| **Morning email** (**Morning brief** in the client portal) | One email at about 08:00 your time: what's due today, what's waiting on you, and what's new on your clients and projects. Days with nothing new are skipped | Off |
| **Friday wins** | One email on Friday at about 16:00 your time with the week's wins: work finished, hours logged, ratings and more | Off |

---

## Emails Your Workspace Sends

The settings above are personal. Owners and people who manage settings can also see and control the emails the **whole workspace** sends, to clients and to the team. Go to **Settings › Email › Email log** (see [Email Log](../settings/branding#email-log)).

### See What Was Sent

The **Sent** tab lists every email the workspace sent in the last 90 days: who it went to, the client and service it was about, what kind of email it was, and whether it arrived. The text of the email isn't kept there. Search by address or subject, or filter by client, kind and status:

| Status | Meaning |
|--------|---------|
| **Sent** | It left EidonCore |
| **Delivered** | It reached the other person's mail server |
| **Failed** or **Bounced** | It didn't arrive. Check the address |
| **Marked as spam** | The person reported it as spam |
| **Turned off** | It wasn't sent, because someone turned off this kind of email |

<Image src="https://eidoncore.com/images/docs/email-log.webp" alt="The Sent tab of the Email log with eight emails, their recipients and clients, and the statuses Delivered, Turned off and Bounced." width="1600" height="1114" />

### Turn Off Emails You Don't Need

<Image src="https://eidoncore.com/images/docs/email-log-turn-off.webp" alt="The Turn off emails dialog with the client Bluewater Dental, ticket emails and the client's people chosen." width="1600" height="900" />

<Steps>
<Step title="Click Turn off emails" icon="mail-x">
Or click **Turn off emails like this** next to an email in the list, which fills in the form for you
</Step>
<Step title="Choose what to stop" icon="filter">
Pick a **Client**, a **Service**, a **Kind of email**, or a mix. Only emails that match everything you choose are turned off
</Step>
<Step title="Choose whose emails" icon="users">
**The client's people**, **Our team** or **Everyone**. Tick **Also stop the notification inside the app** if you don't want it in the inbox either
</Step>
<Step title="Check and confirm" icon="check">
You see how many emails from the last 30 days match. Click **Turn off**
</Step>
</Steps>

Everything you turned off is listed under the **Turned off** tab, with who did it and when. Click **Turn back on** to undo it.

You can stop notification emails by category, and also: automatic invoices, payment reminders and statements, receipts and refunds, unread chat messages, daily and weekly summaries, emails from automations, and automatic replies to incoming email.

<Callout kind="info">
**These always go out:** emails someone sends by hand, sign-in and security emails, signed copies, and notices before a card is charged. Slack messages aren't affected.
</Callout>

Each person's own notification settings still apply on top. Turning a kind of email back on here doesn't turn it on for someone who switched it off for themselves.

