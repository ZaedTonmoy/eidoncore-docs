---
title: "Conversion & Billing"
description: "Turn accepted proposals into a project and invoices. Configure what happens on acceptance, deposits, payment schedules, and catalog-linked billing."
---

Once a proposal is accepted, it becomes real work — a project, invoices, and any services the client signed up for. This page covers what happens on acceptance, manual conversion, deposits, payment schedules, and catalog-linked billing.

<Callout kind="info">
An accepted proposal **always creates a project**, whichever setting you choose. The only exception is a proposal where every accepted line is a digital product: no project is created, and an invoice is created only if there's a deposit or the proposal is set to create one.
</Callout>

---

## On Acceptance

Choose what happens when the client accepts in the **Settings** tab, under **On Acceptance**:

| Setting | Behavior |
|---------|----------|
| **Manual — Convert later** | A project is created; you create invoices yourself |
| **Auto-create Project** | A project is created |
| **Auto-create Invoice → Redirect to Payment** | A project and an invoice are created, and the client is sent to pay |
| **Auto-create Project + Invoice → Redirect to Payment** | A project and an invoice are created, and the client is sent to pay |

A deposit also creates the invoices on acceptance, whatever the setting.

<Callout kind="info">
The client is sent to the secure Stripe payment page only if you've connected Stripe. Otherwise they're told you'll send the invoice. If the client leaves the payment page without paying, the invoice stays as a draft you can send yourself.
</Callout>

After accepting, the client sees a project kickoff welcome and a short tour of their workspace.

---

## Manual Conversion

After a proposal is accepted, click **Convert** and choose what to create:

| Option | What It Creates |
|--------|----------------|
| **Project + Invoice** | The project and an invoice |
| **Project Only** | The project |
| **Invoice Only** | An invoice with the proposal's line items |
| **Milestone Invoices** | Invoices from the payment schedule (needs at least 2 milestones that add up to 100%) |

You can pick a **Project Template (optional)** for the new project (needs a plan with project templates). Each record is created once: an option whose project or invoice already exists shows **Already converted**.

Invoices are created as **drafts** and get their number when you issue them.

---

## Deposits

Set a deposit in the **Settings** tab under **Deposit**:

- **Percentage** — for example 50% up front
- **Fixed amount** — for example $1,000 up front

### Separate Invoices or One Invoice

When a deposit or milestones apply, choose how to bill under **Invoices**:

| Choice | With a deposit | With milestones |
|--------|----------------|-----------------|
| **Separate invoices** | A deposit invoice and a balance invoice | One invoice per milestone |
| **One invoice with a payment schedule** | One invoice; the deposit and balance are its instalments | One invoice; each milestone is an instalment |

With separate invoices, **Deposit — [title]** is due immediately and **Balance — [title]** is due in 30 days. With VAT, the deposit is an advance invoice and the balance a final invoice.

### Deposit Flow

<Steps>
<Step title="Set a deposit" icon="sliders">
In the proposal's Settings tab, choose a percentage or fixed amount.
</Step>
<Step title="Client accepts" icon="pen-tool">
The client accepts and signs the proposal.
</Step>
<Step title="Invoices created" icon="file-text">
The deposit and balance invoices (or instalments) are created.
</Step>
<Step title="Payment & kickoff" icon="credit-card">
If the proposal redirects to payment, the client pays the deposit right away, then lands in their project.
</Step>
</Steps>

---

## Payment Schedules (Milestones)

For larger projects, add a **Payment Schedule** in the Settings tab:

| Field | Description |
|-------|-------------|
| **Name** | The phase or deliverable |
| **Percent** | Share of the total; all milestones must add up to 100% |
| **Description** | Optional detail |

On conversion, the first milestone is due right away and each following one 30 days after the previous.

---

## Catalog-Linked Line Items

Lines added from your [catalog](/services/overview) set up the client's services when the proposal converts:

- Each line becomes an active service **at the price accepted in the proposal**, in the proposal's currency
- With **Redirect to Payment**, services start only after the payment is confirmed. With manual conversion, they start straight away
- A payment you record by hand on an auto-created invoice doesn't start the services
- For a [package choice](/proposals/overview#adding-line-items), only the tier the client picked is invoiced and set up

This lets one proposal combine one-time project fees with ongoing services.

### Reusable Public Packages

Each acceptance of a reusable package creates the new client's own copy and project, as long as your plan has room for another active project. If a line points to an offering you've archived, clients see "This proposal is being updated" and can't accept until you fix the line.

---

## Linked Records

After conversion, the proposal links to everything it created:

- **Linked Project** — open the project from the proposal
- **Linked Invoice(s)** — track payment of each invoice
- **Linked Services** — the subscriptions created from catalog lines

> **See also:** [Proposal Basics](/proposals/overview) for building proposals · [Delivery & Tracking](/proposals/delivery) for sending and client actions · [Projects](/projects) for project management · [Invoicing](/invoicing/overview) for invoice details · [Offerings](/services/overview) for catalog-linked proposals
