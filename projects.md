---
title: "Projects"
description: "Plan and deliver client work in one project workspace: lists, tasks and milestones, status updates with health, files, time and budget, and reusable templates."
---

Projects are the central way to organize work for your clients. Each project has its own workspace with tasks organized in lists, a milestone roadmap, status updates, files and docs, time entries, expenses and a budget.

---

## Creating a Project

Go to **Projects** in the sidebar and click **Project** (or press the new-project shortcut). The **New project** dialog offers three ways to start:

| Start from | What you get |
|------------|-------------|
| **From a template** | Milestones, lists and tasks ready to go. Click **Preview** to see what a template contains |
| **Blank** | Just a name and a client |
| **Plan with AI** | AI drafts milestones and tasks from **a brief**, **an accepted proposal** or **the contract's onboarding answers**. You tick what to keep before anything is created |

### Project Details

Step 2 asks for:

| Field | Description |
|-------|-------------|
| **Name** | A descriptive project name (a web address is generated from it) |
| **Organization** | The client organization, or **Internal (no organization)** for internal work. You can also create a new organization here |
| **Lead** | You by default |
| **Team** | The people who work on the project |
| **Start date / Due date** | Planned timeline |
| **Priority** | Low, Medium, High or Urgent |
| **Budget** | Fixed, Hourly or Retainer, with an amount. Only people who can see money see this |
| **Chat channel** | Optionally create a channel for the project team |
| **Default visibility for new items** | Whether new docs and files start **Internal** or **Shared with client** |

<Callout kind="info">
AI suggests plans and wording, but it never sets a project's dates or health. Those always come from people.
</Callout>

### Project Statuses

Every project has one status: **Not started**, **In progress**, **In review**, **On hold**, **Completed** or **Cancelled**. Change it from the status chip in the project header. Reopening a completed project clears its completion date.

---

## The Projects List

The **Projects** page shows every project with its health and what is waiting on the client.

- **Delivery overview**: a summary of active delivery, how many projects need attention, updates posted, allocated budget and projects delivered in the last 30 days, plus a **Delivery brief** with quick questions you can ask AI
- **Presets**: **All**, **Active**, **Needs attention**, **Waiting on client**, **Delivered** and **Archived**
- **Views**: **Table**, **Board** (drag projects between status columns) and **Cards**, plus a portfolio **Timeline**
- **Search, Filters, Columns and Sort**, with **Save view** to keep a filtered view for later
- **Quick view**: peek at a project's signals, next milestones, latest update, hours and budget without opening it
- **Bulk actions**: select projects to change their status or lead, archive or restore them
- **Export** the list

### Portfolio Timeline

The **Timeline** view puts every active project on one calendar. Bars run from start to due date, show the share of work done, and mark milestones as done, planned or late.

- Group by **Health**, **Organization** or **Lead**
- Zoom between **Weeks**, **Months** and **Quarters**, and jump back with **Today**
- Drag a bar's end to change a project's due date, or use **Set due dates…** to date the projects that have none
- Closed projects are hidden unless you choose to show them

---

## The Project Workspace

Opening a project shows its header and tabs.

**The header** shows the status, health, priority, lead, dates and where the project came from (a contract, proposal or offering). It also holds:

- **Start timer** to time your work on the project
- **Message** and **AI** (**Catch me up**, **Draft update**, **Ask about this project**)
- **Post update** (shortcut **U**)
- **New**: Task, Doc, Milestone, File request, Upload file, Log time, Bill time or Expense
- **More (⋯)**: **Complete and invoice**, **Save as template**, **Archive** or **Delete project**

### Project Tabs

| Tab | What It Contains |
|-----|-----------------|
| **Overview** | The brief, the latest update, the milestone **Roadmap**, **Needs attention** items and recent activity |
| **Work** | Lists, tasks and milestones in one place |
| **Updates** | Status updates with health, comments and reactions |
| **Files** | Files, docs, file requests and approvals |
| **Time & budget** | Hours, time entries, expenses and budget use |
| **Team** | The agency team and the client's participants |
| **Activity** | The full history of the project |
| **Settings** | Name, web address, description, links, client portal options and archiving |

