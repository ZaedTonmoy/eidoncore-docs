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
| **QuickBooks** | Send invoices, payments and credit notes to your accounting software |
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
5. Click **Test draft webhook** to send a test message, then **Save Settings**. After saving, the button reads **Test saved webhook**.

<Callout kind="info">
Posting to one Slack channel is included on every plan. Channel routing and digests need Pro or higher.
</Callout>

> **See also:** [Notifications](../notifications/integrations#slack-integration) for more on Slack notifications

### Gmail & Email

Turn client emails into workspace tasks and tickets from Gmail, or by forwarding to your workspace's capture addresses, with privacy controls. Client users see this page as **Send requests by email**.

> **See also:** [Email & Gmail Integration](../email-integration) for full setup instructions

### Accounting (QuickBooks Online)

Connect your QuickBooks Online company to send invoices, payments and credit notes automatically. Nothing is pulled back, and nothing in your accounting software is overwritten unless you ask. Owners and admins connect and disconnect; disconnecting stops sending but leaves what was already sent in place.

---

## Roles & Permissions

Manage roles under **Settings › Team & roles › Roles & Permissions**. The page has two groups: **Agency Roles** for your staff and **Organization Roles** for client contacts.

- See every system and custom role, with its number of members and permissions. Open one to see its **Assigned Members**
- Create custom roles with **Create Role**: give it a name, tick the permissions it needs (**Select All** ticks a whole group), then click **Create Role**
- Changes to a role apply to everyone who has it
- System role names can't be changed; create a custom role if you need a different name
- The **Agency Owner** role is read-only
- A custom role can be deleted once nobody has it

<Image src="https://eidoncore.com/images/docs/roles-create-role.webp" alt="The Create Role page with the name Contractor, a permission search for task, and three of the eight task permissions switched on." width="1600" height="900" caption="Search to find a permission faster" />

To change the role a person has, use the **Members** tab next to it: pick the new role, click **Update role** and confirm. Their access changes right away and they're notified. **Invite member** on the same tab adds someone new. See [Team](../team#managing-a-member).

### Agency Roles

Built-in agency roles: **Agency Owner**, **Admin**, **Accountant**, **Project Manager** and **Agency Member**.

| Plan | Custom Roles |
|------|--------------|
| Free | — |
| Pro | 5 |
| Enterprise | Unlimited |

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

On Enterprise, the workspace owner can **view as** a team member or a client to see the workspace exactly as they see it. It is read-only: every change is refused while you view as someone, and opening their conversations doesn't mark anything as read for them.

To start, open a team member's profile, go to the **Role & access** tab and click **View as member**. For a client contact, open their organization's **People** tab, select the person and click **View as** under **Portal access**. A bar at the top shows who you're viewing as; click **Exit View** to go back to yourself.

### Preview as Client

To check what a client sees, click **Preview as client** at the top of an organization or a project, then pick one of the client's portal users. You see their portal exactly as they do. A bar shows whose view it is; use **Preview as** to switch to another person, and **Exit preview** to go back to where you were. It is read-only too, and needs the same plan. A client with no portal user yet can't be previewed.

---

## Security Policies

Agency-wide security settings under **Settings › Agency › Security › Policies** (Enterprise):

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

View a log of security and administrative events in your workspace under **Settings › Agency › Security › Audit Log**. The audit log is included on Pro and higher.

- Filter by event type (every event your log holds can be filtered on)
- Turn on **Via AI only** to see just what was done through the [AI Connector](./ai-connector)
- See the event, who did it, the details (including which fields changed) and when
- 25 entries per page

Members who can manage agency settings see the whole workspace's log.

---
