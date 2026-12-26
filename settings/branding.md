---
title: "Branding & Email"
description: "Customize your agency branding, configure SMTP email, and set up custom domains."
---

## Agency Branding

Customize how your workspace, emails, invoices and client portal look under **Settings › Agency › Branding**. The page has five tabs: **Brand Identity**, **Email**, **Invoices**, **Client Portal** and **White Label**. A live preview (light and dark) shows your changes before you save.

<Callout kind="info">
Some branding options need a plan that includes **full branding** (Enterprise, or lifetime tiers 4 and 5). Locked cards show a plan badge. If you saved values on a plan that included them and later move to one that doesn't, the saved values are kept (not deleted) and are used again if your plan includes them; a banner lets you clear them. See [Plan & Billing](./billing).
</Callout>

### Brand Identity

| Setting | What It Affects | Plan |
|---------|----------------|------|
| **Brand Name** | Shown in emails and on invoices | All plans |
| **Logo (Light)** / **Logo (Dark)** | Your logo; the dark version is optional and used in dark mode | All plans |
| **Favicon** | Browser tab icon (32×32 `.ico` or `.png`) | All plans |
| **Primary Color** | Buttons, active elements and accents | All plans |
| **Secondary Color**, **Success / Warning / Danger Colors** | Supporting elements and status colors | Full branding |
| **Font Family** | System Default, Inter, Poppins, Roboto or Outfit | Full branding |
| **Border Radius** | Sharp, Medium or Rounded corners on buttons, cards and inputs | Full branding |
| **Default Language** | Language for new members; each person can change their own in their profile | All plans |

### Email Branding

| Setting | What It Affects | Plan |
|---------|----------------|------|
| **From Name** | The display name recipients see | All plans |
| **Header Logo** / **Footer Logo** | Logos in branded emails. Must be PNG or JPG, because most email clients don't show SVG | Full branding |
| **Email Signature (HTML)** | Signature added to emails | All plans |
| **Footer Text** | Legal or compliance text in the email footer | All plans |
| **Social Links** | Social icons in the email footer | All plans |

