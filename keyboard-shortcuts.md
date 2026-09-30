---
title: "Keyboard Shortcuts"
description: "Master keyboard shortcuts for faster navigation, task management, messaging, and editing across the platform."
---

Speed up your workflow with keyboard shortcuts available throughout the platform. Press **`?`** anywhere to open the shortcuts help overlay.

---

## Global Shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘K` / `Ctrl+K` | Open Command Palette — search tasks, projects, clients, invoices, and navigate anywhere |
| `⌘J` / `Ctrl+J` | Toggle AI Copilot modal with composer auto-focus |
| `⌘\` / `Ctrl+\` | Toggle sidebar collapse on desktop or slide-in drawer on mobile |
| `⌘⇧P` | Create new project (requires `PROJECTS_CREATE`) |
| `?` | Open keyboard shortcuts help overlay (role-filtered) |

<Callout kind="info">
Navigation commands in the Command Palette are **role-filtered** — client users only see pages they can access. When focused inside the rich text editor, `⌘K` opens the insert link dialog instead.
</Callout>

### Command Palette

| Shortcut | Action |
|----------|--------|
| `↑` / `↓` | Navigate results |
| `Enter` | Select highlighted result |
| `Escape` | Close palette |

### Go To Navigation

Press `G`, then a second key within 800ms to jump directly to a page:

| Sequence | Destination |
|----------|-------------|
| `G` → `D` | Dashboard |
| `G` → `T` | Tasks |
| `G` → `P` | Projects |
| `G` → `K` | Tickets (Support Desk) |
| `G` → `M` | Messages |
| `G` → `I` | Invoices & Billing |
| `G` → `O` | Organizations / Clients |
| `G` → `S` | Settings |

---

## Context-Specific Shortcuts

<Tabs>
<Tab title="Tasks Page" icon="check-square">

Shortcuts available on the Tasks page. Ignored when focus is inside a text input.

| Shortcut | Action |
|----------|--------|
| `/` | Focus the task search input |
| `N` or `C` | Open new task creation |
| `⌘Enter` | Submit new task (when creation prompt is open) |
| `1` | Switch to List view |
| `2` | Switch to Board view |
| `3` | Switch to Workload view |

### List View Navigation

| Shortcut | Action |
|----------|--------|
| `J` / `↓` | Move focus to next task |
| `K` / `↑` | Move focus to previous task |
| `Enter` | Open focused task in drawer |
| `X` | Toggle complete on focused task |
| `E` | Inline edit focused task title |

<Callout kind="tip">
Focused rows show a highlighted accent border and auto-scroll into view. When inline editing (`E`), press `Enter` to save or `Escape` to cancel.
</Callout>

</Tab>
<Tab title="Task Drawer" icon="sidebar">

The Task Drawer supports **Tab-prefix shortcuts** — press `Tab`, then a follow-up key within 600ms. Ignored when focus is inside a text input or editor.

| Shortcut | Action |
|----------|--------|
| `Escape` | Close the drawer |
| `Tab` → `S` | Switch to Subtasks tab and focus add-subtask input |
| `Tab` → `A` | Open the assignee picker |
| `Tab` → `D` | Open the due date picker |
| `Tab` → `P` | Cycle priority (Low → Medium → High → Urgent) |
| `Tab` → `C` | Switch to Details tab and focus comment editor |
| `Tab` → `M` | Assign task to yourself |
| `Tab` → `F` | Toggle fullscreen drawer |
| `⌘D` / `Ctrl+D` | Duplicate task |
| `Tab` → `Delete` | Delete task (with confirmation) |

</Tab>
<Tab title="Rich Text Editor" icon="type">

Available in task descriptions, comments, and any rich text field.

| Shortcut | Action |
|----------|--------|
| `⌘B` / `Ctrl+B` | Toggle **bold** |
| `⌘I` / `Ctrl+I` | Toggle *italic* |
| `⌘U` / `Ctrl+U` | Toggle underline |
| `⌘K` / `Ctrl+K` | Insert or edit link |
| `Tab` | Indent list item |
| `Shift+Tab` | Outdent list item |

### @Mention Autocomplete

| Shortcut | Action |
|----------|--------|
| `↑` / `↓` | Navigate mention suggestions |
| `Enter` / `Tab` | Accept selected mention |
| `Escape` | Dismiss mention dropdown |

</Tab>
<Tab title="Messaging" icon="message-circle">

| Shortcut | Action |
|----------|--------|
| `Enter` | Send message |
| `Shift+Enter` | Insert newline (without sending) |

### @Mention Autocomplete

| Shortcut | Action |
|----------|--------|
| `↑` / `↓` | Navigate mention suggestions |
| `Enter` / `Tab` | Accept selected mention |
| `Escape` | Dismiss mention dropdown |

</Tab>
<Tab title="Image Viewer" icon="image">

| Shortcut | Action |
|----------|--------|
| `Escape` | Close lightbox |
| `+` / `=` | Zoom in |
| `-` | Zoom out |
| `0` | Reset zoom |

</Tab>
</Tabs>

---

## UI Shortcut Hints

Several interface elements display keyboard shortcut hints to help you discover shortcuts:

| Element | Hint |
|---------|------|
| Task search input | `/` badge inside the input |
| "+ New Task" button | `N` badge on the button |
| Sidebar collapse | `⌘\` shown on hover |
| Command Palette | `⌘K` shown in search placeholder |

> **See also:** [Tasks](./tasks/overview) for task management · [Messaging](./messaging) for chat features
