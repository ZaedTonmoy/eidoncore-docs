---
title: "Portal Features"
description: "Explore what clients can do: requests, projects, messages and chat by email, services, company details, and buying from your store."
---

## Client Features

### Requests

**Requests** brings every request into one list: support tickets, work requests, tasks, service work and quotes. Filter by **All**, **Waiting on you**, **Open** or **Closed**, and by type.

Clients start one with **New request**, which asks **What do you need?**

| Choice | Creates |
|--------|---------|
| **Something isn't working** | A support ticket |
| **New work on a service I have** | A work request against one of their services |
| **A task on a project** | A task request on a project |
| **A quote for something new** | A quote request |
| **Just a question** | A message to your team |

**Prefer email? Get your request address** gives clients an address to send requests from their inbox. It appears when your workspace's email integration is connected, you're on **Pro** or higher, and the organization has **Client requests by email** turned on. {/* VERIFY: the request address needs the workspace's Gmail email integration switched on; confirm the customer-facing name of that setting. */}

### Projects

Clients see the projects assigned to their company: status and progress, tasks, milestones, files and discussions. They approve deliverables and answer file requests from here, and comments they add are always visible to your team.

### Tasks

Clients see tasks on their projects with title, status, priority and due date, plus details, comments and history.

### Messages

Clients message your team in real time:

- **Organization channel**: one shared channel for the whole client company
- **Project channels**: a channel for each project they belong to
- **Direct messages**: private conversations with your staff

<Callout kind="info">
Internal messages are never shown to clients. Use them for private team discussion inside shared channels.
</Callout>

#### Chat by Email

Turn on **Email unread messages to clients** in **Settings › Workspace › Messaging** under **Chat by email**. When a client hasn't read a message in the app for 15 minutes, they get it by email and can reply straight from their inbox. Internal notes never leave the app. It's off by default, and changing it needs permission to manage channels.

> **See also:** [Messaging](../messaging) for all messaging features

### Billing

Organization Owners and Admins see the company's invoices, payments and outstanding balance, and pay invoices online. Members don't see billing.

### My Services

**My services** shows everything the client has bought from you:

- Usage and what's left of their hours, tasks or credits
- **Request work** on a service, or add more hours, tasks or credits
- Downloads and licence keys for digital products
- Onboarding questions still to answer, with **Answer now**
- **Change plan**: upgrade, downgrade, switch billing period, pause, or cancel at the end of the period. Changes take effect at the next renewal, and you may need to approve them

Prices show only to people with billing access.

> **See also:** [Services](../services/overview#digital-products) for digital products

### Company

**Company** holds the client's company details:

| Tab | What It Shows |
|-----|--------------|
| **Profile** | Company details, read-only, with **Request a change** |
| **People & access** | Who has portal access, their roles and when they last signed in. Members see this as **People** |
| **Services** | The company's services |
| **Billing** | A link to billing, for Owners and Admins |

Organization Owners manage people here; see [Account & Notifications](./management#managing-people).

### Reports

Clients see the reports you send them, with a badge when a new one arrives.

---

## Your Store and Purchases

Clients can browse your store and buy services and digital products.

### Browsing

The store lists your published services and digital products by category, with search and filters. Each offering shows its description, deliverables, FAQ and pricing.

### Buying

1. Open an offering and add it to the cart
2. Review the cart and check out
3. After payment, the confirmation page shows what happens next and any onboarding questions to answer

For services, a project is created automatically and appears in the client's project list. Answers the client already gave, for example in a quote request or at checkout, are filled in so they're never asked twice.

### Saved Payment Methods

At checkout, clients can save their card for later purchases and recurring billing. Saved cards appear under **My Account › Billing Info** with brand, last four digits and expiry.

### Guest Checkout

Your store is also open to visitors without an account. A visitor picks an offering, enters their company and contact details, and pays. Their account, project and service are created after payment, and they can sign in straight away.

```mermaid
graph LR
    A["Browse store"] --> B["Choose offering"]
    B --> C["Enter details"]
    C --> D["Pay"]
    D --> E["Account created"]
    E --> F["Project ready"]
```

> **See also:** [Services](../services/catalog#cart--checkout-flow) for the purchase flow from your side
