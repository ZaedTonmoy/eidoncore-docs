---
title: "Dashboard"
description: "Mission Control architecture: Executive Mission Control, Staff My Day, and Client Portal with Command Band, Subsystem Status Board, calibrated flight displays, and live telemetry."
---

Your dashboard is the operational epicenter of your workspace, built on the **Mission Ops** framework. It dynamically adapts to your effective role and permissions, delivering an information-dense, real-time command deck tailored to executive oversight, personal execution, or client transparency.

---

## Architecture & Role Routing

When you navigate to `/dashboard`, the system evaluates your **effective permissions** (including impersonation state) to present the optimal flight deck:

| Effective Viewer | Default Dashboard | Key Experience |
|------------------|-------------------|----------------|
| **Client / Organization User** | **Client Organization Portal** | Transparent delivery progress, project milestones, next delivery countdown, team notes, and account standing. |
| **Agency Owner** *(outside impersonation)* | **Executive Mission Control** | High-level agency vitals, Subsystem Status Board, revenue primary flight displays (PFDs), cash flow, master caution, and delivery throughput. |
| **Staff with Reports & Invoices Access** | **Executive Mission Control** | Full financial consoles, receivables aging, revenue projections, and operational status board. |
| **Staff with Reports Access** *(no Tasks access)* | **Executive Mission Control** | High-level reporting consoles without personal task execution decks. |
| **Other Staff & Project Managers** | **Staff My Day** | Personal mission flight deck: prime objective, 7-day launch window, searchable assignment queue, and work-in-motion companion column. |

<Callout kind="info">
**Project Manager Override**: Project Managers land on **Staff My Day** by default to focus on active execution. Staff with non-financial reporting access can switch to the management deck anytime by clicking **"Management Overview"** (`/dashboard?view=management`), with a seamless **"My Day"** link to return.
</Callout>

---

## 1. Executive Dashboard (Mission Control)

Available to Owners, Admins, and financial leaders, **Executive Mission Control** is a dark, compact command deck designed to surface health, velocity, and anomalies across five operational subsystems.

```mermaid
graph TD
    A["Command Band (OpsBand)"] --> B["Identity & Master Status Line"]
    A --> C["Mission Clock & Window"]
    A --> D["Subsystem Status Board (5 Cells)"]
    D --> E["FINANCE"]
    D --> F["DELIVERY"]
    D --> G["CLIENTS"]
    D --> H["SUPPORT"]
    D --> I["AUTOMATION"]
    J["Console Sections"] --> K["FIN: Revenue PFDs & Cash Flow"]
    J --> L["SYS: Master Caution & Instruments"]
    J --> M["DLV: Flight Plan & Sprint Throughput"]
    J --> N["CRW: Team Capacity & Workload"]
    J --> O["COM: Support Comms & CRM Pipeline"]
    J --> P["LOG: Real-Time Mission Activity Log"]
```

### The Command Band

The top command band (`OpsBand density="compact"`) provides an immediate pulse of your entire organization:

- **Identity**: Executive workspace eyebrow with agency brand name, Mission Control title, and a time-aware greeting (*Good morning*, *Good afternoon*, or *Good evening*).
- **Master Status Line**: Monospace status summary reflecting overall system posture:
  - `ALL SYSTEMS NOMINAL` when every active subsystem is healthy.
  - Anomaly count when issues occur (e.g., `1 CRITICAL · 2 CAUTION · 0 OFFLINE`).
  - Real-time timestamp tracking data freshness (`as of HH:MM`) and session state updates (`changed HH:MM`).
- **Tools & Sync**: `OpsLive` synchronization pill displaying live status, background syncing, or cached snapshots; Motion toggle button to pause non-essential animations; and instant navigation to **My Day**.
- **Mission Clock**: Dual-readout chronometer displaying local time with time-zone offset and coordinated universal time (UTC).
- **Mission Window**: Active period badge with calendar date range and an elapsed day-progress strip (e.g., `Day 18 of 30`) for bounded reporting windows.
- **Reporting Period Filter**: Filter metrics across `This Month` (default), `Last Month`, `Last 30 Days`, `This Quarter`, `This Year`, `Lifetime`, or `Custom Range`.

### Subsystem Status Board

A five-cell live telemetry board continuously monitors core agency infrastructure. Each cell displays primary readings, a mini-trend sparkline, and the most critical active alert:

