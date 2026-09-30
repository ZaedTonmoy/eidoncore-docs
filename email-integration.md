---
title: "Email & Gmail Integration"
description: "Turn emails into tasks, tickets, comments, and CRM records with the Gmail Add-on, browser extension, and dedicated capture email addresses."
---

## Overview

The EidonCore Email & Gmail integration bridges your email inbox and your agency workspace. You and your team can convert inbound client emails into actionable tasks, support tickets, CRM activity logs, and project comments without leaving your email client — and clients can reply to ticket notifications directly from their email inbox.

```mermaid
graph TD
    A["Client or Team Email"] --> B{"Capture Surface"}
    B -->|Gmail Add-on| C["In-Inbox Sidebar"]
    B -->|Browser Extension| D["Chrome / Edge Extension"]
    B -->|Direct Forward / BCC| E["Dedicated Capture Address"]
    B -->|Client Reply| F["Inbound Reply Webhook"]
    C --> G["EidonCore Capture Service"]
    D --> G
    E --> G
    F --> H["Public Ticket Reply (DKIM-Verified)"]
    G --> I["Task / Ticket / CRM Note / Comment Created"]
```

<Columns cols="3">
  <Card title="Gmail Add-on" icon="mail" href="#gmail-add-on">
    Native Google Workspace Add-on running in Gmail on web, desktop, and Android.
  </Card>
  <Card title="Capture Addresses" icon="at-sign" href="#dedicated-capture-addresses">
    Forward or BCC emails to unique project, task, or client capture email addresses.
  </Card>
  <Card title="Email-to-Ticket" icon="life-buoy" href="#email-to-ticket--inbound-replies">
    Clients reply directly to email notifications to post ticket replies.
  </Card>
</Columns>

---

## Multiple Capture Surfaces

EidonCore provides flexible ways to capture emails depending on how your team works:

<Tabs>
  <Tab title="Gmail Add-on" icon="mail">
    Install the **EidonCore for Gmail** add-on directly from the Google Workspace Marketplace:

    - Works in Gmail web, Google Workspace desktop, and the Gmail mobile app
    - Automatically identifies matching client organizations based on sender email address
    - 1-click conversion to a new task, ticket, or project comment
    - Attachments are automatically imported into the workspace file manager
  </Tab>

  <Tab title="Browser Extension" icon="chrome">
    Install the official EidonCore extension available on **Microsoft Edge Add-ons** and **Firefox Add-ons (AMO)** (with Chrome developer sideloading):

    - **In-Gmail Button**: Displays a direct **"→ EidonCore"** capture button on open emails in webmail (reads only that message, strictly on click).
    - **Global Hotkey (`Alt+Shift+E`)**: Instantly capture the current web page or highlighted selection from any browser tab into a task, ticket, or client note.
    - **Popup Search**: Search workspace tasks, projects, and client records directly from the browser extension popup.
    - **Live Timer Control**: View your active timer and stop/pause it directly from the browser toolbar.
  </Tab>

  <Tab title="Inbound Email Addresses" icon="inbox">
    Forward or BCC incoming emails to your agency's dedicated capture addresses:

    - **Personal Auto-Log BCC** — Add your secret BCC address on client emails to auto-log them to the organization's CRM timeline.
    - **Project Capture Address** — Forward project briefs directly into a project task backlog (`tasks+project-slug@...`).
    - **Support Mailbox** — Point your support email (e.g. `support@yourdomain.com`) to EidonCore to auto-create tickets.
    - **Client "Send to Agency"** — Clients receive a dedicated email address to submit work requests directly into the portal.
  </Tab>
</Tabs>

---

## Dedicated Capture Addresses

Every agency receives a secure capture subdomain (e.g. `@mail.youragency.eidoncore.com`). You can use five distinct address types:

### 1. Support Mailbox Addresses & Email Triage

Point your agency's customer support inbox to your EidonCore support alias:

```text
support@youragency.com ──(Forward)──► support+acme@mail.youragency.eidoncore.com
```

- When an email arrives from a known contact, EidonCore creates a new support ticket with status **Open** or **Triaged**.
- **Email Triage Queue (`/tickets?view=email-triage`)**: When unknown senders email support, messages are placed into the triage queue. Support agents can review, convert to a new client ticket, or dismiss with 1 click.
- Routing rules (Enterprise plan) automatically assign tickets by sender domain, keywords, or destination.
- HTML content, inline images, and file attachments are preserved cleanly.

### 2. Project Task Capture

Send or forward emails directly to a project's unique inbound address:

```text
tasks+website-redesign@mail.youragency.eidoncore.com
```

- Creates a new task in the target project with the email subject as the title.
- The email body becomes the rich text description.
- Attachments are linked to the newly created task.

