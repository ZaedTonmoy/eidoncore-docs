---
title: "Onboarding System"
description: "Four unified onboarding surfaces: First-run welcome, role-aware Getting Started setup guide, contextual page tours (19 modules × 5 role groups), and post-acceptance project kickoff."
---

Eidoncore features a comprehensive onboarding architecture designed to guide every user—from agency founders and accountants to project managers, contractors, and client stakeholders—toward rapid platform proficiency. 

All four onboarding surfaces share a unified design language, per-member state persistence, and full multilingual localization across English, Spanish, French, German, Japanese, and Bengali.

---

## The Four Onboarding Surfaces

```mermaid
graph TD
    A["New User Login"] --> B["1. First-Run Welcome Dialog"]
    B --> C["Take a Quick Tour"]
    B --> D["Open Setup Guide"]
    B --> E["Explore on My Own"]
    F["Header Launcher & Menu"] --> G["2. Getting Started Setup Guide"]
    G --> H["Sectioned Checklist & Auto-Detection"]
    G --> I["Guided Tours Replay Grid"]
    J["Module Navigation"] --> K["3. Contextual Page Tours (19 Modules)"]
    K --> L["Interactive Spotlights & Overlays"]
    M["Proposal Acceptance & Deposit"] --> N["4. Project Kickoff Celebration"]
    N --> O["5-Step Workspace Tour"]
```

| Surface | Location | Target Audience | Primary Function |
|---------|----------|-----------------|------------------|
| **1. First-Run Welcome** | `/dashboard` | New users on first workspace visit | Role-aware greeting, 3 value-delivery highlights, and 1-click launch into the setup guide or dashboard tour. |
| **2. Getting Started Guide** | Header launcher ring (`done/total`) & Account menu | All active workspace members | Sectioned, role-specific checklist with server-side progress auto-detection, "Show me" interactive tour links, and manual Done/Skip controls. |
| **3. Contextual Page Tours** | First visit to any of 19 supported modules | Role groups encountering new features | Intro card (outline & duration) followed by 1–5 anchored spotlight steps with keyboard navigation and focus trapping. |
| **4. Project Kickoff** | `/projects/[id]?welcome=true` | Client users upon accepting a proposal | Post-deposit celebration card with project scope summary and a guided 5-step workspace walkthrough. |

---

## 1. First-Run Welcome Dialog

The **Welcome Dialog** appears immediately when a user visits `/dashboard` for the first time in an agency workspace:

<Steps>
<Step title="Role-Aware Orientation" icon="user-check">
Greets you by name with your specific workspace role, establishing clear expectations for your permissions and capabilities.
</Step>
<Step title="Core Highlights" icon="sparkles">
Presents 3 immediate high-value actions you can perform in the workspace (e.g., agency owners see branding and invoicing; team members see personal task queues and time tracking).
</Step>
<Step title="Flexible Next Steps" icon="compass">
Choose how you want to proceed:
- **"Open setup guide"**: Launches the comprehensive Getting Started drawer.
- **"Take a quick tour"**: Launches the interactive 5-step dashboard tour.
- **"Explore on my own"**: Dismisses the dialog with a 10-minute cooldown before any automated contextual tour prompts.
</Step>
</Steps>

---

## 2. Getting Started Setup Guide

The **Getting Started Guide** is an intelligent, persistent slide-out panel accessible anytime by clicking the **progress ring** (`done/total`) in the top navigation header or via **Account Menu → Getting Started**.

```
Header Launcher ───▶ [ 5/12 Complete ] ───▶ Setup Guide Panel
                                               ├── Progress Ring & Minutes Remaining
                                               ├── 10 Organized Functional Sections
                                               ├── Plan Gating & Upgrade Actions
                                               └── "Guided Tours" Replay Grid
```

### Role-Specific Checklists

Checklists are curated specifically for five distinct role groups:

<Tabs>
<Tab title="Agency Owner" icon="crown">

The founder and executive checklist covers full business setup, client acquisition, and operations:

