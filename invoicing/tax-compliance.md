---
title: "Tax & Compliance"
description: "Number series, tax rates per line, pro forma and advance invoices, Revise, country packs and the invoice archive."
---

EidonCore helps keep your invoices in line with tax rules: numbers without gaps, tax per line with exemption reasons, documents that never change once issued, and country packs for local requirements. These settings live under **Settings › Invoices** (tabs **Numbering**, **Taxes** and **Compliance**). Numbering and tax rates can be changed by the Owner, Admins and Accountants; the country pack and how sent invoices change need permission to manage agency settings.

<Callout kind="alert">
Tax rules differ by country and change over time. Check your rates, wording and settings with your accountant or local law.
</Callout>

---

## Number Series

Invoices get their number **when they are sent**, so a series never has gaps. Until then a draft shows "Draft", and deleting a draft uses up no number.

Under **Settings › Invoices › Numbering** each document type has its own series: **Invoices**, **Credit notes**, **Pro forma invoices**, **Advance invoices** and **Late-fee invoices**.

| Setting | Description |
|---------|-------------|
| **Pattern** | How the number looks, using tokens: year (`YYYY` or `YY`), month (`MM`), fiscal year (`FY`, e.g. 2026-27) and the running number (`SEQ`) |
| **Digits** | Zero-padding of the running number |
| **Start again at 1** | Never, every year, or every fiscal year (the pattern must include the year or fiscal year) |
| **Next number** | The number the next document gets. Type a higher one to continue from another tool. It can't be at or below a number already used |
| **Fiscal year starts in** | The month used by the fiscal-year token and fiscal-year resets |

Invoices already numbered keep their numbers when you change a series. **Show numbers handed out** lists every number a series has given, with the document that has it, and tells you whether any are missing.

---

## Tax Rates

### One Rate per Invoice

By default an invoice has one tax rate. Set the default rate and its label (for example VAT, GST or Sales tax) under **Settings › Invoices › Taxes**.

### Tax Rates per Line

Turn on **Tax rates per line** to give each line its own rate — for example 20% and 5% on one invoice — with one tax row per rate on the invoice. Only new invoices use it; existing invoices keep their single rate. Tax rates per line need the current invoice screens, not the classic ones.

Add named **tax rates** first and choose a default:

| Category | Meaning |
|----------|---------|
| **Standard** | Tax at a percentage (VAT, GST, sales tax). Can be split into parts, such as CGST + SGST |
| **Zero-rated** | Taxable, at 0% |
| **Exempt** | No tax by law — the invoice prints the reason |
| **Reverse charge** | The customer accounts for the tax — the invoice says so |
| **Intra-EU** | A supply to a business in another EU country |
| **Export** | A supply to a customer outside the country |
| **Outside scope** | Not within the scope of the tax |

Exempt and reverse-charge rates need an **exemption reason**, printed under the tax row. Each line keeps its own copy of the rate, so editing or archiving a rate never changes an issued invoice. A rate already used on invoices can't change its category or percentage — archive it and add a new one.

In the editor you can also set:

- **Prices include tax** (tax-inclusive prices)
- A **service period** and an **HSN / SAC** code on each line
- **Place of supply** (India)

### Client Tax Settings

On the client record under **Commercial › Time & billing**, set the client's **tax treatment** (Domestic, Reverse charge, Export, Exempt, Outside scope), their **default tax rate** and their tax ID.

### Your Tax Details

Under **On documents** in the **Taxes** tab, enter your VAT, GST, BIN or EIN number, choose whether to show it on documents, and add your registration number.

EidonCore checks that a VAT number has the right format for its country and flags one that can't be valid. It doesn't look numbers up with the EU's VIES service or HMRC yet, so a number in the right format shows as **Not checked**. You see the result as **VAT number check** in the invoice editor and on the client record under **Commercial › Time & billing**, with **Re-check** and **Check history**. For your own number, look in **Settings › Agency profile**.

---

## Document Types

Choose the **Document type** in the editor. It can't change once the document is issued.

