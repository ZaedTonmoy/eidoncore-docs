---
title: "Client Management"
description: "Work with client organizations: the Organizations list, the organization record, people and portal access."
---

**Organizations** is your built-in CRM. Every client company lives here, from first lead to long-term account, with its people, work, money, files and history in one record.

---

## The Organizations List

Open **Organizations** in the sidebar. The page lists every client company with its stage, health and next renewal.

### Overview

The top of the page sums up your book of business. Click a figure to filter the list to it.

| Figure | What It Shows |
|--------|--------------|
| **Leads** | Organizations in the early stages, with how many are contacted and how many have a proposal sent |
| **Pipeline forecast** | Open deal value weighted by each deal's probability (Advanced CRM) |
| **Healthy** | Share of scored organizations that are Healthy |
| **MRR** | Monthly recurring revenue from contracts |
| **Health warnings** | How many organizations are on Watch or Churn risk |
| **Contracts past due** | Contracts whose payment failed on renewal |
| **Renewing in 60 days** | Contracts and agreement end dates coming up |
| **Active of decided** | Active organizations out of all that reached a decision (active, churned or lost) |

Below the figures, a **Portfolio brief** sums up what needs attention across all clients. It is rule-based. You can click **Reword with AI** or ask a ready-made question such as *Who should I call this week?*, *Which renewals are at risk?* or *Summarize the pipeline*.

### Presets

Quick tabs above the list: **All**, **Active**, **Leads**, **Health warnings**, **Renewing**, **Pinned** and **Archived**. Archived organizations appear only under Archived and are left out of every other tab and total.

### Layouts

| Layout | Description | Shortcut |
|--------|-------------|:--------:|
| **Table** | Rows with the columns you choose, selection boxes and sorting | `1` |
| **Board** | One lane per stage. Drag a card to another lane, or use **Move to…** on the card (Advanced CRM) | `2` |
| **Cards** | A card per organization with logo, health and key figures | `3` |

When you move an organization on the board, you confirm the move and can add an optional reason, which is kept in the audit log.

### Filters and Sorting

- **Search**: press `/` to jump to it
- **Filters**: Manager, Industry, Country, Tag, and **No contact in 30+ days**
- **Sort by**: any sortable column

Filters, sort, page and layout are kept in the page address. The browser's Back button returns you to the same view, and **Copy link to this view** shares it with a teammate.

### Columns

Click **Columns** to choose what the table shows and in which order, or **Reset to default**. **Organization** is always shown.

| Column | What It Shows |
|--------|--------------|
| **Status** | Stage in the lifecycle |
| **Health** | Healthy, Watch, Churn risk or Not scored |
| **Manager** | The account manager |
| **Active projects** | Projects in progress |
| **Open requests** | Open tickets and requests, and how many wait on the client |
| **Last contact** | Most recent call, meeting, email, ticket reply, client chat or portal sign-in |
| **Next renewal** / **Agreement end** | Upcoming contract dates |
| **MRR**, **Revenue**, **Unpaid** | Financial figures, shown only to people with financial access |
| **Portal users**, **Industry**, **Country**, **Tags**, **Created** | Other details |

Use **Compact** or **Comfortable** density to fit more or fewer rows on screen.

### Saved Views

Open **Views** to save the current filters, sort, layout and columns as a named view. Tick **Share with the workspace** to make it visible to your team. Views are labelled **Mine** or **Shared**. When you change a view, it shows **Changed** and you can click **Update view**. Only the person who created a view can delete it.

<Callout kind="info">
Saving views is part of Advanced CRM. Views you already have keep working on every plan.
</Callout>

### Quick View

Press `Space` on a row, or click it, to open a quick view without leaving the list. It shows the contract, hours this period, outstanding amount, open requests, why the organization has its health, key people, next steps and latest activity, with a **Log interaction** button.

### Bulk Actions

Select organizations with the checkboxes (or `X`) to open the bulk bar:

| Action | What It Does |
|--------|-------------|
| **Change status** | Move all selected organizations to a stage, with an optional reason |
| **Change manager** | Assign an account manager |
| **Add tag** / **Remove tag** | Tag or untag the selection |
| **Draft re-engagement…** | AI drafts a check-in for each selected client that has gone quiet. See [Re-engagement Drafts](./reengagement) |
| **Export selected** | Download the selection as CSV |
| **Delete** | Delete the selection after you type the count to confirm |

Organizations that have projects, invoices, contracts, proposals or tickets are never deleted in bulk. Archive them instead.

