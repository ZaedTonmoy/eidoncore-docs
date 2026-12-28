---
title: "Analytics & Branding"
description: "Choose invoice designs and design rules, follow each invoice's activity, and track your finances in the Billing Hub."
---

## Invoice Branding

Invoices, credit notes, receipts and statements are designed under **Settings › Invoices › Designs**. Every design combines a **layout** (what the document is) with a **style** (your look).

<Image src="https://eidoncore.com/images/docs/invoice-design-gallery.webp" alt="The Designs tab in invoice settings with six layouts, Signal selected, and a live preview of an invoice on the right." width="1600" height="900" />

| Layout | Used For |
|--------|---------|
| **Signal** | Most project invoices |
| **Timesheet** | Invoices built from tracked time |
| **Retainer** | Retainers and recurring fees |
| **Milestone** | Deposits, milestones and final invoices of fixed-fee projects |
| **Receipt & Credit** | Receipts, credit notes and refunds |
| **Signal · Formal/AP** | Clients that require a PO: boxed details, remit-to and a remittance stub |

With the workspace layout on **Auto**, the layout is picked by invoice type. Styles are **Plain**, **Band**, **Masthead**, **Wordmark** and **Editorial** (which can carry a cover image).

Pick a design in the gallery, then choose **Set as default**, **Use for this client…** or **Use for recurring invoices**. The preview shows A4 or Letter paper, the first or last page, a paid copy or receipt, **Greyscale** for black-and-white printers, and **Stress data** to see how a long invoice behaves. Sent invoices always keep their design.

### Customise

Click **Customise…** to change options for the workspace, one client's invoices, or a single invoice:

