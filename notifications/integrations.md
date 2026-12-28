---
title: "Integrations & Extras"
description: "Set up Slack notifications and digests, browser push, the installable app, release-note notices, and other platform emails."
---

## Slack Integration

Send notifications to Slack channels through incoming webhooks. Slack notifications arrive in addition to your inbox and email notifications, so your team stays informed without leaving Slack.

### Basic Setup

<Steps>
<Step title="Get a webhook URL" icon="link">
Create an incoming webhook in your Slack workspace (from Slack's app directory)
</Step>
<Step title="Add it in EidonCore" icon="settings">
Go to **Settings › Integrations › Slack** and paste it into **Default Webhook URL** on the **Slack Integration** card
</Step>
<Step title="Choose categories" icon="toggle-left">
Under **Notification Categories**, pick which categories go to Slack. If you pick none, every category is sent
</Step>
<Step title="Save and test" icon="zap">
Save, then use the **Test** button to send a test message. The card shows each step — draft, saved, tested — so you can see where you are. Use **Disconnect** to stop sending to Slack
</Step>
</Steps>

### Notification Format

Each Slack message shows:

- **A priority-colored sidebar** — red (critical), orange (risk), blue (action required), grey (informational)
- **An emoji prefix** — 🚨 critical, ⚠️ risk, 🔔 action required, 📋 informational
- **An Open button** that links straight to the item in EidonCore

Chat messages from direct messages, group messages and private channels are never posted to Slack.

### Channel Routing (Pro+)

Use **Add Channel Route** to send different categories to different Slack channels. For example:

- Invoice notifications → `#finance`
- Task assignments → `#dev-team`
- Client messages → `#client-comms`

Categories without a route go to your default webhook.

### Available Categories (32)

| Group | Categories |
|-------|------------|
| **Tasks** | Task Assigned, Task Status Changed, Mentions & Comments, Time Tracking |
| **Projects** | Project Lifecycle, Milestones, Project Members, Project Delayed, Deadline Approaching, Budget Alerts, Project Documents |
| **Invoices & Payments** | Invoice Created, Invoice Paid, Invoice Overdue, Invoice Viewed, Payment Failed, Recurring Invoice |
| **CRM & Clients** | Client Messages, Client Health, Follow-up Reminders, Contracts Expiring |
| **Team** | Team Updates |
| **Automations & Services** | Automation Failed, Service Purchased, Service Cancelled |
| **Platform** | Plan Updates, Bug Reports, Integrations |
| **Proposals** | Proposal Activity |
| **Approvals & Reports** | Approvals, Client Reports |
| **Tickets** | Ticket Activity |

### Slack Digests (Pro+)

Receive summary reports in Slack:

| Digest | Frequency | What it includes |
|--------|-----------|-----------------|
| **Daily Digest** | Every day | Revenue collected today, outstanding amount, overdue invoices, off-track projects, overdue tasks, team load |
| **Weekly KPI Summary** | Mondays | Weekly revenue, collection rate, task completion, overdue invoices, off-track projects |

Turn digests on under **Slack Digests** in **Settings › Integrations › Slack** and choose the **Delivery Hour (UTC)**.

### Automation Action

Automations can use **Send Slack Message** as an action. When the automation runs, it sends your message to Slack, with variables filled in the title and body.

<Callout kind="info">
**Plan availability:** The basic Slack webhook works on all plans. Channel routing and Slack digests need a **Pro** plan or higher.
</Callout>

To protect your workspace, each workspace can send up to 200 Slack notifications an hour. Your inbox is never capped.

> **See also:** [Automations](../automations) for automation triggers and actions · [Integrations](../settings/integrations) for every connection · [Notification Basics](./overview#escalation) for how alerts escalate

---

## Browser Push Notifications

Push notifications reach you even when EidonCore isn't open in a tab:

1. Go to **Settings › Notifications**
2. Turn on **Push Notifications** and allow notifications when your browser asks. Client users can also open their account menu and choose **Turn on notifications**
3. Notifications then appear as your system's own notifications, with **Done** and **Snooze 1 hour** buttons

If you blocked notifications earlier, enable them in your browser settings first. Push works alongside your inbox — it doesn't replace it. Each workspace can send up to 1,000 push notifications an hour.

On iPhone and iPad, push notifications only work in the installed app (see below).

### Installable App

EidonCore can be installed on desktop and mobile for an app-like experience. The installed app uses your agency's name and icon.

- **Desktop** — use your browser's **Install app** option in the address bar
- **Android** — use the install banner, or **Add to Home Screen** from the browser menu
- **iPhone and iPad** — in Safari, tap **Share › Add to Home Screen**
- **Client portal** — clients can choose **Install this app** in their account menu and follow the steps for their device

The installed app:

- Shows your unread count as a badge on its icon
- Supports push notifications (when turned on)
- Opens full-screen, without the browser's address bar
- On Android, appears in the share menu so you can turn something you share into a task or ticket

The installed app needs a connection to make changes. When you're offline, a banner tells you so.

For the phone app, see [Mobile](../mobile).

---

## Release Notes in Your Inbox

When a new EidonCore version is released, team members see a notice about it in their inbox for 7 days. Clear it with **Done** or **Clear all**. In a white-labelled workspace, only the owner sees these notices. Client contacts never see them.

---

## Platform Emails

Some emails are sent outside the notification inbox:

| Email | When it's sent |
|-------|---------------|
| **Welcome email** | When you register a new agency |
| **Password reset** | When you request a password reset |
| **Invitation email** | When you're invited to join a workspace |

These don't appear in your inbox.

To see every email your workspace sent, or to turn off a kind of email, go to **Settings › Email › Email log**. See [Emails your workspace sends](./config#emails-your-workspace-sends).

### Daily Chat Digest

If you have unread chat messages, a **daily chat digest** email summarizes them. You get it at most once a day, in addition to your regular notification digest.

> **See also:** [Messaging](../messaging) for conversations and per-conversation notification levels

> **See also:** [Configuration](./config) for your notification preferences
