---
title: "Projects"
description: "Plan and deliver client work in one project workspace: lists, tasks and milestones, status updates with health, files, time and budget, and reusable templates."
---

Projects are the central way to organize work for your clients. Each project has its own workspace with tasks organized in lists, a milestone roadmap, status updates, files and docs, time entries, expenses and a budget.

---

## Creating a Project

Go to **Projects** in the sidebar and click **Project** (or press **N**; **Ctrl/⌘ + Shift + P** works from any page). The **New project** dialog offers three ways to start:

| Start from | What you get |
|------------|-------------|
| **From a template** | Milestones, lists and tasks ready to go. Click **Preview** to see what a template contains. If your workspace has a default template, it is already selected |
| **Blank** | Just a name and a client |
| **Plan with AI** | AI drafts milestones and tasks from **a brief** (at least 40 characters), **an accepted proposal** or **the contract's onboarding answers**. You tick what to keep on the **Review plan** step before anything is created |

<Image src="https://eidoncore.com/images/docs/project-new-from-template.webp" alt="The first step of the New project dialog with From a template chosen, the Small website template marked Default, and a preview of its four milestones." width="1600" height="900" caption="The preview shows what the template adds" />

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
| **Chat channel** | Creates a channel for the project team. On by default |
| **Default visibility for new items** | Whether new docs and files start **Internal** or **Shared with client**, or follow the workspace default |

<Callout kind="info">
AI suggests plans and wording, but it never sets a project's dates or health. Those always come from people.
</Callout>

### Project Statuses

Every project has one status: **Not started**, **In progress**, **In review**, **On hold**, **Completed** or **Cancelled**. Change it from the status chip in the project header. Reopening a completed project clears its completion date.

<Callout kind="tip">
The **New project** dialog has no field for the scope. Once the project is open, write it in the **Brief** on the Overview tab, which only your team can read.
</Callout>

---

## The Projects List

The **Projects** page shows every project with its health and what is waiting on the client.

<Image src="https://eidoncore.com/images/docs/projects-list.webp" alt="The Projects page with the active delivery overview, the Delivery brief, and a table of projects with status, health, progress and next milestone." width="1600" height="1233" />

- **Delivery overview**: active projects by status, how many need attention or wait on a client, how many were delivered in the last 30 days, and the allocated budget (only for people who can see money)
- **Delivery brief**: the few things to look at first. Click **Show** on a line to list those projects, or ask AI a quick question such as **What's blocked this week?**
- **Presets**: **All**, **Active**, **Needs attention**, **Waiting on client**, **Delivered** and **Archived**
- **Views**: **Table**, **Board** (drag projects between status columns), **Cards** and a portfolio **Timeline**. Press **1** to **4** to switch
- **Search and Filters**: filter by status, health, priority, organization or lead
- **Columns and Sort**: in the table, pick the **Columns** you want and click a heading to sort. The other views have a **Sort** menu
- **Save view**: keep the filters and layout for later, just for you or shared with your team
- **Quick view**: press **Space** on a project to see its signals, next milestones, latest update, hours and budget without opening it
- **Bulk actions**: select projects to change their status or lead, or to archive or restore them

### Portfolio Timeline

The **Timeline** view puts every active project on one calendar. Bars run from start to due date, show the share of work done, and mark milestones as done, planned or late.

<Image src="https://eidoncore.com/images/docs/projects-timeline.webp" alt="The projects timeline grouped by health and zoomed to months, with done, planned and late milestones and a line for today." width="1600" height="900" caption="A red diamond is a late milestone" />

- Group by **Health**, **Organization** or **Lead**
- Zoom between **Weeks**, **Months** and **Quarters**, and jump back with **Today**
- Drag a bar's end to change a project's due date, or use **Set due dates…** to date the projects that have none
- Closed projects are hidden unless you choose to show them

---

## The Project Workspace

Opening a project shows its header and tabs.

