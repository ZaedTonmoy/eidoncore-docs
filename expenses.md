---
title: "Expenses"
description: "Record project and operating costs, mark them billable with a markup, and turn unbilled expenses into a draft invoice."
---

Expenses let you track what your work costs, from software and hosting to freelancers and travel, and bill the right costs back to your clients. Expenses also feed project budgets and the [Profitability](./reports#2-financial-performance) report.

Open **Expenses** under **Finance** in the sidebar. Expenses are available on every plan.

---

## The Expenses Page

Four figures sit at the top:

| Figure | What It Shows |
|--------|--------------|
| **Total Expenses** | Everything recorded, with the number of entries |
| **Billable Value** | What billable expenses are worth to clients, markup included |
| **Billed / Invoiced** | Billable expenses already reimbursed or invoiced |
| **Unbilled Expenses** | Billable expenses ready to bill to a client |

Below them, search expenses, vendors and notes, and filter by **Category**, **Billing** (billable or non-billable), **Invoicing** (unbilled or invoiced), organization and project.

---

## Recording an Expense

Click **Record Expense** and fill in:

| Field | Description |
|-------|-------------|
| **Expense Title** | What the cost was for (required) |
| **Vendor / Supplier** | Who you paid |
| **Amount** and **Currency** | The cost (required) |
| **Expense Date** | When it was incurred |
| **Category** | Contractor, Software / Tools, Media Spend / Ads, Assets / Media, Travel / Lodging, Hosting / Cloud, Office & Supplies, or Other (default) |
| **Client / Organization** | The client it belongs to, or **None / Internal Operating** |
| **Project** | The project it belongs to, or **None / General** |
| **Billable to client invoice** | Turn on to bill it to the client, with an optional **Markup %**. The final billable amount is shown as you type |
| **Receipt URL / Link** | A link to the receipt |
| **Notes / Justification** | An optional explanation or invoice memo |

You can also add an expense from a project with **New › Expense** in the project header. The project's expenses appear on its **Time & budget** tab.

---

## Billing Expenses to Clients

There are three ways to bill expenses:

- **One expense**: click **Invoice** on its row to create a draft invoice for it
- **Several expenses**: select unbilled expenses (or **Select all unbilled expenses**) and click **Create Invoice from Selected**. One invoice takes at most 200 expenses
- **With time**: **Bill time** on a project can include billable expenses alongside the time (see [Projects](./projects#bill-time))

Each creates a **draft invoice** for you to review before sending. Billing expenses onto an invoice needs permission to both view and create invoices.

<Callout kind="info">
Once an expense is on an invoice, its amount, currency and billable setting can't be changed, and it can't be deleted.
</Callout>

---

## Financial Project Summary

Click **View Financial Project Summary** on an expense linked to a project to see that project's organization, status and budget, its expense entries, and how much is billable, already billed and still unbilled. **Open Project Detail** takes you to the project.

---

## Permissions

| Role | Access |
|------|--------|
| **Owner** / **Admin** | View, record, edit and delete expenses |
| **Accountant** | View, record, edit and delete expenses |
| **Project Manager** | View and record expenses |

Other roles can be given expense permissions in a custom role.

> **See also:** [Reports](./reports) for the Expenses and Profitability reports · [Projects](./projects#time--budget) for project budgets · [Invoicing](./invoicing/overview) for sending invoices