| Subsystem Cell | Visibility Rule | Primary Readings | Mini-Trend Sparkline | Alert Attribution |
|----------------|-----------------|------------------|----------------------|-------------------|
| **FINANCE** | Financial viewers | Revenue this period (with % change) and Outstanding/Overdue balance | 6-month monthly revenue trajectory | Most severe overdue invoice or draft invoice review count |
| **DELIVERY** | Projects/Tasks view | Active projects (with period delta) and tasks due this week | 14-day daily task completion throughput | Count of at-risk or off-track projects |
| **CLIENTS** | Organizations/Proposals view | Active client organizations (with period delta) or proposals awaiting decision | CRM stage distribution ramp (Lead → Active) | Count of expiring contracts or pending client proposals |
| **SUPPORT** | Tickets view & active data | Open support tickets | Daily ticket volume: opened (above line) vs. resolved (below line) | Active SLA breaches or critical ticket cautions |
| **AUTOMATION** | All viewers | Failing automations count | Operational basis | Failed webhook or automation trigger alerts |

#### Subsystem Health States

Cells dynamically calculate operational health based on live data leases and alert severity:
- **NOMINAL** (Green): All metrics operating within normal parameters.
- **CAUTION** (Amber): Warning-level alerts present (stale tasks, upcoming contract expirations, draft invoices pending).
- **CRITICAL** (Red): Action required immediately (overdue invoices, failing subscription renewals, SLA breaches, off-track projects).
- **OFFLINE** (Gray): Data feed unavailable, background synchronization paused, or alert leases expired.

---

## Executive Instruments & Financial Consoles

Below the command band, modular console panels group in-depth instruments by functional subsystem code:

### FIN · Financial Console

Gated strictly to users with financial permissions:

<Columns cols="2">
<Card title="PFD 1 · Total Revenue" icon="dollar-sign">
Primary flight display featuring period revenue, comparison against prior period, pacing bar with dashed trajectory, month-end projected total, transaction count, average deal size, and breakdown by source (Invoices, Subscriptions, Catalog Checkouts, Wallet Top-ups).
</Card>
<Card title="PFD 2 · Monthly Recurring Revenue" icon="refresh-cw">
MRR ring composition displaying monthly, quarterly, and annual subscription streams, Annual Recurring Revenue (ARR = MRR × 12), stream share distribution, and **Renewal Watch** displaying the next 3 auto-renewing charges.
</Card>
<Card title="FIN 3 · Receivables & Aging" icon="clock">
Comprehensive breakdown of outstanding and overdue receivables with an aging share strip (Due soon, Due later, Past terms, and 1–15, 16–30, 31–60, 60+ days overdue bands).
</Card>
<Card title="FIN 4 · Cash Flow Trajectory" icon="trending-up">
6-month historical cash flow chart combining actual collections with current-period projections.
</Card>
</Columns>

#### Financial Breakdown Modals

Clicking any headline reading or primary display opens an interactive breakdown modal:
1. **Total Revenue Modal**: Filterable list of all payments, client sources, transaction timestamps, and payment gateway references.
2. **MRR Breakdown Modal**: Active subscription streams, tier distributions, renewal intervals, and churn risk indicators.
3. **Outstanding Invoices Modal**: Unpaid invoices grouped by due date, client name, and days until due.
4. **Overdue Invoices Modal**: Delinquent accounts ranked by age, with 1-click reminders and escalation actions.

### SYS · Master Caution & Instruments

- **Master Caution Panel**: Consolidated attention queue surfacing high-priority warnings from all subsystems.
- **AI Operational Health Pulse**: Strategic AI diagnostics analyzing cross-workspace velocity, client health trends, and operational risks.
- **Attention Queue Controls**: 1-click navigation to resolve issues or snooze warnings for 24 hours.

### DLV · Delivery & Flight Plan

- **Flight Plan**: Portfolio progress bar across all active projects.
- **Work in Motion**: Milestone completion tracking, task velocity, and sprint throughput.
- **Automated Project Health Scoring**:
  - **On Track** (Green): Progress on pace, milestones healthy.
  - **At Risk** (Amber): >20% tasks overdue or deadline within 7 days with <50% completion.
  - **Off Track** (Red): >40% tasks overdue or passed project deadline.

### CRW · Crew Load & Capacity

- **Team Workload Matrix**: Distribution of active tasks across team members.
- **Overload Protection**: Highlights team members exceeding standard workload baselines (benchmark: 10 active tasks).
- **Unassigned Queue**: Flags unassigned tasks requiring project manager attention.

### COM · Communications & Pipeline

- **Support Comms**: Ticket resolution queue, response velocity, and SLA compliance metrics.
- **Client Pipeline**: Proposals awaiting client decision, contract renewals, and lead progression.

