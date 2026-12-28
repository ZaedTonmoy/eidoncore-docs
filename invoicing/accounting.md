---
title: "Accounting Sync"
description: "Send invoices, credit notes, payments, refunds and Stripe fees to your accounting app automatically."
---

Connect **QuickBooks Online** or **Xero** to send your invoicing to your books automatically. The sync is one-way: EidonCore sends invoices, credit notes, payments, refunds and Stripe fees, nothing is pulled back, and nothing in your accounting app is overwritten unless you ask.

Open **Settings › Integrations › QuickBooks**. One accounting app can be connected at a time — disconnect one before connecting the other. Accounting sync is available on every plan.

<Callout kind="alert">
**Xero isn't available yet.** Its card says so until the connection is ready. If the **QuickBooks** card says **Not available yet**, that connection is still being set up too. The steps below apply once the **Connect** button appears.
</Callout>

---

## Who Can Do What

| Action | Who |
|--------|-----|
| Connect, map accounts, start or stop the sync, disconnect | Owner and Admins (**Manage Integrations**) — each asks for your password, and the owners are told |
| See the connection, sync log and mismatches | Owner, Admins and Accountants |
| Retry a document | The above, with **Manage Billing** or **Manage Integrations** |

---

## Setting Up

<Steps>
<Step title="Connect" icon="plug">
Click **Connect QuickBooks** or **Connect Xero** and approve access. If Xero gives access to several organisations, choose the one this workspace sends to. A company or organisation can be connected to one workspace only
</Step>
<Step title="Map your accounts" icon="git-branch">
Choose where each document lands (see below) and click **Save mapping**. You need at least a default income account and one deposit account before the sync can start
</Step>
<Step title="Start syncing" icon="play">
Choose a **Start date** and click **Start syncing**. Documents dated on or after it are sent, the first within 15 minutes. **Stop syncing** pauses it without disconnecting
</Step>
</Steps>

---

## Mapping

### QuickBooks Online

| Setting | Description |
|---------|-------------|
| **Income** | A default income account, optionally by service category or by service. Items are created for you, one per income account |
| **Customer deposits (liability)** | Deposit invoices from proposals book here instead of income |
| **Customer advances (liability)** | Advance invoices post here and final invoices deduct from it |
| **Tax codes / Tax groups** | The QuickBooks tax code for each rate (or each category and rate with tax rates per line). US companies send lines as taxable or non-taxable with your tax amount |
| **Deposit accounts** | Where Stripe payments, bank transfers and other payments (cash, bKash, Wise, PayPal…) are deposited |
| **Refunds account** | Where refunds are paid from (empty: the payment's deposit account) |
| **Stripe fees** | Optionally book Stripe fees as an expense to a fee account |

### Xero

| Setting | Description |
|---------|-------------|
| **Sales** | The default sales account, and the advances account (a liability) that final invoices deduct from |
| **Tax rates** | The Xero tax rate for each tax group and rate. Zero-rated and exempt sales need one too, so they reach your VAT return |
| **Payment accounts** | Where each kind of payment is received, and where refunds are paid from |
| **Stripe fees** | Optionally book Stripe fees as spend money |
| **Tracking and branding** | Optionally tag each invoice with its project as a tracking category, and pick a Xero branding theme |

### Late Fees and Early-Payment Discounts

For both apps, optionally choose a **Late fee income** account (late fees are booked outside the scope of VAT) and an **Early-payment discount** account (otherwise the discounted lines' income accounts are used).

Pay all payments are sent one per invoice with the Stripe payment as reference, so bank-feed matching can group them. Stripe refunds are sent once they complete.

---

## Sync Log & Mismatches

The connection card shows how many documents are synced, waiting, mismatched or skipped, and when the last sync ran.

| Status | Meaning |
|--------|---------|
| **Pending** | Waiting to be sent, or to be tried again |
| **Synced** | In your accounting app |
| **Failed** | It couldn't be sent. The details say why |
| **Mismatch** | The totals differ between EidonCore and your accounting app |
| **Skipped** | Not sent, with the reason |

The **Sync log** lists every document (invoice, credit note, payment, Stripe fee, refund, customer, item) with its tries and details. Click **Retry** on a failed, skipped or mismatched document to queue it again. The **Mismatches** tab compares the two totals side by side: check your accounting app, then **Send ours again** if EidonCore is right. An invoice's **Related** tab also shows its sync status, with **Retry**.

<Callout kind="info">
If your accounting app stops accepting the connection, the card shows **Reconnect needed** and documents wait until an owner or Admin reconnects. **Disconnect** stops sending new documents; what is already in your accounting app stays there, and the sync log is kept.
</Callout>

---

## Related

<Columns cols="2">
<Card title="Payments & Credits" icon="credit-card" href="./payments">
Payments, credit notes and refunds that flow into your books.
</Card>
<Card title="Tax & Compliance" icon="shield" href="./tax-compliance">
Tax rates and document types your mapping uses.
</Card>
</Columns>
