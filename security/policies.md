---
title: "Policies & Auditing"
description: "Configure security policies, password requirements and AI features, review the audit log, and close a workspace."
---

## Security Policies

Set workspace-wide security rules under **Settings › Agency › Security › Policies**. You need permission to manage agency settings, and security policies are included on **Enterprise**.

| Policy | What It Does |
|--------|-------------|
| **Enforce Two-Factor Authentication** | Everyone in the workspace, including client portal users, must use 2FA. People who haven't set it up must do so before they can continue. You need 2FA yourself first. The page lists each member's 2FA status, with search and a role filter |
| **Idle Timeout** | Signs members out after a period of inactivity: No timeout, 30 minutes, 1, 2, 8 or 24 hours |
| **Max Session Lifetime** | Counted from sign-in, whatever the activity: No limit, 24 hours, 3, 7, 14 or 30 days. Without a limit, a session still ends after 4 hours without activity |
| **Require re-authentication for sensitive actions** | Members must enter their password again before sensitive actions: signing out of all sessions, regenerating 2FA backup codes and changing these security policies. Deleting an account always asks for the password |
| **Email Domain Restrictions** | Only people with email addresses at these domains (e.g. `youragency.com`) can be invited as team members. Existing members and client portal users aren't affected; pending invitations are checked again when accepted. Leave empty to allow any domain |

<Callout kind="info">
If your plan no longer includes security policies, the policies you already saved stay enforced. You can still turn them off.
</Callout>

---

## Password Requirements

All passwords must meet these requirements:

- At least **8 characters** long (and at most 128)
- At least **1 uppercase letter**
- At least **1 lowercase letter**
- At least **1 number**

These requirements apply to registration, password changes and password resets, for your team and for client portal users.

---

## Audit Logging

Security and administrative events in your workspace are recorded in the audit log (Pro and higher):

| Column | What It Shows |
|------------|---------------|
| **Event** | What happened (e.g. role changed, security policy changed, invoice sent) |
| **Actor** | Who did it. A **via AI** tag means it was done through the [AI Connector](../settings/ai-connector), as this person |
| **Details** | What changed, including the fields that changed |
| **Time** | When it happened |

Open the audit log under **Settings › Agency › Security › Audit Log** (you need permission to manage agency settings). Filter by event type, or turn on **Via AI only** to see just what was done through an AI assistant. Every event your log holds can be filtered on. Events and notification types are named in your language.

> **See also:** [Roles & Security](../settings/roles#audit-log)

---

## AI Features

Control how AI is used in your workspace under **Settings › Agency › Security › Policies**, in the **AI features** card. AI features send only the workspace content a request needs to the AI provider (Google Gemini, OpenAI or Anthropic), under terms that don't let them train on it.

<Image src="https://eidoncore.com/images/docs/settings-ai-features.webp" alt="The AI features card with Allow AI features, Client portal AI and Invoice questions switched on, and Help improve EidonCore AI switched off." width="1600" height="756" />

| Setting | What It Does |
|---------|-------------|
| **Allow AI features** | Copilot, drafting tools, email summaries and the [AI Connector](../settings/ai-connector). On by default. When off, no workspace data is sent to an AI provider |
| **Client portal AI** | Lets client users use AI in the portal (the assistant, drafting help, Ask AI), and connect their own AI assistant to the portal. When off, clients see no AI; your team keeps it |
| **Invoice questions** | Lets Organization Owners and Admins ask AI about an invoice in the portal. Works only while Client portal AI is on |
| **Help improve EidonCore AI** | Lets EidonCore use this workspace's recorded AI conversations to improve its AI. Conversations that used email or Google data are never included. **Off by default** |

---

## Automatic Clean-Up

To keep your workspace lean, old records are removed automatically:

| Record | Removed After |
|--------|---------------|
| Notifications and activity | 180 days |
| Automation run history | 90 days |
| The [email log](../notifications/config#emails-your-workspace-sends) | 90 days |
| Security events | 1 year |

---

## Closing a Workspace

The workspace owner can permanently close the workspace from **Settings › Agency › Security › Policies**, under **Danger Zone**.

1. Click **Close workspace**, type your workspace's short name (the one in its web address) to confirm, and enter your password (and your authenticator or recovery code if you use 2FA). Then click **Schedule closure**.
2. The workspace closes after a **14-day grace period**. It keeps working until then, and the owners are emailed the date. An owner can click **Keep workspace** to cancel.
3. When it closes, all projects, organizations, invoices, messages and files are deleted, and the subscription is cancelled (a lifetime plan is lost with it). Members who belong to no other workspace have their personal data erased.

If your workspace has sent invoices, you're asked to download the **invoice archive** first: every issued invoice, credit note, payment and stored PDF. The law in your country may require you to keep them for years. If you already have your own copy, tick **I keep my own copy of the invoices** instead. Export anything else you need before the date (see [Plan & Billing](../settings/billing)). Other members who manage settings see the scheduled closure but can't change it.

---
