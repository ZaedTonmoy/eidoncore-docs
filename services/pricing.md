---
title: "Pricing & Quotas"
description: "Five pricing models, what each price covers, hours and credits tracking, top-ups, renewals and cancellations."
---

Set an offering's price and allowance in the Studio's **Pricing** section. Each model is explained in one plain sentence under the fields (for example "Renews every month with 3 hours included; time beyond them is billed at the overtime rate."), so you can check what a client will get.

---

## Pricing Models

| Model | How It Works | Example |
|-------|-------------|---------|
| **One-time price** | Paid once | Website redesign: $5,000 |
| **Recurring** | Renews every month, quarter or year | SEO retainer: $2,000/month |
| **Hourly, billed as used** | The client is billed for the hours you log, in steps you choose (for example 15 minutes) | Consulting: $150/hour |
| **Prepaid hour block** | The client pays up front for a number of hours; logged time uses them up | Support pack: 10 hours |
| **Credit pack** | Tasks use credits; clients can buy more packs | Design credits: 100 credits |

Each offering has its own **currency**, starting from your workspace's default currency. Digital products are one-time or recurring (for example a yearly licence) and carry no allowance.

### What the Price Covers

For one-time prices and recurring plans, choose what the price includes:

| Allowance | Behavior |
|-----------|----------|
| **No limit** | Work isn't capped |
| **A number of tasks** | New tasks stop at the limit |
| **Included hours** (recurring) | Time beyond them is billed at the **overtime rate**. An optional **internal rate** is used for profitability only, never charged |
| **Credits** (recurring) | Each task uses a set number of credits |
| **Hours billed on top** (recurring) | Logged hours are billed at your rate, in your billing steps |

### Rollover and Expiry

| Setting | Options |
|---------|---------|
| **Unused hours / Unused credits** | Expire at the end of the period · Carry over, up to a limit (a number of periods) · Carry over without a limit · Workspace default |
| **Hours expire after / Credits expire after** | For prepaid hour blocks and credit packs: a number of days. Leave empty and they never expire |

### Priced on Request

Turn off **Checkout › Show the price** and the offering becomes **priced on request**: the store shows "Priced for your project" and **Request a quote** instead of a cart button. See [Quote requests](/services/sales#quote-requests).

<Callout kind="info">
**Changing a price never changes existing contracts.** Every purchase or assignment keeps the price, currency, allowance, rates and rollover rules it was sold with. New terms apply only to new purchases, and the Studio tells you how many contracts keep their current terms before you save.
</Callout>

---

## Hours & Credits Tracking

### Hours

For offerings with included hours or a prepaid block:

- Billable time logged on the project, its tasks, related tickets, or by AI is taken from the remaining hours, then from top-ups
- Once the balance is used up, further time is recorded as **overtime** and billed at the overtime rate
- The hourly and overtime rates are saved on each time entry when it's logged, so later rate changes don't affect past entries
- Deleting an unbilled time entry gives the hours back
- Once a time entry is **billed** (on an invoice), it can't be edited or deleted; **written-off** entries are left out of invoice totals

### Credits and Tasks

- Each new task uses the offering's **credits per task** (credit allowances) or one task (task allowances)
- Credits are tracked in a ledger: **Add** (initial or top-up), **Spend** (work) and **Adjust** (manual correction)
- Deleting a task shortly after creating it can refund its quota if no time was logged on it; completing a task never refunds

### When the Allowance Runs Out

<Callout kind="alert">
When a task or credit allowance is used up, new tasks on that contract are refused until the client tops up or the next period starts. Hour-based allowances never block tasks: extra time becomes overtime. A paused or cancelled contract takes no new tasks.
</Callout>

The project and the client's service page show usage for the current period with a progress bar, with top-ups shown separately.

---

## Top-Ups

Clients can add hours, credits or tasks to a contract. Top-ups go into a separate balance that is never reset by renewals, so it carries over.

<Tabs>
<Tab title="Client-Side" icon="user">

<Steps>
<Step title="Client requests" icon="plus-circle">
On their service page (portal **Offerings** page), the client clicks **Add hours**, **Add credits** or **Add tasks** and enters an amount
</Step>
<Step title="Agency reviews" icon="eye">
The request shows as waiting. Approve it with a price, approve it free of charge, or decline it, from the contract panel on the project or in **Billing › Subscriptions**
</Step>
<Step title="Client pays" icon="credit-card">
For a priced top-up, the client sees **Pay** (people with billing access) and pays online
</Step>
<Step title="Balance updated" icon="check-circle">
The balance is added once Stripe confirms the payment, or at once for a free top-up
</Step>
</Steps>
</Tab>
<Tab title="Agency-Side" icon="building">

Add hours, credits or tasks to a contract yourself as a free grant: in the contract panel's **Manage** section, click **Add hours** (or **Add credits** / **Add tasks**), enter the amount and click **Add**. It's credited immediately. Top-ups aren't available for **Hours billed on top** contracts.
</Tab>
</Tabs>

Both sides see the full top-up history: amount, status (waiting, approved, paid, declined) and date.

<Callout kind="info">
A contract's price, rates and payments show only to team members with financial access. Others, such as Project Managers, see the usage without the amounts.
</Callout>

---

## Contract Statuses

| Status | Meaning |
|--------|---------|
| **Pending** | Just purchased, waiting for setup or delivery |
| **Active** | In use |
| **Paused** | Temporarily on hold (no renewals; running timers stop) |
| **Past Due** | A renewal payment failed |
| **Cancelled** | Ended by the client or the agency |
| **Completed** | A one-time service that has been delivered |

---

## Complete & Invoice (One-Time Projects)

For one-time service projects, **Complete & Invoice** in the project header:

1. Stops all running timers on the project
2. Gathers the unbilled time into a **draft invoice**
3. Marks the project as **Completed**

---

## Renewals

Recurring contracts renew automatically at the end of each period:

- The saved payment method is charged for the next period, at the contract's agreed price
- The allowance resets, with unused hours or credits rolled over by the offering's rules
- Unbilled usage-based and overtime time is gathered into a draft invoice
- If the payment fails, the contract becomes **Past Due** and both sides are told

Clients on a [family](/services/families#plan-changes) plan can stop renewing at the end of the period from their service page and, if you allow it, change tier, switch billing period or pause. Changes take effect at the next renewal.

---

## Cancelling a Subscription

When a subscription is cancelled (by the client or the agency):
<Steps>
<Step title="Timers stopped" icon="clock">
Any **running timers** on it are stopped
</Step>
<Step title="Closing invoice" icon="file-text">
Unbilled usage-based and overtime time is gathered into a closing draft invoice (when anything is owed)
</Step>
<Step title="Status updated" icon="x-circle">
The contract becomes **Cancelled**, with the reason recorded
</Step>
<Step title="Notifications sent" icon="bell">
The agency is notified
</Step>
</Steps>

Clients cancel from their service page (**Cancel service**), which first shows what cancelling means for them. Only people in the client's organization with billing access (by default the Organization Owner and Admin) can cancel or change plans.

> **See also:** [Tasks](../tasks/collaboration#time-tracking) for task-level time tracking · [Projects](../projects#time-budget) for project-level time tracking · [Tickets](../tickets/features#time-tracking-billing) for ticket-level time tracking · [Clients](../clients/contracts#time-billing) for organization-level time billing · [Invoicing](../invoicing/overview) for invoices · [Reports](../reports) for time reports
