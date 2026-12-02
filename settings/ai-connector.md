---
title: "AI Connector"
description: "Connect AI assistants like Claude, Cursor, Windsurf and VS Code to your workspace with the AI Connector (MCP)."
---

Connect AI assistants and AI code editors to your workspace. The AI Connector uses the Model Context Protocol (MCP) standard to let compatible AI tools read and manage your projects, tasks, invoices and more, within each person's own permissions.

<Callout kind="info">
The AI Connector is available on **Pro**, **Enterprise** and every **lifetime** plan. What it may change depends on your plan (see [What the AI Connector Can Change](#what-the-ai-connector-can-change)). See [Plan & Billing](./billing) for the plan comparison.
</Callout>

---

## Compatible Tools

The AI Connector works with any MCP client that supports OAuth sign-in, including:

| Tool | Type |
|------|------|
| **Claude Desktop** (Anthropic) | AI assistant |
| **Cursor** | AI code editor |
| **Windsurf** | AI code editor |
| **VS Code** (and VS Code Insiders) | Code editor with AI tools |
| **Any MCP client** | Any client that supports the Streamable HTTP transport and OAuth 2.1 with PKCE |

---

## Setting Up

Go to **Settings › Integrations › AI Connector**.

<Steps>
<Step title="Enable the connector" icon="toggle-right">
Turn on **Enable AI Connector**. It is off until an owner or admin turns it on.
</Step>
<Step title="Copy the MCP Server URL" icon="copy">
Copy the **MCP Server URL** from **Connection Details**. No API key is needed: your AI tool asks you to sign in.
</Step>
<Step title="Add it to your AI tool" icon="link">
Add the URL as an MCP server in your tool (see the steps below).
</Step>
<Step title="Sign in and authorize" icon="shield-check">
Your browser opens your workspace's consent page. Review which modules the AI can use with your role, and approve the connection.
</Step>
</Steps>

<ExpandableGroup>
<Expandable title="Claude Desktop" default-open="true">
1. Open Claude Desktop › **Settings** and go to the **Developer** tab.
2. Click **Edit Config** and add a new entry under `mcpServers` with your MCP Server URL.
3. Restart Claude Desktop. It asks you to sign in.
</Expandable>
<Expandable title="Cursor">
1. Open Cursor › **Settings** › **MCP**.
2. Click **+ Add new global MCP server**.
3. Paste the MCP Server URL and set the transport to **Streamable HTTP**.
4. Save. Cursor opens a browser window for sign-in.
</Expandable>
<Expandable title="Windsurf">
1. Open Windsurf › **Settings** › **MCP Configuration**.
2. Click **Add Server** and choose the **Streamable HTTP** transport.
3. Paste the MCP Server URL and save. Windsurf opens your browser for sign-in.
</Expandable>
<Expandable title="VS Code and any other MCP client">
1. In your client's MCP configuration, add a new server with the `streamable-http` transport.
2. Set the URL to your MCP Server URL.
3. On first connection, your browser opens for sign-in and authorization.

{/* VERIFY: VS Code-specific menu steps (the settings page shows only the generic steps for VS Code) */}
</Expandable>
</ExpandableGroup>

<Callout kind="alert">
AI features must be turned on for the workspace. If an owner or admin turns them off in **Settings › Agency › Security**, AI assistants can't connect.
</Callout>

### OAuth Authorization

The AI Connector uses **OAuth 2.1 with PKCE**. When connecting:

1. Your AI tool opens your workspace's consent page
2. You review which capabilities are available and which are restricted for your role
3. You approve the connection
4. The AI tool receives secure, time-limited tokens

Refresh tokens are single-use and rotate automatically. You can revoke access at any time (see [Active Sessions](#active-sessions)).

---

## Available Modules

The AI Connector provides **20 modules** with over 120 tools. In the settings page, click any module under **Module Reference** to see its tools and example prompts.

<ExpandableGroup>
<Expandable title="Work Management" default-open="true">

| Module | Capabilities |
|--------|-------------|
| **Projects** | Projects, milestones, budgets, templates, timers |
| **Tasks** | Task management, time tracking, checklists, subtasks |
| **Automations** | Workflow automation rules, creation and logs |
| **Templates** | Project templates and creating projects from them |

</Expandable>
<Expandable title="Financial" default-open="false">

| Module | Capabilities |
|--------|-------------|
| **Invoices** | Invoice listing, creation, sending, payments, recurring |
| **Recurring Invoices** | Recurring invoice schedules and creation |
| **Proposals** | Proposal viewing and management |
| **Services** | Service catalog, creation and management |

</Expandable>
<Expandable title="People & Communication" default-open="false">

| Module | Capabilities |
|--------|-------------|
| **Clients** | CRM contacts, notes, follow-ups, client management |
| **Team** | Team members, workload and profiles |
| **Messaging** | Team and client messaging, direct messages, search |
| **Tickets** | Support tickets, replies and assignment |
| **Email** | Linked client email threads and the Capture inbox |
| **Notifications** | View and manage notifications |

</Expandable>
<Expandable title="Analytics & Utilities" default-open="false">

| Module | Capabilities |
|--------|-------------|
| **Dashboard** | Executive, personal and organization briefings |
| **Reports** | Analytics and financial summaries |
| **Client Reports** | Generate and send client reports |
| **Files** | Document and file management |
| **Search** | Global search across all records |
| **Settings** | Workspace configuration and information |

</Expandable>
</ExpandableGroup>

### What the AI Connector Can Change

| Plan | Read | Write |
|------|------|-------|
| Pro / Lifetime tier 1 | Every module | Tasks only |
| Enterprise / Lifetime tiers 2–5 | Every module | Every module |

AI tools always act with the connected person's own permissions. What an AI tool writes (messages, ticket replies, proposal sections, task text, automation emails) is kept to the formatting your own editor supports, and the AI is told when something was simplified.

### Monthly Calls

AI Connector calls count toward a monthly allowance, shown in **Settings › Plan**:

| Plan | Calls per Month |
|------|-----------------|
| Pro | 5,000 |
| Enterprise | 100,000 |
| Lifetime tier 1 / 2 / 3 / 4 / 5 | 1,000 / 5,000 / 15,000 / 30,000 / 60,000 |

---

## AI Approvals

Before the AI Connector deletes something or sends anything to a client, **you** approve it in EidonCore. The AI tool can't approve on your behalf.

- The request appears in your **notification bell** with **Approve** and **Deny**, and in **Settings › Integrations › AI Connector** under **Waiting for your approval**.
- Each request says exactly what will happen: the record, the recipients, the total, the full message, and every link with the site it really opens. Text your client wouldn't be able to read (for example, words in the background color or too small to see) is pointed out.
- An approval works **once**, for that exact request, within **10 minutes**. If the record changes in the meantime, the AI must ask again.
- Up to 20 requests can wait for one person at a time.
- Only you can answer your own requests, from your own web session, never while "viewing as" someone.

<ExpandableGroup>
<Expandable title="Actions that need approval">

- Sending an invoice, or voiding one
- Sending a proposal
- Sending a client report
- Deleting a client, task or file
- Removing a member from a project
- Sending a message in a client conversation, or to anyone outside your team
- Replying to a ticket (internal notes excepted)
- Adding a task comment that clients can read (AI comments are internal by default)
- Creating an automation with a step that reaches clients, or turning such a rule on
- Changing an offering that is live in your store, or switching one back on

Messages in team-only conversations, internal replies and notes, and turning a rule off don't need approval.

</Expandable>
</ExpandableGroup>

---

## Configuration

Only Agency Owners and Admins can change AI Connector settings; other members see them read-only.

### Exposed Modules

Choose which modules AI assistants can use under **Exposed Modules**. Unchecking a module hides its tools from all connected sessions, even if the person has the permissions. When none are selected, all modules are available.

### Eligible Roles

Choose which agency roles can connect AI assistants under **Eligible Roles**. Until you change it, **Owner**, **Admin** and **Project Manager** can connect. People with other roles are refused at sign-in and on every request. Client portal users can never connect.

### Rate Limit

Set the maximum number of AI tool calls per minute for the whole workspace: **10**, **25** or **60** (the default is 60). Lower values reduce load. If the limit is reached, the AI tool gets a temporary error and can retry shortly.

### AI Instructions

Enter workspace-wide guidance in **AI Instructions**. These instructions are included in every AI session.

<Callout kind="tip">
Use AI instructions to set naming conventions, tone and preferred workflows. For example: "Always prefix task names with the project code" or "Use ISO date format in descriptions".
</Callout>

---

## Active Sessions

View and manage connected AI tools under **Active Sessions**:

- See who is connected, when each session was connected, when it was last active and when it expires
- Revoke one session with **Revoke**, or every session with **Revoke All**

**Recent Activity** lists recent AI tool calls with the person, the tool, the result and the time. Resetting your password also signs out your connected AI tools.

---

## Security

- **OAuth 2.1 with PKCE**: industry-standard sign-in, with no API keys stored in config files
- **Token rotation**: refresh tokens are single-use; old tokens are revoked automatically
- **Audit trail**: every tool call is logged with the person, action, input and result
- **Live permission checks**: permissions are checked on every request, so revocations take effect instantly
- **Workspace isolation**: AI tools can only reach data in your workspace
- **Your approval for deletes and sends**: see [AI Approvals](#ai-approvals)

---

## Related

<Columns cols="3">
<Card title="Security" icon="shield" href="../security/overview">
Workspace-wide security features, 2FA, and session management.
</Card>
<Card title="Roles & Permissions" icon="lock" href="./roles">
Configure team roles and control access levels.
</Card>
<Card title="Plans & Billing" icon="credit-card" href="./billing">
Compare plan features and manage your subscription.
</Card>
</Columns>
