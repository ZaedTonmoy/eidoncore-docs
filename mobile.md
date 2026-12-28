---
title: "Mobile App"
description: "Run your agency from your phone: install the EidonCore web app today, and see what the iPhone and Android app does, from Home and conversations to time tracking and push notifications."
---

## Overview

You can work from your phone in two ways: install EidonCore from your phone's browser, which works today, or use the EidonCore phone app for iPhone and Android once it's in the app stores. Both show the same workspace, for agency owners, project managers, team members and clients alike.

```mermaid
graph TD
    A["EidonCore phone app"] --> B["Home: what needs you"]
    A --> C["Tasks, projects, organizations"]
    A --> D["Conversations"]
    A --> E["Time tracking"]
    A --> F["Push notifications"]
    B --> G["Quick create: task, ticket, time"]
    C --> H["Swipe to complete"]
    E --> I["Start on one device, stop on another"]
```

<Columns cols="3">
  <Card title="Home" icon="home" href="#home">
    See what needs you and what's next, and create work in one tap.
  </Card>
  <Card title="Time Tracking" icon="clock" href="#time-tracking-on-mobile">
    Timers keep counting even when the app is closed.
  </Card>
  <Card title="Push Notifications" icon="bell" href="#push-notifications-deep-linking">
    Act on notifications and jump straight to the right screen.
  </Card>
</Columns>

---

## Two Ways to Use Mobile

