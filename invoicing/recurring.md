---
title: "Recurring Invoices"
description: "Automate billing with recurring invoice schedules that make, send and charge invoices for you."
---

## Recurring Invoices

A recurring schedule makes a new invoice on a regular cycle — as a draft for you to review, or sent automatically. Schedules use the same lines, units, tax and designs as one-off invoices.

<Callout kind="info">
Recurring invoices are available on **Pro** (up to 20 active schedules) and **Enterprise** (unlimited).
</Callout>

### Making an Invoice Recurring

Open the **Repeat** panel in the invoice editor and click **Make recurring** (save the draft first). The invoice you started from becomes the first invoice of the schedule.

| Setting | Description |
|---------|-------------|
| **Schedule name** | Name for reference |
| **Repeats** | Weekly, Every 2 weeks, Monthly, Quarterly, Every 6 months, Yearly, or Custom (every *N* weeks or months) |
| **Day of the month** | Optional fixed day; otherwise the same day as the start |
| **Starts / Ends** | When to begin, and optionally when to stop. Leave the end empty to repeat until stopped |
| **Make each invoice this many days early** | Lead days before each invoice date (0–30, default 5) |
| **When an invoice is made** | **Create as a draft for review**, or **Send automatically** (needs the Send Invoices permission) |
| **Pause until** | Skip invoices until a date |
| **What each invoice bills** | Lines with quantity, unit and price, plus sections and text rows |
| **PO number, message and terms** | Printed on every invoice the schedule makes |

Each invoice keeps the template's design, language, tax settings and bill-to details. If the person who set a schedule to send automatically loses the right to send, the next invoice is kept as a draft and they are alerted.

### Charging Automatically

Turn on **Charge the saved card automatically** on a schedule to charge each new invoice to the client's saved card on its issue date, after an email first. Card autopay must be on for the workspace and the client — see [Autopay](./payments#autopay).

---

## Managing Recurring Invoices

All schedules are listed under **Billing › Recurring invoices**, filtered by **All**, **Active**, **Paused** or **Ended**:

| Column | What It Shows |
|--------|--------------|
| **Name** | Schedule name (opens the schedule) |
| **Schedule** | How often it repeats |
| **Next invoice** | The next invoice date |
| **Each invoice** | The amount of each invoice |

The schedule page shows a preview of the next dates, how invoices are made (draft or sent), what each invoice bills, and **Recent invoices** made from it. Use **Pause** / **Resume** and **Edit** at the top. Upcoming recurring invoices also appear in the Billing Hub's **Upcoming** view.

<Callout kind="info">
Recurring schedules are only visible to agency staff with invoice access — client portal users do not see them. On the classic invoice screens, schedules are on the **Recurring** tab of the Invoices page.
</Callout>

---

## MRR & ARR

Monthly Recurring Revenue (MRR) counts each active schedule's invoice amount as a monthly figure:

| Frequency | Monthly Value |
|-----------|:-------------:|
| Weekly | × 52 ÷ 12 (≈ 4.33) |
| Monthly | × 1 |
| Quarterly | ÷ 3 |
| Yearly | ÷ 12 |

ARR is MRR × 12. MRR is shown per currency on the Billing Hub's **Overview**, together with client subscriptions and retainers.

---

## Retainers and Hourly Work

Invoices for retainers and hourly services use the **Retainer** or **Timesheet** design automatically. A retainer invoice shows the included hours for the period, the hours used, any hours rolled over and any hours billed as overage. Invoices built from tracked time can attach a timesheet appendix listing the entries by date and role.

> **See also:** [Services](../services/pricing) for pricing models and quota management · [Projects](../projects) for project time and budgets · [Clients](../clients/contracts#time--billing) for organization-level time billing · [Reports](../reports) for revenue and time tracking reports
