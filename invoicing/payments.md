---
title: "Payments & Credits"
description: "Get paid online or by bank, follow up with reminders, split invoices into payment plans, and handle credit notes and refunds."
---

## Ways to Get Paid

Set up how clients pay you under **Settings › Invoices › Ways to get paid**. Only the Owner, Admins and Accountants (anyone with **Manage Billing**) can change these settings.

### Stripe

Connect Stripe to take online payments by card, wallets and bank payments. In the same section:

| Setting | Description |
|---------|-------------|
| **Business country** | Where your business is registered — decides which ways to get paid are suggested |
| **Hide card payments above** | Above this amount (in your main currency), clients see bank transfer and your other methods instead of card. Card fees are a percentage; a bank payment costs a small fixed fee |

To offer bank payments through Stripe, turn on **Bank transfers** and **ACH Direct Debit** in your Stripe Dashboard's payment methods.

### Ways to Pay Online

| Setting | Description |
|---------|-------------|
| **Pay on the invoice page** | Clients pay inside the invoice page with Stripe's payment form instead of going to Stripe Checkout |
| **Apple Pay, Google Pay and Link** | Wallet buttons above the payment form. Apple Pay needs your pay domains registered with Stripe — an owner clicks **Register** under **Wallet domains** |
| **Bank first above** | Above this amount the pay panel leads with **Pay by bank** |
| **Methods offered** | Card, Link, ACH Direct Debit, SEPA Direct Debit, Bank transfer, Bacs, BECS and pre-authorized debit. With none chosen, your Stripe Dashboard decides |

<Callout kind="info">
If you see only **Bank first above** here, the other options aren't switched on for your workspace yet. Clients then pay through Stripe Checkout, which opens from the invoice's **Pay** button and offers the payment methods you turned on in your Stripe Dashboard.
</Callout>

### Bank Accounts, Wallets and Payment Links

Click **Add a way to get paid**. You can add up to 20, each for one currency. They are shown on invoices and the pay page with copy buttons and the reference to use:

- **Bank transfer** — ACH (US), IBAN with BIC/SWIFT (a SEPA QR code is shown for EUR), UK sort code, or a local bank
- **Wise** and **Payoneer** accounts, or **PayPal**, **Wise** and **Payoneer** payment links
- **bKash**, **Nagad** and **Bangla QR** for BDT
- **Other** — free-text instructions

Mark one as the **default** for each currency. Every change asks for your password (and two-factor code), and the workspace owners are told. Invoices already sent keep the details they were sent with.

---

## The Pay Page

Every sent invoice has a secure pay link that clients open without logging in. The page is shown in the client's language (English, Spanish, German, French, Japanese or Bengali) and lets them:

- See the invoice, download its PDF and pay online (card, wallets or bank payment — whatever you offer)
- Enter a part payment, when partial payments are allowed on the invoice
- Pay a deposit or the full amount, take an early-payment discount, or pay the next instalment
- See your bank and wallet details, and tap **I've already paid** after paying another way
- Ask a **Question about this invoice** (it becomes a ticket) or **Promise to pay by…** a date
- **Email me a copy** of the invoice
- **Request a payment plan**, when you allow it
- See their payments and receipts once paid

<Image src="https://eidoncore.com/images/docs/invoice-pay-page.webp" alt="The pay page a client sees without signing in, with the invoice on the left, and the amount due, bank transfer details and the I've already paid button on the right." width="1600" height="900" />

Anyone with the link can pay. Clients' Organization Owners and Admins can also pay from **Billing** in their portal. There they can use **Ask about this invoice**, where AI answers questions about that invoice from the invoice itself. You can turn it off under **Settings › Invoices › Delivery & email**, in **AI voice for client emails**.

| Link State | When |
|-----------|------|
| **Active** | Until 120 days after the due date while money is due |
| **Receipts** | 90 days after the invoice is paid |
| **Cancelled notice** | 30 days after the invoice is voided |

When a link has expired, the client can enter the email address the invoice was sent to and get a fresh link. **Replace pay link** on the invoice issues a new one straight away.

### Partial Payments

