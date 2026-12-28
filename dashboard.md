---
title: "Dashboard"
description: "Mission Control for the agency, My Day for your own work, and Home for your clients: live status, revenue and MRR breakdowns, delivery health, and what needs attention."
---

Your dashboard is the live operations board for your workspace. It adapts to your role and permissions: a full agency view for owners and finance, a personal view for people doing the work, and a clear project view for your clients.

---

## Which Dashboard You See

| Who | Dashboard | What it's for |
|-----|-----------|---------------|
| **Clients** | **Home** | Their projects, what needs them, updates from your team and their account |
| **Agency Owner** | **Mission Control** | The whole agency: money, delivery, clients, support and automation |
| **Staff with access to reports and invoices** | **Mission Control** | The same, including financial consoles |
| **Staff with access to reports but not tasks** | **Mission Control** | Agency overview without a personal task view |
| **Everyone else, including Project Managers** | **My Day** | Your own tasks, projects and deadlines |

<Callout kind="info">
Project Managers with access to reports can open **Management overview** from My Day, and return with **My Day**. When you use **View as** to see the workspace as someone else, the dashboard shows what that person would see.
</Callout>

---

## 1. Mission Control

Mission Control is a compact, live command deck that shows the health of the agency at a glance and points you to anything that needs attention.

<Image src="https://eidoncore.com/images/docs/dashboard-mission-control.webp" alt="Mission Control with five status cells for finance, delivery, clients, support and automation, the Overview tab, the period This Month, and the revenue panels below." width="1600" height="900" />

### The Top Band

- **Greeting**: the **Executive Workspace** eyebrow (or **Delivery overview** for people without financial access), the **Mission Control** title and a greeting for the time of day.
- **Status line**: **All systems nominal** when everything is healthy, or a count such as `1 critical · 2 caution · 1 offline`, with when it was last checked or changed.
- **Tools**: a live sync indicator, a **Motion** toggle to calm animations, and a link to **My Day**.
- **Mission clock**: your local time and UTC.
- **Mission window**: the reporting period with a progress strip (e.g., `Day 12 of 30`).

### Subsystem Status Board

Five cells summarise the agency. You only see the cells your role has access to.

| Cell | What it shows |
|------|---------------|
| **FINANCE** | Revenue this period and outstanding or overdue balances |
| **DELIVERY** | Active projects, tasks due and projects at risk |
| **CLIENTS** | Active client organizations, proposals and contracts |
| **SUPPORT** | Open tickets and SLA cautions |
| **AUTOMATION** | Failing automations |

Each cell shows one of four states: **NOMINAL**, **CAUTION**, **CRITICAL** or **OFFLINE** (no data right now).

### Views and Reporting Period

The toolbar switches between three views:

- **Overview**: every console below.
- **Delivery**: projects, work and team.
- **Activity**: the full mission log, with filters by subsystem.

Choose a reporting period (**This Month** by default, **Last Month**, **Last 30 Days**, **This Quarter**, **This Year**, **Lifetime** or **Custom**), and use **Refresh** to update now.

---

## Consoles

### FIN · Money

Shown to people with financial access.

<Columns cols="2">
<Card title="PFD 1 · Total revenue" icon="dollar-sign">
Revenue for the period compared with the previous one. For a bounded period, a **Projection** estimates where you'll land at the current pace once a few days have passed.
</Card>
<Card title="PFD 2 · Monthly recurring revenue" icon="refresh-cw">
MRR from your subscriptions, ARR (MRR × 12) and **Renewal watch** for the next three renewals.
</Card>
<Card title="FIN 3 · Receivables" icon="clock">
Outstanding and overdue balances, with aging from due soon to well overdue, and what's **Incoming** in the next 14 days.
</Card>
<Card title="FIN 4 · Cash flow" icon="trending-up">
Six months of invoiced against collected.
</Card>
</Columns>

#### Breakdowns

Click a reading to open its breakdown:

- **Revenue**: every payment in the period, with tabs for **All**, **Invoices**, **Renewals**, **Checkouts** and **Top-ups**, and search.
- **MRR**: each subscription with its **Last** and **Next renewal**, and flags for **Past due**, overdue renewals and **No Auto-Renew**.
- **Outstanding** and **Overdue**: unpaid invoices grouped by how long they've been due.

### SYS · Cautions & Instruments

