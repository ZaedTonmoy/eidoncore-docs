---
title: "Getting Started"
description: "Create your agency workspace, verify your email, complete onboarding, and navigate your first dashboard login."
---

Get your agency workspace up and running in minutes. This guide walks you through account creation, your first login, and understanding your dashboard.

---

## Creating Your Agency Workspace

### Registration
<Steps>
<Step title="Visit the registration page" icon="globe">
Go to `register.eidoncore.com`
</Step>
<Step title="Set up your workspace" icon="building">
Enter your **agency name** and choose a **workspace URL** (e.g., `myagency.eidoncore.com`). URLs must be 3–63 characters, lowercase letters, numbers, and hyphens only. Availability is checked in real time.
</Step>
<Step title="Create your account" icon="user-plus">
Enter your **name**, **email**, and **password** (minimum 8 characters with at least one uppercase letter, one lowercase letter, and one digit). Click **Create Account**.
</Step>
</Steps>

Your workspace subdomain is provisioned automatically — no DNS setup required.

### Email Verification
<Steps>
<Step title="Check your inbox" icon="mail">
A confirmation email is sent to your registration address
</Step>
<Step title="Click the verification link" icon="check-circle">
The link is valid for 24 hours. You'll be redirected to your workspace login page.
</Step>
<Step title="Sign in" icon="log-in">
Use the email and password you chose during registration
</Step>
</Steps>
<Callout kind="tip">
Didn't receive the email? Click **"Resend verification email"** on the confirmation screen.
</Callout>
<Callout kind="alert">
Accounts that are not verified within 7 days of registration are automatically removed.
</Callout>

### Onboarding Questionnaire

After registration (before email verification), you'll complete a quick 5-step questionnaire:

| Step | Question |
|------|----------|
| 1 | How large is your team? |
| 2 | What type of agency are you? |
| 3 | Have you used similar tools? |
| 4 | Which tools? *(only if you answered yes)* |
| 5 | How did you hear about us? |

All steps include a "Prefer not to say" option. Your answers help us tailor the platform to your needs.

### Free Trial
<Callout kind="success">
Every new workspace starts with a **14-day free trial** of the Pro plan. You'll get full access to Pro features — no credit card required. When the trial ends, your workspace downgrades to the Free plan unless you subscribe.
</Callout>

