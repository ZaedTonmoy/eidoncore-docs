---
title: "Proposal Basics"
description: "Create professional proposals with a block-based builder, add line items, and manage proposal settings."
---

Create professional, branded proposals and deliver them to clients for review, acceptance, or negotiation. The proposal builder supports content blocks, line item pricing, package choices, client signatures, version tracking, and conversion to a project and invoices.

<Columns cols="2">
<Card title="Delivery & Tracking" icon="send" href="/proposals/delivery">
Send proposals, track views, and manage share links
</Card>
<Card title="Conversion & Billing" icon="refresh-cw" href="/proposals/conversion">
Turn accepted proposals into projects and invoices
</Card>
</Columns>

---

## The Proposals List

Navigate to **Proposals** in the sidebar. The top strip shows your **Pipeline Value**, **Won Revenue** and acceptance rate, proposals **Awaiting Decision**, and those that **Need Attention**.

| View | Shortcut | Description |
|------|----------|-------------|
| **Table** | `1` | Sortable list |
| **Cards** | `2` | Visual cards with proposal summaries |
| **Pipeline** | `3` | Board with columns Drafting, Client Review, Negotiation, Accepted / Won and Closed / Lost |

Quick filters: **All**, **Active Pipeline**, **Awaiting Client**, **Won** and **Needs Attention**. Select several proposals to **Withdraw** or **Reactivate** them, or to **Archive** or **Unarchive** them.

---

## Creating a Proposal

Click **+ New Proposal** (or press `N`).

| Field | Description |
|-------|-------------|
| **Organization** | The client organization (for private proposals) |
| **Title** | A descriptive proposal title |
| **Type** | **Private proposal** (for one client) or **Public offer link** |
| **Reusable** | For public links: **Let several clients accept it (a reusable public package)** |
| **Template (optional)** | Start from a saved template, or **Start from scratch** |

Currency and validity are set afterwards in the [Settings tab](#proposal-settings). A new proposal is valid for 30 days by default.

### Private vs. Public Proposals

- **Private proposals** belong to one client organization. Only that organization's contacts can review and respond.
- **Public offer links** are open self-serve links: anyone with the link can view the proposal. When they accept, they sign up or sign in, and the agreement, deposit and project are tied to their company.
- **Reusable public packages** can be accepted by several clients. Each acceptance creates that client's own copy of the proposal.

<Callout kind="tip">
Use **reusable public packages** for standard packages, discovery audits, or retainer onboarding on your website.
</Callout>

---

## Proposal Builder

The builder uses **blocks** — add, reorder, and edit them to build your proposal. Changes are **saved automatically** as you type.

### Block Types

| Group | Blocks |
|-------|--------|
| **Content** | **Heading** (three sizes), **Paragraph**, **Rich Text**, **Image** (with caption), **Video** (YouTube, Vimeo or Loom), **Attachments** |
| **Sections** | **Scope of Work**, **Timeline**, **Terms & Conditions**, **Deliverables**, **Team Bios** |
| **Financial** | **Pricing Table**, **Total Summary**, **Deposit Callout** |
| **Layout** | **Divider**, **Spacer** |
| **Signature** | Where the client signs |

<Callout kind="info">
Older proposals may contain a Pricing Configurator block. It's no longer offered; use optional line items or a package choice instead.
</Callout>

---

## Line Items & Pricing

The **Line Items** tab holds the proposal's prices.

### Adding Line Items

- **Manual items** — enter a name, quantity, unit price and optional discount
- **From the service catalog** — pull in offerings at their catalog prices. Offerings in another currency can't be added. Needs a plan with the store (**Pro** or **Enterprise**)
- **Add a package choice** — pick a [family](/services/families) and a billing period. Its tiers are added as **Choice of one**: the client picks exactly one, and only that tier is invoiced and set up

### Line Item Features

| Feature | Description |
|---------|-------------|
| **Quantity & Unit Price** | Set the quantity and per-unit price |
| **Discounts** | Per-item percentage or fixed discount |
| **Optional Items** | Clients choose whether to include them when accepting. Tick **Pre-selected for the client** to have one ticked by default |
| **Billing Type Badges** | **RECURRING**, **SERVICE**, **ONE-TIME** |

### Pricing Summary

- **Subtotal** — sum of the included items
- **Discount** — document-level percentage or fixed discount
- **Tax** — one proposal-level rate, applied after the discount
- **Grand Total** — final amount

<Callout kind="info">
When a client accepts, the totals are **recalculated** from the optional items and package tier they picked.
</Callout>

---

## Proposal Settings

The **Settings** tab holds:

| Setting | Description |
|---------|-------------|
| **Pricing** | Currency, discount and tax rate |
| **Deposit** | A percentage or fixed amount due on acceptance |
| **On Acceptance** | What happens when the client accepts — see [Conversion & Billing](/proposals/conversion) |
| **Payment Schedule** | Milestones (name, percentage, description) that add up to 100% |
| **Validity** | **Valid For** (days) and the expiry date |
| **Internal Notes** | Notes only your team sees |
| **Share link** | Extend or replace the client's link — see [Delivery & Tracking](/proposals/delivery#share-links) |

---

## Proposal Templates

Save a proposal's blocks, line items and settings as a **template**. Manage templates in **Settings › Templates** (Proposal Templates), where **New template from a proposal** copies an existing one. Agency Owners and Admins can manage templates.

---

## Download & Print

| Action | Description |
|--------|-------------|
| **Download PDF** | Download the proposal as a PDF |
| **Print** | Opens a clean print-ready view |
| **Copy Share Link** | Copy the client's link (available after the first send) |

Proposals sent by email include the PDF, in the client's language.

---

## Permissions

| Permission | What It Allows | Default Roles |
|-----------|---------------|---------------|
| **View Proposals** | See proposals (own or all) | Owner, Admin, PM (own only) |
| **Create** | Create new proposals | Owner, Admin, PM |
| **Edit** | Edit proposal content and settings | Owner, Admin, PM (own only) |
| **Send** | Send proposals to clients, approve reviews | Owner, Admin |
| **Delete** | Delete and archive proposals | Owner, Admin |
| **Convert** | Convert accepted proposals to projects/invoices | Owner, Admin |
| **View All** | View all proposals regardless of ownership | Owner, Admin |
| **Manage Templates** | Create, edit, and delete templates | Owner, Admin |

<Callout kind="info">
Proposals are available on the **Pro** and **Enterprise** plans. On Free, the sidebar item shows a lock and an upgrade prompt.
</Callout>

> **See also:** [Delivery & Tracking](/proposals/delivery) for sending, analytics, and client actions · [Conversion & Billing](/proposals/conversion) for converting to projects and invoices
