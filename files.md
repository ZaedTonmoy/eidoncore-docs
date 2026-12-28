---
title: "File Management"
description: "Upload, organize, and manage files across projects and tasks, with virus scanning, public links, and plan-based storage limits."
---

Upload, organize, and manage files across your agency workspace. Files can be attached to projects, tasks, tickets and offerings, or stored in the agency-wide file browser.

---

## Uploading Files

### How to Upload

| Location | How |
|----------|-----|
| **Projects → Files tab** | Click **New › Upload file** and choose up to 20 files at once |
| **Tasks** | Use the paperclip in the description or a comment, or drag files into the text |
| **Agency Files page** | Click **Upload**, or drag and drop onto the page |
| **Branding settings** | Logos, favicons, and signatures |
| **Offerings** | Gallery images and product files |

### Supported Files

Only safe, common file types are accepted:

- **Images**: JPG, PNG, GIF, WebP, SVG, BMP, ICO
- **Documents**: PDF, DOC, DOCX, XLS, XLSX, PPT, PPTX, TXT, CSV
- **Archives**: ZIP, RAR, GZ
- **Video**: MP4, WebM, MOV
- **Audio**: MP3, WAV, OGG

<Callout kind="alert">
Files of any other type are rejected on upload. Re-export the file in a supported format.
</Callout>

```mermaid
graph LR
    A["Upload File"] --> B{"Valid Type?"}
    B -->|Yes| C{"Under Size and Storage Limit?"}
    B -->|No| D["❌ Rejected"]
    C -->|Yes| E["Virus scan"]
    C -->|No| D
    E -->|Clean| F["✅ Available"]
    E -->|Infected| G["❌ Removed"]
```

### Size Limits

| Plan | Largest file |
|------|:------------:|
| **Free** | 5 MB |
| **Pro** | 25 MB |
| **Enterprise** | 50 MB |

- **Branding and offering gallery images**: up to **5 MB**
- **Message attachments**: see [Messaging](/messaging#file-attachments)

---

## Virus Scanning

New uploads are checked for viruses.

- **Clients see a file only once it's confirmed clean.** Until then, they see that it's being checked. Your team and the person who uploaded it can see it straight away.
- If a check takes unusually long, the file is released after about a day and is still scanned.
- **Infected files are removed**, and the uploader and the workspace owners are notified.
- Public images, product files and chat attachments are scanned before they're stored.

Your plan includes a monthly allowance of file scans, shown as **Virus scans** in **Settings › Plan & Billing**. When it is used up, new files wait, and clients see them once they are scanned.

---

## Public File Links

Some files need a permanent public link, for example a logo in an email or an attachment in a public proposal. A published copy keeps working even if the original file, or the proposal it came from, is deleted.

| Who | What they can publish |
|-----|-----------------------|
| Members with **Manage Files** | Any file |
| Other team members | Pictures (logos, covers, images in text) and attachments on proposals they can edit |
| Clients | Nothing |

---

## Agency Files Manager

The **Files** page (`/files`, under **Tools** in the sidebar) is an agency-wide file console.

### Storage Quota & Stats Strip

| Tile | What It Shows |
|------|--------------|
| **Total Files** | All files across projects, tasks, tickets, offerings and direct uploads |
| **Images** | Image files across the workspace |
| **Documents** | PDF, Word and spreadsheet documents |
| **Storage Quota** | Usage against your plan, turning to a warning above 70% and red above 90% |

### View Modes & Lightbox

- **List View**: Compact rows with thumbnail, name, type, context, size and upload date
- **Detail View**: Medium preview cards with uploader and dates
- **Grid View**: Large thumbnails for images and creative assets

Files load 200 at a time; click **Load more** for the rest. Sort by date, name, size or type.

<Callout kind="tip">
Clicking an image thumbnail opens a **full-size lightbox**. Press `Escape` or click outside to close it.
</Callout>

### Virtual Folders

- **Create Folders** to organize files across projects or clients
- **Move Files**: select files and click **Move** in the bulk action bar, then pick a folder or type a new folder name. An empty folder isn't kept, so move files into it straight away
- **Remove a folder** without deleting the files in it; they move back to **Root**. To rename a folder, move its files to a new one
- **Bulk download or delete** selected files

### File Details Panel

Click a file to open its details:

- **Rename** the file by clicking its name
- **Context** — where the file lives, such as `Client › Project › Task` or `Direct upload`
- **Activity** — uploader, download count, last accessed and size
- **Actions** — Download, Pin or Unpin, Delete

<Image src="https://eidoncore.com/images/docs/files-details.webp" alt="The Files page in Detail view with the details panel open for a menu page design, showing its preview, type, size, project and uploader." width="1600" height="900" />

### Filters & Search

| Filter | Options |
|--------|---------|
| **Source** | All, Pinned, Project files, Task attachments, Ticket attachments, Offering files, Intake uploads, Org documents, Direct uploads, your folders |
| **Type** | All, Images, PDFs, Documents |
| **Client** | Filter by client organization |

### Access & Permissions

The Files page is open to members with the **Manage Files** permission — the Owner and Admins by default, plus any custom role you give it to. Project and task files stay available to team members with access to that project.

---

## Project Files

Files uploaded within a project are in the project's **Files** tab:

- Everyone on the project team can view and download them. Clients see only the ones marked **Shared**
- Each file keeps its **versions**: upload a new one, download an earlier one or restore it
- Send a shared file for the client's **approval**, or **request files** from the client
- **Pinned files** appear on the project overview
- **Docs** you write in a project are kept there too, and download as PDF or Word
- When a file is uploaded, the project's team members are notified. Clients are notified too when your team uploads a file shared with them.

> **See also:** [Projects](/projects#files-and-docs) for project files, docs, versions and approvals

---

## Task Attachments

Files you add to a task's description or comments show in the **Attachments** section of the task drawer. They're stored on the task and linked to its project, where the **Files** tab lists them too.

> **See also:** [Task Features](/tasks/features#file-attachments) for attaching files to a task

---

## Storage Limits by Plan

| Plan | Storage Limit |
|------|:------------:|
| **Free** | 500 MB |
| **Pro** | 10 GB |
| **Enterprise** | 100 GB |

**What counts:** uploaded files, chat attachments, invoice documents and receipts, project documents, and written docs. **Stored email doesn't count** toward storage.

An upload that would go over your limit is refused, and the workspace owners are notified.

**Settings › Plan & Billing** shows your plan's exact storage and how much is used.

> **See also:** [Settings](/settings/billing#plans-billing) for plan details and upgrading
