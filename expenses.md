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

Below them, search expenses, vendors and notes, and filter by **Category**, **Billing** (billable or non-billable), **Invoicing** (unbilled or invoiced), organization and project. The figures follow the organization and project you filter by, and are kept per currency.

The list shows the date, expense, category, client and project, vendor, amount, whether it is billable, its invoice status and a **Receipt** link. Click **Load more** to see older expenses.

---

## Recording an Expense

Click **Record Expense** and fill in:

| Field | Description |
|-------|-------------|
| **Expense Title** | What the cost was for (required) |
| **Vendor / Supplier** | Who you paid |
| **Amount** and **Currency** | The cost (required). It starts in your workspace currency and changes to the client's when you pick one |
| **Expense Date** | When it was incurred |
| **Category** | Contractor, Software / Tools, Media Spend / Ads, Assets / Media, Travel / Lodging, Hosting / Cloud, Office & Supplies, or Other (default) |
| **Client / Organization** | The client it belongs to, or **None / Internal Operating** |
| **Project** | The project it belongs to, or **None / General**. Choosing a project fills in its client |
| **Billable to client invoice** | On by default. Turn it off for costs you carry yourself, or add a **Markup %**. The final billable amount is shown as you type |
| **Receipt URL / Link** | A link to the receipt, for example in your cloud drive. Files can't be uploaded here |
| **Notes / Justification** | An optional explanation or invoice memo |

You can also add an expense from a project with **New › Expense** in the project header. The project's expenses appear on its **Time & budget** tab and count toward its budget.

<Callout kind="info">
You can edit an expense later, but not move it to another client or project. If you picked the wrong one, delete the expense and record it again.
</Callout>

---

## Billing Expenses to Clients

There are four ways to bill expenses:

- **One expense**: click **Invoice** on its row to create a draft invoice for it
- **Several expenses**: select unbilled expenses (or **Select all unbilled expenses**) and click **Create Invoice from Selected**. They must belong to one client and be in one currency, and one invoice takes at most 200 expenses
- **From the invoice editor**: open **Add from…** and choose **Expenses** (see [Invoice Basics](./invoicing/overview#add-from-your-work))
- **With time**: **Bill time** on a project can include billable expenses alongside the time (see [Projects](./projects#bill-time))

<Image src="https://eidoncore.com/images/docs/expenses-select-to-invoice.webp" alt="The Expenses page as an accountant, with three unbilled expenses of one client ticked and the Create Invoice from Selected button above the list." width="1600" height="900" />

Each creates a **draft invoice** for you to review before sending. Billing expenses onto an invoice needs permission to both view and create invoices.

<Callout kind="info">
Once an expense is on an invoice it can't be edited or deleted, and its row shows the invoice instead.
</Callout>

---

## Financial Project Summary

Click the project's name in the **Client & Project** column to see that project's organization, status and budget, its expense entries, and how much is billable, already billed and still unbilled. **Open Project Detail** takes you to the project.

---

## Permissions

| Role | Access |
|------|--------|
| **Owner** / **Admin** | View, record, edit and delete expenses |
| **Accountant** | View, record, edit and delete expenses |
| **Project Manager** | View and record expenses, but not edit, delete or invoice them |
| **Agency Member** | No access |

Other roles can be given expense permissions in a custom role.

> **See also:** [Reports](./reports) for the Expenses and Profitability reports · [Projects](./projects#time-budget) for project budgets · [Invoicing](./invoicing/overview) for sending invoices