You can also choose an email design for your branded notifications on this tab. The **From Email** and **Reply-To** address are set on the [Email (SMTP)](#email-smtp-setup) page.

Branded email notifications (your logo, colors and signature) are included from Pro upwards. Emails to clients name your brand when your plan includes branding, and your workspace name otherwise.

### Invoice Branding

| Setting | What It Affects | Plan |
|---------|----------------|------|
| **Invoice Logo** | Logo on invoices (PNG, JPG or SVG) | Full branding |
| **Accent Color** | Heading and total color on invoices | Full branding |
| **Signature Image** | Authorized signature on invoices | Full branding |
| **Print & Display Options** | Show logo, payment history, bank details and notes; paper size (including US Letter) | All plans |
| **Bank Details** / **Payment Instructions** | How clients pay you by bank transfer | All plans |
| **Invoice Footer Note**, **Registration Number**, **Display Tax ID on Invoices** | Footer and legal details | All plans |
| **Show "Powered by EidonCore"** | Can be turned off only on plans with white label | White label |

<Callout kind="alert">
**Bank Details** and **Payment Instructions** change how clients pay you, so they stay locked until the workspace owner (or a member who manages billing) confirms their password.
</Callout>

Invoice defaults such as numbering are no longer on this page; they live under **Settings › Invoices**.

> **See also:** [Invoicing](../invoicing/analytics#invoice-branding) for invoice branding details

### Client Portal Branding

Customize what clients see when they sign in and use the portal:

| Setting | What It Affects | Plan |
|---------|----------------|------|
| **Portal Login Logo** | Logo on the login and registration pages | Full branding |
| **Accent Color** | Buttons and links on the login pages | Full branding |
| **Background Image** | Login page background | Full branding |
| **Headline** / **Subtext** | Welcome text on the login page | Full branding |
| **Footer Text** | Text at the bottom of the login pages | Full branding |
| **Welcome Message** | Banner on the client dashboard. You can set a different message for one organization in its own portal settings | Full branding |
| **Default Landing Page** | Where clients land after signing in: Dashboard, Projects, Tasks, Invoices, Service Catalog, My services or Billing | Full branding |
| **Custom 404 Message** | "Page not found" text for clients | Full branding |
| **Announcements** | Dismissible cards shown to all clients on their dashboard | All plans |
| **Navigation Visibility** | Hide navigation items from client users | Full branding |

### White Label

<Callout kind="info" collapsed="true" title="White Label Settings">
White label is included on Enterprise and lifetime tiers 4 and 5. It removes platform branding from client-facing pages.

| Setting | What It Does |
|---------|-------------|
| **Enable White Label** | Turns white labeling on |
| **Hide Platform Name** | Removes the platform's name from every surface |
| **Hide Platform Logo** | Replaces the platform logo with your brand logo |
| **Hide Footer Credits** | Removes "Powered by" credits |
| **Custom Page Title Format** | Your own browser tab title, e.g. `{page} — Your Agency` |
| **Support Email / Support URL** | Your own support contact details |

</Callout>

### Installable App

Your team and clients can install the workspace as an app on their phone or computer. The installed app uses your **brand name**, an icon made from your **favicon or logo**, and your **brand color**. It works from your workspace address and from any [custom domain](#custom-domains).

- On iPhone and iPad, open the workspace in Safari, tap **Share**, choose **Add to Home Screen** and tap **Add**.
- On Android, once you're signed in, Chrome, Edge and similar browsers show an **Install App** banner at the bottom of the screen; tap **Install**. If you closed it, it comes back after 7 days, or use the browser's menu › **Install app**.
- On a computer, use the browser's own install option (for example the install icon in Chrome's or Edge's address bar).
- Clients can also choose **Install this app** in the portal's account menu; on iPhone and iPad it shows these steps.
- When you change your logo or color, the installed app picks up the change after a while. iOS keeps the icon it was installed with, so reinstall to see a new icon there.

---

## Email (SMTP) Setup

Send email from your own mail server under **Settings › Agency › Email (SMTP)**. A custom sending server is included on Enterprise and lifetime tiers 4 and 5. Without one, email goes out through the platform's default sending service.

Choose a provider and the connection details are filled in for you:

| Provider | What You Enter |
|----------|----------------|
| **SMTP** | **SMTP Host**, **Port**, **Username**, **Password** and **Encryption** (TLS or SSL) |
| **Resend** | **Resend API Key** (the username is filled in for you) |
| **Postmark** | Your server token in both **Server Token** fields |
| **SendGrid** | **SendGrid API Key** (the username is filled in for you) |
| **Mailgun** | **SMTP Username** and **SMTP Password** |
| **Emailit** | **Username** and **Emailit API Key** |

With a named provider, the host, port and encryption are set for you and can't be changed.

Then set the **From Email** and **Reply-to Email**, turn on **Enable**, and save. Use **Test Email › Test saved configuration** to send yourself a test message; it tests what is saved, so save your changes first.

### Inbound Email Replies

When **Inbound Email Replies** is on, ticket and task notification emails carry a reply address, so recipients can answer by email and their reply appears as a ticket reply or task comment. This overrides your Reply-to Email for those notifications only; invoices and proposals still use your own Reply-to address. Replies by email are always on until you save an email server on this page.

### After a Downgrade

If your plan no longer includes a custom server, the server you saved is kept and email goes out through the default service. It is used again if your plan includes it, and you can turn it off on this page. After a downgrade, your server keeps working for a 14-day grace period first.

---

## Custom Domains

Serve your client portal, store, sign-in page and links from your own domain under **Settings › Agency › Domains**.

| Plan | Custom Domains |
|------|----------------|
| Free / Pro / Lifetime tiers 1 and 2 | — |
| Enterprise | 3 |
| Lifetime tiers 3, 4 and 5 | 1 |

### Setup Steps

<Steps>
<Step title="Add your domain" icon="globe">
Enter your domain (e.g., `portal.myagency.com`) and click **Add Domain**.
</Step>
<Step title="Add the DNS records" icon="server">
At your DNS provider, create the **CNAME record** pointing to the target shown on the page, and the **TXT ownership record**. Leave the ownership record in place after verification. If you manage a delegated sub-zone, the page shows the record name relative to that zone.
</Step>
<Step title="Verify" icon="check-circle">
Click **Verify**. The platform checks your DNS records.
</Step>
<Step title="HTTPS" icon="lock">
The security certificate is set up automatically. If it is still pending, click **Check again** after a few minutes.
</Step>
</Steps>

Once verified, your custom domain and your workspace address both keep working. Each address has its own sign-in session (see [Advanced Security](../security/advanced#custom-domain-security)).

<ExpandableGroup>
<Expandable title="Someone else already added my domain">
If another workspace added your domain but never verified it, the page asks you to prove ownership with the TXT record. Once your records check out, the domain is yours.
</Expandable>
<Expandable title="What happens if my plan no longer includes custom domains?">
Your verified domains keep working for 14 days. After that, visitors are sent to the same page on your workspace's own address. Owners (and members who can manage the plan) get a notification and an email when the 14 days start and again when 3 days are left. If your plan includes custom domains again, the domain is served again.
</Expandable>
<Expandable title="Do domains stay checked?">
Yes. Verified domains are re-checked daily, so a removed DNS record shows up on this page.
</Expandable>
</ExpandableGroup>

---