Turn on **Partial payments** in the editor's **Payment** section and set the **Minimum first payment** (default 25% of the amount due). Clients then enter the amount they want to pay. Recording a payment yourself allows any amount.

---

## Recording Payments

Click **Record payment** on an invoice:

| Field | Description |
|-------|-------------|
| **Amount** | Payment amount |
| **Method** | Bank transfer, Cash, Check / Cheque, Wise, PayPal, Card (Stripe), Other or Manual |
| **Brand or service** | Shown when you choose Other, for example bKash or Payoneer |
| **Reference** | Transaction or cheque reference |
| **Date received** | When the payment arrived — can't be in the future |
| **Notes** | Payment notes |
| **Email the client a receipt** | Tick it to send a receipt for this payment |

- A payment that covers the amount due marks the invoice **Paid**; less marks it **Partially paid**
- If a payment is more than the amount due, keep the difference as **client credit** or reduce the payment
- Recording a payment on a draft asks you to confirm first, because it issues the invoice
- **Details** beside a payment on the **Payments** tab shows who recorded it, how it was paid, the receipt, and refunds. Finance roles also see the Stripe fee and net amount
- Online payments are recorded automatically, with the Stripe fee and net amount shown on the payment
- A **receipt** is emailed to the client automatically when an invoice is paid (and retried if sending fails). **Send receipt** sends it again

### "I've Paid" Claims

When a client taps **I've already paid**, they add the method, date, transaction ID and an optional proof (photo or PDF, up to 5 MB). Reminders pause for 5 business days, the invoice shows **Payment claimed**, and anyone with **Record Payment** clicks **Confirm** (which records the payment) or **Not received**.

---

## Reminders & Collections

### Turn On Automatic Reminders

Automatic reminders are **off until someone turns them on**.

<Image src="https://eidoncore.com/images/docs/invoice-reminders-preview.webp" alt="The preview of reminders for the next 7 days with the email for an overdue invoice open, and the Turn on reminders button below it." width="1600" height="900" caption="Nothing is sent until you turn reminders on" />

<Steps>
<Step title="Preview" icon="eye">
Go to **Settings › Invoices › Reminders & late fees** and click **Preview next 7 days** to see who would be emailed. Choose a row to read the email.
</Step>
<Step title="Turn on" icon="bell">
Click **Turn on reminders**. They go out in your name.
</Step>
</Steps>

If the person who turned reminders on can no longer send invoices, reminders pause for the whole workspace. Someone who can send clicks **Turn on as me** to start them again.

### Reminder Policies

Reminders follow a **policy** set under **Settings › Invoices › Reminders & late fees**. Start from a preset — **Gentle**, **Standard**, **Firm** or **Standard (classic)** — or click **Duplicate to customise** to make your own.

| Policy Setting | Description |
|---------------|-------------|
| **Steps** | Up to 10 steps, from 30 days before to 120 days after the due date, each with a tone (Friendly to Final), an email and options: attach the PDF, Cc, tell the invoice owner, include the late-fee notice |
| **Minimum amount due** | Invoices with less due get no reminders |
| **Send at** | The hour, in each client's time zone |
| **Repeat the last step** | Keep reminding every *N* days until paid |
| **Business days only** | A step that falls on a weekend goes out on Monday |
| **Combine reminders** | Several invoices of one client due the same day go out as one statement email |

The workspace default applies to every client and invoice without its own policy. Set a client's policy (or pause their reminders) on the client record under **Commercial › Time & billing**, and skip, pause, resume or **Send now** from the invoice's **Reminders** card.

Reminders also pause on their own while something is pending: a payment claim, a promise to pay, an open question or a payment plan request.

To change what a step says, open its **Wording**. You can write it per language or start with AI, preview it, and click **Send test to me**. New wording is a draft until an Owner or Admin approves it.

### Send a Reminder Yourself

Click **Send reminder** on an invoice (or press **R** on the work list). The message starts from the reminder the invoice is due for:

- Pick a **Tone** — Friendly, Neutral, Polite or Firm — or click **Draft with AI**
- Change the subject and message as you like, and check the recipients
- Click **Send reminder**

