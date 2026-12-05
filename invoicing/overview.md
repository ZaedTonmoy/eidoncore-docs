---
title: "Invoice Basics"
description: "Create, review, send and manage invoices from the Invoices work list, with checks before every send, approvals and team permissions."
---

Create invoices from your work, send them with a check before every send, track every delivery and view, and follow up from one work list. Payments, credits and reminders are covered in [Payments & Credits](./payments).

<Callout kind="info">
Invoicing 2.0 rebuilt the invoice list, editor and detail pages. Owners can switch the whole workspace back with **Use the classic screens** at the top of **Settings › Invoices** — nothing on any invoice changes, and the owners are told. Newer options such as tax rates per line, sections and formatted text can only be edited on the new screens.
</Callout>

---

## The Invoices Work List

**Invoices** in the sidebar opens a work list built around what needs doing next.

The overview strip at the top shows what is **Outstanding** (split by due date: not yet due, due within 7 days, and 1–30 / 31–60 / 61–90 / 90+ days overdue), **Drafts to send**, **Due this week**, **Paid last 30 days** and the estimated value of **unbilled** work. Amounts are never added across currencies — switch the currency shown instead. Team members without financial access see counts of their own invoices instead of amounts.

| Tab | What It Shows |
|-----|--------------|
| **To bill** | Delivered work (tracked time, billable expenses, accepted proposals) not on an invoice yet, per client — finance roles only |
| **Needs attention** | Invoices with something to act on, such as a payment claim, a bounced email or a broken promise to pay |
| **Drafts** | Drafts not sent yet |
| **Outstanding** | Sent invoices with money still due |
| **Paid** | Fully paid invoices |
| **All** | Every invoice |

More ways to work the list:

- **Search** by text, or **Ask** in plain words (for example "Acme, overdue 30+ days") to set the filters for you
- **Filter** by client, project, owner, currency, dates, amount, status, source (manual, tracked time, proposal, recurring, AI, imported), delivery, reminders, way paid, payment claimed, promised or PO
- **Saved views** — ready-made views plus your own, which you can share with the team
- **Sort** by due date, issue date, amount, client or number; on overdue lists, **Chase today** puts the invoices most worth chasing first
- Switch between **Table** and **By client** (outstanding and overdue totals per client, with **Remind all**)
- Click a row to **Preview** it without leaving the list. The row's main action (**Review & send**, **Send reminder**, **Confirm payment**, **Record payment** or **Copy pay link**) is one click away

### Bulk Actions

Select invoices to **Send**, **Send reminder now**, **Pause** or **Resume reminders**, **Download PDFs** (a zip, with a download link in your notifications), **Export CSV**, **Mark as sent**, **Void** or **Delete drafts**. Before anything runs you see how many invoices qualify and why the others are skipped. Sends and reminders run in the background with progress and a result for each invoice.

---

## Creating an Invoice

Click **New invoice**, or open its menu to start **From unbilled time**, **From accepted proposal**, **Duplicate last for client…** or **Import from another tool**. On the **To bill** tab, **Create draft** starts an invoice from a client's unbilled work.

The editor shows the invoice as the client will see it, with an inspector beside it (Client, Design, Payment, Repeat, Attachments, Internal, Activity). Drafts save automatically and are kept on your device if you go offline.

### Invoice Fields

