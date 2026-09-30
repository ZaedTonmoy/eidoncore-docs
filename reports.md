---
title: "Reports & Analytics"
description: "Agency and client reporting workspace: financial performance, profitability, delivery velocity, team utilization, client growth, and export tools."
---

The **Reports** workspace (`/reports`) delivers deep, factual operational and financial intelligence across your agency. Organized into dedicated analytical views with accessible charts, date-range controls, and flexible export capabilities, it ensures leaders and client stakeholders stay fully aligned on progress, profitability, and utilization.

---

## Workspace Navigation & Architecture

Navigation adapts automatically based on viewer role and financial permissions:

| Audience | Navigation Group | Analytical Views |
|----------|------------------|------------------|
| **Agency** | **Overview** | Cross-cutting agency overview (revenue, projects, tasks, hours) |
| **Agency (Financial Access)** | **Financial Performance** | **Revenue & Payments**, **Profitability**, **Expenses**, **Time & Utilization** |
| **Agency** | **Delivery & Support** | **Projects & Tasks**, **Support** (tickets & SLA metrics) |
| **Agency** | **Clients & Growth** | **Organizations**, **Proposals**, **Client Reports** |
| **Organization (Client)** | **Overview** | Client organization executive summary |
| **Organization (Client)** | **Delivery & Support** | **Projects & Tasks**, **Team Contribution**, **Support** |
| **Organization (Client)** | **Shared with You** | **Your Reports** (archived custom reports shared by the agency) |

<Callout kind="info">
Financial views (Profitability, Expenses, and Revenue breakdowns) require effective financial reporting permissions (`REPORTS_VIEW` + financial access). Team members without financial access see only operational delivery and support views.
</Callout>

---

## Agency Reports

### 1. Agency Overview

A high-level briefing summarizing the core pillars of agency operations:

| Metric | What It Measures |
|--------|------------------|
| **Total Revenue** | Cumulative payments received within the active period |
| **Total Invoiced** | Gross invoice value issued within the period |
| **Outstanding & Overdue** | Total unpaid receivables requiring collection |
| **Collection Rate** | Percentage of invoiced amounts successfully collected |
| **Active Projects** | Projects currently in delivery |
| **Task Completion Rate** | Proportion of deliverable tasks closed vs. created |
| **Utilization Rate** | Billable hours as a percentage of total hours logged |

---

### 2. Financial Performance

<Columns cols="2">
<Card title="Revenue & Payments" icon="dollar-sign">
Historical revenue trends across 7 days, 30 days, 90 days, or 12 months, with breakdown by payment method (Stripe, bank transfer, manual) and client revenue concentration.
</Card>
<Card title="Profitability" icon="trending-up">
Comprehensive profit-and-loss analytics comparing gross revenue against project expenses, subcontractor costs, and logged hours.
</Card>
<Card title="Expenses" icon="credit-card">
Granular breakdown of operational expenses categorized by vendor, client attribution, and tax-deductible status.
</Card>
<Card title="Time & Utilization" icon="clock">
Team-wide billable vs. non-billable ratio, individual capacity benchmarks, and hours logged per project.
</Card>
</Columns>

---

### 3. Delivery & Support

<Tabs>
<Tab title="Projects & Tasks" icon="briefcase">

- **Velocity & Completion**: Track tasks completed over time and identify delivery bottlenecks.
- **Health Distribution**: Portfolio breakdown across **On Track**, **At Risk**, and **Off Track** projects.
- **Budget Tracking**: Monitor hours and financial budget consumption against initial estimates.
- **Turnaround Time**: Measure average time elapsed from task creation to sign-off.

</Tab>
<Tab title="Support & SLA" icon="life-buoy">

- **Ticket Volume**: Inbound vs. resolved support ticket velocity.
- **Resolution Velocity**: First response time and mean time to resolution (MTTR).
- **SLA Compliance**: Percentage of tickets resolved within guaranteed service-level agreements.
- **CSAT Ratings**: Customer satisfaction score distributions (on supported plans).

</Tab>
</Tabs>

---

### 4. Clients & Growth

- **Organizations**: Client acquisition velocity, lifetime value (LTV), active contracts, and client health scoring.
- **Proposals**: Win rates, average deal size, proposal cycle time (issue to signature), and pipeline conversion velocity.
- **Client Reports Library**: Build, schedule, and publish branded client summary reports.

---

## Client Organization Reports

Client portal users (Organization Owners and Admins) access transparent, organization-scoped reporting:

<Tabs>
<Tab title="Overview" icon="pie-chart">

- **Active Projects & Progress**: High-level completion rates and deliverable statuses.
- **Investment Summary**: Total spent, open invoices, and payment history.
- **Workload Summary**: Active tasks in progress, completed deliverables, and hours invested by the agency.

</Tab>
<Tab title="Delivery & Team Contribution" icon="users">

- **Projects & Tasks**: Deliverable status donuts, priority distributions, and completion velocity.
- **Team Contribution**: Agency team members active on your account and hours dedicated to each project.

</Tab>
<Tab title="Shared Reports" icon="file-text">

- Access formal PDF or web summaries published and shared directly by your agency account team.

</Tab>
</Tabs>

---

## Filtering, Search & Export Tools

### Reporting Periods

Filter any report across standard or custom date windows using the period toolbar:
- **Presets**: `7 Days`, `30 Days` (default), `90 Days`, `This Month`, `Last Month`, `12 Months`, or `All Time`.
- **Custom Range**: Pick explicit start and end dates with the integrated date picker.

### Interactive Data Tables

Detailed tabular breakdowns feature:
- Instant text search across rows.
- Multi-column ascending and descending sorting.
- 15-row accessible pagination controls.

### Export Capabilities

Users with the **Export Reports** permission (`REPORTS_EXPORT`) can download data anytime:
- **CSV Export**: Clean spreadsheet export of all matching records, including active filters and visible columns. Formula injection protections are enforced automatically.
- **Print View**: Formatted, print-ready document view optimized for saving as a presentation-grade PDF.

---

## Permissions

| Permission | What It Allows | Default Roles |
|------------|---------------|---------------|
| **View Reports** | Access general operational and delivery reports | Owner, Admin, PM, Accountant |
| **Financial Reports** | Access revenue, profitability, expenses, and utilization | Owner, Admin, Accountant |
| **Export Reports** | Download CSV spreadsheets and print-ready PDF views | Owner, Admin, Accountant |

---

## Related Guides

<Columns cols="2">
<Card title="Mission Control Dashboard" icon="layout" href="/dashboard">
Explore the executive command deck, real-time alerts, and subsystem status board.
</Card>
<Card title="Billing Hub" icon="credit-card" href="/invoicing/analytics#billing-hub">
Manage centralized cash flow, receivables aging, and subscription renewals.
</Card>
<Card title="Projects" icon="briefcase" href="/projects">
Manage deliverable tasks, budgets, milestones, and client approvals.
</Card>
<Card title="Team Capacity" icon="users" href="/team#team-workspace-views">
Schedule resource allocations and monitor team bandwidth utilization.
</Card>
</Columns>