- **Master caution**: everything that needs attention, from all subsystems. Open an item to deal with it, or hide it for 24 hours. **View all** and **Show hidden** bring back the full list.
- **Business instruments**, gauges from 0 to 100: **Balance not past due**, **Projects on track** and **Win rate**. Win rate appears once at least 5 proposals have been answered.

### DLV · Delivery

- **Flight plan**: your active projects, each **On track**, **At risk** or **Off track**, with a schedule and risk timeline. Health comes from each project's own health, the same one shown on the project.
- **Work in motion**: tasks in **To Do**, **In Progress** and **In Review**.

### CRW · Crew & Throughput

Team hours as a heat grid (for financial viewers on plans with advanced reports), or open-task load per person, plus how much work the team completes.

### COM · Clients & Support

Support queue health and your client pipeline by CRM stage.

### LOG · Mission Log

Recent events across the workspace. **Open activity view** shows the full log with subsystem filters.

---

## Alerts

Alerts appear in Mission Control's master caution and refresh every minute. You can hide any alert for 24 hours.

<Tabs>
<Tab title="Critical" icon="alert-circle">

| Alert | When it appears |
|-------|-----------------|
| **Overdue invoices** | An invoice is unpaid past its due date |
| **Critical projects** | A project is off track |
| **Failed automations** | An automation failed when it ran |
| **Past-due subscriptions** | A subscription renewal hasn't been paid |

</Tab>
<Tab title="Caution" icon="alert-triangle">

| Alert | When it appears |
|-------|-----------------|
| **Stale overdue tasks** | Tasks have been overdue for between 3 and 30 days |
| **Expiring contracts** | A client contract ends within 30 days |

</Tab>
<Tab title="Info" icon="info">

| Alert | When it appears |
|-------|-----------------|
| **Inactive clients** | A client has gone quiet |
| **Unassigned tasks** | More than 5 open tasks have no assignee |
| **Proposals awaiting response** | Sent proposals haven't had a decision |

</Tab>
</Tabs>

---

## 2. My Day

My Day puts your own work first.

<Columns cols="2">
<Card title="Your next task" icon="target">
The task to work on now, with **Open task**, and a status board for **Due today**, **Overdue**, **Next 7 days**, **Completed** and **Hours**.
</Card>
<Card title="7-day launch window" icon="calendar">
A day-by-day strip of your upcoming deadlines.
</Card>
<Card title="Your queue" icon="list">
Your assigned work with **All**, **Today**, **Overdue** and **In review** filters and search.
</Card>
<Card title="Projects & tickets" icon="activity">
Your project cards, work in motion, assigned tickets with SLA countdowns, recent completions and unread updates.
</Card>
</Columns>

- **Updates due** reminds people who post client updates which projects are due one.
- The **Morning digest** card sums up what **Needs you today**, what changed **Since yesterday**, and upcoming renewals.

---

## 3. Client Home

Clients (Organization Owners, Admins and Members) see Home, branded with your agency:

- **Top band**: their company, a greeting and a one-line summary (things that need them, projects in progress, next delivery), with **Message your team** and **Request support**.
- **At a glance**: overall progress, a countdown to the next delivery and active projects.
- **A note from your team**, if you've written a welcome message.
- **Needs you**: approvals, uploads, payments, replies and forms, overdue first. When there's nothing, they see **You're all caught up**.
- **My projects**: up to four projects with the next milestone, health from your latest shared update, and tasks done per week.
- **Updates from your agency**: shared project updates and their notifications.
- **Summary column**: their team (account manager and project lead, with **Message**), services, billing (for people with financial access), what's coming up, the latest report and announcements.

Milestones are celebrated when they're reached.

> **See also:** [Client Portal](./client-portal/overview) for everything clients can do

---

## Related Guides

<Columns cols="2">
<Card title="Onboarding" icon="compass" href="/onboarding">
The welcome dialog, Getting started guide and guided tours.
</Card>
<Card title="Reports" icon="bar-chart" href="/reports">
Profitability, utilization and client growth reports.
</Card>
<Card title="Billing Hub" icon="credit-card" href="/invoicing/analytics">
Cash flow, recurring revenue and subscription health.
</Card>
<Card title="AI Copilot" icon="sparkles" href="/ai-copilot">
Ask about your workspace and take confirmed actions.
</Card>
</Columns>

<Callout kind="tip">
Dashboard charts are keyboard-friendly: each chart is one tab stop, and you can move through its data with the arrow keys. See [Keyboard Shortcuts](./keyboard-shortcuts).
</Callout>
