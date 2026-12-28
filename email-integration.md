---
title: "Email & Gmail Integration"
description: "Turn emails into tasks, tickets, comments and CRM records with the Gmail add-on, the browser extension, capture addresses and the Capture inbox, and let clients reply by email."
---

## Overview

The EidonCore email integration connects your inbox with your workspace. Your team can turn client emails into tasks, tickets, CRM notes and comments without leaving their email, and clients can answer tickets, comments and conversations straight from their inbox.

Set it up in **Settings › Integrations › Gmail & email**. EidonCore never reads your mailbox — it only sees the emails you send to it or open it on.

```mermaid
graph TD
    A["An email"] --> B{"How it reaches EidonCore"}
    B -->|Gmail add-on| C["Sidebar in Gmail"]
    B -->|Browser extension| D["Button in Gmail, menu, shortcut"]
    B -->|Forward or BCC| E["Your capture addresses"]
    B -->|Upload| F[".eml file"]
    B -->|Client reply| G["Reply to a notification"]
    C --> H["Task / Ticket / Note / Comment"]
    D --> H
    E --> I["Command in the subject?"]
    I -->|Yes| H
    I -->|No| J["Capture inbox"]
    F --> J
    J --> H
    G --> K["Posted on the ticket, comment or conversation"]
```

<Columns cols="3">
  <Card title="Gmail Add-on" icon="mail" href="#ways-to-capture-email">
    A sidebar in Gmail on the web and in the Gmail app on iPhone and Android.
  </Card>
  <Card title="Capture Addresses" icon="at-sign" href="#capture-addresses">
    Forward or BCC emails to your own private addresses.
  </Card>
  <Card title="Reply by Email" icon="life-buoy" href="#reply-by-email">
    Clients answer tickets, comments and conversations from their inbox.
  </Card>
</Columns>

---

## Ways to Capture Email

