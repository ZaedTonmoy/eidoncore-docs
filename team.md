---
title: "Team Management"
description: "Invite team members, assign built-in or custom roles, manage seats and hourly rates, and plan workload and capacity."
---

Invite colleagues to your agency workspace, give them roles with the right permissions, and plan who works on what.

---

## Inviting Team Members

### How to Invite

Open **Team** in the sidebar and click **Invite member**.

<Steps>
<Step title="Enter details" icon="user-plus">
Enter their **First name**, **Last name** and **Work email**. **Department** is optional
</Step>
<Step title="Select a role" icon="shield">
Under **Workspace role**, choose a built-in role (Admin, Project Manager, Accountant or Agency Member) or one of your custom roles. You only see the roles you're allowed to give: only the owner can invite an **Admin**
</Step>
<Step title="Send the invitation" icon="send">
Click **Send invitation**. They get an email with a link to join your workspace. The link works for **7 days**
</Step>
</Steps>

> If the person already has an account in another workspace, they sign in with their existing password.

### Invitations

The **Invitations** tab lists everyone who hasn't joined yet, with when and by whom they were invited. You can resend an invitation with a fresh link (up to three times a day) or **Cancel invitation**. Each pending invitation holds a seat until it's accepted or cancelled.

---

## Seats

The Team page shows **[used] of [limit] seats**, with pending invitations included.

| Plan | Team seats | Client portal users |
|------|:----------:|:-------------------:|
| Free | 2 | 10 |
| Pro | 15 | Unlimited |
| Enterprise | Unlimited | Unlimited |

Seats count by role: agency roles take team seats, and client portal roles take portal seats, never team seats. If someone's role changes, their seat moves with it.

### When the Team Is Over Its Seats

If more people are on the team than your plan includes, for example after a downgrade, new invitations can't be sent. After **14 days**, the newest active members above the limit are paused and marked **Paused: no seat**. They stay on the team but can't sign in. When a seat frees up, by removing someone or adding seats in **Settings › Plan & Billing**, they come back automatically, longest-paused first.

Suspending someone keeps their seat. Only removing a member frees one.

---

## Built-In Roles

| Role | Best For | Access |
|------|----------|--------|
| **Agency Owner** | Agency founder | Everything, including plan, billing and ownership |
| **Admin** | Operations managers | Everything in the workspace |
| **Project Manager** | Client-facing project leads | Organizations, all projects and tasks, proposals, tickets and services |
| **Accountant** | Finance team | Invoices, payments, finance, plan and billing, reports and expenses |
| **Agency Member** | Individual contributors | Their assigned projects and tasks, files, comments, messages and tickets |

### Role Comparison

| Capability | Owner | Admin | PM | Accountant | Agency Member |
|-----------|:-----:|:-----:|:--:|:----------:|:-------------:|
| View organizations | ✓ | ✓ | ✓ | ✓ | ✗ |
| Create and edit organizations | ✓ | ✓ | ✓ | ✗ | ✗ |
| Client credentials vault | ✓ | ✓ | ✓ | ✗ | ✗ |
| Manage projects | ✓ | ✓ | ✓ | ✗ | Assigned only |
| Manage tasks | ✓ | ✓ | ✓ | ✗ | Assigned only |
| Invoices | ✓ | ✓ | Create only | ✓ | Create only |
| Plan & billing | ✓ | ✓ | ✗ | ✓ | ✗ |
| Manage team | ✓ | ✓ | ✗ | ✗ | ✗ |
| Settings, branding, roles | ✓ | ✓ | ✗ | ✗ | ✗ |
| Expenses | ✓ | ✓ | View, create | ✓ | ✗ |
| Reports | ✓ | ✓ | ✓ | ✓ | ✗ |
| Automations | ✓ | ✓ | ✗ | ✗ | ✗ |
| Services | ✓ | ✓ | View | ✗ | ✗ |
| Proposals | ✓ | ✓ | View, create, edit | ✗ | ✗ |
| Tickets | ✓ | ✓ | ✓ | ✗ | View, create, reply |
| Messaging | ✓ | ✓ | ✓ | ✗ | ✓ |
| Files library | ✓ | ✓ | ✗ | ✗ | ✗ |
| Bug reports | ✓ | ✓ | ✓ | ✗ | ✗ |