| Type | What It Is |
|------|-----------|
| **Invoice** | A standard tax invoice |
| **Pro forma** | Not a tax invoice. Numbered in its own series and never counted as owed; each payment on it issues an advance invoice. Use **Convert to invoice…** to create the invoice for the full amount — sending it closes the pro forma |
| **Advance invoice** | Issued for money received before the final invoice, with its tax |
| **Final invoice** | Created with **Create final invoice…** from a pro forma or a proposal deposit. When sent, the advance invoices are deducted per tax rate and only the balance is due |

The invoice page's **Document chain** shows the linked pro forma, advance and final documents.

---

## Revising a Sent Invoice

Once sent, an invoice's content doesn't change in place. Click **Revise…** to correct it:

<Steps>
<Step title="Start a revision" icon="edit">
Add an internal reason if you like and click **Start revision**. You edit a copy of the invoice as a draft. Nothing changes for your client until you send it
</Step>
<Step title="Send it" icon="send">
Sending cancels the original with a credit note and emails both documents in one message
</Step>
<Step title="Old link follows" icon="link">
Your client's old pay link opens the new invoice
</Step>
</Steps>

**Compare versions** shows what changed between versions: lines, details, totals and tax. Choose which version to **Compare with**, view the two **Unified** or **Side by side**, and **Print** the comparison.

Changed your mind before sending? The original invoice stays valid. Someone who can delete drafts can delete the revision like any other draft. A pro forma can't be revised; convert it or send a new one.

Revise is for invoices where no money has moved yet. Once a payment is recorded or processing, or the invoice already has a credit note, use **Adjust…** to issue a credit note instead — see [Payments & Credits](./payments#credit-notes-client-credit).

### Editing Sent Invoices

Under **Settings › Invoices › Compliance**, **Editing sent invoices** chooses how sent invoices change:

- **Revise** (recommended) — a credit note and a corrected invoice with a new number
- **Edit in place** — the sent invoice keeps its number and the client is told it was updated. Not allowed when your workspace is VAT-registered or a country pack is active

---

## Country Packs

A **country pack** sets your country's invoice titles, required fields and legal wording. Packs exist for the **United States**, the **United Kingdom**, **Bangladesh** and **India**. Under **Settings › Invoices › Compliance**, choose **Auto** (the pack for your business country) or **Off**, and say whether you are registered for VAT or GST (and, in India, your state). To change your business country, click **Change in Billing details**.

<Callout kind="info">
All four packs are still **Pending accountant review**, so none of them changes your invoices yet. You can already set up tax rates, exemption reasons, numbering and Revise yourself, as described above.
</Callout>

| Status | Meaning |
|--------|---------|
| **Active** | Invoices carry the pack's titles and wording, Review & send checks the fields it requires, and a sent invoice changes only through Revise |
| **Pending accountant review** | Every rule in a pack is drafted and applies only once a qualified accountant's review is recorded. Until then, your invoices stay as they are |
| **Off** | Invoices keep their usual titles, fields and checks |

When a pack is active, **Set up** walks you through the pack's suggestions: tax rates per line, its tax rates, a numbering pattern, the fiscal year and Revise.

### VAT in Your Local Currency

Turn on **Show VAT in my local currency** so invoices in another currency also show their VAT in your local currency, at the rate on the tax point. Some country packs require this. Published ECB and HMRC rates aren't switched on yet, so you enter the exchange rate on each invoice; the settings say so beside the rate source.

---

## Retention & the Invoice Archive

Issued invoices, credit notes, the PDFs as sent, delivery records and invoice history are kept for 10 years while your workspace exists, and can't be deleted.

Under **Settings › Invoices › Compliance**, the owner and anyone with **Manage Billing** can **Export archive** to download every issued invoice, credit note, payment and stored PDF, with each PDF checked against the checksum recorded when it was stored. Exporting and downloading ask for your password, and the owners are notified. The archive is prepared in the background and only the person who asked for it can download it, until the date shown beside it. Download an archive before you close your workspace or cancel your plan — the law in your country may require you to keep invoices for years.

---

## Related

<Columns cols="2">
<Card title="Invoice Basics" icon="file-text" href="./overview">
Create, send and manage invoices.
</Card>
<Card title="Accounting Sync" icon="book-open" href="./accounting">
Send invoices and payments to your accounting app.
</Card>
</Columns>