<Tabs>
  <Tab title="Gmail Add-on" icon="mail">
    In **Settings › Integrations › Gmail & email**, under **Gmail add-on and browser extension**, click **Install from Google Workspace Marketplace**. The button appears when the add-on is available for your workspace. The add-on works in Gmail on the web and in the Gmail app on iPhone and Android. To link it, sign in with the same email address as your EidonCore account.

    **For your team**, the add-on offers: **Create task**, **Create ticket**, **Add comment**, **Reply on ticket**, **CRM note**, **New organization**, **Log time**, **Link to record** and **Summarize**. Logging an email and creating a follow-up from a CRM note need Advanced CRM.

    **For clients**, the add-on shows **Send to agency**: **Report an issue**, **Request work**, **Add task** or **Reply to ticket**.

    When you write an email, **Keep EidonCore in the loop** adds a copy address so replies on that thread are added automatically.
  </Tab>

  <Tab title="Browser Extension" icon="chrome">
    Install the EidonCore extension with the **Edge** or **Firefox** button in **Settings › Integrations › Gmail & email**. The buttons appear when the extension is available for your browser. For Chrome, use the **Bookmarklet (Chrome)** offered in the same place.

    - **Button in Gmail** — a **→ [workspace]** button on the email you have open. It reads only that email, and only when you click it
    - **Right-click menu** — capture the page, a link or selected text from any website
    - **Keyboard shortcut** — **Alt+Shift+E**
    - **Search** — find tasks, projects and organizations from the extension's popup
    - **Timer** — see your running timer and stop it

    In a white-labelled workspace, the extension shows your brand.
  </Tab>

  <Tab title="Capture Addresses" icon="inbox">
    Forward or BCC emails to your private capture addresses. See [Capture Addresses](#capture-addresses).
  </Tab>

  <Tab title="Upload" icon="upload">
    In the Capture inbox, use **Upload .eml** or drop the file on the page to add a saved email (up to 15 MB).
  </Tab>
</Tabs>

---

## Capture Addresses

Your addresses are listed in **Settings › Integrations › Gmail & email**. Each one is private and random, so keep it to yourself. If one gets out, click **New address** to replace it — the old one stops working.

| Address | What it does | Plan |
|---------|-------------|------|
| **Capture address** | Your personal address. Forward an email here to capture it | All plans |
| **Log address** | Add it in **BCC** when you email a client, and the email is logged to that client's timeline | Pro+ |
| **Thread addresses** | Added by **Keep EidonCore in the loop**, so replies on a thread are added automatically | Pro+ |
| **Project address** | Set in the project's **Settings** tab. Emails sent here become tasks in that project. Only members of your workspace can send to it | Pro+ |
| **Support mailbox address** | Forward your support inbox here to turn emails into tickets (see [Support Mailboxes](#support-mailboxes)) | Pro+ |
| **Request address** | Clients send work requests from their own inbox. Clients find theirs under **Send requests by email** | Pro+ |

### Addresses allowed to send here

Your account email can always send to your addresses. Under **Addresses allowed to send here** you can add up to **5** more. Each one is confirmed with a **6-digit code** that expires after 30 minutes. Emails from other senders are not captured.

### Forwarding from Gmail

If you set up Gmail to forward to your capture address, EidonCore shows Gmail's confirmation for you. On Pro+, **Automatic logging** walks you through a Gmail filter that forwards your clients' emails to your log address. Under **Never log** you can leave out a domain, an address or a subject word, or log known contacts only.

### Commands

Tell EidonCore what to do by starting the subject with a command (or adding it as a plus tag to the address):

| Command | What happens |
|---------|-------------|
| `task:` | Creates a task |
| `ticket:` | Creates a ticket |
| `note:` | Adds a CRM note |
| `log:` | Logs the email to a client's timeline |
| `private:` | Keeps the email with personal details removed and visible only to you |

Add details anywhere in the subject: `#project` for the project, `@person` to assign, `!high` or `!urgent` for priority, and `due:friday` for a due date.

Clients can use `issue:`, `work:`, `task: #project` and `private:`.

Without a command, the email goes to your [Capture inbox](#the-capture-inbox). Either way, you get a confirmation email.

---

## The Capture Inbox

Open **Capture inbox** under **Tools** in the sidebar to sort captured emails. Only you can see emails in your Capture inbox. Search it from the box at the top.

<Image src="https://eidoncore.com/images/docs/email-capture-inbox.webp" alt="The Capture inbox with two emails, one of them open, and the buttons Create Task, Create Ticket, More and Dismiss." width="1600" height="900" />

<Steps>
  <Step title="Pick an email" icon="inbox" titleType="p">
    The **To do** tab lists new emails. **Added** and **Dismissed** keep the ones you've handled.
  </Step>

  <Step title="Review it" icon="eye" titleType="p">
    Check the sender, subject, text and attachments.
  </Step>

  <Step title="Create something or dismiss it" icon="check-circle" titleType="p">
    Choose what to create — such as a task, ticket or CRM note — or add the email to a record you already have. Check **What gets saved**, then click **Create [item]**. Or click **Dismiss** for emails you don't need.
  </Step>
</Steps>

<Image src="https://eidoncore.com/images/docs/email-capture-review.webp" alt="The form that turns an email into a task, with the project chosen, the privacy options and the What gets saved preview open." width="1600" height="1067" />

On a computer, use the up and down arrows to move, **Enter** to create and **E** to dismiss.

---

## Bookmarklet and Share

Capture a web page, not just an email:

- **Bookmarklet (Chrome)** — in **Settings › Integrations › Gmail & email**, click **Bookmarklet (Chrome)**. Show your bookmarks bar (**Ctrl/Cmd + Shift + B**) and drag the **Send to [workspace]** button onto it, or create a bookmark yourself and paste the code shown as its address. On any page, select some text if you like and click the bookmark. It sends only the page title, address and your selection, and only when you click it.
- **Share from your phone** — with EidonCore installed as an app on Android, choose it in your phone's share menu (see [Installable App](./notifications/integrations#installable-app)).

Either way, a small window shows what was shared. Choose **Create a task or ticket** to open the same capture form, with its privacy options, or **Share in Messages** to post it in a conversation (not offered from the bookmarklet). Clients see **Send to your agency** instead. Shared pages count toward your monthly inbound emails.

---

## Support Mailboxes

Forward your support inbox (for example `support@yourdomain.com`) to your support mailbox address, and emails become tickets.

- Emails from known contacts become tickets
- Under **Emails from unknown senders**, choose what happens: **Hold for review** (the default), **Create a ticket anyway** or **Ignore**
- Review waiting emails on the **Tickets** page: click **N emails to route**, choose the organization and click **Create ticket**. They also appear in [Triage](./tickets/overview#triage)
- Set a default ticket type, and choose whether senders get an acknowledgement with their ticket number
- Routing rules that assign tickets automatically are available on Enterprise
- Answer from EidonCore, or send replies through a shared Gmail connection so they come from your own address

Support mailboxes are available on Pro (1 mailbox) and Enterprise (unlimited). If your monthly inbound email allowance runs out, support emails still wait in triage.

---

## Reply by Email

People don't need to sign in to answer. They can reply to:

- **Ticket notifications** — the reply is added to the ticket
- **Task comment notifications** — the reply is added to the comments
- **Conversation emails** — with **Chat by email** on, the reply is posted in the conversation (see [Messaging](./messaging#clients-reading-and-answering-by-email))

EidonCore checks that each reply comes from the address the email was sent to, and removes quoted earlier messages. If a reply can't be added, the sender gets an email saying their reply wasn't posted.

---

## Privacy Controls

Choose **What to include** when an email is saved:

| Option | What is stored |
|--------|----------------|
| **Everything, with sender details** | The full email, with sender and recipients |
| **Only the message content** | Subject and text, without the people's details |
| **Content with personal details removed** | Subject and text, with personal details removed |
| **Removed details, don't keep the original** | The text with personal details removed; the original email isn't kept |

Choose **Who can see the original email**: **Everyone who can see the record**, **Owners and admins only**, or **Only me**.

Card numbers, bank account numbers (IBANs) and codes are always masked. Whoever manages integrations sets the starting choices under **Privacy defaults**. On Enterprise, **Privacy rules everyone must follow** sets a minimum privacy level and how long originals are kept.

Clients using the Gmail add-on choose between full and redacted.

---

## Organization Emails

An organization's **Emails** view shows the email threads linked to that client. Turn on **Waiting for our reply** to see only threads you still need to answer. On Pro+, you can import an **.mbox** file of past emails (up to 50 MB).

To help EidonCore recognize a client's emails, add their **Email domains** in the organization's settings. The same place has a switch for whether their people can send requests by email.

Looking for the emails your workspace has **sent**? See [Emails your workspace sends](./notifications/config#emails-your-workspace-sends).

---

## Automations with Email

[Automations](./automations) have two email triggers (Pro+):

- **Email linked to a record** — when an email is turned into a task, ticket, comment or note
- **Email received on a capture address** — when an email arrives at a capture or support address

### Example Automation Rule

> **Trigger**: Email received on a capture address (your support mailbox)
> **Condition**: Subject contains "urgent" or "down"
> **Action**: Send a notification to your on-call PM

---

## Plan Limits

| Feature | Free | Pro | Enterprise |
|---------|:----:|:---:|:----------:|
| **Inbound emails** | 200 / month | 5,000 / month | Unlimited |
| **Email AI runs** | 25 / month | 1,000 / month | 5,000 / month |
| **Support mailboxes** | — | 1 | Unlimited |
| **Captured emails kept** | 90 days | 365 days | Unlimited |
| **Gmail add-on, extension, capture address, .eml upload** | ✓ | ✓ | ✓ |
| **Log and thread addresses, project addresses, auto-forwarding** | — | ✓ | ✓ |
| **Replying from your own Gmail** | — | ✓ | ✓ |
| **Clients sending requests by email** | — | ✓ | ✓ |
| **Advanced email AI** | — | ✓ | ✓ |
| **Enforced privacy policies** | — | — | ✓ |

**Inbound emails** count every email captured in a month — including ones you add by hand from the web, an .eml upload, the extension, the Gmail add-on or the share page. Once the allowance is used up, new emails are refused until next month. Stored emails don't count toward your storage.

**Email AI runs** also use your plan's monthly AI allowance. When either runs out, triage and reply drafts fall back to rules and templates.

See [Settings](./settings/billing#plans-billing) for your plan and usage.

---

## Permissions

| Permission | What it allows |
|-----------|---------------|
| **Use Email Capture** | Capture emails with the Gmail add-on, browser extension and your capture addresses (team) |
| **Send Requests by Email** | Send requests to your agency from Gmail or by forwarding (clients) |
| **View Linked Emails** | Read stored emails on records you can already see |
| **View Restricted Originals** | See originals restricted to admins, including hidden ticket requesters |
| **View Organization Emails** | See automatically logged client email on an organization's timeline |
| **Manage Integrations** | Set up support mailboxes and workspace email settings |

Email capture is on for every workspace at the start. Someone with **Manage Integrations** can switch it off for everyone with **Email integration is on for this workspace**, in **Settings › Integrations › Gmail & email**; the Capture inbox then leaves the sidebar.

In **Settings › Team & roles › Roles & Permissions** the first five sit in the **Email & Integrations** group and **Manage Integrations** in **Agency & Account**.