Everyone who works on a project or task can still see and add its files. The **Files library** is the **Files** page, with every file in the workspace.

---

## Custom Roles

Create roles that fit your agency in **Settings › Team & roles › Roles & Permissions**. The page has two parts: **Agency Roles** for your team and **Organization Roles** for client portal users.

Custom roles are included on **Pro** (up to 5) and **Enterprise** (unlimited).

### Available Permissions

Permissions are grouped by area:

<ExpandableGroup>
<Expandable title="Agency & People">

| Area | Permissions |
|------|------------|
| **Agency & Account** | Manage Agency Settings, Branding, Domains, Integrations, Plan & Billing, Team Members; View Team; Manage Roles & Permissions; View Audit Log |
| **Organizations (CRM)** | View, Create, Edit, Delete; Manage Notes; Manage Credentials & Vault |
| **Messaging** | View, Send, Delete Any Message, Manage Channels, Browse All Channels |
| **Comments** | View, Create, Delete, View Internal Comments |

</Expandable>
<Expandable title="Delivery">

| Area | Permissions |
|------|------------|
| **Projects** | View, Create, Edit, Delete, Assign Members, Manage Docs, View All, View Assigned Only, Manage Templates, Approve Deliverables |
| **Tasks** | View, Create, Edit, Delete, Assign, Change Status, View All, View Assigned Only |
| **Services** | View, View All, Create, Edit, Delete, Assign to Organizations |
| **Tickets** | View, Create, Reply, Manage, Manage SLA |
| **Files & Documents** | View, Upload, Delete, Manage |

</Expandable>
<Expandable title="Money & Sales">

| Area | Permissions |
|------|------------|
| **Invoices & Finance** | View, Create, Edit, Send, Delete, Record Payment, Void, Issue Refunds, Mark Bad Debt, View Reports, Manage Billing |
| **Proposals** | View, Create, Edit, Send, Delete, Convert, View All, Manage Templates |
| **Expenses** | View, Create, Edit, Delete |

</Expandable>
<Expandable title="Insights & Tools">

| Area | Permissions |
|------|------------|
| **Reports & Analytics** | View, Export |
| **Automations** | View, Create, Edit, Delete, Run |
| **Email & Integrations** | Use Email Capture, Send Requests by Email, View Linked Emails, View Restricted Originals, View Organization Emails |
| **Bug Reports** | View, Create |

</Expandable>
</ExpandableGroup>

Custom roles can't be deleted while anyone is assigned to them.

<Callout kind="info" collapsed="true" title="About Internal Comments">
**View Internal Comments** lets a role see internal comments on projects, tasks and other records. Client portal roles never have it.
</Callout>

---

## The Team Page

**Team** has four tabs.

<Tabs>
<Tab title="Directory" icon="users">

Everyone on the team, as cards or a list:
- **Search** by name, email, role or department, and filter by department, role and status
- **Sort** by Name A–Z, Most active tasks, Most overdue or Recently added
- See when each person was last active: **Active now**, or for example **Active 2 hours ago**
- Click a member to open their profile panel
- A **Team note** for everyone: how your team works, where to find help, or what's important this week

</Tab>
<Tab title="Workload" icon="activity">

How work is spread across the team:
- Active tasks per person, by status, measured against a reference of 10 tasks (a task count, not hours)
- Estimated effort, with **Effort unestimated** when tasks have no estimate
- Overdue tasks and tasks **Due in 7 days**

</Tab>
<Tab title="Capacity & Timeline" icon="calendar">

