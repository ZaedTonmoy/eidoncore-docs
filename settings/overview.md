---
title: "Settings Overview"
description: "Navigate settings with search, manage your account profile, and configure agency-level information."
---

Configure your account, brand your workspace, set up email delivery, connect integrations, and manage your plan. Open **Settings** with the gear in the header, or press `G` then `S`.

The first page has shortcuts to your **Profile**, **Security** and **Notifications**, and to the **Changelog**. If your plan includes the audit log, agency staff also see **Recent Settings Changes**: who changed what, and when.

<Image src="https://eidoncore.com/images/docs/settings-overview.webp" alt="The first Settings page with the settings list on the left, shortcuts to Profile, Security, Notifications and Changelog, and a table of recent settings changes." width="1600" height="900" />

---

## How Settings Is Organized

The settings sidebar is grouped into sections. You only see the sections and pages your role can use.

| Section | Pages | Who sees it |
|---------|-------|-------------|
| **Account** | Profile, Security, Notifications | Everyone |
| **Agency** | Agency profile, Branding, Email, Domains, Team & roles, Security, Plan & Billing | Owners and Admins. Anyone else sees only the pages their role allows: an Accountant sees **Plan & Billing** (read-only) |
| **Workspace** | Integrations, Tickets, Templates, Custom Fields, Messaging, Invoices, Proposals | Each page appears for members whose permissions cover it. Everyone sees Integrations, client users too |
| **Changelog** | At the bottom of the list | Agency staff. In a white-label workspace, only the owner |

Three items open several related pages, shown as tabs at the top:

| Item | Tabs |
|------|------|
| **Email** | **Sending**, **Design**, **Email log** |
| **Team & roles** | **Members**, **Roles & Permissions** |
| **Security** (under Agency) | **Policies**, **Audit Log** |

Pages your plan doesn't include (for example **Domains** or **Audit Log**) carry a lock mark in the sidebar, and the page explains what the feature is and that your plan doesn't include it.

---

## Settings Search

The settings sidebar includes a **keyword-based search** to help you find any setting quickly:

1. Type in the search bar at the top of the settings sidebar
2. Results match both page titles and deep content keywords (form labels, toggle names, feature names), in your language
3. Click a result to go straight to that setting — the matching section is **highlighted with a flash animation** so you can spot it immediately
4. For pages with tabs (e.g., Branding › Client Portal, or Email › Design), search results open the correct tab

Search results are scoped to your role — you'll only see settings you have permission to access.

---

## Account Settings

Accessible to all users under **Settings › Account**.

### Profile

| Setting | Description |
|---------|-------------|
| **First & Last Name** | Your name |
| **Email** | Shown for reference — email changes go through the sign-in flow |
| **Display Name (this agency)** | Optionally override how your name appears in this workspace |
| **Avatar (this agency)** | Your profile picture in this workspace |
| **Timezone** | Your local timezone for timestamps and scheduling |
| **Language** | **English**, **Español**, **Français**, **Deutsch**, **日本語** or **বাংলা**, or the agency default. Applies to the app, notifications and emails |

Click **Save Changes** when you're done.

Under **Guided tours and onboarding** you can **Open setup guide**, **Pause all tours** (or **Turn tours back on**) and **Reset all page tours** to see them again.

### Display Preferences

Customize how the interface looks for you.

