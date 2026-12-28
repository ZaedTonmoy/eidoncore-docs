---
title: "Task Features"
description: "Monitor task health, manage subtasks, create checklists, and set up task dependencies."
---

## Task Health

Each open task is automatically assessed for health based on its due date, dependencies and activity:

| Indicator | Condition |
|-----------|-----------|
| ● **On Track** | On schedule, no issues |
| ● **At Risk** | Due today or within the next 2 days |
| ● **Overdue** | The due day has passed and the task isn't done |
| ● **Blocked** | Waiting on a dependency that isn't done |
| ○ **Stalled** | No changes for 3 or more days while still open |

Health is evaluated in this order: Blocked → Overdue → At Risk → Stalled → On Track. Tasks in a status that counts as done have no warning.

```mermaid
graph TD
    A[Evaluate Task] --> B{Done?}
    B -->|Yes| L["● On Track"]
    B -->|No| D{Blocked?}
    D -->|Yes| E["● Blocked"]
    D -->|No| F{Past due day?}
    F -->|Yes| G["● Overdue"]
    F -->|No| H{Due within 2 days?}
    H -->|Yes| I["● At Risk"]
    H -->|No| J{No changes for 3+ days?}
    J -->|Yes| K["○ Stalled"]
    J -->|No| L
```

Due dates are judged on your own calendar day, so a task is never shown as overdue on its due day. Health indicators appear on task cards, in the list and in the task panel.

---

## AI Help on a Task

In the task panel's **Subtasks** section, click **AI** to get a suggested breakdown of the work:

- **Break down** proposes subtasks, with optional hour estimates, and acceptance criteria
- **Acceptance criteria** proposes only checklist items that describe when the task is done. They start with "Accept:"

Nothing is added until you pick the items you want and click **Add selected**. Estimates are saved only if you tick them.

Client users see an **AI breakdown** button instead, which proposes subtasks. To ask questions about a task, click **Ask AI** at the top of the panel.

---

## Subtasks

Break large tasks into smaller **subtasks**. Type a title in **Add a subtask…** and press **Enter**:

- Click the circle to mark a subtask complete, and again to reopen it
- Click a subtask's title to read or write its description
- The parent task shows subtask completion progress, in the panel and on its card
- Subtasks live inside their parent. They aren't listed on their own on the Tasks page or in a project's **Work** tab
- When a subtask is marked Done, the parent task's assignee and creator are notified

---

## Checklists

Add a checklist to any task for a quick to-do list:

- Type an item and press **Enter** to add it. Click an item's text to change it
- Check off items as they're completed
- A **checklist progress bar** shows the completion percentage on every task card
- When **all items** are checked, the task assignee and creator are notified
- Great for multi-step processes that don't need full subtasks

---

## Dependencies

Link related tasks with dependencies to define the order of work:

| Dependency Type | Meaning |
|----------------|---------|
| **Blocking** | This task must be completed before the linked task can start |
| **Blocked By** | This task is waiting on another task |

To add one, open the task that has to wait, click **Add dependency** in the panel and search for the task it depends on. It can be in another project. The other task then shows this one under **Blocking**.

A waiting task shows **Blocked by** on its row and card, and its assignee is notified when all its blockers are done. You can't remove a dependency while the waiting task is **In Progress** or **In Review**.

<Callout kind="alert">
A task cannot be marked as Done if it has unfinished dependencies. Complete the blocking tasks first.
</Callout>

---

## File Attachments

Attach files to tasks via the **paperclip button** in the rich text editor toolbar (available in task descriptions and comments).

### Upload Process

<Steps>
<Step title="Select files" icon="paperclip">
Click the paperclip button, drag files into the editor, or paste an image
</Step>
<Step title="Upload & scan" icon="upload">
Files are uploaded and automatically scanned for security threats
</Step>
<Step title="Inserted" icon="check-circle">
Images appear inline; other files appear as downloadable links
</Step>
</Steps>

### Upload Limits

| Limit | Value |
|-------|-------|
| **Maximum file size** | Set by your plan: 5 MB per file on Free, 25 MB on Pro and 50 MB on Enterprise |
| **Allowed types** | Images, documents, spreadsheets, presentations, archives, video and audio. See the [full list](../files#supported-files) |

### Progressive Upload Feedback

While uploading, a placeholder in the editor shows real-time progress:

| Phase | Message |
|-------|---------|
| **Uploading** | "Uploading [filename]..." |
| **Scanning** | "Scanning [filename] for security..." |
| **Long scan** | "Still scanning [filename]... almost done" |

The **Attachments** section of the task panel lists every file added to the task's description or comments. It appears once the task has a file. Click an image or file to preview it, or download it. Files in a project's tasks are also listed in the project's **Files** tab.

---