Plan who is booked and who has room:
- View **1**, **2** or **4** weeks at a time, with **Team utilization**, **Booked**, **Over capacity** and **Room for more work**
- Each day is measured against the person's weekly capacity: **Has capacity** (under 60%), **Well booked** (60–100%) or **Overloaded** (over 100%)
- **Allocate time** books someone onto a project (or general work) and optionally a task, from a start to an end date, for a number of hours a day, with notes
- Set each person's **Weekly capacity**: Full time (40 h), Four-day week (32 h), Half time (20 h), Quarter time (10 h), or any whole number of hours from 1 to 168. A day is a fifth of the week

People who can manage the team make allocations and change capacity; others can view the timeline.

</Tab>
<Tab title="Invitations" icon="mail">

Everyone waiting to join, with resend and cancel. See [Invitations](#invitations).

</Tab>
</Tabs>

---

## Member Profiles

Click a team member to open their profile panel. It has three tabs: **Work**, **Details** and **Role & access**.

| Section | What It Shows |
|---------|--------------|
| **Status** | At the top: when they were last active, or Invited, Suspended or Paused: no seat |
| **Work** | Current, completed and overdue tasks, active projects, and recent activity |
| **Details** | Name, email, role, department, employment (Full time, Contractor or Intern), and when they joined and last signed in |
| **Hourly rates** | On the **Details** tab: **Internal cost / hour** and **Billable rate / hour**, in your billing currency |
| **Role & access** | Their role and membership (see below) |

Hourly rates are only shown to, and set by, people with financial access.

<Callout kind="info" title="Per-Workspace Profiles">
Someone who belongs to several agency workspaces can use a different display name and avatar in each.
</Callout>

### Managing a Member

These are on the **Role & access** tab of the profile panel:

| Action | What It Does |
|--------|-------------|
| **Update role** | Changes their workspace role right away; they're notified |
| **Suspend access** | They can't sign in until you **Restore access**. Their work stays, and they keep their seat |
| **Remove member** | Takes away their access and frees their seat. Their work and history are kept |
| **View as member** | See the workspace with their permissions, read-only. For the workspace owner, on Enterprise |

<Image src="https://eidoncore.com/images/docs/team-member-access.webp" alt="A team member's profile panel on the Role & access tab, with the workspace role, Suspend access, View as member and Remove member." width="1600" height="900" />

The owner can't be suspended or removed, and you can't change your own role. Only the owner can make someone an Admin, or change or remove an Admin.

You can also change roles from **Settings › Team & roles › Members**: pick a role next to the person, click **Update role** and confirm. **Profile** opens their panel.

### Leaving a Workspace

A team member can ask to delete their account in a workspace from their own settings. It's removed after a **14-day** grace period, and agency owners are notified of the request. When an owner asks, the workspace is scheduled to close.

---

## Team Notices

Notices meant for the team reach every teammate whose role gives access, not only the owner. That includes new tickets, invoices to approve, payments and refunds, proposal activity, and plan and integration alerts.

---

## Team Copilot

People with AI access can open the Team Copilot from the Directory. It uses only information your role can see, and suggests prompts:

<Columns cols="3">
<Card title="Clarify responsibilities" icon="briefcase">
Draft clear role responsibilities for your team.
</Card>
<Card title="Onboarding checklist" icon="check-square">
Plan a new member's first days.
</Card>
<Card title="Handoff checklist" icon="share-2">
Prepare a handoff when someone changes projects or goes on leave.
</Card>
</Columns>

<Callout kind="info">
Prompts open in the Copilot for you to review first. Nothing is changed or reassigned without your confirmation.
</Callout>

---

## Notifications

| Event | Who Gets Notified |
|-------|------------------|
| Member joined | The person who invited them and agency owners |
| Role changed | The affected member |
| Member removed | The removed member and agency owners |
| Member asked to delete their account | Agency owners |

> **See also:** [Settings](./settings/overview) for notification preferences · [Projects](./projects#project-team) for project team members