| Setting | Options | Default | Description |
|---------|---------|---------|-------------|
| **Font Size** | Small, Medium, Large | Medium | Adjusts text size across the interface |
| **UI Density** | Comfortable, Compact | Comfortable | Compact tightens spacing to fit more content on screen |
| **Single-key shortcuts** | On, Off | On | Single-letter keyboard shortcuts on lists. See [Keyboard Shortcuts](../keyboard-shortcuts#single-key-shortcuts) |

<Callout kind="info">
Click **Save Changes** under Display Preferences to apply them. They stay on until you change them, and don't affect what other users see. To switch between light and dark, use **Appearance** in the account menu.
</Callout>

### Security

Under **Settings › Account › Security** you can:

- **Change your password** — Requires your current password, and signs out your other sessions. Passwords are per workspace, so changing it here doesn't change it in your other workspaces
- **Turn on two-factor authentication (2FA)** with an authenticator app, and regenerate your recovery codes
- **See where you're signed in** and sign out other devices, or every device (this also signs out the phone app)
- **Review your security activity** — sign-ins, password and 2FA changes, and sign-outs
- **Export your data or delete your account** (see below)

> **See also:** [Security Basics](../security/overview) for 2FA, recovery codes and sessions in detail

### Notification Preferences

| Setting | Options |
|---------|---------|
| **Email Notifications** | On / Off |
| **In-App Notifications** | On / Off |
| **Emails from** your workspace | On / Off. Shown if you belong to more than one workspace |
| **Push Notifications** | Turn on for this browser or device |
| **Digest Frequency** | Instant, Daily, or Weekly |
| **Quiet Hours** | A start and end time when non-critical notifications are muted |
| **Scope** | All, Only Mine, or My Projects |
| **Per-Category Toggles** | Choose email and in-app delivery for each notification category |
| **Personality** | Wording, celebrations, sounds, a morning email and Friday wins |

**View History** opens your notification history.

> **See also:** [Notifications](../notifications/overview) for how notifications work

### Data & Privacy

- **Export Account Data** — Click **Export** to download your personal data in this workspace as a JSON file: profile, preferences, security log, time entries, tasks, comments, messages, uploaded file details, notifications, activity and AI conversations.
- **Request Account Deletion** — Removes you from this workspace after a **14-day grace period**. You're signed out on every device at once, and you can cancel until the date shown. Your personal data is erased once you no longer belong to any workspace.

<Callout kind="alert">
If you **own** the workspace, deleting your account also **closes the workspace**: after 14 days its subscription is cancelled (or its lifetime or complimentary plan ends), and all of its data and files are permanently deleted.
</Callout>

Records the workspace must keep by law, such as issued invoices, credit notes and payments, stay with the workspace, and work you added shows as "Deleted user".

Anyone can also read how to delete their account — in the phone app or on the web — on the public **Delete your account** page, without signing in: `app.eidoncore.com/delete-account`, or `/delete-account` on your workspace's own address.

---

## Agency Settings

Accessible to **Owners** and **Admins** under **Settings › Agency**.

### Agency Profile

| Setting | Description |
|---------|-------------|
| **Agency Name** and **Agency Logo** | Your agency's name and logo |
| **Email (Reply-to)**, **Phone**, **Address** | Your contact details. The email is the address people's replies go to |
| **Business Information** | Legal business name, tax / VAT ID, and the tagline shown on printed invoices |
| **Defaults** | **Default Currency** and **Default Timezone** for new records, and **Default Language** for everyone who hasn't chosen their own, clients included |
| **Legal** | Links to **your own** Terms of Service and Privacy Policy. Your storefront, quote form, checkout and proposals link to them. Add both — a document left empty is named without a link |

The **Project defaults** card on the same page sets how often **Status updates** are due and whether **New docs and files start shared with the client**. These save at once, and you can change either for a single project on its **Settings** tab. See [Projects](../projects).

### Other Agency Pages

| Page | What it covers | Learn more |
|------|---------------|------------|
| **Branding** | Logos, colors, fonts, invoice and portal branding, white label | [Branding & Email](./branding) |
| **Email › Sending** | Your own sending server, and replies by email | [Branding & Email](./branding#email-smtp-setup) |
| **Email › Design** | Sender name, logos, signature and footer of your emails, with previews | [Branding & Email](./branding#email-design) |
| **Email › Email log** | Every email your workspace sent, and which ones are turned off | [Emails your workspace sends](../notifications/config#emails-your-workspace-sends) |
| **Domains** | Custom domains for your client portal and store | [Branding & Email](./branding#custom-domains) |
| **Team & roles › Members** | Change what each team member can do, and invite people | [Team](../team#managing-a-member) |
| **Team & roles › Roles & Permissions** | Built-in and custom roles | [Roles & Security](./roles#roles-permissions) |
| **Security › Policies** | Workspace security policies, AI features, closing the workspace | [Policies & Auditing](../security/policies) |
| **Security › Audit Log** | Who changed what, and when | [Policies & Auditing](../security/policies#audit-logging) |
| **Plan & Billing** | Your plan, usage, monthly allowances, billing history and data export | [Plans & Billing](./billing) |

---

## Workspace Settings

These pages appear for members whose permissions cover them:

| Page | What it covers |
|------|---------------|
| **Integrations** | Stripe, Slack, Gmail & email, accounting (QuickBooks) and the [AI Connector](./ai-connector). See [Integrations](./integrations) for everything EidonCore connects to |
| **Tickets** | Default responders, ticket statuses, response templates, assignment rules and forms. See [Tickets](../tickets/features) |
| **Templates** | Project templates. Proposal templates are in **Proposals › Templates** |
| **Custom Fields** | The extra fields every organization shows in its details. See [Organizations](../clients/overview#custom-fields) |
| **Messaging** | What clients see in chat, your reply-time target, how long messages can be edited, and chat by email. See [Messaging](../messaging) |
| **Invoices** | Numbering, ways to get paid, reminders and other invoice defaults. See [Invoicing](../invoicing/overview) |
| **Proposals** | Design, language, validity, signing, follow-ups and review for new proposals. See [Proposals](../proposals/overview) |

---

## Changelog

**Settings › Changelog** shows what's new, improved and fixed in each release.