<Tabs>
  <Tab title="Phone App (iOS & Android)" icon="smartphone">
    The **EidonCore app** for iPhone and Android isn't in the App Store or Google Play yet. Until it is, use the installable web app on the next tab; it works on any phone.

    In the app:

    - Lock the app with **Face ID** or **fingerprint**
    - Switch between your workspaces
    - Choose a light or dark theme, or follow your phone
    - Pick your language under **Language**; it's also used in the web app and in the emails you get
    - The app updates itself in the background; updates apply the next time you open it
  </Tab>

  <Tab title="Installable Web App" icon="globe">
    Install EidonCore from your phone's browser without an app store:

    - Open your workspace address in Safari or Chrome
    - On iPhone, open it in Safari and tap **Share › Add to Home Screen**. On Android, use the install banner, or choose **Install app** in your browser's menu
    - It opens full-screen with your agency's name and icon
    - The main pages are in a bar at the bottom of the screen, and the **AI Copilot** opens as a sheet from the bottom
    - Clients can also choose **Install this app** and **Turn on notifications** in their account menu

    <Image src="https://eidoncore.com/images/docs/mobile-web-app.webp" alt="The Projects page on a phone, with the bar for Dashboard, Projects, Messages, Tickets and Reports at the bottom." width="360" height="738" />

    See [Integrations & Extras](./notifications/integrations#installable-app).
  </Tab>
</Tabs>

---

## Signing In

<Steps>
  <Step title="Enter your workspace address" icon="building" titleType="p">
    Under **Workspace address**, enter your workspace name, its eidoncore.com address, or your agency's own domain. If you don't know it, tap **Don't know your address? Find it by email**, enter your work email, type the six-digit code we send you, and choose your workspace.
  </Step>

  <Step title="Sign in" icon="log-in" titleType="p">
    Enter your email and password. If you use two-factor authentication, enter the code from your authenticator app or a 16-character recovery code. **Forgot password?** opens the reset page in your browser.
  </Step>

  <Step title="Lock with biometrics" icon="shield-check" titleType="p">
    Turn on the Face ID or fingerprint lock in the app's **Settings**, under **Account**. The app then asks for it each time it opens.
  </Step>
</Steps>

Sign-in copes with weak connections, so a slow or patchy network doesn't break it.

<Callout kind="tip">
  If you belong to several workspaces, you can switch from the app. You'll be asked for that workspace's password (and two-factor code, if it uses one).
</Callout>

When you sign out, change your password, or are removed from a workspace, the app is signed out within seconds. **Log out of all devices** in the app's **Settings** signs you out everywhere.

---

## Navigation

The tab bar depends on your role. Tabs for areas you don't have permission for are hidden, and everything else is in **More**.

| Role | Tabs |
|------|------|
| **Owner, Admin, PM** | Home · Tasks · Projects · Organizations · Chat · More |
| **Accountant** | Home · Invoices · Reports · Organizations · More |
| **Agency Member** | Home · Tasks · Projects · Chat · More |
| **Client contacts** | Home · Projects · Requests · Messages · More |

On very narrow screens, **Tasks** moves into **More**.

### What's in More

**More** lists every other area your role can open, with a search field at the top:

| Group | What you'll find |
|-------|------------------|
| **Work** | Support tickets, Time tracking, Notifications and Capture inbox, plus any of Tasks, Projects or Chat that isn't a tab |
| **Clients and revenue** | Organizations, Proposals, Invoices, Services and Intake forms |
| **Workspace** | Reports, Files, Team, Automations, Integrations, Plan and Client portal |
| **Support** | Settings and Send feedback |

Clients see **Your organization** instead, with Billing, Proposals, Services, My services, Cart, My account and Members.

---

## Home

Home shows what matters right now:

- **A greeting** and what to focus on
- **Quick create** — **New task**, **New ticket** and **Track time**
- **Up next** — what's due soon, and anything overdue
- **Needs attention** — what's at risk or waiting on your team
- **Overview**, your projects in motion, and **What's happening**
- **Search** and your **notifications inbox**

Clients get their own Home: **Needs you** (approvals, files and payments waiting for them), what's waiting on someone else, **My projects**, **Updates**, and shortcuts such as **Pay invoices** and **Services**. The **+** button starts a new request.

---

## Working on Your Phone

### Tasks and Lists

| Gesture | Action |
|---------|--------|
| **Swipe right** | Complete the task (or reopen a completed one) |
| **Swipe left** | Show more actions, or open it |
| **Long press** | Quick actions |
| **Pull down** | Refresh |
| **Tap** | Open the task with its description, checklist, comments and files |

### Organizations, Projects and Clients

- **Organizations** show the client's health with the reasons behind it, next steps, activity, contracts and documents
- **Projects** have tabs for tasks, milestones, files, docs, updates with project health, approvals and file requests
- **Clients** can review approvals, upload requested files, read updates and send new requests

### Conversations

The app has the same conversations as the web — see [Messaging](./messaging). You can use **Needs reply**, **Unreads**, **Activity** and **Saved**, **Send later**, the waiting chip, **Turn into work**, translation, decisions and acknowledgements, threads, catching up, forwarding, and each conversation's notification level.

### Proposals, Invoices and Files

- **Proposals**: your team can follow the pipeline, send reminders, extend or withdraw a proposal and start a new version. To write the document or change its lines and prices, use a larger screen.
- **Signing**: clients tap **Review and sign**. The proposal opens in the phone's browser, where they read, sign and pay as usual.
- **Invoices**: clients can pay in the app, and you can share an invoice's PDF.
- **Files**: preview documents without leaving the app.

### AI on Your Phone

The phone app has AI help in conversations (catch up, summarize a thread, draft or rewrite a reply, translate, turn messages into work) and on invoices (explain an invoice, improve a line's wording, write a reminder). The [AI Copilot](./ai-copilot) itself is in the web app, which also works in your phone's browser.

If you use the [AI Connector](./settings/ai-connector), you can approve or deny what your AI assistant asks for in the app's **Notifications**.

### No Connection

The app needs a connection to save changes. When you're offline, a banner tells you, and changes can't be saved until you reconnect.

### What to Do on the Web

Some things need the web app, on a computer or in your phone's browser:

- The AI Copilot
- Writing a proposal's document, lines and prices (best on a computer)
- Building an automation (in the app you can see your automations and switch them on or off)
- Connecting integrations and setting up the AI Connector
- Adding a domain, setting up your own email server, and the email log
- Security policies, including the AI switches
- Changing your EidonCore plan
- Quiet hours

---

## Time Tracking on Mobile

Timers are kept by EidonCore, not by your phone:

```mermaid
sequenceDiagram
    participant User as Phone app
    participant Server as EidonCore
    User->>Server: Start timer on a task
    Server-->>User: Timer started at 14:00
    Note over User: Phone locked or app closed for 2 hours
    User->>Server: Open the app at 16:00 and stop the timer
    Server-->>User: Records 2h 00m from the start time
```

- **Nothing lost** — even if your phone closes the app, the elapsed time stays correct
- **Works across devices** — start a timer in your browser and stop it from your phone, or the other way round
- **Pause and resume** — then tap **Stop and log** to save the time
- **Log time** — add time entries and mark them billable or not
- **See your totals** — for today, this week and this month

---

## Push Notifications & Deep Linking

- **Grouped and color-coded** — notifications are grouped and marked by priority
- **Act right away** — use **Done** or **Snooze 1 hour** on the notification, or **Reply** on a chat message
- **Notifications inbox** — sorted into **Needs you**, **Updates**, **Snoozed** and **Done**. Swipe one to mark it done or snooze it, and approve, reply or start a timer without opening the record
- **Deep links** — tapping a notification opens the exact screen: the task, ticket, conversation or invoice
- **Quiet hours** — non-critical push notifications respect the quiet hours you set in **Settings › Notifications** in the web app

### Notifications follow the account on the phone

A phone's notifications belong to the account signed in on it. Only that account can move them or turn them off. If you reinstall the app or someone else signs in, notifications go to whoever is signed in now, once the updated app has confirmed the phone.

> **See also:** [Notification Basics](./notifications/overview) · [Configuration](./notifications/config)

---

## Your Account

In the app's **Settings** you can switch workspace, change your theme and language, manage your password, two-factor authentication and sessions, choose your notifications, open the Terms and Privacy pages, and log out.

**Delete account** starts a 14-day grace period before your account is removed.
