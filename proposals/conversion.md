---
title: "Conversion & Billing"
description: "Turn accepted proposals into a project and invoices. Choose what happens on acceptance, what is due at signing, and how the rest is paid."
---

Once a proposal is accepted, it becomes real work: a project, invoices, and any services the client signed up for. This page covers what happens on acceptance, the payment plan, converting by hand, and catalog lines.

<Callout kind="info">
An accepted proposal **always creates a project**, whichever setting you choose. The only exception is a proposal where every accepted line is a digital product: no project is created, and an invoice is created only if something is due at signing or the proposal is set to create one.
</Callout>

---

## On Acceptance

Choose what happens when the client signs. Select the **Pricing** block in the editor and look for **On acceptance** in the panel on the right:

| Setting | Behavior |
|---------|----------|
| **Nothing yet: I convert it later** | A project is created. You create the invoices yourself |
| **Create a project** | A project is created |
| **Create an invoice** | A project and its invoices are created |
| **Create a project and an invoice** | A project and its invoices are created |

If something is **due at signing**, the invoices are created too, whatever the setting.

After signing, the client sees what happens next and can pay the amount due: **Pay now** by card if you've connected Stripe, or by bank transfer. They then get a welcome and a short tour of their new project.

---

## Due at Signing and the Payment Plan

Set these in the same panel, under **Payment plan**:

- **Due at signing**: nothing, a percentage, or an amount
- **Add a step**: the rest, in up to 10 steps. Each step is due some days after signing, on a date, at a milestone, or on delivery

The steps must add up to the total, or the proposal can't be sent. The client sees the plan before they sign.

### What gets invoiced

<Steps>
<Step title="Client signs" icon="pen-tool">
The project and one draft invoice per step are created, with the exact amounts the client agreed to.
</Step>
<Step title="The amount due at signing" icon="credit-card">
The client pays it right away by card, or chooses a bank transfer. Its invoice is issued when they do.
</Step>
<Step title="Later steps" icon="calendar">
Steps with a date have their due date filled in. Steps at a milestone or on delivery wait as drafts until you issue them.
</Step>
</Steps>

No steps? The rest goes on one balance invoice with the client's usual payment terms. And if the proposal creates an invoice but nothing is due at signing, the whole total is due then.

### Repeating lines

Lines that repeat monthly, quarterly or yearly are set up as a **paused** recurring invoice. Check it and start it when the work begins. Repeating lines from your catalog become [services](#catalog-linked-line-items) instead.

---

## After the Client Signs

The proposal's page shows a checklist of what's done and what's left: signed, paid, joined the portal, project created, invoices issued, services started. The **Next step** card gives you the next action, such as **Issue invoice** or **Send payment reminder**. A client who hasn't paid the amount due at signing gets a reminder a day later.

Under **Linked** you find the project, each invoice, and the quote request or ticket it came from.

---

## Manual Conversion

On an accepted proposal, click **Convert to project** and choose what to create:

| Option | What It Creates |
|--------|----------------|
| **Project + Invoice** | The project and an invoice |
| **Project Only** | The project |
| **Invoice Only** | An invoice with the proposal's lines |
| **Milestone Invoices** | Invoices from the milestones (needs at least 2 that add up to 100%) |

You can pick a **Project Template (optional)** for the new project. Each record is created once: an option whose project or invoice already exists shows **Already converted**.

Invoices are created as **drafts** and get their number when you issue them.

### Separate Invoices or One Invoice

When you convert by hand and something is due at signing, choose how to bill under **Invoices**:

| Choice | With an amount due at signing | With milestones |
|--------|----------------|-----------------|
| **Separate invoices** | A deposit invoice and a balance invoice | One invoice per milestone |
| **One invoice with a payment schedule** | One invoice; the deposit and balance are its instalments | One invoice; each milestone is an instalment |

With VAT, invoices stay separate: the deposit is an advance invoice and the balance a final invoice.

---

## Catalog-Linked Line Items

Lines added from your [catalog](/services/overview) set up the client's services when the proposal converts:

- Each line becomes an active service **at the price accepted in the proposal**, in the proposal's currency
- When the proposal creates its invoices on acceptance, services start once the payment is confirmed. When you convert by hand, they start straight away
- A payment you record by hand on those invoices doesn't start the services
- For a [package choice](/proposals/overview#adding-line-items), only the tier the client picked is invoiced and set up

This lets one proposal combine one-time project fees with ongoing services.

### Reusable Public Packages

Each acceptance of a reusable package creates the new client's own copy and project, as long as your plan has room for another active project. If a line points to an offering you've archived, clients see "This proposal is being updated" and can't accept until you fix the line.

> **See also:** [Proposal Basics](/proposals/overview) for building proposals · [Delivery & Tracking](/proposals/delivery) for sending and client actions · [Projects](/projects) for project management · [Invoicing](/invoicing/overview) for invoice details · [Offerings](/services/overview) for catalog-linked proposals