| Tab | What You Set |
|-----|-------------|
| **Style** | Density (comfortable, compact, or auto for long invoices) |
| **Brand** | Logo, logo on dark backgrounds and accent colour (or use your logo colour) |
| **Content** | Blocks (PO, project, service period, signature, time log appendix, pay QR code, a "What you're paying for" link), columns and labels, line grouping and subtotals, hours format, amount in words, staff names on timesheets |
| **Ways to pay** | Shows the ways to pay from [Ways to get paid](./payments#ways-to-get-paid) |
| **Locale** | Language, digits and paper size (A4 or Letter — clients in the US and Canada get Letter automatically) |
| **Legal** | Footer line, legal name, address, tax ID display, registration number, Formal/AP mode with supplier ID and contract reference |

Some brand settings depend on your plan.

> **See also:** [Settings](../settings/branding#agency-branding) for your agency logo and brand colours

### Design Rules

Below the gallery, **Design rules** give a group of invoices their own design, language, paper, delivery mode, reminder policy or email wording — for example, German for clients in Germany. Click **Add rule**, then choose what it matches: the client's country or tag, the currency, whether the client is VAT-registered or needs a PO, the kind of invoice, where it came from, or a minimum total. Rules are tried from the top, and the first rule that matches decides. Drag them into order, switch one off without losing it, and use **Test a client** to see which rule a client gets. A workspace can have up to 50 rules.

Each invoice's design is chosen in this order:

1. The invoice's own choice
2. Where it came from (a recurring schedule, a retainer)
3. The client's default
4. The first design rule that matches
5. The workspace default
6. Automatic, by what the invoice is

The editor's **Design** panel and Review & send show which step chose the design. Design rules change new documents only.

### One Client's Documents

On the client record under **Commercial › Time & billing**, the client's document settings override the workspace: their design, delivery mode and Cc addresses, **PO required** with a **Default PO number**, a **Buyer reference**, and extra fields printed on every invoice.

---

## Invoice Activity

Every invoice's **Activity** tab shows its history in order:

- Created, edited (with what changed), sent, scheduled, revised and imported
- Each delivery: accepted by the mail server, delivered, bounced or marked as spam
- Views by the client, first and repeat
- Reminders sent, promises to pay (kept or broken) and questions asked
- Payments, refunds, credit notes and late fees
- Void and write-off events

The **Payments** tab lists each payment with its method, reference, who recorded it and its receipt, plus any credit applied and refunds.

---

## Financial Overview

- **Invoices** — the overview strip shows outstanding money by due date, drafts to send, invoices due this week, payments in the last 30 days and unbilled work. See [Invoice Basics](./overview#the-invoices-work-list)
- **Billing Hub** — cash collected, receivables aging, recurring revenue and expected income (below)
- **Reports** — revenue, profitability and collections metrics, see [Reports](../reports)

Every figure is kept per currency — currencies are never added together. Team members without financial access never see amounts.

<Callout kind="info">
On the classic invoice screens, the Invoices page also has an **Analytics** tab with outstanding and overdue amounts, revenue, collection rate, average days to payment, MRR / ARR, aging buckets, top clients and a revenue forecast.
</Callout>

---

## Billing Hub

**Billing** in the sidebar is your agency's financial command center: what was paid, what is owed, what renews next and who cancelled what. Invoices are where you create and send documents; the Billing Hub brings them together with subscriptions, retainers and purchases.

<Image src="https://eidoncore.com/images/docs/billing-hub-overview.webp" alt="The Billing overview with money collected in the last 30 days, outstanding and overdue amounts, monthly recurring revenue and expected income." width="1600" height="900" />

### Agency Views

Available to the Owner, Admins and Accountants. Project Managers and Agency Members don't see **Billing** in the sidebar. The views are grouped as Overview, **Collect**, **Recurring** and **Ledger**:

| View | What It Shows |
|------|--------------|
| **Overview** | Cash collected (with the previous period), outstanding and overdue amounts, monthly recurring revenue and ARR, expected income for the next 30 days, a 12-month cash-flow chart, receivables aging, a **Needs attention** list with money at risk first, and recent activity |
| **Receivables** | Opens the Invoices work list on its outstanding invoices, filtered by client or age when you came from the hub |
| **Upcoming** | Renewals, recurring invoices and due dates in the next 7, 30, 60 or 90 days, with the amounts to expect |
| **Subscriptions** | Recurring client subscriptions and digital product licences, with their next charge and status. Use the **Type** filter for retainers or one-time purchases; one-time purchases never count toward recurring revenue |
| **Recurring invoices** | Every recurring invoice schedule — see [Recurring Invoices](./recurring) |
| **Cancellations** | What ended, for which client, when, why and who started it, with the recurring revenue it cost |
| **Activity** | One timeline of payments, renewals, purchases, refunds, credits and subscription changes. Narrow it to Money in, Refunds & credits, Failures, Subscriptions or Invoices, and export up to 2,000 rows as CSV |
| **Refunds & credits** | Refunds recorded, credit notes issued, unapplied client credit and write-offs |

<Image src="https://eidoncore.com/images/docs/billing-hub-cash-flow.webp" alt="The lower part of the Billing overview with a cash flow chart by month and the receivables aging list." width="1600" height="900" caption="Select an age to see its invoices" />

Choose a period (this month, last 30 or 90 days, last 12 months, year to date and more) and filter by client. A client's **statement** opens from the hub, where you can download it or send it with a Pay all link. Very long lists say when they show only part of your data.

Click a subscription to open it beside the list. You see what it includes, its payments and its history, and you can act on it: pause or resume, change the renewal date, turn auto-renew on or off, add allowance, retry a failed charge, create an invoice, email the client or cancel it.

**AR brief**, on the Overview, writes a short summary of cash collected, receivables and how fast clients pay. Choose **This month**, **Last month** or **This quarter** and click **Write the brief**. Every figure comes from your books and is listed under **Facts cited**.

<Callout kind="tip">
Use the receivables aging to follow up on overdue invoices before they reach 90+ days — where collection rates drop sharply.
</Callout>

### Client Portal Billing

Client **Organization Owners** and **Admins** have their own **Billing** area in the portal:

| View | What It Shows |
|------|--------------|
| **Overview** | What they owe, what renews next and what needs their attention |
| **Invoices** | Open, paid and all invoices, with **Pay** on each open one |
| **Payments** | Every payment, renewal, purchase, refund and credit |
| **Subscriptions** | What they subscribe to or bought, with prices and renewal dates. A name opens that service in **My services**, where they can change plan or use **Cancel service** |
| **Statements** | A statement of account for any period as a PDF, and **Pay all** |
| **Billing details** | Billing email, address, tax ID and any cards saved when paying online, with **Request a change** to ask you for an update |

In **Billing**, **Organization Members** see only **My services** instead: the services in use, their status and remaining allowance, with no amounts.

---

## Related

<Columns cols="2">
<Card title="Reports" icon="bar-chart-2" href="../reports">
Revenue, profitability and collections analytics.
</Card>
<Card title="Clients" icon="users" href="../clients/overview">
Per-client time, billing and payment settings.
</Card>
</Columns>