<Image src="https://eidoncore.com/images/docs/project-overview.webp" alt="The Overview tab of a website project with the brief, the latest update, a roadmap whose current milestone waits for approval, and the project facts on the right." width="1600" height="1144" />

**The header** shows the status, health, priority, lead, dates and where the project came from (a contract, proposal or offering). It also holds:

- **Start timer** to time your work on the project
- **Message**, which opens the project's chat channel (shown when the project has one you belong to)
- **AI**: **Catch me up**, **Draft update** or **Ask about this project**
- **Preview as client** (Agency Owner on Enterprise), to see the portal the way one of the client's people does. See [Preview as Client](./client-portal/overview#preview-as-client)
- **Post update** (shortcut **U**)
- **New**: Task, Doc, Milestone, File request, Upload file, Log time, Expense or Bill time. You see the ones your role allows
- **More (⋯)**: **Complete and invoice** (projects on a one-time contract), **Save as template**, **Archive** (or **Restore**) and **Delete project**

### Project Tabs

**Activity** and **Settings** sit under **More**, at the end of the tabs.

| Tab | What It Contains |
|-----|-----------------|
| **Overview** | The brief, the latest update, the milestone **Roadmap**, **Needs attention** items and recent activity |
| **Work** | Lists, tasks and milestones in one place |
| **Updates** | Status updates with health, comments and reactions |
| **Files** | Files, docs, file requests and approvals |
| **Time & budget** | Hours, time entries, expenses, budget use and profitability |
| **Team** | The agency team and the client's participants |
| **Activity** | The full history of the project, with filters for tasks, comments, updates, approvals and files |
| **Settings** | Name, web address, description, internal notes, organization and contract, client portal options, template and archiving |

### The Overview Tab

- **Brief**: what the project is for, what is in and out of scope, and who approves. Only your team sees it. Click **Write a brief**, or let AI draft it from the proposal or offering and **Tighten** it
- **Needs attention**: overdue, blocked and unassigned tasks, waiting approvals and file requests, late milestones and updates that are due. **Show** opens the items, and **Remind** nudges the client
- **Facts**: people, progress, dates, tasks, hours, contract usage, budget and visibility, plus pinned docs and files
- **Channels**: create the project's chat channel here if it has none. **Email in** gives the project its own email address: click **Turn on**, then **Copy address**. Emails your team sends there become tasks in the project. It needs Pro or Enterprise, and the same address is on the project's **Settings** tab

---

## Work: Lists, Tasks and Milestones

The **Work** tab holds every task in the project.

<Image src="https://eidoncore.com/images/docs/project-work-list.webp" alt="The Work tab in List view with the list tree open on the left and the tasks grouped by milestone." width="1600" height="640" />

- **Lists and sections**: organize tasks into lists, and group lists into sections. Click **Lists** to open the list tree, then use a list's menu to rename it, give it a colour or icon, reorder it or move it to a section. The number of lists per project depends on your plan (Free 3, Pro 10, Enterprise unlimited)
- **Views**: **List**, **Board**, **Calendar** and **Timeline**. See [Tasks](./tasks/overview) for how each view works
- **Filters and grouping**: filter by assignee, status, priority, milestone, due date, label and visibility, or click **My tasks**. Group by status, list, milestone or assignee. The **Status** filter starts on **Open**, so finished tasks stay hidden until you click **Show done**
- **Quick add**: type in **Add a task…** and press Enter to save, or Tab to add details
- **Bulk actions**: select tasks to change their status, priority, assignee, milestone or list, or to delete them. Tasks with logged time are archived instead of deleted, so their hours are kept
- **Add tasks from a plan**: ask AI to plan the work, then pick what to keep

Each task row shows its visibility (**Shared** or **Internal**), its subtasks, what blocks it and any approval waiting on the client.

### Milestones and Approvals

Milestones appear on the **Roadmap** on the Overview tab and the client's project page. Click **Milestone** to add one, start from a template or **Plan with AI**. Each has a name, owner, date and description, and shows how many of its linked tasks are done.

