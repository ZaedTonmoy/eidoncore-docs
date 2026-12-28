---
title: "Invoice Basics"
description: "Create, review, send and manage invoices from the Invoices work list, with checks before every send, approvals and team permissions."
---

Create invoices from your work, send them with a check before every send, track every delivery and view, and follow up from one work list. Payments, credits and reminders are covered in [Payments & Credits](./payments).

<Callout kind="info">
This page describes the current invoice screens, which every workspace starts on. If your team prefers the older list and editor, anyone who can edit invoices can switch the whole workspace with **Use the classic screens** at the top of **Settings › Invoices**. You are asked to confirm, nothing on any invoice changes, and the owners are told. Newer options such as tax rates per line, sections and formatted text can only be edited on the current screens.
</Callout>

---

## The Invoices Work List

**Invoices** in the sidebar opens a work list built around what needs doing next.

<Image src="https://eidoncore.com/images/docs/invoices-work-list.webp" alt="The Invoices page with the outstanding total split by age, and the Outstanding tab listing invoices that are overdue, partially paid, viewed or sent." width="1600" height="900" caption="The colored bar shows how late the money is" />

The overview strip at the top shows what is **Outstanding** (split by due date: not yet due, due within 7 days, and 1–30 / 31–60 / 61–90 / 90+ days overdue), **Drafts to send**, **Due this week**, **Paid last 30 days** and the estimated value of **unbilled** work. Amounts are never added across currencies — switch the currency shown instead. Team members without financial access see counts of their own invoices instead of amounts: **My drafts**, **Sent by me** and **Awaiting payment**.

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
- **Filter** by client, project, owner, currency, dates, amount, status, source (manual, tracked time, proposal, recurring, AI, your connected AI assistant, imported), delivery, reminders, way paid, payment claimed, promised or PO
- **Saved views** — **Ready-made** views plus your own, which you can share with the team
- **Sort** by due date, issue date, amount, client or number; on overdue lists, **Chase today (rule of thumb)** puts the invoices most worth chasing first
- Switch between **Table** and **By client** (outstanding and overdue totals per client, with **Remind all**)
- Click a row to **Preview** it without leaving the list. The row's main action (**Review & send**, **Send reminder**, **Confirm payment**, **Record payment** or **Copy pay link**) is one click away

### To Bill

The **To bill** tab lists each client with delivered work that isn't on an invoice yet: unbilled hours, their estimated value, how old the oldest work is, expenses, and accepted proposals with budget left. Sort by **Value × age**, **Oldest work first** or **By client**.

- **Create draft** turns a client's unbilled work into a draft invoice. **Needs a rate** means there is no hourly rate to price the time with yet
- Select several clients and click the **Create … drafts** button to do them in one go. You then see each draft with its checks, and choose **Review & send all** to go through them one by one, or send only the drafts that pass every check
- **Skip until…** hides a client until a date you pick. **Show skipped** brings the hidden ones back into view, and **Show again** undoes the skip
- **Write off time…** marks a client's unbilled hours as never to be billed. The time entries stay, and your reason is kept in the activity log
- **Open client** goes to the client's record

### Bulk Actions

Select invoices to **Send**, **Send reminder now**, **Pause** or **Resume reminders**, **Download PDFs** (a zip, with a download link in your notifications), **Export CSV**, **Mark as sent**, **Void** or **Delete drafts**. Before anything runs you see how many invoices qualify and why the others are skipped. Sends and reminders run in the background with progress and a result for each invoice. Voiding several invoices asks you to type **VOID**.

**Export the whole view (CSV)** downloads every invoice that matches your current tab and filters, not only the ones on screen. People who can't see financials get the file without amounts.

**Draft reminders with AI** (on plans with advanced invoice AI) writes a reminder for each selected invoice into **Reminder drafts**. Read each one, change the wording if you like, then **Approve & send** or **Discard**. Nothing is sent until you approve it.

### AI Help for Collections

Finance roles get two helpers under the list:

- **Chase today: why now** — when the list is sorted by **Chase today**, click **Explain the top 10** to get one line per invoice: why it needs attention and which tone to use. It needs a plan with advanced invoice AI
- **Health check** — **Run the check** looks for possible duplicates, unusual totals, missing tax, unpriced or old unbilled work, and accepted proposals not invoiced yet

### Keyboard Shortcuts