| Section | Step Item | Key Action | Auto-Detected When |
|---------|-----------|------------|-------------------|
| **Setup** | `profile` | Customize profile & avatar | Profile name or avatar updated |
| **Setup** | `secure_account` | Enable two-factor authentication (2FA) | Two-factor auth activated |
| **Workspace** | `brand` | Upload logo, colors, and favicon | Custom branding saved |
| **Workspace** | `custom_domain`* | Connect custom domain or subdomain | Domain record verified |
| **Team** | `invite_team` | Invite colleagues to workspace | First team member invited |
| **Clients** | `add_client` | Create first client organization | Client organization created |
| **Clients** | `invite_client` | Invite client contact to portal | Portal user contact linked |
| **Work** | `create_service` | Publish service to catalog | First service created |
| **Work** | `create_project` | Launch your first project | Project created |
| **Work** | `add_task` | Create project deliverable tasks | First task created |
| **Money** | `send_proposal` | Issue a client proposal | Proposal created & sent |
| **Money** | `connect_stripe` | Connect Stripe for payments | Stripe account connected |
| **Money** | `send_invoice` | Generate and dispatch invoice | First invoice issued |
| **Support** | `support_desk`* | Configure support ticket desk | Support settings configured |
| **Scale** | `create_automation`* | Set up automated workflow rule | Automation rule created |
| **Scale** | `capture_email`* | Connect Gmail add-on or capture inbox | Inbound email link created |
| **Scale** | `support_inbox`* | Set up inbound support mailbox | Support mailbox registered |

*\* Optional items that do not block overall completion status.*

</Tab>
<Tab title="Agency Staff & PM" icon="briefcase">

Designed for project managers and operational administrators:

- **Setup**: Customize personal profile and activate 2FA security.
- **Clients**: Explore CRM client directory and portfolio relationships.
- **Work**: Create client projects and assign deliverable tasks.
- **Team**: Invite team members and inspect team workload balancing.
- **Money**: Draft client proposals for review.
- **Support**: Triage inbound support tickets and manage resolution queues.
- **Collaboration**: Say hello in team messaging channels.

</Tab>
<Tab title="Accountant" icon="dollar-sign">

Focused on billing workflows, receivables, and tax compliance:

- **Setup**: Profile setup and 2FA authentication.
- **Money**: Review centralized Billing Hub (`/billing`), issue draft invoices, record manual payments, and configure auto-renewing subscriptions.
- **Insights**: Explore agency financial reports, revenue forecasting, and client payment health standing.
- **Work**: Set up email capture for invoice receipts.

</Tab>
<Tab title="Team Member" icon="user">

Focused on personal execution, time tracking, and collaboration:

- **Setup**: Profile customization and 2FA authentication.
- **Work**: Review **My Tasks** queue, inspect assigned projects, log billable time with the global timer, and comment on task deliverables.
- **Collaboration**: Post updates in project messaging channels.
- **Tools**: Connect the Gmail add-on or browser extension to capture client tasks.

</Tab>
<Tab title="Client User" icon="building">

Tailored for client stakeholders using the Organization Portal:

- **Setup**: Profile customization and security settings.
- **Deliverables**: View active projects, milestones, and deliverable statuses.
- **Collaboration**: Submit task requests, review milestones, and chat with the agency project lead.
- **Support**: Submit support tickets or report urgent issues.
- **Finances**: Review billing history, view receipts, and pay outstanding invoices via Stripe.
- **Email**: Submit requests directly via client email forwarding.

</Tab>
</Tabs>

### Automated Progress Detection

You never need to manually check off steps. Eidoncore executes non-blocking, multi-tenant scoped existence queries in the background:
- Actions taken anywhere in the app (e.g., inviting a member, creating an invoice, connecting Stripe) are **instantly marked complete**.
- Manual **Done** and **Skip** actions are available for optional preferences.
- Plan-gated items (such as automations or custom domains) display an **Upgrade** badge for agency owners and are hidden for restricted roles.
- When all required items are finished, a **"You're all set!"** card activates with a **Finish Setup** button that triggers a celebration and dispatches an official completion notification.

---

## 3. Contextual Page Tours

When you visit a feature page for the first time, a non-intrusive **Contextual Page Tour** provides an interactive walkthrough of key controls and layouts:

```mermaid
graph LR
    A["Visit Module Page"] --> B["Check Seen Status"]
    B -->|Unseen| C["Intro Card (Duration & Summary)"]
    C --> D["Anchored Spotlight Step 1"]
    D --> E["Spotlight Step 2"]
    E --> F["Complete / Marked Seen"]
    B -->|Seen| G["Tour Idle / Available in Replay Grid"]
```

### Tour Features & Interaction Rules

- **Introductory Card**: Displays the module title, an outline of what will be covered, and estimated completion time (typically 30–60 seconds).
- **Target Spotlights**: Dynamically illuminates active UI components (e.g., view switchers, action toolbars, AI drawers) with an anchored callout card and arrow caret.
- **Smart Target Skipping**: If a target is hidden due to permissions or plan limits, the tour gracefully skips the step without interrupting flow.
- **Mobile Responsive**: On screens ≤640px, tour cards seamlessly transition into a docked bottom sheet to avoid obscuring mobile controls.
- **Keyboard & Focus Navigation**: Full support for `Tab`, `Shift+Tab`, `Arrow Keys`, and `Escape` dismissal, with strict focus traps to maintain accessibility.