### LOG · Mission Activity Log

A real-time workspace event stream recording task updates, file uploads, invoice dispatches, payment completions, and client sign-offs, with subsystem filter toggles (`FIN`, `DLV`, `CRW`, `COM`, `SYS`).

---

## 2. Team Member Dashboard (Staff My Day)

Designed for individual contributors and project managers, **Staff My Day** transforms the dashboard into an execution cockpit focused on immediate priorities:

<Columns cols="2">
<Card title="Prime Objective" icon="target">
Prominent hero card highlighting your highest-priority active task, due date, project badge, and 1-click timer launcher.
</Card>
<Card title="7-Day Launch Window" icon="calendar">
Chronological day-by-day strip displaying upcoming deadlines, scheduled milestones, and ticket assignments for the next 7 days.
</Card>
<Card title="Searchable Work Queue" icon="list">
Grouped assignment list (To Do, In Progress, In Review) with instant search, priority badges, and quick status advance actions.
</Card>
<Card title="Work-in-Motion Companion" icon="activity">
Sidebar column tracking your active timer, recently completed items, assigned support tickets, and unread team notifications.
</Card>
</Columns>

---

## 3. Client Dashboard (Organization User Portal)

Client contacts (Organization Owners, Admins, and Members) access a clean, branded portal view focused on deliverables, approvals, and collaboration:

- **Mission Status Band**: High-level overview displaying overall project completion percentage, active project count, and a countdown timer to your next major delivery date.
- **Project Workspace Navigator**: Dropdown switcher to select between active projects, displaying milestone roadmap progress, deliverables pending review, and completed phases.
- **Actionable Next Steps**: Clear cards outlining deliverables awaiting client review or approval, open file requests, and unsigned proposals.
- **Team Notes & Agenda**: Announcements and upcoming meeting agendas published by your agency account team.
- **Account & Financial Standing**: Permitted client users (Organization Owners/Admins) view billed totals, outstanding balances, paid invoices, and 1-click Stripe payment links.

---

## Real-Time Alerts & Notification Engine

Real-time alert banners evaluate workspace rules continuously, surfacing actionable notifications:

<Tabs>
<Tab title="Critical Alerts" icon="alert-circle">

| Alert Type | Underlying Trigger | Recommended Action |
|------------|-------------------|--------------------|
| **Overdue Invoices** | Invoice remains unpaid past due date | Send payment reminder or open overdue breakdown |
| **Critical Projects** | Project health drops to Off Track | Open project workspace to reallocate resources |
| **Failing Subscriptions** | Auto-renewal payment attempt fails | Update client payment method via Stripe link |
| **Failed Automations** | Automation rule errors during execution | Inspect execution log in `/automations` |
| **SLA Breaches** | Support ticket exceeds maximum response or resolution SLA | Immediate triage in `/tickets` |

</Tab>
<Tab title="Caution Alerts" icon="alert-triangle">

| Alert Type | Underlying Trigger | Recommended Action |
|------------|-------------------|--------------------|
| **Stale Tasks** | Task in progress without updates for >3 days | Check in with assignee in task comments |
| **Expiring Contracts** | Client service agreement ends within 30 days | Initiate proposal renewal or contact client |
| **Draft Invoices Pending** | Recurring billing cycle generated unbilled drafts | Review and issue drafts in `/invoices` |
| **Unassigned Tasks** | More than 5 active tasks lack an assigned owner | Assign team members in `/tasks` |

</Tab>
</Tabs>

---

## Motivational Quote & Personalization

Every morning, the dashboard header presents an inspiring quote curated from a library of 345 classic and modern perspectives on leadership, craft, problem-solving, and perseverance. The quote rotates automatically every 24 hours based on calendar date.

---

## Related Guides

<Columns cols="2">
<Card title="Onboarding Guide" icon="compass" href="/onboarding">
Explore the 4 unified onboarding surfaces, setup checklist, and interactive tours.
</Card>
<Card title="Reports & Analytics" icon="bar-chart-2" href="/reports">
Deep-dive into agency-wide profitability, utilization, and client growth reports.
</Card>
<Card title="Billing Hub" icon="credit-card" href="/invoicing/analytics#billing-hub">
Manage centralized cash flow, recurring revenue, and subscription health.
</Card>
<Card title="AI Copilot" icon="sparkles" href="/ai-copilot">
Leverage AI strategic briefings, operational pulse diagnostics, and 1-click workspace actions.
</Card>
</Columns>