| Key | What It Does |
|-----|--------------|
| **J** / **K** | Move down or up the list |
| **Enter** / **O** | Open the invoice / preview it |
| **X** | Select the invoice (**Shift+X** selects a range) |
| **R** / **P** / **E** | Send a reminder / record a payment / edit |
| **N** | New invoice |
| **/** | Search |
| **1** / **2** | Table or By client |
| **?** | Show every shortcut |

You can turn **Single-key shortcuts** off under **Settings › Profile**.

---

## Creating an Invoice

Click **New invoice** for a blank one, or open its menu:

- **From unbilled time** — start from a client's tracked work
- **From accepted proposal** — pick an accepted proposal to open it, then create the invoice from there
- **Duplicate last for client…** — copy a client's most recent invoice into a new draft
- **Import from another tool** — see [Import from Another Tool](#import-from-another-tool)

<Image src="https://eidoncore.com/images/docs/invoice-new-editor.webp" alt="The invoice editor with a client chosen, a section heading with three lines below it, the client and design panel on the right, and a green Ready to send label at the top." width="1600" height="900" />

The editor shows the invoice as the client will see it, with an inspector beside it (Client, Design, Payment, Repeat, Attachments, Internal, Activity).

<Callout kind="info">
A brand-new invoice is kept on your device only ("Not saved yet · kept on this device") until you click **Save draft**. After that every change saves automatically, and your edits are kept on your device if you go offline.
</Callout>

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

- **Units** — No unit, Hours (with an hours-and-minutes picker), Days, Weeks, Months, Items, Words, Pages, Fixed fee or Custom. The quantity column can show Qty, Hours, Days, a custom label, or be hidden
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

The same menu can bring in the lines of a **Previous invoice**, add a **Section** or a **Text row**, or **Draft from a sentence**: describe the work in your own words and AI turns it into lines.

Time entries are claimed when you insert them, so they can't be billed twice; deleting the line or the draft releases them. Invoices built from tracked time can attach a **timesheet appendix**.

### Invoice AI

**Write with AI** drafts the client message, and AI can turn task titles and notes into client-ready line descriptions. **Check the wording with AI**, in the editor's checks list, points out lines that are vague or read like internal notes. AI never sets prices: hours, rates and prices come from your time entries, services or earlier invoices, and anything else is marked **Needs a price**. Suggestions change nothing until you apply them, and AI use counts toward your plan's monthly AI allowance.

### New Invoice Defaults

Set what new invoices start with (payment terms, default unit, terms text, default hourly rate) under **Settings › Invoices › Numbering**. A client's own settings come first. Numbering and taxes are covered in [Tax & Compliance](./tax-compliance).

### Checks, PDF and Editor Shortcuts

The bar at the top of the editor shows whether the draft is saved, the amount due and the **Checks**. Open the checks to see what is missing and jump to it; when nothing is, it reads **Ready to send**. **Exact PDF** shows the PDF the client will get.

| Shortcut | What It Does |
|----------|--------------|
| **Ctrl/⌘ + S** | Save the draft |
| **Ctrl/⌘ + Enter** | Add a line |
| **/** (on a new line) | Open Add from… |
| **Ctrl/⌘ + D** | Duplicate the line |
| **Ctrl/⌘ + Shift + ↑ / ↓** | Move the line |
| **Ctrl/⌘ + Shift + Backspace** | Delete the line |
| **Ctrl/⌘ + P** | Exact PDF |
| **Ctrl/⌘ + Shift + Enter** | Review & send |

---

## Review & Send

**Review & send** opens a drawer that checks the invoice before it goes out — a recipient, a due date after the issue date, a price on every line, a way to pay, the client's usual currency and tax, a PO where the client needs one, no internal words in the message, possible duplicates and more. You can send anyway when a check doesn't apply.

<Image src="https://eidoncore.com/images/docs/invoice-review-send.webp" alt="The Review and send drawer with 11 checks passed, the recipient, design and subject on the right, and the desktop email preview on the left." width="1600" height="900" caption="You see the exact email before you send it" />

| Section | What You Set |
|---------|-------------|
| **To / Cc / Bcc** | Defaults come from the client's billing contacts and your workspace Bcc. Addresses that bounced or marked an invoice email as spam are left out unless you add them back. Up to 10 addresses in To and Cc. **Save as client default** remembers the list for this client, and **Send me a copy** sends one to you |
| **Design and delivery** | The layout, style, language and delivery mode chosen for this client — change them here |
| **Subject & message** | Merge fields (amount due, due date, invoice number, pay link, first name…) are filled in when sent. **Write with AI** offers Warm, Neutral and Formal tones, then can make the text shorter, warmer or more formal, add project context or translate it. Anything in double braces that isn't a merge field is flagged as you type |
| **Attachments** | Add files and the timesheet appendix |
| **Preview** | The email, the exact PDF and the client page, on desktop or mobile, plus **Send test to me** |

<Callout kind="info">
Invoices go to people you know. Everyone who can send may use the client's own contacts and billing addresses. Owners, Admins and Accountants can also type the address of someone your workspace already works with. If an address is refused, add the person to the client as a contact, or put them in Cc and choose **Save as client default**.
</Callout>

Then choose:

- **Send now**
- **Schedule** — sends at a date and time in the client's time zone
- **Mark as sent** — no email; for invoices you deliver another way (by hand, client portal only, or a WhatsApp link)

Delivery modes are **Link + PDF**, **Link only**, **AP mode** (a short email with the PO in the subject, for accounts-payable teams) and **Mark as sent**. Invoice emails name your company: your brand name when your plan includes custom branding, otherwise your workspace name. Your legal name stays on the invoice and its PDF.

### Submit for Approval

Approvals let finance check an invoice before it goes out. Under **Settings › Invoices › Delivery & email**, choose **Off**, **Invoices by people who can't send on their own**, or **Invoices above an amount by people who can't send on their own**. The amount is in your workspace currency; invoices in another currency always need approval.