Short codes such as `{{amount_due}}`, `{{due_date}}` and `{{pay_link}}` stand for the real figures and are filled in when the reminder is sent. The composer lists each code with the value it will show, and flags any code it doesn't know.

A reminder you send yourself appears in the reminder history. Automatic and bulk reminders then leave that client alone for 48 hours, so nobody is chased twice in a row.

### Client Replies

If you capture email with the Gmail integration, a client's reply to an invoice email becomes a suggestion on the invoice — a promise to pay, "already paid", a dispute (turned into a ticket) or a question. Accept it, edit it or dismiss it, and use **Draft a reply** to answer.

> **See also:** [Reports](../reports) for collections metrics (collected after reminders, reminder coverage, dispute rate and Stripe fees)

---

## Late Fees

<Callout kind="info">
If **Reminders & late fees** shows only a **Late fee policy** text box, charging late fees isn't switched on for your workspace yet. The text is printed on your invoices and nothing is charged automatically.
</Callout>

Late fees are **opt-in**. Create policies under **Settings › Invoices › Reminders & late fees**:

| Fee Type | How It Works |
|---------|-------------|
| **Flat fee** | A fixed amount after the due date |
| **% of the unpaid balance** | A percentage of what is still due |
| **Monthly interest** | Interest each month on the unpaid balance |
| **UK statutory** / **EU statutory** | Statutory interest and fixed compensation |

Each policy can add the fee again every few days while the balance is unpaid and cap the total. A policy is printed on each invoice before its due date — invoices sent before you turn it on are never charged. The first fee waits for your review (**Apply now**), and each late fee is its own invoice, numbered in its own series. Fees can be waived or stopped on any invoice. Clients and individual drafts can use a different policy.

<Callout kind="alert">
Rules on late fees and statutory interest differ by country and state. Check local law before you turn a policy on.
</Callout>

---

## Deposits, Payment Schedules & Plans

### Deposits

On a draft, **Request a deposit** (a percentage or an amount). The client pays the deposit first; the rest is due on the invoice's due date. The pay page lets them pay the deposit or the full amount.

### Payment Schedules

In the editor's **Payment** section, choose how the client pays: **Pay in full**, **Deposit + balance**, **Instalments** or **Milestones**.

- 2 to 24 payments that add up to the total, split evenly or by hand
- Instalments every week, 2 weeks, month, or on custom dates
- A milestone can be due **On approval** — click **Mark reached** when it is, and it becomes due that day
- An invoice has a deposit or a schedule, not both. After sending, a schedule changes only through **Revise**

### Payment Plans After Sending

To give a client more time on a sent invoice, click **Set up a payment plan…** (needs **Record Payment**). Choose the number of payments, how often (weekly, every two weeks, monthly) and the first date. Paid amounts stay as they are, reminders follow the plan, and the invoice and its PDF don't change.

Turn on **Payment plan requests** in **Ways to get paid** to let clients ask for a plan from the pay page or portal (2 to 12 payments, the first within 30 days of the due date). A request pauses reminders (at most 10 business days) until you **Accept…** or **Decline…** it on the invoice. Declining needs a reason, and you choose whether to email it to the client.

### Early-Payment Discounts

Reward clients who pay in full by a date: in the editor's **Payment** section, turn on **Early-payment discount** (a percentage or an amount) and choose the **Pay by** date. The pay page shows "Pay early and save", and the discount is booked as a credit note when the payment arrives. Set a workspace suggestion for new drafts under **Ways to get paid**. Not available with a deposit or a payment schedule; requires credit notes on your plan.

---

## Autopay