> **See also:** [Settings](./settings/billing#plans--billing) for plan details and pricing

---

## Onboarding & Setup Guide

When you log in for the first time, Eidoncore welcomes you with a multi-surface onboarding experience:

<Steps>
<Step title="First-Run Welcome Dialog" icon="sparkles">
A role-aware greeting outlining key capabilities and offering an immediate quick tour or setup guide launch.
</Step>
<Step title="Header Progress Ring" icon="check-circle">
A persistent launcher in the top header tracking completed steps (`done/total`) with auto-detected progress across 10 structured sections.
</Step>
<Step title="Contextual Page Tours" icon="compass">
Interactive spotlight walkthroughs on your first visit to any of 19 workspace modules.
</Step>
</Steps>

<Callout kind="info">
Progress is **auto-detected**: when you complete an action (e.g., invite a team member, create a project, connect Stripe), the step automatically marks complete. You can access the guide anytime from the header ring or the account menu.
</Callout>

> **See also:** [Onboarding](./onboarding) for the full guide across all role groups and module tours

---

## Your First Login

### Logging In

Navigate to your workspace URL (`yourslug.eidoncore.com`) and sign in with the email and password you used during registration.
<Callout kind="tip">
If your agency uses a **custom domain** (e.g., `app.myagency.com`), use that URL instead.
</Callout>

### Finding Your Workspace

If you can't remember your workspace URL, visit the login page and use the **"Find your workspace"** link. Enter the email you registered with to locate your workspace.

### Forgot Password

Click **"Forgot password?"** on the login page. You'll receive a branded email with a password reset link (valid for 1 hour).
<Callout kind="info">
For security, you can only request 3 resets per 10 minutes. Password requirements: minimum 8 characters with at least one uppercase letter, one lowercase letter, and one digit.
</Callout>

---

## Understanding Your Dashboard

Your dashboard is built on the **Mission Ops** framework, adapting to your role and effective permissions:

<Tabs>
<Tab title="Executive Mission Control" icon="crown">

**For Owners, Admins, and Financial Leaders** — A compact dark command deck monitoring operational vitals:

| Component | What It Shows |
|-----------|--------------|
| **Command Band** | Master status summary line (`ALL SYSTEMS NOMINAL` or active anomaly counts), Mission Clock (local + UTC), elapsed reporting window, and `OpsLive` sync pill |
| **Subsystem Status Board** | 5 real-time telemetry cells (**FINANCE**, **DELIVERY**, **CLIENTS**, **SUPPORT**, **AUTOMATION**) with live health states and mini-trend sparklines |
| **Revenue PFDs** | Calibrated flight displays for total revenue, month-end projection, pacing bar, and recurring revenue (MRR/ARR) with Renewal Watch |
| **SYS & Master Caution** | Centralized attention queue surfacing overdue items, failed automations, and AI Operational Health Pulse diagnostics |
| **DLV & Flight Plan** | Active project portfolio velocity, milestone roadmap progress, and sprint throughput |
| **CRW & COM** | Team workload distribution benchmark and support comms ticket queue |

<Callout kind="tip">
Clicking any headline revenue or invoice reading opens a deep breakdown modal with granular transaction audit trails.
</Callout>

The dashboard also features a **daily motivational quote** rotating every 24 hours across 345 curated perspectives.
</Tab>
<Tab title="Staff My Day" icon="user">

**For Team Members & Project Managers** — An execution-first cockpit:

- **Prime Objective**: Prominent card highlighting your top active task with 1-click timer launch.
- **7-Day Launch Window**: Chronological timeline of upcoming task and milestone deadlines.
- **Searchable Work Queue**: Filterable assignment list across To Do, In Progress, and In Review.
- **Work-in-Motion Companion**: Sidebar tracking active timer, recent completions, assigned support tickets, and unread mentions.

<Callout kind="info">
Project Managers can toggle between Staff My Day and the permitted **Management Overview** (`/dashboard?view=management`) anytime.
</Callout>
</Tab>
<Tab title="Client Organization Portal" icon="building">

**For Client Stakeholders** — A clean, deliverable-focused portal:

- **Mission Status Band**: Overall project completion rate and next-delivery countdown timer.
- **Project Workspace Navigator**: Milestone roadmap progression and completed phases.
- **Next Steps & Approvals**: Deliverables awaiting sign-off, open file requests, and unsigned proposals.
- **Team Notes & Agenda**: Announcements and meeting schedules published by your agency team.
- **Account & Invoices**: Unpaid balance summary with 1-click Stripe online payments.
</Tab>
</Tabs>

---

## Understanding Roles

Eidoncore has two categories of users:
<Tabs>
<Tab title="Agency Staff" icon="briefcase">

| Role | What They Can Do |
|------|-----------------|
| **Owner** | Full access to everything. Manages billing, plan, and team roles |
| **Admin** | Full operational access — settings, branding, team management |
| **Project Manager** | Manages projects, tasks, and team assignments |
| **Accountant** | Manages invoices, payments, and financial reports |
| **Team Member** | Works on assigned tasks, logs time, manages their own work |
</Tab>
<Tab title="Client Users" icon="users">

| Role | What They Can Do |
|------|-----------------|
| **Organization Owner** | Full client portal access — projects, tasks, invoices, services, reports, and member management |
| **Organization Admin** | Projects, tasks, invoices, and documents — no member management |
| **Organization Member** | Project work only — tasks, comments, and statuses. No financial access |
</Tab>
</Tabs>

> **See also:** [Team Management](./team) for inviting staff · [Clients](./clients/overview) for setting up client portal access · [Client Portal](./client-portal/overview) for what clients see

---

## Next Steps

Now that you're set up, explore these key features:
<Columns cols="2">
<Card title="Customize your branding" icon="palette" href="/settings#agency-branding">
Add your logo, colors, and fonts
</Card>
<Card title="Invite your team" icon="user-plus" href="/team#inviting-team-members">
Bring your colleagues on board
</Card>
<Card title="Create your first project" icon="briefcase" href="/projects#creating-a-project">
Start managing work
</Card>
<Card title="Add a client" icon="users" href="/clients#adding-a-client">
Set up your first client organization
</Card>
<Card title="Set up email" icon="mail" href="/settings#email-smtp-setup">
Configure email for notifications and invoices
</Card>
<Card title="Start a conversation" icon="message-circle" href="/messaging">
Chat with your team or clients in real time
</Card>
</Columns>
