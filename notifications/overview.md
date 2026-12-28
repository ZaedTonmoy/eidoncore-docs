---
title: "Notification Basics"
description: "Understand the notifications inbox, email and push delivery, priority levels, team notices, and how alerts are delivered."
---

Stay informed about what's happening in your workspace through the notifications inbox, email, push notifications, digest summaries, and Slack.

---

## The Notifications Inbox

The bell icon in the top-right of every page shows how many notifications need you. Click it to open your inbox.

| Tab | What it holds |
|-----|---------------|
| **Needs you** | Things that need you to act |
| **Updates** | Things worth knowing about |
| **Snoozed** | Notifications you snoozed, until they come back |
| **Done** | Notifications you've finished with |

On each notification you can:

- **Mark as done** — move it to **Done**
- **Snooze** — **In 1 hour**, **Tomorrow morning** or **Next week**
- **Mark as unread**
- Click it to jump straight to the task, invoice, project, conversation or other item

**Clear all** marks everything in the tab as done, after a **Clear N?** check, and you can undo it. When nothing is left, you'll see **You're all caught up**.

### The full inbox page

Click **Open the inbox** for a full-page view. Use the keyboard to work through it quickly: **J / K** to move, **Enter** to open, **E** for done, **S** to snooze and **U** for unread.

### Act without leaving the inbox

Many notifications let you act right where they are:

| Notification | Actions |
|--------------|---------|
| Unassigned task or ticket | **Assign to me** |
| Task assigned to you | **Start timer** |
| Comment, ticket reply or chat message | **Reply** (into the comment thread, the ticket or the conversation). Press **Ctrl+Enter** (**⌘+Enter** on a Mac) to send |
| Chat message | **React** with 👍 ✅ 🎉 ❤️ |
| Client approval | **Approve** or **Request changes** |
| Follow-up reminder | **Complete follow-up** |
| Request from your AI assistant | **Approve** or **Deny**, one by one or several at once |

Anything involving money always opens the item itself — there are no money actions in the inbox.

When an AI assistant connected through the [AI Connector](../settings/ai-connector#ai-approvals) wants to delete, send or change something important, its request waits here for 10 minutes. Nothing runs until you approve it. If it asks for several things together, tick the ones you agree with and choose **Approve all**, **Approve some, deny the rest**, or **Deny all**.

### Notifications that resolve themselves

When the work behind a notification is finished — the task is closed, the ticket resolved, the approval answered — the notification moves to **Done** on its own.

Notifications older than 180 days are removed automatically.

---

## Email Notifications

Notifications can also be delivered by email, depending on your preferences and the notification type.

### Delivery Modes

| Mode | How it works |
|------|-------------|
| **Instant** | Email sent when the event occurs |
| **Daily** | One summary email a day, at 08:00 your time |
| **Weekly** | One summary email on Mondays at 08:00 your time |

Default delivery mode depends on your role:

| Role | Default mode |
|------|-------------|
| Owner, Admin, PM, Organization Owner, Organization Admin | Instant |
| Accountant, Agency Member, Organization Member | Daily |

You can change this in **Settings › Notifications**.

To keep your inbox calm, some comment and chat emails are bundled: they wait about 10 minutes and arrive together, and if you've already read the item in EidonCore, no email is sent.

### Per-Category Email Control

Turn email on or off for each notification category. This lets you see everything in the inbox but only get emails for what matters most. See [Configuration](./config).

### Branded Emails

Notification emails carry your agency's logo, colors and signature. Each email has a button that opens the item, such as **View task** or **Open conversation**. The footer has two links:

- **Stop emails like this** — turns off email for that category
- **Unsubscribe from all** — turns off notification email. If you belong to more than one workspace, you can choose to stop only this workspace's emails

You'll still see everything in your inbox.

Important account emails, such as security alerts, still arrive.

If an address bounces or is reported as spam, EidonCore stops sending notification emails to it.

### See What Was Sent, or Stop It

Owners and people who manage settings can see every email the workspace sent in the last 90 days, and turn off kinds of email for a client, for the team, or for everyone, in **Settings › Email › Email log**. See [Emails your workspace sends](./config#emails-your-workspace-sends).

> To send from your own address, use **Settings › Email › Sending**. See [Email (SMTP) Setup](../settings/branding#email-smtp-setup).

---

## Push Notifications

Get notifications on your computer or phone even when EidonCore isn't open. Push notifications include **Done** and **Snooze 1 hour** buttons. Turn them on in **Settings › Notifications**, or choose **Turn on notifications** in the client portal's account menu. See [Integrations & Extras](./integrations#browser-push-notifications) and [Mobile](../mobile).

---

## Priority Levels

Every notification has a priority:

| Priority | Meaning | Behavior |
|----------|---------|----------|
| ● **Critical (P1)** | Money lost, something broken, a deadline missed badly | Always delivered at once — skips digests and quiet hours, and pushes to your devices even if you turned push off |
| ● **Risk (P2)** | Heading toward a problem — needs attention soon | Normal delivery, following your settings |
| ● **Action Required (P3)** | You need to do something specific | Normal delivery, following your settings |
| ○ **Informational (P4)** | Updates and context | Normal delivery, following your settings |

### Critical Events (P1)

- **Payment failed** and **Payment disputed**
- **Ticket SLA breached** and **Ticket escalated**
- **Automation failed**
- **Budget alert** at 100%
- **Security alerts**
- **Plan payment failed**
- **Integration failing**, including Stripe payouts being turned off
- **Proposal accepted** and **Counter-proposal received**

### Escalation

Some notifications become more urgent the longer they're left:

| Event | Escalation |
|-------|-----------|
| **Invoice overdue** | Day 1: Risk · Day 7: Critical · Day 30: Critical |
| **Project delayed** | Day 1: Risk · Day 7: Critical |
| **Ticket SLA** | Warning at 80%: Risk · Breached: Critical |
| **Client health** | At risk: Risk · Churn risk: Critical |
| **Budget alert** | 80%: Risk · 100%: Critical |
| **Contract expiring** | Risk |

### Cooldown & Grouping

To prevent alert fatigue:

- The same notification about the same item isn't repeated within **23 hours**. Critical notifications and conversation notifications (like chat replies) aren't held back.
- Similar notifications are grouped. See [Smart Grouping](./config#smart-grouping).

---

## Team Notices

Some events matter to everyone who handles them, not just one person. New tickets, invoices waiting for approval, payments and refunds, proposal activity, and plan and integration alerts reach every teammate whose role gives them access to that area.

---

> **See also:** [Configuration](./config) for quiet hours and categories · [Integrations & Extras](./integrations) for Slack and push notifications · [Mobile](../mobile) for phone notifications
