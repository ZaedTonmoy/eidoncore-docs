---
title: "Integrations"
description: "Every way EidonCore connects to the tools you already use — what each connection does, where to set it up, and which plans include it."
---

EidonCore connects to payments, chat, email, accounting and AI tools. Most connections are set up in **Settings › Integrations**; a few (like the Gmail add-on or the phone app) are installed on your own device. This page lists them all and links to the detailed guide for each.

---

## Settings › Integrations

Open **Settings › Integrations** to see each connection with its status (**Connected**, **Not Connected**, **Enabled** or **Not Enabled**). Click a row to open its page. A lock means your plan doesn't include it.

| Integration | What it does | Who sets it up | Plans | Guide |
|-------------|--------------|----------------|-------|-------|
| **Stripe** | Take card, wallet and bank payments on invoices, store purchases and subscriptions | Owner and Admins | All plans | [Payments](../invoicing/payments#stripe) |
| **Slack** | Post workspace notifications to your Slack channels | Owner and Admins | All plans. Channel routing and digests: Pro+ | [Slack](../notifications/integrations#slack-integration) |
| **Gmail & email** | Turn emails into tasks, tickets and CRM notes; let clients send requests and replies by email | Each person sets up their own capture; members with **Manage Integrations** set up support mailboxes and workspace options | All plans. Some features Pro+ | [Email & Gmail](../email-integration) |
| **QuickBooks** | Send invoices, payments, credit notes, refunds and Stripe fees to your books | Owner and Admins | All plans | [Accounting Sync](../invoicing/accounting) |
| **AI Connector** | Let Claude, ChatGPT, Cursor and other AI assistants work in your workspace through MCP | Owner and Admins enable it; each person connects their own tool, and clients can too if you allow it | Pro, Enterprise and lifetime plans | [AI Connector](./ai-connector) |

**Who sees what:**

- **Stripe** and **Slack** appear for the owner and members who can manage agency settings.
- **QuickBooks** appears for the owner, admins and members who can view invoices (Accountants, for example), who see the connection's status and sync log.
- **AI Connector** appears for every agency team member; members who can't manage settings see whether it's enabled.
- **Client users** see **Send requests by email**, where they find their own request address. They also see **AI Connector** when your workspace lets clients connect their own AI assistant to the portal (see [Clients and the AI Connector](./ai-connector#clients-and-the-ai-connector)).

> **See also:** [Roles & Security](./roles#integrations) for the Stripe and Slack setup steps

---

## Apps and Tools You Install

These connect from your own browser, mailbox or phone. Each one signs in to your workspace and acts with your own permissions.

| Tool | What it does | Where to get it | Guide |
|------|--------------|-----------------|-------|
| **Gmail add-on** | A sidebar in Gmail (web, iPhone and Android) to create tasks, tickets, comments and CRM notes from an email | Google Workspace Marketplace (link in **Settings › Integrations › Gmail & email**) | [Email & Gmail](../email-integration#ways-to-capture-email) |
| **Browser extension** | A button on the open email in Gmail, right-click capture from any page, quick search and your running timer | Microsoft Edge Add-ons and Firefox Add-ons | [Email & Gmail](../email-integration#ways-to-capture-email) |
| **Bookmarklet** | Capture any web page from Chrome without installing anything | **Settings › Integrations › Gmail & email** | [Bookmarklet and Share](../email-integration#bookmarklet-and-share) |
| **Installable web app** | EidonCore on your desktop or home screen, with push notifications and a share target on Android | Your browser's **Install app** or **Add to Home Screen** | [Installable App](../notifications/integrations#installable-app) |
| **Phone app** | The whole workspace on iPhone and Android | See the guide | [Mobile App](../mobile) |

---

## Connections Inside Other Features

| Connection | What it does | Guide |
|------------|--------------|-------|
| **Send Slack message** automation action | Posts a message to Slack when an automation runs | [Automations](../automations#available-actions) |
| **Store embeds** | Put a buy button or pricing table on your own website (Pro+) | [Store & Checkout](../services/catalog#embeds) |
| **Custom domain** | Serve your client portal and store from your own address | [Branding & Email](./branding#custom-domains) |
| **Your own email server (SMTP)** | Send workspace emails from your own address | [Branding & Email](./branding#email-smtp-setup) |
| **Browser push notifications** | Notifications on your desktop or phone, even when EidonCore isn't open | [Notification Basics](../notifications/overview#push-notifications) |

---

## Disconnecting

Each integration's page has its own **Disconnect** (or turn-off) option. Disconnecting stops new data from flowing; what was already sent or created stays where it is. To remove the browser extension's access, disconnect it from the extension's own settings or uninstall it.
