---
title: "Mobile App"
description: "Run your agency on the go with the EidonCore mobile app for iOS and Android — action-first Home, live time tracking, swipe gestures, and push notifications."
---

## Overview

The EidonCore mobile platform brings the power of your agency workspace to your smartphone and tablet. Built for agency owners, project managers, team members, and clients, the mobile experience is designed for speed, clarity, and instant execution.

```mermaid
graph TD
    A["EidonCore Mobile Experience"] --> B["Action-First Home"]
    A --> C["Gestures & Offline Drafts"]
    A --> D["Live Time Tracking"]
    A --> E["Client Support on the Go"]
    A --> F["Instant Push Alerts"]
    B --> G["One-Tap Tasks & Timers"]
    C --> H["Swipe-to-Complete & Local Caching"]
    D --> I["Background-Safe Derivation"]
```

<Columns cols="3">
  <Card title="Action-First Home" icon="home" href="#action-first-home-screen">
    Jump straight into your active tasks, urgent tickets, and quick-start timer.
  </Card>
  <Card title="Live Timers" icon="clock" href="#live-time-tracking-on-mobile">
    Start and pause timers with background-safe elapsed time calculation.
  </Card>
  <Card title="Push Alerts" icon="bell" href="#push-notifications--deep-linking">
    Get instant notifications with direct deep links to tasks, comments, and tickets.
  </Card>
</Columns>

---

## Three Ways to Use Mobile

EidonCore supports three mobile deployment options:

<Tabs>
  <Tab title="Universal App (iOS & Android)" icon="smartphone">
    Download the official **EidonCore app** from the Apple App Store or Google Play Store:

    - Built with React Native & Expo for smooth, 60fps native performance
    - Supports **Face ID / Touch ID / Biometric login**
    - Seamless multi-workspace discovery and switching
    - Offline draft support for task descriptions and comments
  </Tab>

  <Tab title="Progressive Web App (PWA)" icon="globe">
    Install EidonCore directly from your mobile browser without visiting an app store:

    - Open your workspace URL (e.g. `youragency.eidoncore.com`) in Safari or Chrome
    - Tap the browser Share/Menu button and select **"Add to Home Screen"**
    - Runs in standalone full-screen mode with cached assets for fast loading
  </Tab>

  <Tab title="Branded White-Label" icon="award">
    For Enterprise plans, deliver a fully custom-branded mobile app for your agency:

    - Your agency icon, splash screen, and brand colors in app stores
    - Custom bundle identifier and app listing
    - Clients download your branded app directly
  </Tab>
</Tabs>

---

## First-Run & Workspace Discovery

Getting started on the mobile app takes seconds:

<Steps>
  <Step title="Enter your workspace address" icon="building" titleType="p">
    Open the app and enter your agency's subdomain or custom domain (e.g., `acme.eidoncore.com` or `app.acmemedia.com`).
  </Step>

  <Step title="Sign in" icon="log-in" titleType="p">
    Log in using your workspace credentials, Passkey, or Magic Link.
  </Step>

  <Step title="Enable biometrics" icon="shield-check" titleType="p">
    Opt in to Face ID or fingerprint authentication for instant, secure access on subsequent launches.
  </Step>
</Steps>

<Callout kind="tip">
  If you belong to multiple agency workspaces, tap your profile avatar at the top of the screen to switch workspaces instantly without logging out.
</Callout>

---

## Action-First Home Screen

The mobile interface is designed to get work done quickly without navigating nested menus:

- **Active Timer Card** — If a live timer is running, an active timer card remains pinned to the top, showing the current elapsed time and task title with pause/stop buttons.
- **My Tasks Today** — Quick-access list of tasks assigned to you that are due today or overdue.
- **Recent Client Tickets** — Immediate visibility into client inquiries requiring response.
- **Floating Action Button** — Tap the **`+`** button to create a task, log time, or draft a ticket from anywhere.
- **Floating Tab Bar** — Clean bottom navigation bar with fluid transitions between Home, Tasks, Tickets, Messaging, and More.

---

## Gesture-Driven Task Management

Managing tasks on mobile is built around intuitive touch interactions:

| Gesture | Action |
|---------|--------|
| **Swipe Right on Task** | Mark task as Completed |
| **Swipe Left on Task** | Open quick actions (Reassign, Change Due Date, Delete) |
| **Pull Down** | Refresh view with real-time server sync |
| **Tap Task Card** | Open full-screen Task Drawer with description, checklist, comments, and files |

<Callout kind="info">
  **Offline Draft Protection**: If you lose internet connectivity while writing a lengthy task description or reply, the app automatically saves your draft locally so nothing is lost when you reconnect.
</Callout>

---

## Live Time Tracking on Mobile

Time tracking on mobile uses **server-timestamp derivation** rather than fragile client timers:

```mermaid
sequenceDiagram
    participant User as Mobile App
    participant Server as EidonCore Server
    User->>Server: Start Timer (task_123)
    Server-->>User: Timer started at 14:00:00 UTC
    Note over User: App backgrounded or phone locked for 2 hours
    User->>Server: Reopen app at 16:00:00 UTC -> Stop Timer
    Server-->>User: Accurately records 2h 00m (computed from start timestamp)
```

- **Background Safe** — Even if iOS or Android terminates the background app process to save battery, your elapsed time is never corrupted.
- **Cross-Device Sync** — Start a timer on your desktop browser, step away for a meeting, and stop the timer from your phone.
- **Overtime & Billable Toggles** — Mark time entries as billable or overtime with one tap.

---

## Push Notifications & Deep Linking

Stay connected to critical agency events without keeping the app open:

- **Instant Push Alerts** — Receive immediate alerts for task assignments, comment mentions (`@name`), urgent ticket submissions, and overdue invoice escalations.
- **Direct Deep-Linking** — Tapping a notification opens the app and navigates straight to the exact task drawer, ticket conversation, or invoice detail.
- **Quiet Hours Respected** — Push notifications respect your configured quiet hours from web settings, ensuring off-hours peace of mind.

<Callout kind="success">
  Mobile push notifications use native Apple Push Notification service (APNs) and Firebase Cloud Messaging (FCM) for sub-second delivery.
</Callout>