### 3. Personal CRM Log Address & Auto-Forward Wizard

When emailing clients from your everyday email app, include your personal logging address in **BCC**:

```text
log+user-token@mail.youragency.eidoncore.com
```

- EidonCore inspects the **To:** recipient, identifies the matching client organization, and logs the email thread to the client's **Communication Timeline** in your CRM.
- **Auto-Forward Filter Wizard**: Go to **Settings → Integrations → Gmail** to generate a custom Gmail filter string (`from:(...)`) that automatically forwards correspondence from your clients' domains into your agency log.

### 4. Allowed Senders Verification

To prevent address spoofing and spam:
- Each staff member can register up to **5 allowed sender email addresses**.
- When adding an address, EidonCore sends a **6-digit verification code** to confirm ownership.
- Inbound capture emails sent from unauthorized addresses are safely quarantined or dropped.

---

## The Capture Inbox (`/inbox/capture`)

When emails are forwarded without a specific project or task tag, they arrive in your agency's **Capture Inbox**:

<Steps>
  <Step title="Open Capture Inbox" icon="inbox" titleType="p">
    Navigate to **Inbox → Captured Emails** in the sidebar.
  </Step>

  <Step title="Review the Email" icon="eye" titleType="p">
    Review the sender, subject, sanitized body, and attachments in a clean split-panel preview.
  </Step>

  <Step title="Convert with 1-Click" icon="check-circle" titleType="p">
    Choose how to route the message:
    - **Create Task** — select target project and assignee
    - **Create Ticket** — assign support priority and category
    - **Log to Client CRM** — attach as meeting note or email log
    - **Archive / Dismiss** — ignore promotional or spam emails
  </Step>
</Steps>

---

## Email-to-Ticket & Inbound Replies

Clients and stakeholders do not need to log into the portal to respond to support tickets or comments:

```mermaid
sequenceDiagram
    participant Agency as Agency Agent
    participant System as EidonCore System
    participant Client as Client Email Inbox
    Agency->>System: Posts public reply on TKT-104
    System->>Client: Sends branded notification email (Reply-To: tkt-104@mail.agency.com)
    Note over Client: Client reads email in Outlook/Gmail & clicks Reply
    Client->>System: Sends email reply: "Thanks! That resolved the issue."
    System->>System: Verifies DKIM & matches message ID
    System->>Agency: Appends public reply to TKT-104 & notifies assignee
```

### Security & Authenticity

To protect your workspace from email spoofing, EidonCore enforces strict cryptographic authentication:

- **DKIM & SPF Verification** — Inbound replies must pass DKIM validation matching the sender domain.
- **Unique Message Fingerprints** — Every notification email contains a signed cryptographic identifier in the headers, ensuring replies can only attach to the legitimate ticket thread.
- **Server-Side Sanitation** — Tracking pixels, quoted email reply chains, and marketing disclaimers are automatically stripped, leaving only the author's real response.

---

## Privacy & Redaction Controls

Agency emails often contain sensitive personal data, tracking cookies, or confidential billing numbers. EidonCore applies privacy controls before saving any email:

| Privacy Mode | What Is Stored |
|--------------|----------------|
| **Full** | Complete email subject, sender, recipients, and formatted body |
| **Content Only** | Subject and body content stored; personal recipient headers omitted |
| **Redacted** | Email body is scanned for credit card numbers, passwords, and PII; sensitive strings replaced with `[REDACTED]` |
| **No Trace** | Only records that an email was received; raw email body is discarded after task creation |

---

## Automations with Email

The automations engine supports two email triggers:

- **`email_linked`** — Fires whenever an email is converted into a task, ticket, or client note.
- **`email_received`** — Fires when an inbound message arrives at a support mailbox or capture address.

### Example Automation Rule

> **Trigger**: `email_received` (channel = Support Mailbox)  
> **Condition**: Subject contains "urgent" or "down"  
> **Action**: `ai_triage_ticket` → `send_notification` (Critical priority to On-Call PM)

---

## Plan Limits

| Feature | Free Plan | Pro Plan ($29/mo) | Enterprise ($79/mo) |
|---------|:---------:|:-----------------:|:-------------------:|
| **Inbound Emails** | 200 / month | 5,000 / month | Unlimited |
| **Email AI Runs** | 25 / month | 1,000 / month | Unlimited |
| **Support Mailboxes** | 0 | 1 mailbox | Unlimited mailboxes |
| **Email Retention** | 90 days | 365 days | Unlimited |
| **Gmail Add-on** | ✓ | ✓ | ✓ |
| **Enforced Privacy Policies** | ✗ | ✗ | ✓ |
