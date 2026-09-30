---
title: "Team Management"
description: "Invite team members, assign built-in or custom roles with granular permissions, and monitor workload across your agency."
---

Invite colleagues to your agency workspace, assign roles with specific permissions, and monitor your team's workload.

---

## Inviting Team Members

### How to Invite

Navigate to **Team** in the sidebar and click **"Invite Member"**.

<Steps>
<Step title="Enter details" icon="user-plus">
Enter the team member's **email address** and **name**
</Step>
<Step title="Select a role" icon="shield">
Choose a **role** (Owner, Admin, Project Manager, Accountant, or Team Member — or a custom role)
</Step>
<Step title="Send the invite" icon="send">
Click **Send Invite** — the invited user receives a branded email with a link to set their password and join your workspace
</Step>
</Steps>

> If the invited user already has an account with another workspace, they can log in with their existing password.

### Member Details

When inviting or editing a team member, you can optionally set:

| Field | Purpose |
|-------|---------|
| **Department** | Categorize by team (e.g., Design, Engineering, Marketing) |
| **Employment Type** | Full-time, Contractor, or Intern |

These are displayed on member profiles and can be used for filtering on the team page.

### Invite Management

- **Resend** invites to pending members
- **Cancel** pending invites
- Pending members can be filtered and tracked on the Team page
- Agency owners are notified when an invite is sent

---

## Built-In Roles

| Role | Best For | Access Level |
|------|----------|-------------|
| **Owner** | Agency founder / principal | Full access to everything including billing, plans, and team management |
| **Admin** | Operations managers | Full operational access — settings, branding, team, projects, invoices |
| **Project Manager** | Client-facing project leads | Manages projects, tasks, team assignments, client organizations |
| **Accountant** | Finance team | Manages invoices, payments, billing, financial reports |
| **Team Member** | Individual contributors | Works on assigned tasks, logs time, manages their own work |

### Role Comparison

| Capability | Owner | Admin | PM | Accountant | Team Member |
|-----------|:-----:|:-----:|:--:|:----------:|:-----------:|
| View Dashboard (Executive) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Manage Projects | ✓ | ✓ | ✓ | ✗ | ✗ |
| Manage Tasks | ✓ | ✓ | ✓ | ✗ | Own only |
| View/Create Invoices | ✓ | ✓ | ✓ | ✓ | Create only |
| Manage Billing & Plans | ✓ | ✗ | ✗ | ✗ | ✗ |
| Manage Team | ✓ | ✓ | ✓ | ✗ | ✗ |
| Manage Settings | ✓ | ✓ | Partial | ✗ | ✗ |
| Manage Branding | ✓ | ✓ | ✗ | ✗ | ✗ |
| Manage Roles & Permissions | ✓ | ✓ | ✗ | ✗ | ✗ |
| View Reports | ✓ | ✓ | ✓ | ✓ | ✗ |
| Manage Automations | ✓ | ✓ | ✗ | ✗ | ✗ |
| Manage Services | ✓ | ✓ | ✓ | ✗ | ✗ |
| View Clients | ✓ | ✓ | ✓ | ✓ | ✗ |
| Messaging | ✓ | ✓ | ✓ | ✓ | ✓ |

---

## Custom Roles

Create custom roles tailored to your agency's needs:

1. Go to **Settings → Agency → Roles & Permissions**
2. Click **"Create Role"**
3. Name the role and toggle individual permissions on/off

### Available Permissions

Permissions are organized by feature area:

<ExpandableGroup>
<Expandable title="Projects & Tasks">

| Area | Permissions |
|------|------------|
| **Projects** | View, Create, Edit, Delete, Archive, Manage Members, Manage Docs |
| **Tasks** | View, Create, Edit, Delete, Manage Labels |

</Expandable>
<Expandable title="Finance">

| Area | Permissions |
|------|------------|
| **Invoices** | View, Create, Edit, Send, Void, Delete, Record Payment, Bad Debt, Refund |

</Expandable>
<Expandable title="People & Communication">

| Area | Permissions |
|------|------------|
| **Team** | View, Manage |
| **Clients** | View, Create, Edit, Delete |
| **Messaging** | View, Send, Delete Any, Manage Channels, Browse All Channels |

</Expandable>
<Expandable title="Services & Automation">

| Area | Permissions |
|------|------------|
| **Services** | View, Create, Edit, Delete, Manage Access, Manage Templates |
| **Automations** | View, Create, Edit, Delete |

</Expandable>
<Expandable title="Settings & Data">

| Area | Permissions |
|------|------------|
| **Reports** | View, Export |
| **Settings** | Manage Organization Settings, Manage Branding, Manage Roles, Manage Domains, Manage Plan |
| **Files** | Upload, Delete, Manage |
| **Time Tracking** | Log Time, Manage All Entries |

</Expandable>
</ExpandableGroup>

Custom roles cannot be deleted if any team members are currently assigned to them.

<Callout kind="info" collapsed="true" title="About Internal Comments">
The Comments permission includes a special **View Internal** sub-permission. Roles with this enabled can see internal comments on projects, tasks, clients, and invoices. Client roles (Organization Owner/Member) never have this permission.
</Callout>

---

## Managing Members

### Changing Roles

Administrators can change a member's role at any time. The affected user receives a notification showing their old and new role.

### Removing Members

Remove team members who no longer need access:

