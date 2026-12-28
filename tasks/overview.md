---
title: "Task Basics"
description: "View tasks as a list, board, calendar, timeline or workload, create and edit tasks, and manage statuses, lists and sections."
---

Tasks are the building blocks of project work. Assign them to team members, organize them in lists, schedule them with start and due dates, track time, and collaborate through comments.

You'll find tasks in two places: the **Tasks** page in the sidebar (all your tasks across projects) and the **Work** tab of each project.

---

## Task Views

| View | Best For |
|------|----------|
| **List** | A detailed table with sorting, filtering and grouping |
| **Board** | A visual workflow: drag tasks between status columns |
| **Calendar** | Tasks on a month calendar by due date |
| **Timeline** | Tasks as bars from start date to due date |
| **Workload** | Task distribution, capacity and overdue counts per team member (Tasks page, agency staff only) |

Switch views with the view toggle at the top of the page, or with the number keys in the order the views are shown. Your choice is remembered.

In a project, choosing **List** or **Board** while a list is open saves that view on the list for everyone, if you can edit the project. The app tells you which one happened: **This view is saved on the list for everyone** or **This view is saved for you only**.

### Calendar and Timeline

The **Calendar** and **Timeline** views show tasks by date:

- Move through the dates with **Previous**, **Next** and **Today**. On the Timeline, zoom between **Weeks**, **Months** and **Quarters**
- **Drag a task** to another day or along the timeline to change its dates
- Click **Move to…** or **Set dates…** on a task to type its **Start** and **Due** dates, or **Clear dates**
- Tasks without dates wait in the **No dates** rail. Drag one onto a day to give it a due date
- Overdue tasks are marked, and very busy days show **+N more**

A task's **start date** can't be after its due date.

<Callout kind="tip">
Start dates are set here, on the Calendar and Timeline. The task panel has only the due date.
</Callout>

### Workload

The **Workload** view on the Tasks page shows a card for each teammate with their open and overdue tasks, and the hours they logged this week against their weekly capacity. Each card reads **Overloaded**, **Near capacity** or **Has capacity**. People who can't see all tasks see only their own card.

### Finding Tasks

- On the **Tasks** page, switch between **All tasks**, **Overdue**, **Due today** and **Due this week**, search, and filter by status, priority, health or project. **My tasks** shows only your own
- In a project's **Work** tab, filter by assignee, status, milestone, priority, due date, label (the tags on your tasks) or visibility. The **Status** filter starts on **Open**; click **Show done** at the bottom to see finished tasks

### Columns (List View)

In List view, choose which columns are visible, and click a column heading to sort. In a project's **Work** tab, the **Columns** menu also lets you reorder the columns and switch the density between **Compact** and **Comfortable**.

### Task Overview

Above the task list on the **Tasks** page, an overview shows your active work and its status mix, plus three due-date counts: **Overdue**, **Due today** and **Due this week**. Click a count to filter the list to those tasks. An AI insight footer summarizes what was completed this week and offers quick prompts to plan your day or unblock work.

---

## Creating & Editing Tasks

### Task Fields

| Field | Description |
|-------|-------------|
| **Title** | Short, descriptive name |
| **Description** | Rich text details and context |
| **Status** | The task's place in its pipeline (To Do, In Progress, In Review, Done by default) |
| **Priority** | Low, Medium, High, Urgent |
| **Assignee** | Who is responsible for this task |
| **Project** | Which project the task belongs to |
| **List** | Which list in the project holds it |
| **Milestone** | Optional milestone within the project |
| **Due date** | When the task is due |
| **Start date** | When work starts. Set it on the Calendar or Timeline view |
| **Estimate** | Planned hours |
| **Tags** | Short text tags, shown when the task has any. AI plans and [automations](../automations) add them |

Tasks can also have **subtasks**, checklists, attachments and dependencies.

### Quick Add

**In a project**, type a title in **Add a task…** and press **Enter** to save it and carry on with the next one, or **Tab** to save it and open its details.

**On the Tasks page**, click **New task** (or press **N**), type a title and choose the project. Press **Enter** to create the task and open its panel.

Press **Escape** to cancel without creating anything.

You can also add a task from a status column on the board, or let AI plan several at once with **Add tasks from a plan** on a project's Work tab.

### Task Panel

Click any task to open it in a side panel, where you can edit its details and see its checklist, subtasks, attachments, dependencies, linked emails and comments. The **Activity** tab holds the time entries and the activity log.

<Image src="https://eidoncore.com/images/docs/task-panel.webp" alt="A task open in its side panel with details, a description, a half finished checklist, two subtasks, and two comments, one of them marked Internal." width="1600" height="1256" caption="Clients never see a comment marked Internal" />

- Click the title or description to edit it. The description saves when you click away
- **Mark complete** finishes the task; click it again to reopen it
- The top of the panel has **Share**, **Ask AI**, **Copy link** and **Full screen**
- **More actions (⋯)** holds **Add subtask**, **Duplicate task**, **Print** and **Delete task**

### Bulk Actions

Select several tasks in List view to change their status, priority or assignee, or delete them in one go. In a project's **Work** tab you can also set their milestone and move them to another list. Tasks with logged time are archived instead of deleted, so their hours are kept.

### Activity Log

Every task keeps an **activity log** of all changes: creation, status changes, comments, time entries, reassignments and more, with who made each change and when.

---

## Task Statuses

By default, tasks flow through four statuses:

| Status | Meaning |
|--------|---------|
| **To Do** | Not yet started |
| **In Progress** | Actively being worked on |
| **In Review** | Completed work awaiting review |
| **Done** | Finished |

Drag tasks between columns on the board, or change the status in the task panel.

Each board column has its own menu (**⋯**) to collapse the column, add a task to it or move all its tasks to another status. A card's menu can move the task, set its priority or delete it.

### Custom Statuses

Each project, and each list within it, can have its own statuses. Click **Edit statuses** on the project's **Work** tab, or on the Tasks page when it is filtered to one project, to:

- **Add** a status with a name and colour
- **Rename** a status or change its colour
- **Reorder** statuses (the order is the order of the board's columns)
- Mark a status as **Counts as done**, so tasks in it count as completed
- **Delete** a status and choose where its tasks move. The last status can't be deleted, and deleting needs permission to delete tasks

---

## Lists & Sections

Organize tasks within a project in **lists**, and group lists into **sections**. Manage them from the **Lists** tree on the project's **Work** tab.

```
Project
├── Section
│   ├── List
│   │   ├── Task
│   │   └── Task
│   └── List
├── List (no section)
└── Tasks at the project root (no list)
```

| Concept | Description |
|---------|-------------|
| **Sections** | Group related lists. Deleting a section moves its lists to the top level with their tasks |
| **Lists** | Hold tasks and can have their own statuses. Rename, recolour, give an icon, reorder or move a list to another section from its menu |
| **All tasks** | Shows every task in the project, including those at the project root |

When you move a task to another list and its status doesn't exist there, it moves to that list's default status.

In **All tasks**, you can group by **Status**, **List**, **Milestone** or **Assignee**.

<Callout kind="info">
The number of lists per project depends on your plan: **Free** 3, **Pro** 10, **Enterprise** unlimited.
</Callout>

> **See also:** [Projects](../projects#work-lists-tasks-and-milestones) for the Work tab · [Keyboard Shortcuts](../keyboard-shortcuts#page-shortcuts) for task keyboard shortcuts