- **Submit for approval** sends a milestone to the client's approver, who can **approve** it or **request changes** with a comment. Files and docs are approved the same way from the **Files** tab
- The approver is the contact marked as approver on the organization, or its primary contact. If neither can use the portal, the organization's Owners and Admins are asked
- The approver gets a notification and an email with a private review link. The link works without signing in, once, for 72 hours. After that they can ask for a new link or answer in the portal
- The roadmap shows how long an approval has been waiting. You can send one reminder a day for each item
- You can cancel a pending request at any time. Each new request starts a new round, and earlier rounds stay in the history
- Milestones can be reordered, completed or deleted. Deleting one keeps its tasks in the project

> **See also:** [Notifications](./notifications/overview) for milestone and project notifications

---

## Status Updates and Health

A project's health is **declared by people in status updates**. Click **Post update**, choose **On track**, **At risk** or **Off track**, and say what happened, what's next and what's blocked.

<Image src="https://eidoncore.com/images/docs/project-update-composer.webp" alt="The update composer with On track chosen, a team version, a client version, and Share with client ticked." width="1600" height="900" caption="The team version stays internal, the client reads the other one" />

- **Who can post**: people who can edit projects (by default the Agency Owner, Admins and Project Managers). Everyone else on the project can read the updates and comment
- **Snapshot**: each update includes an automatic snapshot (tasks done, overdue, milestone progress, approvals waiting, and hours logged for the team only)
- **Draft from activity**: AI can draft the text from recent activity and suggest a health, with the reason. You always choose the health
- **Team and client versions**: turn on **Share with client** to publish a client version, which leaves out staff hours, budget, internal tasks and warning signals. AI can write a client-friendly version for you. **Sharing needs a client version**: until you write one, you can't post a shared update, because clients never see the team version. An older update shared without one is hidden from the client. The client is notified when you share an update
- **Comments and reactions**: anyone with access can comment on an update, reply and react. Staff choose whether a comment is **Shared** or **Internal**. Clients can ask questions under shared updates
- **Editing**: authors can edit an update for 24 hours after posting. Deleting an update removes its comments too. If it was the newest one, the project goes back to the health of the update before it
- **Save draft** keeps unfinished text in your browser until you come back

### Update Cadence

Each project expects an update on a cadence (**Weekly**, **Every two weeks**, **Monthly** or a custom number of days). Leads get a reminder on the morning an update is due. If no update is posted in time, the health chip turns grey until the next one.

Set the workspace default under **Settings › Agency profile**, in the **Project defaults** card, and override it per project on the project's **Settings** tab. The same card decides whether new docs and files start shared with the client.

### Signals

Alongside the declared health, rules flag issues the same way for everyone. Signals never change the health; they show what may need attention:

- Past the due date, or due within 7 days with little done
- More than 15% of open tasks overdue (severe above 30%)
- A late milestone, an approval or file request waiting
- No activity for 7 days, or an update past its cadence
- 80% or more of the budget used, or over budget (shown only to people who can see money)

---

## Files and Docs

The **Files** tab holds the project's files, docs and requests. Filter by **All**, **Shared**, **Internal**, **Awaiting approval**, **Requests** or **Docs**, search, and switch between list and grid layouts.

- **Upload**: click **New › Upload file** and choose up to 20 files at a time. You can put them in a folder and turn on **Share with the client now**
- **Visibility**: every file and doc is **Shared** with the client or **Internal**. New items follow the project's default; anything the client adds is always shared
- **Versions**: upload a new version of a file, download earlier ones or restore one as current
- **Folders and pins**: open a file or doc to move a file to a folder, or to pin it to the Overview tab
- **Approvals**: submit a shared file or doc for the client's approval. An item waiting for approval can't be made internal until you cancel the request
- **File requests**: click **Request a file** and give a title, what you need and a due date. Open requests show under **Waiting on the client**, and you can send one reminder a day
- **Task files**: files attached to the project's tasks are listed here too, and follow their task