The creator clicks **Submit for approval** and can add a **Note for finance**. Finance clicks **Approve & send** or **Return with note**. Changing an approved draft sends it back for approval.

### Delivery and Views

After sending, the invoice page tracks each recipient — Sent, Delivered, Viewed — along with bounces and spam reports. **Viewed** counts only a real person opening the invoice, never an email link scanner and never your own team. The invoice creator and the owners are told on the first view.

If an email fails, the invoice's main button becomes **Send again**, and you can choose to send a link without the PDF.

### Delivery & Email Settings

**Settings › Invoices › Delivery & email** holds the defaults behind every invoice email:

| Setting | What It Does |
|---------|--------------|
| **Delivery health** | Shows whether your invoice emails are healthy, slowed down or paused because of bounces or spam reports |
| **Bcc on every invoice email** | Copies every invoice email to an archive address. Owners are told when it changes |
| **Default delivery** | The delivery mode new sends start with, unless the client has their own. You can also attach the timesheet appendix by default |
| **Submit for approval** | When finance must approve an invoice first (see above) |
| **Email wording** | Change the subject, greeting, intro and closing of each email, per language. Leave a field empty to use the default. Amounts, the pay button and payment details always come from the invoice |
| **AI voice for client emails** | How AI writes to your clients: **Warm**, **Neutral** or **Formal**, with your own style note. Here you also turn the AI answers on the client's invoice page on or off |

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
| **Draft** | Still being prepared |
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
- **Delete** is only available for unsent invoices — once sent, invoices must be voided instead. By default only Owners and Admins can delete drafts. Numbers are assigned at sending, so deleting a draft never leaves a gap
- **Void** asks you to type the invoice number to confirm, takes an optional reason and can email the client that the invoice was cancelled. It is offered only while nothing has been paid, and it can't be undone
- **Write off** marks an unpaid invoice as uncollectable for reporting

---

## Import from Another Tool

**Settings › Invoices › Import** brings in clients, open invoices, items and recurring schedules from a CSV file. It knows the exports of FreshBooks, Harvest, Bonsai, QuickBooks, Wave and Invoice Ninja, and reads a CSV from any other tool.

<Steps>
<Step title="Choose a file" icon="upload">
Pick what the file holds (clients, open invoices, items or recurring schedules) and the tool it was exported from. Import clients first, so invoices can find them.
</Step>
<Step title="Match columns" icon="columns">
Check which column holds what, then click **Check the file**.
</Step>
<Step title="Check" icon="list-checks">
See what will be imported and which rows need fixing. Paid, draft and cancelled invoices are left out.
</Step>
<Step title="Import" icon="check">
Import the records. When you bring in invoices, you can continue your numbering from your last invoice number.
</Step>
</Steps>

Nothing is emailed to your clients. Imported invoices keep their numbers, recurring schedules arrive paused, and reminders stay off. Under **Earlier imports** you can turn reminders on, resume the schedules or choose **Undo import**.

---

## Get Paid Checklist

**Settings › Invoices** opens with a **Get paid checklist** until you hide it. It shows how ready you are to get paid and links to what is missing: your brand kit, a way to get paid, bank details for each currency, sender identity, automatic reminders, your tax ID (optional) and your first invoice. Click **Set up** beside an item to fix it, or **Hide the checklist** when you are done.

---

## Permissions

| Permission | What It Allows |
|-----------|---------------|
| **View Invoices** | See every invoice, its amounts and analytics |
| **Create Invoices** | Create new invoices and duplicates |
| **Edit Invoices** | Edit drafts, invoice settings and reminder policies |
| **Send Invoices** | Send, schedule and remind; approve invoices awaiting approval |
| **Void Invoice** | Void an invoice |
| **Delete Invoices** | Delete drafts. Owners and Admins only, unless you give it to a custom role |
| **Record Payment** | Record payments, confirm payment claims, apply credit, set up payment plans |
| **Mark Bad Debt** | Write invoices off |
| **Issue Refunds** | Issue credit notes (Adjust) and refunds |

Project Managers and Agency Members can create invoices and edit and send **the invoices they created**; they only see their own. Clients never see drafts.

### What an Accountant Sees

The **Accountant** role is built for finance. In the sidebar an Accountant has the dashboard, Organizations and Team (view only), **Billing**, **Invoices**, **Expenses**, **Reports** and Settings, plus the capture inbox when Gmail is connected. There are no projects, tasks, proposals, messages or tickets.

- They can create, edit, send, approve, adjust, refund, void and write off every invoice, and record payments. They can't delete drafts
- They can change everything under **Settings › Invoices** except the country pack and how sent invoices change
- They see every report, including the financial ones, and can export
- They see the accounting sync log and can retry a document, but only the Owner and Admins connect or disconnect an accounting app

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
Send invoices and payments to your accounting app.
</Card>
<Card title="Analytics & Branding" icon="bar-chart" href="./analytics">
Invoice designs, the Billing Hub and financial metrics.
</Card>
</Columns>