| Field | Description |
|-------|-------------|
| **Invoice Number** | Assigned when the invoice is sent, from your number series. A draft shows "Draft" until then |
| **Document type** | Invoice, Pro forma, Advance invoice or Final invoice — see [Tax & Compliance](./tax-compliance#document-types) |
| **Client** | The client being billed. Choosing a client applies their defaults (currency, terms, tax, Cc) |
| **Bill to** | Company, contact, email, address and tax ID. The tax ID is saved on the client for every invoice |
| **Issued / Due** | Issue and due dates. **Payment terms** (Due on receipt, Net *N*, or custom) move the due date with the issue date |
| **PO number / Buyer reference** | Optional purchase order and reference fields |
| **Service period** | Optional period or supply date |
| **Custom fields** | Extra label–value pairs printed in the details block |
| **Currency** | Defaults to the client's currency. Rates are never converted when you change it |
| **Message to client** | Printed on the invoice |
| **Terms** | Payment terms text, printed separately from the message |
| **Internal notes** | Team-only notes — never printed or emailed |

### Line Items

Each line has an **item**, a **description** (with bold, italic, bullets and links), a **quantity** with a **unit**, a **rate** and an optional **discount** (percentage or fixed amount). Tax is set once per invoice, or per line when tax rates per line are on — see [Tax & Compliance](./tax-compliance#tax-rates).

- **Units** — hours (with an hours-and-minutes picker), days, or a custom unit. The quantity column can show Qty, Hours, Days, a custom label, or be hidden
- **Sections and notes** — add section headings (optionally collapsed to their subtotals on the document) and text rows between lines
- **Reorder** lines by drag-and-drop or from the keyboard; duplicate, convert or delete them from each line's menu
- **Save line as service** to reuse it later
- Suggestions appear as you type: your **services**, **saved items** and this client's **earlier lines**
- Add an invoice-level **discount** and **tax** under the totals

### Add from Your Work

Press **/** on a new line, or open **Add from…**, to pull in the chosen client's billable work:

| Source | What It Adds |
|--------|-------------|
| **Unbilled time** | Tracked time for a period, grouped by task, project, role, person or day, with optional rounding and a rate from the project, contract, client, member or workspace default |
| **Expenses** | Billable expenses with any markup; their receipts can be attached to the email |
| **Proposals & milestones** | What is left to bill on accepted proposals |
| **Retainer period** | A retainer's period, with included and overage hours |
| **Saved items** | Your saved line items |

Time entries are claimed when you insert them, so they can't be billed twice; deleting the line or the draft releases them. Invoices built from tracked time can attach a **timesheet appendix**.

### Invoice AI

**Write with AI** drafts the client message, and AI can turn task titles and notes into client-ready line descriptions. AI never sets prices: hours, rates and prices come from your time entries, services or earlier invoices, and anything else is marked **Needs a price**. Suggestions change nothing until you apply them, and AI use counts toward your plan's monthly AI allowance.

### New Invoice Defaults

Set what new invoices start with (payment terms, default unit, terms text, default hourly rate) under **Settings › Invoices › Numbering**. A client's own settings come first. Numbering and taxes are covered in [Tax & Compliance](./tax-compliance).

---

## Review & Send

**Review & send** opens a drawer that checks the invoice before it goes out — a recipient, a due date after the issue date, a price on every line, a way to pay, the client's usual currency and tax, a PO where the client needs one, no internal words in the message, possible duplicates and more. You can send anyway when a check doesn't apply.

| Section | What You Set |
|---------|-------------|
| **To / Cc / Bcc** | Defaults come from the client's billing contacts and your workspace Bcc. Addresses that bounced or marked an invoice email as spam are left out unless you add them back. Up to 10 addresses in To and Cc |
| **Design and delivery** | The layout, style, language and delivery mode chosen for this client — change them here |
| **Subject & message** | Merge fields (amount due, due date, invoice number, pay link, first name…) are filled in when sent. **Write with AI** offers Warm, Neutral and Formal tones. Anything in double braces that isn't a merge field is flagged as you type |
| **Attachments** | Add files and the timesheet appendix |
| **Preview** | The email, the exact PDF and the client page, on desktop or mobile, plus **Send test to me** |

Then choose:

- **Send now**
- **Schedule** — sends at a date and time in the client's time zone
- **Mark as sent** — no email; for invoices you deliver another way (by hand, client portal only, or a WhatsApp link)

Delivery modes are **Link + PDF**, **Link only**, **AP mode** (a short email with the PO in the subject, for accounts-payable teams) and **Mark as sent**. Invoice emails name your company: your brand name when your plan includes custom branding, otherwise your workspace name. Your legal name stays on the invoice and its PDF.

### Submit for Approval

When approvals are turned on in **Settings › Invoices › Delivery & email**, invoices sent by Project Managers and Team Members — or only those above an amount you set — need finance approval. The creator clicks **Submit for approval**; finance clicks **Approve & send** or **Return with note**. Changing an approved draft sends it back for approval.

### Delivery and Views

After sending, the invoice page tracks each recipient — Sent, Delivered, Viewed — along with bounces and spam reports. **Viewed** counts only a real person opening the invoice, never an email link scanner and never your own team. The invoice creator and the owners are told on the first view.

---

## The Invoice Page

Each invoice opens with the stored PDF exactly as sent, the amount due, a **Next step** card that says what to do now (for example "The client says they've paid. Check and confirm the payment."), and tabs for **Activity**, **Payments**, **Related** (project, proposal, recurring schedule, time entries, expenses, credit notes, tickets) and **Notes**.

The main button changes with the invoice's state, and **More actions** holds the rest — see [Payments & Credits](./payments#invoice-actions). Also on this page:

- **Copy pay link** and **Share on WhatsApp**
- **Replace pay link** — issues a new link; the old one shows "This link was replaced"
- **Document versions** — every stored PDF of the invoice
- **Duplicate**, **Print** and **Download PDF**

---

## Invoice Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Still being prepared — only drafts can be deleted |
| **Scheduled** | Set to send automatically at a future time |
| **Sent** | Issued to the client |
| **Viewed** | A person at the client opened it |
| **Partially paid** | Some payment has been received |
| **Paid** | Fully paid |
| **Overdue** | Past its due date with money still due |
| **Written off** | Marked as uncollectable |
| **Void** | Cancelled — can't be paid or changed |
| **Refunded** | Payment has been fully refunded |

Labels such as **Awaiting approval**, **Payment claimed**, **Promised** and **Returned for changes** appear beside the status in the list.

---

## Changing a Sent Invoice

<Callout kind="alert">
Once an invoice is sent, its content no longer changes in place. Use **Revise…** to send a corrected invoice (a credit note cancels the original), or **Adjust…** to issue a credit note once money has moved. Internal notes can always be updated. See [Tax & Compliance](./tax-compliance#revising-a-sent-invoice).
</Callout>

---

## Duplicate, Void & Delete

- **Duplicate** any invoice to start a new draft from it
- **Delete** is only available for drafts — once sent, invoices must be voided instead. Numbers are assigned at sending, so deleting a draft never leaves a gap
- **Void** asks you to type the invoice number to confirm, takes an optional reason and can email the client that the invoice was cancelled. It can't be undone
- **Write off** marks an unpaid invoice as uncollectable for reporting

---

## Import from Another Tool

**Settings › Invoices › Import** brings in clients, open invoices, items and recurring schedules from a CSV file. Nothing is emailed to your clients, imported invoices keep their numbers, recurring schedules arrive paused, and reminders stay off until you turn them on. Import clients first.

---

## Permissions

| Permission | What It Allows |
|-----------|---------------|
| **View Invoices** | See every invoice, its amounts and analytics |
| **Create Invoices** | Create new invoices and duplicates |
| **Edit Invoices** | Edit drafts, invoice settings and reminder policies |
| **Send Invoices** | Send, schedule and remind; approve invoices awaiting approval |
| **Void Invoice** | Void an invoice |
| **Delete Invoices** | Delete drafts |
| **Record Payment** | Record payments, confirm payment claims, apply credit, set up payment plans |
| **Mark Bad Debt** | Write invoices off |
| **Issue Refunds** | Issue credit notes (Adjust) and refunds |

Project Managers and Team Members can create invoices and edit and send **the invoices they created**; they only see their own. Clients never see drafts.

<Callout kind="tip">
Use custom roles to fine-tune invoice permissions. For example, let Project Managers create drafts and turn on **Submit for approval** so finance checks every invoice before it goes out.
</Callout>

---

## Related

<Columns cols="3">
<Card title="Payments & Credits" icon="credit-card" href="./payments">
Ways to get paid, reminders, payment plans, credit notes and refunds.
</Card>
<Card title="Tax & Compliance" icon="shield" href="./tax-compliance">
Number series, tax rates, document types, Revise and country packs.
</Card>
<Card title="Recurring Invoices" icon="repeat" href="./recurring">
Schedules that make and send invoices for you.
</Card>
<Card title="Accounting Sync" icon="book-open" href="./accounting">
Send invoices and payments to QuickBooks Online or Xero.
</Card>
<Card title="Analytics & Branding" icon="bar-chart" href="./analytics">
Invoice designs, the Billing Hub and financial metrics.
</Card>
</Columns>