### Writing Docs

Write briefs, meeting notes, plans and specifications inside the project.

<Image src="https://eidoncore.com/images/docs/project-doc-writer.webp" alt="A project brief open in the doc writer with headings and a list, the Shared chip, and the Download menu with PDF and Word." width="1600" height="900" />

<Steps>
<Step title="Start a doc" icon="file-plus">
Click **New › New doc**, or **Write a doc** in the **Docs** view
</Step>
<Step title="Write" icon="pencil">
Give it a title and write. The toolbar has headings, lists, quotes, links and a paperclip for images and files
</Step>
<Step title="Choose who sees it" icon="eye">
The chip next to the title shows **Internal** or **Shared**. Click it to change it
</Step>
<Step title="Save" icon="check-circle">
Click **Save** (**Ctrl/⌘ + S**). Docs don't save by themselves, and you are asked before closing with unsaved changes
</Step>
</Steps>

- **Download** a doc with **Print or save as PDF** or **Word (.docx)**
- **Copy link** to send a doc to someone. People on the project can open it; the client only when the doc is shared
- If someone else saved the doc while you were writing, you are told before anything is replaced
- **Clients can write docs too**, from **New document** on their project page. Their docs are always shared, and clients can edit only the docs they wrote

<Callout kind="info">
Writing docs needs the **Manage Docs** permission. The Agency Owner, Admins and client users have it by default. Give it to other roles, such as Project Managers, under **Settings › Team & roles › Roles & Permissions**. Without it you can still read the project's docs.
</Callout>

> **See also:** [File Management](./files) for the agency-wide file browser and storage limits

---

## Time & Budget

The **Time & budget** tab shows hours logged, every time entry and expense, and how much of the budget is used.

| Budget type | How use is counted |
|------------|-------------|
| **Fixed** / **Retainer** | Labour at each person's cost rate plus expenses |
| **Hourly** | Every hour logged on the project |

The budget bar reads **Within budget**, **80% or more used** or **Over budget**. Set a **Default hourly rate** for the project to use when billing its time.

**Profitability** compares what the project earned with its labour cost and expenses, and shows the gross profit, the margin and the effective hourly rate. It is for people who can see money, on Pro and Enterprise, and it needs a cost rate for each person who logs time.

### Logging Time

Use **Start timer** in the header to time your work, or **Log time** to add an entry with its hours, minutes, description and whether it is billable. The entry is dated today; click the pencil on it to change the details later. Entries that are already on an invoice are locked.

To log time against one task, open the task instead. See [Time Tracking](./tasks/collaboration#time-tracking).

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

> **See also:** [Tasks](./tasks/collaboration) for task timers · [Reports](./reports) for time export and profitability · [Clients](./clients/contracts#time-billing) for contract billing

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
- Add one to a project you already made with **Use a template** on the Overview tab's empty roadmap. This works while the project has no lists or tasks

### Managing Templates in Settings

**Settings › Templates › Project templates** lists every template with its milestone, list and task counts and how often it's been used. From there you can:

- **New template** — build one from scratch, or **From a project** to copy an existing project's structure
- **Edit**, **Duplicate** or **Delete** a template. Deleting doesn't change projects already made from it
- **Make default** — the default template is marked **Default** and is already selected when you start a new project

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

---

## What Clients See

Clients open their projects from **Projects** in the portal. Each project has four tabs:

| Tab | What the client sees |
|-----|----------------------|
| **Overview** | **We need from you** (approvals and file requests), the latest shared update, the roadmap, next tasks, contract usage and your team |
| **Tasks** | Shared tasks, with **Ask for a task on this project** |
| **Updates** | The client version of each shared update, with comments |
| **Files** | Files you asked for, shared files, documents and approvals. They can upload files and write documents |

Clients never see the brief, internal docs and files, internal comments, staff hours, budgets or profitability.

> **See also:** [Services](./services/catalog#cart-checkout) for the purchase flow · [Client Portal](./client-portal/overview) for what clients see
