---
title: "Reports & Analytics"
description: "Agency and client reporting workspace: revenue and collections, profitability, expenses, time, delivery, support, client growth, client reports and exports."
---

The **Reports** workspace delivers clear operational and financial reporting across your agency. Each view answers one question, with charts, a reporting period and exports, so leaders and client stakeholders stay aligned on progress, profitability and utilization.

---

## Workspace Navigation

Navigation adapts to who is viewing and what they may see:

| Audience | Group | Views |
|----------|-------|-------|
| **Agency** | — | **Overview** |
| **Agency (financial access)** | **Financial performance** | **Revenue & payments**, **Profitability**, **Expenses**, **Time & utilization** |
| **Agency** | **Delivery & support** | **Projects & tasks**, **Support** |
| **Agency** | **Clients & growth** | **Organizations**, **Proposals**, **Client reports** |
| **Client users** | — | **Overview** |
| **Client users** | **Delivery & support** | **Projects & tasks**, **Team contribution**, **Support** |
| **Client users** | **Shared with you** | **Your reports** |

<Callout kind="info">
The financial views need access to invoices (Owner, Admin and Accountant by default). Staff without it see the overview and the delivery, support and client views only.
</Callout>

### Plan Availability

| View | Free | Pro | Enterprise |
|------|:----:|:---:|:----------:|
| Overview and Support | ✅ | ✅ | ✅ |
| All other agency views (Advanced reports) | ❌ | ✅ | ✅ |
| Client reports | ❌ | ✅ | ✅ |

Client users' own report views are available on every plan; **Your reports** shows reports your agency shared with them. On the dashboard, the revenue trend, period comparison and cash flow are on every plan, while the projection, run rate and pipeline value are part of Advanced reports. {/* VERIFY: confirm the revenue projection on the dashboard is gated by Advanced reports, as the run rate and pipeline value are */}

---

## Agency Reports

### 1. Overview

A starting point for the business, delivery and the details behind them: payments recorded, amount invoiced, current projects, task progress, time entries and the billable share of hours, with a delivery pulse, invoice collection and links into each deeper report.

The overview uses record creation dates for payments, invoices, tasks and time in the period; project counts are a current snapshot.

---

### 2. Financial Performance

<Columns cols="2">
<Card title="Revenue & Payments" icon="dollar-sign">
Payments collected in the period (by payment date), the revenue trend, invoice status, payments by organization and **How clients paid** (by payment method).
</Card>
<Card title="Profitability" icon="trending-up">
Revenue less direct costs (labor at each person's cost rate plus project expenses), with gross profit, gross margin and effective hourly rate per organization. Expand an organization to see each project.
</Card>
<Card title="Expenses" icon="credit-card">
Spending over time, cost by category, total billable value (with markup), what's been invoiced to organizations and what's still **to be invoiced**, plus an expense ledger.
</Card>
<Card title="Time & Utilization" icon="clock">
How recorded time is spread across people, projects and organizations, the billable share of hours, and a full time entry list you can filter and export.
</Card>
</Columns>

#### Invoice Collections

The **Revenue & payments** view also includes collection metrics, each with its definition: **Collected**, **Collection rate**, **Outstanding**, **Collection effectiveness (CEI)**, **DSO**, **Best possible DSO**, **Average days delinquent**, **Paid on time**, **Days to pay**, **Billing lag**, **Unbilled work** and **Written off**, plus the sent → viewed → paid funnel, promises kept, the aging trend and which payment reminders worked.

#### Profitability Basis

Choose the **Revenue basis**:

- **Invoiced (Billed)**: total billed amounts
- **Collected (Cash)**: cash actually received

**Direct cost coverage** shows revenue divided by direct costs on the chosen basis. Organizations are ranked by gross profit, and values below zero indicate a loss.

#### Currencies

Money is shown in one currency at a time and is never converted or summed across currencies. Use the currency switcher on a financial view to see another currency.

---

### 3. Delivery & Support

<Tabs>
<Tab title="Projects & Tasks" icon="briefcase">

- **Delivery pressure**: open tasks past their due date and unassigned tasks
- **Task progress**: tasks created in the period with their current status
- **Project register**: the projects created in the period, exportable in full

</Tab>
<Tab title="Support" icon="life-buoy">

- **Ticket volume**: tickets created in the period with their current status
- **First response and resolution time**: resolution measured on active time
- **SLA compliance**: resolved tickets that met their SLA target
- **CSAT ratings**: customer ratings (on plans with CSAT)

</Tab>
</Tabs>

---

### 4. Clients & Growth

- **Organizations**: your client portfolio, organizations added in the period, and paid amounts by organization
- **Proposals**: proposals awaiting a decision, days from sending to acceptance and the proposal creation trend
- **Client reports**: create a draft report for an organization, review it, then share it with your client. Every report stays in the library

---

## Client Organization Reports

Client portal users see reporting scoped to their own organization:

<Tabs>
<Tab title="Overview" icon="pie-chart">

- **Progress**: where their projects stand and how many tasks are complete
- **Your account at a glance**: an invoice snapshot, including overdue invoices
- **Time**: hours your team has recorded on their work

</Tab>
<Tab title="Delivery & Team Contribution" icon="users">

- **Projects & tasks**: project stages, task progress and overdue tasks
- **Team contribution**: the people working on their account and the time they contributed

</Tab>
<Tab title="Your Reports" icon="file-text">

- Reports your agency shared with them, with the latest one first and unread ones marked

</Tab>
</Tabs>

---

## Periods, Tables & Export

### Reporting Periods

Filter reports with the period selector:
- **Presets**: 7 days, 30 days (default), 90 days, this month, last month, 12 months or all time
- **Custom range**: pick a start and end date with **Edit dates**

### Data Tables

Detail tables support search, sorting and pagination.

### Export

People with the **Export Reports** permission can export:
- **CSV export**: every matching row across all pages, with the displayed columns
- **Print view**: a print-ready layout you can save as PDF

### Time Export

On **Time & utilization**, filter by team member, organization, project or billable status, choose your columns (such as date, team member, organization, project, task, description, hours and billable), then export. The CSV includes **every matching entry**, not only the rows listed on screen, with a total for hours. If too many entries match, narrow the period or filters and export again.

---

## Permissions

| Permission | What It Allows | Default Roles |
|------------|---------------|---------------|
| **View Reports** | Open the Reports workspace | Owner, Admin, Project Manager, Accountant, and client Org roles (their own organization) |
| **Financial views** | Revenue, profitability, expenses and time (needs access to invoices) | Owner, Admin, Accountant |
| **Export Reports** | CSV exports and the print view | Owner, Admin, Accountant |

Team Members don't have access to Reports by default.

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
<Card title="Expenses" icon="receipt" href="/expenses">
Record costs, mark them billable and invoice them to clients.
</Card>
</Columns>
