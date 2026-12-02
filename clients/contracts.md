---
title: "Contracts & Services"
description: "Track agreement dates and renewals, manage a client's contracts and purchases, bill tracked time, and post client announcements."
---

## Agreement Dates and Renewals

Each organization's facts panel has an **Agreement** group:

| Field | Description |
|-------|-------------|
| **Start** / **End** | The agreement period |
| **Renewal** | Automatic or Manual |
| **Notice** | Days of notice needed before the end date |
| **SLA tier** | Basic, Standard, Premium or Enterprise |

When the end date falls within the notice period, the organization shows it under **Needs attention**, and agency owners and the account manager are notified before the notice deadline. The Organizations list shows upcoming dates in the **Next renewal** and **Agreement end** columns and the **Renewing** preset.

---

## Contracts

Open **Delivery › Contracts** on an organization to see the services it has with you. Switch between **Current**, **Ended** and **All**, and use **Assign offering** to give the client a service.

Click a contract to open its panel:

- Hours, credits or tasks left, and the overtime rate
- Time used this period, and earlier periods
- **Top-up requests** from the client, to **Approve** or **Decline**

From **Manage** you can:

| Action | What It Does |
|--------|-------------|
| **Add hours** / **credits** / **tasks** | Add to the balance |
| **Pause** | Stops timers on the contract and tells the client |
| **Resume** | Restarts a paused contract |
| **Cancel contract…** | Ends the contract |

Agency owners and people who can edit offerings manage contracts.

> **See also:** [Services](../services/overview) for your service catalog · [Invoicing](../invoicing/overview) for billing clients

---

## Products & Services

**Commercial › Products & services** lists what the client has bought, with each purchase's status and the files and licence keys handed over. You need permission to view services; changing a purchase needs permission to edit offerings.

---

## Time & Billing

**Commercial › Time & billing** brings together every time entry across the client's projects and tickets. It's shown to people with financial access.

### Figures

| Figure | What It Shows |
|--------|--------------|
| **Total hours** | All tracked time |
| **Billable hours** | Time marked billable |
| **Unbilled** | Billable time not yet invoiced |
| **Billed** | Time already on an invoice |

### Entries

Filter by status (**All**, **Unbilled**, **Billed**) and by project or ticket. Each entry shows its **Source**, **Who**, **Duration**, **Description**, **Billable** and **Status**, and the date. Entries already on an invoice can't be billed again.

### Bill Time

Click **Bill time** to create a draft invoice from unbilled time:

<Steps>
<Step title="Pick the period" icon="calendar">
Choose Last Month, This Month, or a custom range.
</Step>
<Step title="Choose grouping" icon="layers">
Decide how entries become invoice lines.
</Step>
<Step title="Tidy short entries" icon="scissors">
Optionally combine entries shorter than a number of minutes into one Miscellaneous line.
</Step>
<Step title="Set the hourly rate" icon="dollar-sign">
Enter the rate to apply. It's required.
</Step>
<Step title="Generate" icon="file-plus">
Check the live estimate and click **Generate Draft Invoice**.
</Step>
</Steps>

#### Grouping Modes

| Mode | How It Groups |
|------|--------------|
| **Per Project** | One line per project |
| **Per Task & Ticket** | One line per task or ticket |
| **Per Entry** | One line per time entry |
| **Per Member** | One line per person who tracked time |
| **Single Line** | Everything on one line |

### Client Billing Settings

The same tab holds the client's billing settings: reminders, autopay, credit, tax ID and tax defaults, late fees, document defaults and billing address.

<Callout kind="info">
Each project's **Budget** tab also tracks time and creates invoices for that project. Use the organization view for billing across projects.
</Callout>

> **See also:** [Tasks](../tasks/collaboration#time-tracking) · [Tickets](../tickets/features#time-tracking--billing) · [Projects](../projects#time-tracking) · [Reports](../reports)

---

## Organization Settings

The organization's **Settings** tab controls what this client sees in the portal.

| Setting | What It Does |
|---------|-------------|
| **Welcome message** | A note from you on the client's portal Home |
| **Announcements** | Title, message, an optional **Show until** date, and **Pin to top**. You can see how many people dismissed each one |
| **Portal seats** | How many portal seats the organization uses |
| **Client requests by email** | Lets the client open requests by email |
| **Email domains** | Emails from these domains are linked to this organization |
| **Organization URL** | The address of the record |

Organization announcements show beside your workspace-wide announcements in the client's portal, pinned ones first. The **Danger zone** archives or deletes the organization.

> **See also:** [Branding](../settings/branding) for workspace-wide portal announcements · [Client Portal](../client-portal/overview) for the portal experience