<Callout kind="info">
Changing many organizations at once is part of Advanced CRM. Export stays available on every plan, and re-engagement drafts need AI to be on for your workspace.
</Callout>

### Import, Export, Merge and Tags

- **Export**: download the current page or all matching organizations as CSV
- **Import**: upload a CSV. Company Name is required. Website, industry, status, country, lead source, tags, notes, company size, currency, billing email, expected budget and a contact are optional. Map the columns, preview the first rows, and import. If an organization already exists, its row is skipped but its contacts are still added
- **Merge**: combine two duplicate organizations. Pick the one to keep and the one to remove, check the list of what moves, then confirm. Everything moves to the one you keep, and the other is deleted for good
- **Tags**: create, rename, recolor or delete tags. Deleting a tag removes it from every organization

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `/` | Focus search |
| `N` | New organization |
| `1` / `2` / `3` | Table / Board / Cards |
| `J` / `K` | Next / previous row |
| `Space` | Quick view |
| `X` | Select row |
| `Enter` | Open the organization |

---

## Adding an Organization

Click **+ Organization** (or press `N`). The **New organization** dialog asks for:

| Field | Description |
|-------|-------------|
| **Name** | The company's name |
| **Website** | Its website |
| **Status** | Starting stage |
| **Manager** | Account manager (defaults to you) |
| **Primary contact** | Optional name and email of your main contact |
| **Tags** | Tags to organize it |
| **Currency** | Defaults to your workspace currency |

If an organization with the same name exists, you'll see a warning with an **Open it** link. Use **Create and add another** to add several in a row.

### Statuses

| Status | Meaning |
|--------|---------|
| **Lead**, **Contacted**, **Proposal sent** | Pipeline stages before the deal is won |
| **Active** | A current client |
| **Paused** | Work is on hold |
| **Churned** / **Lost** | The client left, or the deal was lost |
| **Archived** | Hidden from lists and totals, but kept and restorable |

Moving an organization to Lost, Churned or Archived asks for an optional reason, kept in the audit log. When a client buys a service from your catalog, an organization in an early stage moves to **Active** automatically.

---

## The Organization Record

Click an organization to open its record.

<Image src="https://eidoncore.com/images/docs/organization-record.webp" alt="The Overview tab of a healthy, active client with its health score, project and invoice tiles, next steps, and key people on the right." width="1600" height="900" />

### Header

- **Logo and name**: editors can upload a logo and rename the organization in place
- **Switcher**: jump to another organization (pinned, recent, or search) while staying on the same tab
- **Status**: change the stage
- **Health**: click the health chip to see why the organization has that score ([CRM & Intelligence](./crm))
- **Tags**: add one with **+ Tag**
- **Who manages it**, the client's local time, **Customer since**, and **Last contact** with its channel

Header buttons: **Message**, **Ask about this client** (AI), and **New** for a note, interaction, next step, project, proposal, invoice, ticket or file upload. The **⋯** menu has **Billing statement**, **Export**, **Merge**, **Pin**, **Archive** (or **Restore from archive**) and **Delete**. An organization with projects, invoices, contracts, proposals or tickets can't be deleted. Archive it instead.

### Tabs

| Tab | What It Contains |
|-----|-----------------|
| **Overview** | Highlights, Needs attention, Next steps, delivery snapshot, recent activity, billing at a glance, contracts |
| **Activity** | Every note, interaction, email, ticket, chat message, piece of work, invoice and system event |
| **Delivery** | Projects, Contracts, Requests and Reports |
| **Commercial** | Proposals, Invoices, Time & billing, Products & services |
| **Files** | All files, Documents, and Brand kit & vault |
| **People** | Contacts, portal access and seats |
| **Settings** | Welcome message, announcements, portal seats, requests by email, email domains, the organization's URL, and the danger zone |

You only see the tabs and sections your role can read.

### Facts Panel

The panel beside the tabs (the **Details** sheet on small screens) holds the organization's facts. Editors change them in place.

| Group | Fields |
|-------|--------|
| **Key people** | Primary, billing and approver contacts, and portal users |
| **Relationship** | Status, Manager, Customer since, Last contact, Lead source |
| **Agreement dates** | Start and end dates, renewal (Automatic or Manual), notice period, SLA tier |
| **Pipeline** | Deal value, probability, weighted value, close date, deal source, expected budget |
| **Expansion** | Upsell probability, expansion value, notes |
| **Money** | Currency, payment terms, billing email, tax ID, outstanding, MRR |
| **Portal** | Portal users and seats, last sign-in, welcome message |
| **About** | Industry, website, size, country, timezone, address |
| **Custom fields** and **Tags** | Your own fields |

