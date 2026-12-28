---
title: "Advanced Security"
description: "Monitor security events, understand data isolation, and learn about threat protection."
---

## Security Events

Your recent security events are listed under **Settings › Account › Security › Security Activity**, each with when it happened:

| Event | When It's Logged |
|-------|------------------|
| **Login** | You signed in |
| **Failed login attempt** | Someone tried to sign in to your account and failed |
| **Password changed** | Your password was changed |
| **2FA enabled** / **2FA disabled** | Two-factor authentication was turned on or off |
| **Identity confirmed** | You confirmed your password before a sensitive action |
| **Re-auth failed** | A password confirmation failed (the reason is shown) |
| **Signed out other devices** / **Signed out all devices** | You signed out your other sessions, or every session |
| **Session revoked** | One session was signed out |
| **Backup codes regenerated** | New 2FA recovery codes were generated |
| **Account deletion requested** / **Account deletion canceled** | You asked to delete your account, or changed your mind |
| **Data exported** | You exported your data |
| **Workspace security policy changed** | Workspace-wide security settings were updated |
| **Payment details changed** | Where your clients' payments go was changed |

Your security events are private to you: they aren't shown to someone "viewing as" you. Your full security log is included when you use **Export Account Data**. Security events are kept for one year.

---

## Data Isolation Between Workspaces

Each workspace is completely isolated:

- All data is scoped to your workspace; no data is shared between workspaces
- If the same email address belongs to several workspaces, each workspace has its own **password**, **2FA**, **display name** and **avatar**
- Client data, projects, tasks, invoices and all other records are strictly separated
- Deleting your account in one workspace never removes you from another

---

## Protection Against Common Threats

The platform includes built-in protection against:

<ExpandableGroup>
<Expandable title="Authentication Attacks">

| Threat | Protection |
|--------|-----------|
| **Password guessing** | Sign-in attempts are limited per account and per network, and too many wrong 2FA codes lock authenticator codes for a while (see [2FA](./overview#too-many-wrong-codes)) |
| **Reset-link flooding** | Password reset requests are limited per email address |
| **Automated sign-ups** | A bot check on registration and password reset requests |
| **Session hijacking** | Secure, HTTP-only cookies scoped to the exact address you signed in on |
| **Man-in-the-middle** | HTTPS enforced everywhere with HSTS |

</Expandable>
<Expandable title="Injection & Forgery">

| Threat | Protection |
|--------|-----------|
| **Cross-site scripting (XSS)** | User content is sanitized when saved, plus a Content Security Policy |
| **Cross-site request forgery (CSRF)** | Request origins are checked, and unknown origins are refused |
| **Clickjacking** | Pages can't be embedded in other sites (except the pricing-table embed you choose to publish) |

</Expandable>
<Expandable title="Files">

| Threat | Protection |
|--------|-----------|
| **Malicious uploads** | New uploads are checked for viruses, and a file stays hidden from clients until it's confirmed clean |

</Expandable>
</ExpandableGroup>

---

## Custom Domain Security

Every address your workspace is served on, whether your workspace address or a [custom domain](../settings/branding#custom-domains), has its **own sign-in session**. A session works only on the address it was signed in on, so signing in on one doesn't sign you in on another.

- Domain ownership is proven with a TXT record that stays in place
- DNS checks use secure DNS-over-HTTPS to prevent spoofing
- HTTPS certificates are set up automatically

> **See also:** [Branding & Email](../settings/branding#custom-domains) for setting up custom domains · [Policies & Auditing](./policies) for configuring security policies
