---
title: "Contracts & Services"
description: "Track agreement dates and renewals, manage a client's contracts and purchases, send client reports, bill tracked time, and post client announcements."
---

## Agreement Dates and Renewals

Each organization's facts panel has an **Agreement dates** group:

| Field | Description |
|-------|-------------|
| **Start** / **End** | The agreement period |
| **Renewal** | Automatic or Manual |
| **Notice** | Days of notice needed before the end date |
| **SLA tier** | Basic, Standard, Premium or Enterprise |

When the end date falls within the notice period, the organization shows it under **Needs attention**, and agency owners and the account manager are notified before the notice deadline. The Organizations list shows upcoming dates in the **Next renewal** and **Agreement end** columns and the **Renewing** preset.

---

## Contracts

Open **Delivery › Contracts** on an organization to see the services it has with you. Switch between **Current**, **Ended** and **All**. Use **Assign offering** to give the client a service: choose the offering, decide whether to create a project for it, and add internal notes if you like.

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

### Moving a client to another plan

To change a client's plan, billing period or renewal, open the offering and go to its **Customers** tab. There you approve changes the client asked for, or schedule one yourself. Changes start at the next renewal. See [Plan Changes](../services/families#plan-changes).

> **See also:** [Services](../services/overview) for your service catalog · [Invoicing](../invoicing/overview) for billing clients

---

## Products & Services

**Commercial › Products & services** lists what the client has bought or been given, with its status, renewal date and price. Click a purchase to hand things over:

- **Files for this client**: click **Upload file** to add a file only this client can download
- **Licence keys**: paste one key per line and click **Add keys**. Keys are stored encrypted, and the client sees them on their service page. **Revoke** hides a key again

The client can open the files and keys while the purchase gives them access. You need permission to view offerings, and permission to edit them to add files or keys.

---

## Client Reports

**Delivery › Reports** makes a progress report for one client.

<Steps>
<Step title="Choose the period" icon="calendar">
Pick **Monthly**, **Quarterly** or **Yearly**, then the month, quarter or year.
</Step>
<Step title="Generate" icon="file-plus">
Click **Generate Report**. It's saved as a draft only your team can see.
</Step>
<Step title="Check it" icon="eye">
Turn on **Client preview** to read it as your client will. Not right? Delete the draft and make a new one.
</Step>
<Step title="Send" icon="send">
Click **Send to Client**. They get an email and find the report in their portal, and you see when they've viewed it.
</Step>
</Steps>

Client reports are part of the **Pro** and **Enterprise** plans. Every report also appears in [Reports](../reports).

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

The same tab holds the client's billing settings: reminders, credit, tax ID and tax defaults, billing address, and document defaults such as language, paper size and the design of this client's invoices and proposals.

<Callout kind="info">
Each project's **Budget** tab also tracks time and creates invoices for that project. Use the organization view for billing across projects.
</Callout>

> **See also:** [Tasks](../tasks/collaboration#time-tracking) · [Tickets](../tickets/features#time-tracking-billing) · [Projects](../projects#time-budget) · [Reports](../reports)

---

## Organization Settings

The organization's **Settings** tab controls what this client sees in the portal.

| Setting | What It Does |
|---------|-------------|
| **Welcome message** | A note from you on the client's portal Home |
| **Announcements** | Title, message with formatting and links, an optional **Show until** date, and **Pin to the top**. You can see how many people dismissed each one |
| **Portal seats** | How many portal seats the organization uses. The number itself can't be changed here |
| **Client requests by email** | Lets the client open requests by email |
| **Email domains** | Emails from these domains are linked to this organization |
| **Organization URL** | The address of the record |

Organization announcements show beside your workspace-wide announcements in the client's portal, pinned ones first. The **Danger zone** archives or deletes the organization.

> **See also:** [Branding](../settings/branding) for workspace-wide portal announcements · [Client Portal](../client-portal/overview) for the portal experience