Pipeline, Expansion and Money are shown only to people with financial access. The organization's currency is set here only; its invoices and contracts use it.

### Custom Fields

Define your own fields in **Settings › Custom Fields**. Types: **Text**, **Number**, **Date**, **One choice**, **Several choices** and **Link**. They appear on every organization's facts panel.

### Pin

Pin an organization from the **⋯** menu. Pinned organizations have their own preset in the list and appear first in the switcher.

---

## Files, Brand Kit and Vault

The **Files** tab holds everything for the client.

- **All files**: files from the record and its projects. Filter by source, project, type, visibility (**Shared with client** or **Internal**), date, category or pinned
- **Documents**: **Upload document**, **Add link** or **Write a document**, filed as Contract, NDA, Statement of work, Brand asset, Onboarding, Proposal or Other. Rename, change the category, replace the file, pin or delete
- **Brand kit & vault**: the client's brand kit and credentials

### Brand Kit

Keep the client's colour palette, heading and body fonts, logos and other assets, and brand guidelines in one place.

### Credentials Vault

Store the client's logins safely, grouped as **Logins & Portals**, **API Keys & Tokens**, **Databases**, **Servers & SSH**, **Domains & Hosting** or **Other**. Each entry has a host or URL, a username or ID, a password or secret, and optional custom fields and notes, all stored encrypted.

To reveal a secret you need permission to edit organizations or to manage credentials, and you enter your password again. The secret stays visible for 45 seconds, and the entry shows when it was last revealed and by whom.

<Callout kind="info">
An Accountant sees only Documents and Brand kit & vault on the Files tab.
</Callout>

---

## People and Portal Access

The **People** tab lists everyone you work with at the company. Filter by **Primary**, **Billing**, **Approvers**, **Has login**, **Invited** or **Inactive**, switch between cards and a table, and click **Add person**.

### Person Details

| Field | Description |
|-------|-------------|
| **Name, Job title, Email, Phone** | Who they are |
| **Preferred channel** | Email, Phone, Slack, WhatsApp or Other |
| **Local time** | Their timezone |
| **Role type** | Decision maker, Finance, Technical, Ops or Other |
| **Primary contact** | The main person you deal with |
| **Billing contact** | Gets invoices and reminders |
| **Approver** | Can approve milestones and files |
| **Socials** | LinkedIn, X, Instagram, Facebook, YouTube, TikTok, GitHub, website |

### Portal Access

From a person's panel you can **Send invite** (or **Resend invite**), send a password reset link, deactivate or reactivate their login, or delete them. The workspace Owner can also **View as** them, to see the portal the way they do. A person who works with several of your client companies has one login and switches between companies in the portal. Their portal role applies to every company.

**Share portal** gives you the portal address (your custom domain once it's verified), ready-made invitation text and a QR code to download.

Each portal user has one portal role:

| Role | Capabilities |
|------|-------------|
| **Organization Owner** | Everything an Admin can do, plus invite and remove people and change their roles |
| **Organization Admin** | Projects, tasks, files, requests and messages; approves deliverables; sees and pays invoices |
| **Organization Member** | Project work, requests and messages. No billing; approves only when asked |

Organization Owners can also invite people themselves from **Company › People & access** in the portal.

### Portal Seats

The People tab shows how many of the organization's portal seats are used. Your plan's portal user limit applies across the whole workspace. A person keeps their seat until they are deleted.

> **See also:** [Client Portal](../client-portal/overview) for what clients see and can do

---

## Notifications

| Event | Who Gets Notified |
|-------|-------------------|
| New organization created | Agency owners |
| Next step assigned, due today or overdue | The next step's owner |
| Contract notice deadline coming up | Agency owners and the account manager |
| Health moves to Watch or Churn risk, or recovers | Agency owners and the account manager |
| Billing email, tax ID or company name changed | Agency owners, the account manager and people with invoice access |

---

## Related

<Columns cols="2">
<Card title="CRM & Intelligence" icon="kanban" href="./crm">
Health, needs attention, activity, next steps and AI briefs.
</Card>
<Card title="Re-engagement Drafts" icon="sparkles" href="./reengagement">
AI drafts a check-in for each client that has gone quiet. You send each one.
</Card>
<Card title="Contracts & Services" icon="file-text" href="./contracts">
Agreements, contracts, purchases, client reports and time billing.
</Card>
<Card title="Client Portal" icon="globe" href="../client-portal/overview">
What your clients see when they sign in.
</Card>
</Columns>
