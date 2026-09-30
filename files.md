---
title: "File Management"
description: "Upload, organize, and manage files across projects and tasks with drag-and-drop, filtering, and plan-based storage limits."
---

Upload, organize, and manage files across your agency workspace. Files can be attached to projects, tasks, or stored in the agency-wide file browser.

---

## Uploading Files

### How to Upload

Files can be uploaded in several places:

| Location | How |
|----------|-----|
| **Projects → Files tab** | Drag and drop or click to browse |
| **Task Drawer → Attachments** | Drag and drop or click to browse |
| **Agency Files page** | Drag and drop to the files page |
| **Branding settings** | Logos, favicons, and signatures |
| **Invoice signatures** | Signature images |

All uploads use a simple **drag-and-drop** interface — you can also click the upload area to browse your files.

### Supported Files

File types are validated on upload — only safe, common file types are accepted:

- **Images**: JPG, PNG, GIF, SVG, WebP
- **Documents**: PDF, DOC, DOCX, TXT
- **Spreadsheets**: XLS, XLSX, CSV
- **Archives**: ZIP
- **Media**: MP4, MP3, WAV, WebM

<Callout kind="alert">
Files that don't match an allowed MIME type are rejected on upload. Rename or re-export the file in a supported format.
</Callout>

```mermaid
graph LR
    A["Upload File"] --> B{"Valid Type?"}
    B -->|Yes| C{"Under Size Limit?"}
    B -->|No| D["❌ Rejected"]
    C -->|Yes| E["✅ Stored"]
    C -->|No| D
```

### Size Limits

- **Maximum file size**: 10 MB per file
- **Branding images** (logos, favicons): Up to **5 MB**
- **Message attachments**: Varies by plan (see [Messaging](./messaging#file-attachments))

> Total storage is limited by your plan. See [Settings](./settings/billing#plans--billing) for storage limits per plan.

---

## Agency Files Manager

The **Files** page (`/files`, available under Tools in the sidebar) provides a centralized, agency-wide file management console.

### Storage Quota & Stats Strip

Four KPI metric tiles monitor organization-wide storage at a glance:

| Tile | What It Shows |
|------|--------------|
| **Total Files** | Total file count across projects, tasks, tickets, and direct uploads |
| **Documents** | Count of PDF, Word, and spreadsheet documents |
| **Images** | Count of image files across the workspace |
| **Storage Quota Bar** | Live usage vs. plan capacity (`usedMB / limitMB`) with a progress bar that shifts from brand accent to warning (>70%) and danger (>90%) |

### View Modes & Lightbox

Toggle between three viewing formats using the segmented view switcher:
- **List View**: Compact rows displaying thumbnail, name, extension badge, context, size, upload date, and quick action icons.
- **Detail View**: Medium preview cards with uploader identity and timestamps.
- **Grid View**: Large visual thumbnail cards ideal for image galleries and creative assets.

<Callout kind="tip">
Clicking any image thumbnail opens a **full-resolution lightbox overlay**. Press `Escape` or click outside to dismiss.
</Callout>

### Virtual Folders

Organize files with custom **Virtual Folders** in the left sidebar:
- **Create Folders**: Add custom folders anytime to organize assets across multiple projects or clients.
- **Move Files**: Select files and use the **"Move to Folder"** action in the fixed bottom bulk action bar.
- **Rename & Delete**: Rename or delete folders without deleting the underlying files (files revert to root).

### 420px File Details Panel

Clicking any file row opens a dedicated slide-out details panel:
- **Inline Rename**: Click the filename in the header to edit it directly—saves on Enter or blur without altering storage keys.
- **Context Breadcrumb**: Traces the file's lineage (e.g., `Client › Project › Task`, `Service › Offering`, or `Direct upload`).
- **Activity & Telemetry**: Displays uploader name, total download count, last accessed timestamp, and file size.
- **Direct Actions**: Download signed URL, toggle star pin/favorite, or permanently delete.

### Filter Dimensions & Search

The left sidebar provides multi-dimensional filtering:

| Filter | Options |
|--------|---------|
| **Source** | All, ⭐ Pinned, Project files, Task attachments, Ticket attachments, Offering files, Intake uploads, 📁 User folders |
| **Type** | All, Images, PDFs, Documents, Spreadsheets, Archives |
| **Client** | Filter files by client organization |

Combine filters with instant name search to locate any asset across your agency in seconds.

### Access & Permissions

The Files console is restricted to the **Agency Owner** by default to maintain privacy across all client accounts. Project-level and task-level files remain accessible to team members with project access.

---

## Project Files

Files uploaded within a project are accessible in the project's **Files** tab:

- All project members can view and download files
- **Pinned files** appear on the project overview page for quick access
- When a file is uploaded, all project members (except the uploader) receive a notification

> **See also:** [Projects](./projects#project-files) for project file management

---

## Task Attachments

Attach files directly to tasks via the task drawer:

- Files are stored both on the task and linked to the parent project
- Accessible from the task drawer's attachments section

---

## Storage Limits by Plan

| Plan | Storage Limit |
|------|:------------:|
| **Free** | 500 MB |
| **Pro** | 10 GB |
| **Enterprise** | 100 GB |

<Callout kind="info">
When approaching your storage limit, consider archiving old files or upgrading your plan.
</Callout>

> **See also:** [Settings](./settings/billing#plans--billing) for plan details and upgrading
