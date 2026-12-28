---
title: "Portal Overview"
description: "Learn what the client portal is, understand portal roles, and see what clients can access."
---

The client portal gives your clients one place to see what needs them, follow their projects, send requests, message your team, and handle billing, all under your agency's name and branding.

---

## What Is the Client Portal?

When you give a client contact **portal access**, they sign in to your workspace and see only what belongs to their company. The portal shows your agency's name, icon and branding.

Clients reach the portal at your workspace address (`yourslug.eidoncore.com`) or your custom domain (`app.youragency.com`). From the organization's **People** tab, **Share portal** gives you the address, invitation text and a QR code. Clients can also **Install this app** on their phone or computer and **Turn on notifications**.

> **See also:** [Clients](../clients/overview#portal-access) for how to give contacts portal access

---

## Portal Roles

| Role | What They Can Do |
|------|-----------------|
| **Organization Owner** | Everything an Admin can do, plus invite and remove people and change their roles |
| **Organization Admin** | Projects, tasks, files, requests and messages. Approves deliverables. Sees and pays invoices |
| **Organization Member** | Projects, tasks, files, requests and messages. No billing; approves only when asked |

All three roles can see client reports. Each person sees their company and role at the bottom of the menu, for example "Owner of Acme". A person who works with several of your client companies has one login and the same role in each.

You can name one contact as the approver or primary contact. That person can answer approvals and proposals even with the Member role.

---

## What Clients See

### Home

**Home** opens with your announcements, if you have any. Below them it greets the client and shows how many things need them, projects in progress and the next delivery, with the buttons **Message your team** and **Request support**. If you wrote a welcome message, it shows here as a note from the account manager until the client dismisses it.

<Image src="https://eidoncore.com/images/docs/portal-home.webp" alt="The Home page of the client portal with an announcement, a greeting, three items under Needs you, two projects, and the team, services and billing in the side column." width="1600" height="1311" caption="What a client sees first after signing in" />

| Section | What It Shows |
|---------|--------------|
| **Needs you** | Approvals, file requests, onboarding forms, overdue tasks, invoices, top-up requests, failed renewals, agreements ending, proposals, tickets and quotes waiting on them, new reports, and conversations waiting on the client |
| **My projects** | Their projects and progress |
| **Updates from [agency]** | Project updates and reports you've shared. The client can switch to **My notifications** |

A side column shows **Your team**, **Services**, **Billing**, what's **Coming up** and the latest report. Each item appears only for people who can act on it; for example, invoices show only to Owners and Admins.

### Announcements

Announcements are cards at the top of the client's Home. Use them for news such as holidays or planned maintenance.

- **For every client:** go to **Settings › Branding**, open the **Client Portal** tab and click **New announcement**
- **For one client:** open the organization's **Settings** tab

Enter a **Title** and a **Message**. You can set **Show until**, or **Pin to the top**. Click **Publish**. Clients can dismiss an announcement, and you see how many people did.

### Navigation

| Item | Who Sees It |
|------|-------------|
| **New request** | Everyone |
| **Home** | Everyone |
| **Messages** | Everyone |
| **Projects** | Everyone |
| **Tasks** | Everyone |
| **Requests** | Everyone |
| **Offerings** | Everyone. The services and products they have with you |
| **Proposals** | Everyone, once the client has a proposal |
| **Billing** | Owners and Admins |
| **Reports** | Everyone |
| **Company** | Everyone |

The search box at the top finds projects, tasks, requests, invoices and proposals, as far as the person's role lets them see them. On a phone, a bottom bar shows Home, Projects, Requests, Messages, then Billing or Company. Badges count unread messages, file requests, requests waiting on the client, unpaid invoices and new reports.

<Callout kind="tip">
Hide navigation items in **Settings › Branding**, on the **Client Portal** tab under **Navigation Visibility**. Hiding Invoices or Billing hides **Billing**: Owners and Admins then see **My Account** in its place, where they reach their payments, and on a phone the last tab becomes Company. On the same tab, **Default Landing Page** sets the page clients see first.
</Callout>

---

## Languages

The portal is available in English, Spanish, German, French, Japanese and Bengali. Client screens and the emails clients receive follow each client's own language, which they choose in **Settings › Profile**. German client screens use the formal *Sie* or neutral wording.

---

## Preview as Client

See the portal exactly as a client does before you share something.

- Click **Preview as client** in the organization's header, on a contact in its **People** tab, or in a project's header, and pick a portal user
- A blue banner reads **Previewing [company] as [name]**. Everything is read-only. Use **Preview as** in the banner to switch to another person, and **Exit preview** to go back to where you were
- Only the agency owner can preview, on the **Enterprise** plan. If your workspace requires two-factor sign-in, set it up first
- The company needs at least one person with a portal login
- Preview isn't available in the phone app

**View as** is the older way to see the workspace as one person, and it also works for your own team members. It shows an amber banner, and every change is refused there too. See [View As](../settings/roles#view-as).

---

## Client Portal AI

Clients can use AI in the portal: the assistant, help drafting tasks, tickets and messages, translating messages, Ask AI, and invoice questions. The AI only sees what that client can see.

Clients can also connect their own AI assistant, such as Claude or ChatGPT, in **Settings › Integrations › AI Connector**. It works in their name and never sees your internal notes. It never pays or signs anything. Answering an approval, or changing the company's people, waits for the client's own OK. This needs the AI Connector to be on for your workspace. See [Clients and the AI Connector](../settings/ai-connector#clients-and-the-ai-connector).

Turn all of this off in **Settings › Agency › Security** with the **Client portal AI** switch; your team keeps AI either way. Under it, **Invoice questions** lets Organization Owners and Admins ask AI about an invoice.

Client AI use comes out of your plan's AI allowance, with clients able to use up to a fifth of it.
