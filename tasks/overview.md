---
title: "Task Basics"
description: "View tasks as a list, board, calendar, timeline or workload, create and edit tasks, and manage statuses, lists and labels."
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

Switch views with the view toggle at the top of the page, or with the number keys. Your choice is remembered.

### Calendar and Timeline

The **Calendar** and **Timeline** views show tasks by date:

- Move through the dates with **Previous**, **Next** and **Today**. On the Timeline, zoom between **Weeks**, **Months** and **Quarters**
- **Drag a task** to another day or along the timeline to change its dates, or use **Move to…** and **Set dates…** from the keyboard
- Tasks without dates wait in the **No dates** rail. Drag one onto a day to give it a due date
- Overdue tasks are marked, and very busy days show **+N more**

A task's **start date** can't be after its due date.

### Columns (List View)

In List view, click **Columns** to choose which columns are visible, and switch the density between **Compact** and **Comfortable**. In a project, a view saved on a list applies to everyone; your own changes are saved for you only.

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
| **Start Date / Due Date** | When work starts and when it is due |
| **Estimated Hours** | Planned effort |
| **Labels** | Color-coded tags for categorization |
| **Tags** | Free-form text tags |
| **Complexity** | Optional score from 1 to 5 |
| **Billable** | Whether time logged on this task counts as billable (default: yes) |
| **Visibility** | **Shared** with the client or **Internal** (see [Permissions](./permissions)) |

Tasks can also have **subtasks**, checklists, attachments and dependencies.

### Quick Add

Type a title in **Add a task…** and press **Enter** to save, or **Tab** to add details. On the Tasks page, quick add asks which project the task goes in. Press **Escape** to cancel without creating anything.

### Task Panel

Click any task to open it in a side panel, where you can edit every detail and see comments, attachments, checklists, time entries and the activity log.

### Bulk Actions

Select several tasks to change their status, priority or assignee, move them, or delete them in one go. Tasks with logged time are archived instead of deleted, so their hours are kept.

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

### Custom Statuses

Each project, and each list within it, can have its own statuses. Click **Edit statuses** on a project's board to:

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

---

## Labels

Create color-coded **labels** to categorize tasks across projects:

- Labels are shared across your workspace
- Assign multiple labels to a single task
- Filter tasks by label in every view

> **See also:** [Projects](../projects#work-lists-tasks-and-milestones) for the Work tab · [Keyboard Shortcuts](../keyboard-shortcuts#tasks-page) for task keyboard shortcuts