---

## Work: Lists, Tasks and Milestones

The **Work** tab holds every task in the project.

- **Lists and sections**: organize tasks into lists, and group lists into sections. Rename lists, give them a colour or icon, and reorder them from the list's menu. The number of lists per project depends on your plan (Free 3, Pro 10, Enterprise unlimited)
- **Views**: **List**, **Board**, **Calendar** and **Timeline**. See [Tasks](./tasks/overview) for how each view works
- **Filters and grouping**: filter by assignee, status, priority, milestone, due date, label and visibility, or click **My tasks**. Group by milestone, list, assignee or status
- **Quick add**: type in **Add a task…** and press Enter to save, or Tab to add details
- **Bulk actions**: select tasks to move or delete them. Tasks with logged time are archived instead of deleted, so their hours are kept
- **Add tasks from a plan**: ask AI to plan the work, then pick what to keep

Each task row shows its visibility (**Shared** or **Internal**), its subtasks, what blocks it and any approval waiting on the client.

### Milestones and Approvals

Milestones appear on the **Roadmap** on the Overview tab and the client's project page. Each has a name, owner, date and description, and shows how many of its linked tasks are done.

- **Submit for approval** sends a milestone to the client's approver, who can **approve** it or **request changes**. The roadmap shows how long an approval has been waiting, and you can send a reminder
- You can cancel a pending request at any time
- Milestones can be reordered, completed or deleted

> **See also:** [Notifications](./notifications/overview) for milestone and project notifications

---

## Status Updates and Health

A project's health is **declared by people in status updates**. Click **Post update**, choose **On track**, **At risk** or **Off track**, and say what happened, what's next and what's blocked.

- **Snapshot**: each update includes an automatic snapshot (tasks done, overdue, milestone progress, approvals waiting, and hours logged for the team only)
- **Draft from activity**: AI can draft the text from recent activity and suggest a health, with the reason. You always choose the health
- **Team and client versions**: turn on **Share with client** to publish a client version, which leaves out staff hours, budget, internal tasks and warning signals. AI can write a client-friendly version for you
- **Comments and reactions**: anyone with access can comment on an update, reply and react. Staff choose whether a comment is **Shared** or **Internal**. Clients can ask questions under shared updates
- **Editing**: authors can edit an update for 24 hours after posting. Deleting an update removes its comments too, and the project keeps its current health

### Update Cadence

Each project expects an update on a cadence (**Weekly**, **Every two weeks**, **Monthly** or a custom number of days). Leads get a reminder on the morning an update is due. If no update is posted in time, the health chip turns grey until the next one.

Set the workspace default under **Settings › Security › Project defaults**, and override it per project on the project's **Settings** tab.

### Signals

Alongside the declared health, rules flag issues the same way for everyone. Signals never change the health; they show what may need attention:

- Past the due date, or due within 7 days with little done
- More than 15% of open tasks overdue (severe above 30%)
- A late milestone, an approval or file request waiting
- No activity for 7 days, or an update past its cadence
- 80% or more of the budget used, or over budget (shown only to people who can see money)

---

## Files and Docs

The **Files** tab holds the project's files, docs and requests. Filter by **All**, **Shared**, **Internal**, **Awaiting approval**, **Requests** or **Docs**, and switch between list and grid layouts.

- **Visibility**: every file and doc is **Shared** with the client or **Internal**. New items follow the project's default; anything the client adds is always shared
- **Versions**: upload a new version of a file, download earlier ones or restore one as current
- **Approvals**: submit a file for the client's approval; the reviewer is emailed a link to their portal
- **File requests**: ask the client for files with a title, description and due date. Open requests show under **Waiting on the client**, and you can send a reminder
- **Docs**: create rich text docs (briefs, meeting notes, specifications) from **New doc**

> **See also:** [File Management](./files) for the agency-wide file browser and storage limits

---

## Time & Budget

The **Time & budget** tab shows hours logged, every time entry and expense, and how much of the budget is used.

