---
title: "Roles & Security"
description: "Configure team roles and permissions, enforce security policies, and review the audit log."
---

## Integrations

Manage your connected services under **Settings › Integrations**. Each integration shows whether it is connected or enabled. Members without permission to manage settings can still see which integrations are available.

| Integration | What It Does |
|-------------|--------------|
| **Stripe** | Accept payments for invoices, services and subscriptions |
| **Slack** | Send workspace notifications to your Slack channels |
| **Gmail & email** | Turn emails into tasks and tickets from Gmail or by forwarding, with privacy controls |
| **QuickBooks Online / Xero** | Send invoices, payments and credit notes to your accounting software |
| **AI Connector** | Connect Claude, Cursor and other AI assistants (see [AI Connector](./ai-connector)) |

### Stripe

<Steps>
<Step title="Open the Stripe integration" icon="settings">
Go to **Settings › Integrations › Stripe**.
</Step>
<Step title="Connect your account" icon="credit-card">
Click **Connect with Stripe** and connect a new or existing Stripe account.
</Step>
<Step title="Complete verification" icon="check-circle">
Finish Stripe's onboarding. The page then shows your account, onboarding status and whether payouts are enabled.
</Step>
</Steps>

Once connected, clients can pay invoices through Stripe, and recurring billing and one-time charges use your Stripe account. Use **Open Stripe Dashboard** to manage the account itself, or **Disconnect** to remove it.

### Slack

1. Go to **Settings › Integrations › Slack**.
2. Enter your **Default Webhook URL** (a Slack incoming webhook). All notifications go here unless you route them elsewhere.
3. Choose your **Notification Categories**.
4. Optionally add **Channel Routing** to send specific categories to their own channels, and turn on **Slack Digests**: a **Daily Digest** and a **Weekly KPI Summary**, delivered at the hour (UTC) you choose.
5. Click **Test** to send a test message, then save. You can test the draft webhook before saving.

<Callout kind="info">
Posting to one Slack channel is included on every plan. Channel routing and digests need Pro or higher (including every lifetime tier).
</Callout>

> **See also:** [Notifications](../notifications/integrations#slack-integration) for more on Slack notifications

### Gmail & Email

Turn client emails into workspace tasks and tickets from Gmail, or by forwarding to your workspace's capture addresses, with privacy controls. Client users see this page as **Send requests by email**.

> **See also:** [Email & Gmail Integration](../email-integration) for full setup instructions

### Accounting (QuickBooks Online & Xero)

Connect your QuickBooks Online company or Xero organization to send invoices, payments and credit notes automatically. Nothing is pulled back, and nothing in your accounting software is overwritten unless you ask. Owners and admins connect and disconnect; disconnecting stops sending but leaves what was already sent in place.

---

## Roles & Permissions

Manage roles under **Settings › Agency › Roles & Permissions**. The page has two groups: **Agency Roles** for your staff and **Organization Roles** for client contacts.

- See every system and custom role, with its number of permissions and its **Assigned Members**
- Create custom roles with **Create Role**, and search permissions while you edit
- System role names can't be changed; create a custom role if you need a different name
- The **Agency Owner** role is read-only

### Agency Roles

Built-in agency roles: **Agency Owner**, **Admin**, **Accountant**, **Project Manager** and **Agency Member**.

| Plan | Custom Roles |
|------|--------------|
| Free | — |
| Pro / Lifetime tier 1 | 5 |
| Enterprise / Lifetime tiers 2–5 | Unlimited |

### Organization (Client Portal) Roles

Client contacts with portal access get one of these roles:

| Role | Access Level |
|------|-------------|
| **Organization Owner** | Projects, tasks, files, invoices, proposals, tickets, messaging and reports, plus managing the organization's own members |
| **Organization Admin** | Same as Organization Owner, but can only view the organization's members |
| **Organization Member** | Project work: tasks, files, comments, messaging, proposals and tickets. No invoices |

Custom client roles hold client portal permissions only, so only those are listed when you edit one.

> **See also:** [Team](../team) for detailed role descriptions, seats and permissions · [Clients](../clients/overview#portal-access) for portal access setup

### View As

On Enterprise (and lifetime tiers 2–5), the workspace owner can **view as** a team member or a client to see the workspace exactly as they see it. It is read-only: every change is refused while you view as someone, and opening their conversations doesn't mark anything as read for them.

To start, open a team member's profile, go to the **Access** tab and click **View as member**. For a client contact, open their organization's **People** tab, select the person and click **View as** under **Portal access**.

---

## Security Policies

Agency-wide security settings under **Settings › Agency › Security** (Enterprise and lifetime tiers 2–5):

| Policy | Description |
|--------|-------------|
| **Enforce Two-Factor Authentication** | Everyone in the workspace, including client portal users, must set up 2FA |
| **Idle Timeout** | Sign out after a period of inactivity (up to 24 hours) |
| **Max Session Lifetime** | Require a new sign-in after a set period (up to 30 days) |
| **Re-Authentication** | Ask for the password again before sensitive actions |
| **Email Domain Restrictions** | Only allow team invites to specific email domains |

> **See also:** [Security Policies](../security/policies) for full details

---

## Audit Log

View a log of security and administrative events in your workspace under **Settings › Agency › Audit Log**. The audit log is included on Pro and higher.

- Filter by event type (every event your log holds can be filtered on)
- See the event, who did it, the details (including which fields changed) and when
- 25 entries per page

Members who can manage agency settings see the whole workspace's log.

---