<Callout kind="info">
Charging a client's saved card automatically isn't available yet. Until it is, clients pay each invoice themselves from its pay link or their portal, and [automatic reminders](#turn-on-automatic-reminders) do the follow-up for you.
</Callout>

---

## Statements & Pay All

From a client's statement in the [Billing Hub](./analytics#billing-hub), **Download statement of account** or **Send statement** — the email carries a **Pay all** link so the client can settle every open invoice in that currency in one payment (requires Stripe). Clients can also download a statement for any period and pay everything at once from **Billing › Statements** in their portal.

---

## Credit Notes & Client Credit

Credit notes are documents of their own, numbered in their own series, with a PDF the client receives.

### Adjust

Click **Adjust…** on a sent invoice to issue a credit note in five steps:

<Steps>
<Step title="Lines" icon="list">
Credit an amount of a line, a quantity at the line's rate, or add a custom line
</Step>
<Step title="Amount" icon="calculator">
See the credit before and after tax and how the amount due changes
</Step>
<Step title="Reason" icon="message-square">
A reason printed for the client, plus an internal note
</Step>
<Step title="Paid money" icon="wallet">
If the credit covers money already paid: keep it as client credit, refund it through Stripe, or record that you refunded it outside Stripe
</Step>
<Step title="Review" icon="check-circle">
Preview the credit note and choose whether to email it to the client
</Step>
</Steps>

The invoice itself stays as issued. A credit note can be voided while none of it has been used.

### Client Credit

Unused credit stays with the client for their other invoices in the same currency. Click **Apply credit** on an invoice, or turn on **Apply client credit to new invoices automatically** under **Settings › Invoices › Numbering** to use the oldest credit first whenever an invoice is issued. Clients see their available credit in the portal.

<Callout kind="info">
Credit notes and client credit are available on **Pro** plans and above.
</Callout>

---

## Refunds

On a paid or partly paid invoice, choose **Record refund** under **More actions**, or open a payment's **Details** and click **Refund…**:

- **Refund via Stripe** — when it's switched on for your workspace, sends money back to the card or bank account the client paid with, fully or in part. You confirm the amount, method and client first; it can take 5–10 business days to arrive and can't be undone
- **Record refund (already refunded elsewhere)** — records money you already returned yourself. Choose how it went back: **Through Stripe** (a refund made in your Stripe Dashboard), **Bank transfer**, **Cash** or **Other**

A refund made in your Stripe Dashboard and the same refund recorded here count once, in either order, and the client is told once. Amounts are rounded the way the invoice's currency does; an amount too small to pay back is refused. A fully refunded invoice becomes **Refunded**; a partly refunded invoice becomes due again while money is still owed.

Refund statuses: Pending → Refunded / Failed.

---

## Invoice Actions

The invoice page shows the next action as its main button and the rest under **More actions**, based on your permissions and the invoice's state:

| Action | When Available | Required Permission |
|--------|---------------|:-------------------:|
| **Review & send** / **Schedule** | Drafts | Send Invoices (own invoices for PMs and Agency Members) |
| **Submit for approval** / **Approve & send** | When approvals are on | Creator / Send Invoices |
| **Edit** | Drafts and scheduled invoices | Edit Invoices |
| **Send reminder** | Open invoices | Send Invoices |
| **Send again** | An email that didn't arrive | Send Invoices |
| **Copy pay link** / **Share on WhatsApp** | Sent, unpaid invoices | View Invoices |
| **Replace pay link** | Sent invoices | Edit Invoices |
| **Send receipt** | Paid invoices | Send Invoices |
| **Duplicate** | Any invoice | Create Invoices |
| **Print** / **Download PDF** / **Document versions** | Any invoice | View Invoices |
| **Record payment** / **Confirm payment** | Open invoices | Record Payment |
| **Apply credit** | Balance due and client credit available | Record Payment |
| **Set up a payment plan…** | Sent, unpaid invoices | Record Payment |
| **Adjust…** | Sent invoices | Issue Refunds |
| **Record refund** / **Refund…** | Paid or partly paid | Issue Refunds |
| **Revise…** | Sent, before money moves (after that it points you to Adjust) | Edit and Send Invoices |
| **Compare versions** | Invoices that were revised | View Invoices |
| **Convert to invoice…** / **Create final invoice…** | Pro formas and advance invoices | See [Tax & Compliance](./tax-compliance#document-types) |
| **Write off** | Unpaid invoices | Mark Bad Debt |
| **Void** | Not paid | Void Invoice |
| **Delete** | Drafts and scheduled invoices with nothing paid | Delete Invoices |

<Callout kind="info">
Buttons you don't have permission for are hidden — you'll never see a button that would fail when clicked. Money actions are also unavailable while you're viewing as another member.
</Callout>