| Budget type | How use is counted |
|------------|-------------|
| **Fixed** / **Retainer** | Labour at each person's cost rate plus expenses |
| **Hourly** | Every hour logged on the project |

The budget bar reads **Within budget**, **80% or more used** or **Over budget**. Set a **Default hourly rate** for the project to use when billing its time.

### Logging Time

Use **Start timer** in the header, or **Log time** to add an entry with its duration, date, description, task and billable flag. Time logged on a task by someone other than the assignee notifies the assignee.

### Bill Time

**Bill time** turns unbilled time and expenses into a draft invoice:

<Steps>
<Step title="Choose what to bill" icon="list-checks">
This project, everything for the client in a date range, or everything unbilled for the client
</Step>
<Step title="Pick the dates" icon="calendar">
Last month, this month, last 30 days, this quarter, all unbilled or a custom range
</Step>
<Step title="Set lines and rate" icon="layers">
One line per task, team member, project or entry, or a single line. Use the rate rule (the project's rate, else the last rate billed to the client, else your workspace rate) or one fixed rate. Optionally round each entry to 6, 15, 30 or 60 minutes and include billable expenses
</Step>
<Step title="Create draft" icon="check-circle">
Review the preview and click **Create draft**. Tax is added on the draft
</Step>
</Steps>

Time is billed in the organization's currency, and rates are never converted. Hours covered by a service contract stay out, because the contract bills them. **Complete and invoice** in the ⋯ menu completes the project and creates a draft from the contract's unbilled time.

> **See also:** [Tasks](./tasks/collaboration) for task timers · [Reports](./reports) for time export and profitability · [Clients](./clients/contracts#time--billing) for contract billing

---

## Project Team

The **Team** tab lists the agency team and the client's participants.

- Add people with a project role: **Lead**, **Member** or **Viewer**. Project roles are labels for notices and filters; what people can do comes from their workspace role
- Each person shows their planned capacity for the month, on this project and overall
- **Client participants** are the client's people who were assigned work or commented. Client users take part through the portal and can't join the project team

---

## Archiving and Deleting

**Archive** takes a project out of the active lists and counts; restore it from the **Archived** preset. **Delete project** removes its tasks, docs, files and updates and can't be undone. A project with logged time can't be deleted; archive it instead.

---

## Project Templates

A template captures a project's lists, milestones and tasks so you can reuse it. People, dates and files are not included.

- **Save as template** from a project's ⋯ menu or its **Settings** tab
- Manage templates under **Settings › Templates** (requires the Manage Templates permission)
- Choose a template in the **New project** dialog under **From a template**. Each template shows its milestone and task counts and how often it has been used

### Managing Templates in Settings

**Settings › Templates › Project Templates** lists every template with its milestone, list and task counts and how often it's been used. From there you can:

- **New template** — build one from scratch, or **From a project** to copy an existing project's structure
- **Edit**, **Duplicate** or **Delete** a template. Deleting doesn't change projects already made from it
- **Make default** — the default template is marked **Default**

When building or editing a template you set:

| Section | What you set |
|---------|--------------|
| **Template details** | Name, icon, description, default priority and default budget (**No budget**, **Fixed**, **Hourly** or **Retainer**, with an amount) |
| **New docs and files** | Whether docs and files added to projects made from it start **Internal** or **Shared with client**, or follow the workspace default |
| **Milestones** | Milestones and the tasks under each |
| **Lists** | Sections and lists (each shown as a list or a board), with the tasks each starts with |

Each task can have a priority, estimated hours and a checklist. Use **Move up** and **Move down** to reorder.

<Callout kind="info">
Project templates are available on **Pro** (up to 10 templates) and **Enterprise** (unlimited).
</Callout>

> **See also:** [Services](./services/overview#project-templates-and-default-team) for service-level project scaffolding

---

## Auto-Created Projects

Projects can be created automatically from a service purchase, an accepted proposal or a contract. The header shows where the project came from, and it stays linked to that source.

> **See also:** [Services](./services/catalog#cart--checkout-flow) for the purchase flow · [Client Portal](./client-portal/overview) for what clients see