- The removed member and all agency owners are notified
- Agency owners cannot be removed — they must transfer ownership first

### Account Deletion

Team members can request their own account deletion:

- A **7-day grace period** applies before the account is actually deleted
- Agency owners must transfer ownership before deleting their account

---

---

## Team Workspace Views

The **Team** workspace (`/team`) provides four purpose-built views switched from an accessible tab bar:

<Tabs>
<Tab title="Directory" icon="users">

The team directory lists all active agency staff with comprehensive filtering and sorting:
- **Card / List View**: Switch between visual profile cards or compact data rows with a single click.
- **Search & Filters**: Instant search across names, emails, roles, and departments, with multi-select status filters.
- **Sorting Options**: Sort by Name, Active Workload, Overdue Workload, or Date Joined.
- **Member Drawer**: Click any member to open a 420px slide-out drawer with task metrics, logged hours, project assignments, and direct profile actions.

</Tab>
<Tab title="Workload" icon="activity">

The workload view gives managers transparent visibility into team task distribution:
- **Task Volume Bars**: Displays active tasks categorized by status (To Do, In Progress, In Review).
- **10-Task Benchmark**: Tasks are benchmarked against an explicit 10-task reference point (`activeTasks / 10`) to highlight volume density.
- **Estimated Effort Tracking**: Pairs task counts with transparent estimated effort (`estimatedHours`, `estimatedTasksCount`, `unestimatedTasksCount`). When tasks lack estimates, "Effort unestimated" is clearly flagged so disparate tasks are never confused with identical capacity.
- **Deadlines & Overdue**: Flags overdue tasks and upcoming deadlines within the next 7 days.

</Tab>
<Tab title="Capacity & Timeline" icon="calendar">

An interactive **resource scheduling and bandwidth management matrix** for agency resource planners:

- **Weekly Capacity Baseline**: Tracks standard weekly hours per member (`weeklyCapacityHours`, default: 40h/week = 8h/weekday). Managers can customize capacity (e.g., 32h for 4-day workweeks or 20h for part-time staff).
- **Scheduled Allocations**: Schedule project deliverables and task commitments across 1-week, 2-week, or 4-week time windows (`team.createAllocation`).
- **Daily Booked Hours**: Automatically calculates planned hours per working day (excluding weekends).
- **Bandwidth Utilization Tiers**:
  - **Available** (&lt;60%): Open bandwidth; ready to accept new project deliverables.
  - **Optimal** (60%–100%): Healthy workload balance; meeting delivery commitments.
  - **Overloaded** (&gt;100%): Overallocation warning; triggers visual caution badges for burnout prevention.

</Tab>
<Tab title="Invitations" icon="mail">

Dedicated queue for tracking pending onboarding invitations:
- View invite dispatch date and recipient email.
- Resend branded onboarding invitations with 1 click.
- Revoke or cancel pending invitations before activation.

</Tab>
</Tabs>

---

## Member Profiles & Drawers

Clicking on any team member opens their linkable profile drawer (`?member=<userId>`):

| Section | What It Shows |
|---------|--------------|
| **Identity** | Name, email, avatar, role, department, employment type |
| **Status** | Active, Invited, or Suspended — with join date and last active |
| **Work Metrics** | Total tasks assigned, completed, overdue, and completion rate |
| **Capacity & Hours** | Weekly capacity baseline, scheduled allocations, and logged billable time |
| **Active Projects** | Projects where the member is currently an assigned collaborator |
| **Recent Activity** | Real-time audit trail of actions taken by this member |

<Callout kind="info" title="Per-Workspace Profiles">
If a user belongs to multiple agency workspaces, they can set a different display name and avatar for each. This guarantees strict tenant isolation—for example, a contractor collaborating with multiple agencies maintains distinct identities.
</Callout>

### Member Status Lifecycle

| Status | Meaning |
|--------|---------|
| **Invited** | Invite sent, waiting for the member to log in |
| **Active** | Member has logged in and is actively working |
| **Suspended** | Temporarily deactivated — can be re-activated |

> Suspended members cannot log in, but their historical tasks, comments, and time entries remain preserved.

---

## Team AI Assistant & Onboarding Briefs

Agency managers with AI Copilot access can launch the **Team AI Assistant** (`TeamAiBrief`) directly from the team companion column:

<Columns cols="3">
<Card title="Role Responsibilities" icon="briefcase">
Generate clean, scope-aligned role descriptions and deliverable expectations tailored to the member's department and title.
</Card>
<Card title="First-Week Onboarding" icon="check-square">
Generate a tailored 5-day onboarding checklist with workspace setup, project intros, and initial shadowing milestones.
</Card>
<Card title="Handoff Checklists" icon="share-2">
Generate comprehensive handoff checklists when members transition between projects or take planned leave.
</Card>
</Columns>

<Callout kind="info">
Prompts are loaded into the AI Copilot composer for user review before execution. Eidoncore never mutates business records or reassigns tasks without explicit manager confirmation.
</Callout>

---

## Notifications

| Event | Who Gets Notified |
|-------|------------------|
| Team member invited | All agency owners |
| Invite accepted (welcome) | Newly joined member |
| Invite reminder resent | Invited user |
| Role changed | Affected user |
| Member removed | Removed user + agency owners |

> **See also:** [Settings](./settings/overview) for notification preferences · [Projects](./projects#project-team-members) for project-level team management
