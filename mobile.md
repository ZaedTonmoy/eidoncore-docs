---
title: "Mobile App"
description: "Run your agency on the go with the EidonCore phone app for iPhone and Android — every module, a Home that shows what needs you, conversations, time tracking, and push notifications."
---

## Overview

The EidonCore phone app brings your whole workspace to your phone. Since version 8.10.0 every module is in the app, and later releases refreshed the design (9.0) and added new screens for organizations, projects, clients and conversations (9.6 and 9.7). It's built for agency owners, project managers, team members and clients alike.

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
  <Card title="Push Notifications" icon="bell" href="#push-notifications--deep-linking">
    Act on notifications and jump straight to the right screen.
  </Card>
</Columns>

---

## Two Ways to Use Mobile

<Tabs>
  <Tab title="Phone App (iOS & Android)" icon="smartphone">
    The **EidonCore app** for iPhone and Android. If you can't find it in your phone's app store, use the installable web app on the next tab; it works on any phone. {/* VERIFY: is the app published in the App Store and Google Play? If yes, add the store links */}

    In the app:

    - Lock the app with **Face ID** or **fingerprint**
    - Switch between your workspaces
    - Light and dark themes
    - The app updates itself in the background; updates apply the next time you open it
    - The app's language follows your account's language
  </Tab>

  <Tab title="Installable Web App" icon="globe">
    Install EidonCore from your phone's browser without an app store:

    - Open your workspace address in Safari or Chrome
    - On iPhone, tap **Share › Add to Home Screen**. On Android, use the install banner or **Add to Home Screen**
    - It opens full-screen with your agency's name and icon

    See [Integrations & Extras](./notifications/integrations#installable-app).
  </Tab>
</Tabs>

---

## Signing In

<Steps>
  <Step title="Enter your workspace address" icon="building" titleType="p">
    Under **Workspace address**, enter your workspace name, its eidoncore.com address, or your agency's own domain. Don't know it? Tap **Find your workspace**, enter your email, and confirm with the six-digit code we send you.
  </Step>

  <Step title="Sign in" icon="log-in" titleType="p">
    Enter your email and password. If you use two-factor authentication, enter the code from your authenticator app or a 16-character recovery code. **Forgot password?** opens the reset page in your browser.
  </Step>

  <Step title="Lock with biometrics" icon="shield-check" titleType="p">
    Turn on Face ID or fingerprint in **Account Security** to protect the app.
  </Step>
</Steps>

Sign-in copes with weak connections, so a slow or patchy network doesn't break it.

<Callout kind="tip">
  If you belong to several workspaces, you can switch from the app. You'll be asked for that workspace's password (and two-factor code, if it uses one).
</Callout>

When you sign out, change your password, or are removed from a workspace, the app is signed out within seconds. **Sign out of all devices** signs the app out too.

---

## Navigation

The tab bar depends on your role. Tabs for areas you don't have permission for are hidden, and everything else is in **More**.

| Role | Tabs |
|------|------|
| **Owner, Admin, PM** | Home · Tasks · Projects · Organizations · Chat · More |
| **Accountant** | Home · Invoices · Reports · Organizations · More |
| **Team Member** | Home · Tasks · Projects · Chat · More |
| **Client contacts** | Home · Projects · Requests · Messages · More |

On narrow screens, **Tasks** moves into **More**. Client contacts find tasks and billing in **More**. The **Capture inbox** and **Client portal** are in **More** too.

---

## Home

Home shows what matters right now:

- **A greeting** and your day at a glance
- **Needs you** — things waiting for you
- **Up next** — what's due soon, and anything overdue
- **Quick create** — **New task**, **New ticket** and **Track time**
- **Search** and your **notifications inbox**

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
- **Projects** have **Updates** with project health, approvals and file requests
- **Clients** get a Home with **Needs you**, can review approvals, upload requested files, read updates and send new requests

### Conversations

The app has the same conversations as the web — see [Messaging](./messaging). You can use **Needs reply**, **Unreads**, **Activity** and **Saved**, **Send later**, the waiting chip, **Turn into work**, translation, decisions and acknowledgements, threads, catching up, forwarding, and each conversation's notification level.

### Documents and Invoices

Sign documents with the signature pad, preview documents, and share invoice PDFs from your phone.

### No Connection

The app needs a connection to save changes. When you're offline, a banner tells you that changes need a connection.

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
- **Log time** — add time entries and mark them billable or not

---

## Push Notifications & Deep Linking

- **Grouped and color-coded** — notifications are grouped and marked by priority
- **Act right away** — use **Done** or **Snooze 1 hour** on the notification
- **Deep links** — tapping a notification opens the exact screen: the task, ticket, conversation or invoice
- **Quiet hours** — non-critical push notifications respect the quiet hours in **Settings › Notifications**

### Notifications follow the account on the phone

A phone's notifications belong to the account signed in on it. Only that account can move them or turn them off. If you reinstall the app or someone else signs in, notifications go to whoever is signed in now, once the updated app has confirmed the phone.

> **See also:** [Notification Basics](./notifications/overview) · [Configuration](./notifications/config)

---

## Your Account

From the app you can open the Terms and Privacy pages and delete your account.