### Supported Module Tours (19 Modules × 5 Role Groups)

| Module Key | Navigation Route | Primary Tour Focus |
|------------|------------------|-------------------|
| `dashboard` | `/dashboard` | Command band, subsystem board, personal launch window, and KPI grids |
| `organizations` | `/clients` | Client directory, CRM pipeline stages, and organization creation |
| `projects` | `/projects` | AI delivery strip, KPI metrics bar, view switchers (Card/Table/Board) |
| `project_workspace` | `/projects/[id]` | Overview tab, milestone timeline, deliverable docs, and file requests |
| `tasks` | `/tasks` | List/Board/Workload views, quick-add task composer, and task drawers |
| `invoices` | `/invoices` | Invoice creation, Stripe sync status, tax exports, and client pay links |
| `billing` | `/billing` | Centralized Billing Hub, receivables aging, subscriptions, and activities |
| `proposals` | `/proposals` | Block-based proposal builder, pipeline board, and e-signatures |
| `automations` | `/automations` | Trigger categories, nested condition builders, and action recipes |
| `files` | `/files` | Agency file manager, virtual folders, quota bars, and lightboxes |
| `intake_forms` | `/intake-forms` | Multi-page form builder, conditional logic, and service linking |
| `messages` | `/messages` | Channel navigation, slash entity mentions, and Channel Info Drawer |
| `offerings` | `/offerings` | Service catalog builder, pricing packages, and digital deliverables |
| `team` | `/team` | Directory, capacity timeline, workload benchmark, and invitations |
| `members` | `/members` | Client contact directory and portal invitation management |
| `tickets` | `/tickets` | Support desk queues, AI reply drafting, and SLA indicators |
| `reports` | `/reports` | Financial performance, delivery utilization, and client growth reports |
| `settings` | `/settings` | Agency branding, domains, email SMTP, roles, and security |
| `bug_reports` | `/bug-reports` | System diagnostics and user feedback submission |

---

## 4. Post-Acceptance Project Kickoff

When a client accepts an online proposal (and completes any required upfront deposit via Stripe), they are redirected directly to `/projects/[id]?welcome=true`:

<Columns cols="2">
<Card title="Project Launched Celebration" icon="party-popper">
A vibrant celebration modal acknowledging the proposal sign-off, displaying client name, deposit receipt confirmation, budget summary, and initial project status.
</Card>
<Card title="5-Step Workspace Tour" icon="compass">
An automated interactive tour switching through the project's core workspace tabs: **Overview**, **Deliverable Tasks**, **Documents & Files**, **Milestone Timeline**, and **Agency Team Contacts**.
</Card>
</Columns>

---

## Managing Tours & Replay Controls

You retain total control over your onboarding experience:

<Tabs>
<Tab title="From the Account Menu" icon="user">

- Click your user avatar in the top right.
- Select **"Getting started"** to reopen the setup guide at any time, restoring it even if previously dismissed.

</Tab>
<Tab title="From Profile Settings" icon="sliders">

Navigate to **Settings → Profile → Guided Walkthroughs**:
- **Progress Counter**: View total module tours completed out of 19.
- **Reset All Page Tours**: Clears your tour history, first-run welcome record, and checklist marks so you can experience all walkthroughs afresh.
- **Pause / Re-Enable Tours**: Temporarily suppress automatic tour popups while keeping on-demand replays active.

</Tab>
<Tab title="From the Setup Guide Drawer" icon="layout">

- Expand the **"Guided Tours"** grid at the bottom of the setup guide to replay any individual module tour on demand with a single click.

</Tab>
</Tabs>

---

## Related References

<Columns cols="2">
<Card title="Getting Started Tutorial" icon="book-open" href="/getting-started">
Step-by-step registration, workspace setup, and first login guide.
</Card>
<Card title="Mission Control Dashboard" icon="layout" href="/dashboard">
Learn about the Executive Mission Control deck, Staff My Day, and Client Portal.
</Card>
<Card title="Keyboard Shortcuts" icon="command" href="/keyboard-shortcuts">
Boost your productivity with global hotkeys and navigation shortcuts.
</Card>
<Card title="Roles & Permissions" icon="shield" href="/settings/roles">
Explore permission mappings and access levels across all 5 built-in roles.
</Card>
</Columns>
