---
title: "Visibility & Permissions"
description: "Control who sees tasks, who can be assigned, and which task notifications people receive."
---

## Task Visibility

New tasks in a client's project are **Shared**: the client's portal users can open them in their project. Some older tasks may be marked **Internal**:

| Visibility | Who Can See |
|-----------|-------------|
| **Shared** (default) | Your team, plus the client's portal users for that project |
| **Internal** | Only the people the task was given to, plus the agency Owner. Client users never see it |

The **Work** tab shows each task's visibility, and you can filter by it. Internal tasks are left out of client-facing places such as the client's project page and project templates.

<Callout kind="alert">
Write task titles and descriptions as if the client will read them. For anything your client shouldn't see, use an [internal note](./collaboration#comments-collaboration) in the comments, an **Internal** doc in the project's **Files** tab, or a project with no organization.
</Callout>

### What Each Role Sees

| Role | Tasks they can see |
|------|-------------------|
| **Agency Owner** | Every task |
| **Admin** / **Project Manager** | Every task, except Internal tasks they weren't given |
| **Agency Member** | By default, only the tasks assigned to them or created by them. An admin can grant **View All Tasks** in a custom role |
| **Accountant** | No tasks |
| **Client users** | Only Shared tasks in their organization's projects |

> **See also:** [Team](../team#built-in-roles) for roles and custom permissions

---

## Assignee Rules

The assignee list shows different people depending on context:

| Context | Who Appears |
|---------|------------|
| Task inside a project | The project team, the agency Owner, and the client's users linked to the project's organization |
| Task without a project | All agency staff and the agency Owner |

Client users can assign tasks in their own projects to the project team, the agency Owner or people from their own organization. When a client adds a task with no assignee, the project's leads are notified (or the account manager or owners when the project has no lead).

---

## Notifications

You'll receive automatic notifications for key task events:

| Event | Who Gets Notified |
|-------|------------------|
| Task assigned to you | Assignee |
| A task is taken off you by someone else | Previous assignee |
| Task completed | Assignee + creator |
| Task moved into a review status | Creator + project leads (agency staff only) |
| Task sent back from review | Assignee (changes requested) |
| Task reopened | Assignee + creator |
| Task unblocked (all its blockers are done) | Assignee |
| Due date moved by someone else | Assignee |
| Task due tomorrow / due today | Assignee |
| Logged time reaches the estimate | Assignee, creator and project leads |
| New comment on a task | Assignee, creator and people who commented before |
| Reply to your comment | Comment author |
| Reaction on your comment | Comment author |
| @mentioned in a comment | Mentioned user |
| Sub-task completed | Parent task assignee + creator |
| All checklist items completed | Task assignee + creator |
| Timer stopped because the task was done | The person timing it |
| Last open task of a milestone or project done | Milestone owner or project leads |
| A client asks for work | Project leads |

You are never notified about your own changes. Other status moves (for example To Do to In Progress) don't send a notification; they appear in the task's activity log.

> **See also:** [Notifications](../notifications/overview) for setting up preferences and digest frequency · [Automations](../automations) for automating task actions
