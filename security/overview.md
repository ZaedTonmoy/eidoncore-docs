---
title: "Security Basics"
description: "Learn about data encryption, two-factor authentication setup, and session management."
---

EidonCore is built with security at every layer. This guide covers the security features available to you and your team.

---

## Data Protection & Encryption

### Encryption at Rest

Sensitive data is protected before it is stored:

| Data | Protection |
|------|-----------|
| **Passwords** | Stored only as a one-way hash (they can't be read back) |
| **2FA recovery codes** | Stored only as a one-way hash |
| **2FA secrets, mail server passwords and connected-app tokens** | Encrypted |

Data exports never include passwords, 2FA secrets, recovery codes, sessions or tokens.

### Encryption in Transit

All connections use **HTTPS/TLS**, including [custom domains](../settings/branding#custom-domains), so data is encrypted between your browser and the platform at all times.

### Your Password Is Per Workspace

If you belong to more than one workspace with the same email address, each workspace has its **own password and its own 2FA**. Changing or resetting your password in one workspace doesn't change it anywhere else.

---

## Two-Factor Authentication (2FA)

Add an extra layer of security to your account using an authenticator app.

### Setting Up 2FA

<Steps>
<Step title="Open security settings" icon="settings">
Go to **Settings › Account › Security**.
</Step>
<Step title="Enable 2FA" icon="shield">
Click **Enable Two-Factor Authentication**.
</Step>
<Step title="Scan the QR code" icon="smartphone">
Scan the QR code with your authenticator app (Google Authenticator, Authy, 1Password, etc.), or enter the key shown manually.
</Step>
<Step title="Verify" icon="check-circle">
Enter the 6-digit code from your app **and your password for this workspace**, then click **Verify & Enable**.
</Step>
<Step title="Save recovery codes" icon="key">
Save your **8 recovery codes** somewhere safe. They are shown only once.
</Step>
</Steps>

```mermaid
graph LR
    A["Security Settings"] --> B["Enable 2FA"]
    B --> C["Scan QR Code"]
    C --> D["Enter Code + Password"]
    D --> E["Save Recovery Codes"]
    E --> F["✅ 2FA Active"]
```

Turning on 2FA signs out your other sessions.

### Using 2FA

After setup, you'll be asked for a 6-digit code from your authenticator app each time you sign in. Each code works only once.

### Too Many Wrong Codes

After **10 wrong codes within 24 hours**, authenticator codes are refused for a while and you get a security alert. You can still sign in with a **recovery code**. Signing in successfully clears the count.

### Recovery Codes

If you lose access to your authenticator app, sign in with one of your recovery codes. Each code can be used only once. To get a new set, click **Regenerate Backup Codes** in **Settings › Account › Security**; you may be asked to confirm your password first, and your previous codes stop working.

### Disabling 2FA

Disable 2FA in **Settings › Account › Security**. You'll need to enter your password and a code from your authenticator app, or a recovery code.

### Agency-Wide 2FA

On Enterprise, owners can **require everyone**, including client portal users, to use 2FA:

1. Go to **Settings › Agency › Security** and stay on the **Policies** tab
2. Under **Enforce Two-Factor Authentication**, click **Enable**

People without 2FA are asked to set it up before they can continue. The page shows how many members already use 2FA and lists each member's status.

> Note: You must have 2FA enabled yourself before requiring it for others.

---

## Session Management

### Viewing Active Sessions

Under **Settings › Account › Security › Active Sessions**, you can see the browsers signed in to this workspace in the last few hours:

| Information | What It Shows |
|------------|--------------|
| **Device** | Desktop, mobile or tablet |
| **Browser** and **Operating System** | Which browser and system are being used |
| **Created** | When the session started |
| **Last Active** | When the session was last used |

Your current session is marked **This device**. A session marked **EidonCore support** is a support agent who signed in to help you. It can look but not change anything. Sign it out if you didn't ask for help.

### Signing Out Sessions

| Action | What It Does |
|--------|-------------|
| **Sign out** | Ends one session |
| **Sign out others** | Ends every session except this one, **including the phone app** |
| **Sign out all** | Ends every session, including this one and the phone app |

The phone app is signed out within a few seconds. This is useful if you suspect unauthorized access or signed in on a shared device.

### Session Timeouts

Sessions end after **4 hours** of inactivity by default. On Enterprise, owners can set stricter policies:

<Callout kind="info" collapsed="true" title="Configurable Timeout Policies">

| Policy | Options |
|--------|---------|
| **Idle Timeout** | No timeout, 30 minutes, 1, 2, 8 or 24 hours |
| **Max Session Lifetime** | No limit, 24 hours, 3, 7, 14 or 30 days |

See [Security Policies](./policies).

</Callout>

---

## Password Resets

Use **Forgot Password?** on the sign-in page to get a reset link by email. The link works for **1 hour** and resets your password **for that workspace only**.

When you reset your password:

- You're signed out everywhere in that workspace: browsers, the phone app, connected AI tools and add-ons
- A security alert is sent to you, so you'll know if someone else reset it
- A sign-in lockout from too many wrong passwords is lifted

---

## Security Alerts

You always get a security alert when any of the following happens. Security alerts can't be turned off in your notification preferences.

- Your password is changed or reset
- 2FA is turned on or off
- Authenticator codes are refused after too many wrong codes
- Someone signs in from a new device while you have other active sessions
- A phone app session is ended because its sign-in was reused

If you didn't do it, change your password and sign out your other sessions straight away.

---
