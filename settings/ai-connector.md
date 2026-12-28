---
title: "AI Connector"
description: "Connect AI assistants like Claude, ChatGPT, Cursor, Windsurf and VS Code to your workspace with the AI Connector (MCP)."
---

Connect AI assistants and AI code editors to your workspace. The AI Connector uses the Model Context Protocol (MCP) standard to let compatible AI tools read and manage your projects, tasks, invoices and more, within each person's own permissions.

<Callout kind="info">
The AI Connector is available on **Pro**, **Enterprise** and every **lifetime** plan. What it may change depends on your plan (see [What the AI Connector Can Change](#what-the-ai-connector-can-change)). See [Plan & Billing](./billing) for the plan comparison.
</Callout>

---

## Compatible Tools

The AI Connector works with MCP clients that support remote servers and OAuth sign-in, including:

| Tool | Type |
|------|------|
| **Claude** (web, desktop and phone) | AI assistant |
| **ChatGPT** (on accounts that allow custom MCP servers) | AI assistant |
| **Cursor** | AI code editor |
| **Windsurf** | AI code editor |
| **VS Code** (and VS Code Insiders) | Code editor with AI tools |
| **Any MCP client** | Any client that supports the Streamable HTTP transport and OAuth 2.1 with PKCE |

---

## Setting Up

Go to **Settings › Integrations › AI Connector**.

<Image src="https://eidoncore.com/images/docs/ai-connector-connection-details.webp" alt="The Connection Details card with the MCP Server URL and a Copy button, above the list of compatible AI tools." width="1600" height="900" />

<Steps>
<Step title="Enable the connector" icon="toggle-right">
Next to **Enable AI Connector**, click **Enable**. It is off until an owner or admin turns it on.
</Step>
<Step title="Copy the MCP Server URL" icon="copy">
Under **Connection Details**, copy the **MCP Server URL**. It's your workspace's address followed by `/api/mcp`, for example `https://your-agency.eidoncore.com/api/mcp`. No API key is needed: your AI tool asks you to sign in.
</Step>
<Step title="Add it to your AI tool" icon="link">
Add the URL as a connector or MCP server in your tool (see the steps below).
</Step>
<Step title="Sign in and authorize" icon="shield-check">
Your browser opens your workspace. Sign in if you're asked to, check what the AI can use with your role, and click **Authorize**.
</Step>
</Steps>

Each person connects their own AI tool with their own account. The tool then sees and does only what that person can.

<ExpandableGroup>
<Expandable title="Claude (web, desktop and phone)" default-open="true">
1. In Claude, open **Customize › Connectors**.
2. Click **+ Add**, then **Add custom connector**.
3. Paste your MCP Server URL and click **Continue**.
4. Give it a name, such as your agency's name, and click **Add**.
5. Click **Connect**, then sign in to your workspace and click **Authorize**.

You set it up once: the connector then works in Claude on the web, on your computer and on your phone. On a Claude Team or Enterprise plan, an owner of your Claude organization adds the connector first, and then each person clicks **Connect**.

Claude's menus can change. If yours look different, see [Claude's guide to custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).
</Expandable>
<Expandable title="ChatGPT" default-open="false">
Custom MCP servers in ChatGPT depend on your ChatGPT plan, and a workspace admin may need to allow them first.

1. In ChatGPT on the web, open **Plugins**, click the plus button and choose **Add custom MCP server**.
2. Enter a name and paste your MCP Server URL as the **Server URL**.
3. Choose **OAuth** as the authentication, confirm that you want to continue, and create it.
4. Sign in to your workspace and click **Authorize**.

ChatGPT's menus change often. If yours look different, follow [OpenAI's guide to custom MCP servers](https://developers.openai.com/api/docs/guides/developer-mode).
</Expandable>
<Expandable title="Cursor" default-open="false">
1. Open Cursor › **Settings** › **MCP**.
2. Click **+ Add new global MCP server**.
3. Paste the MCP Server URL and set the transport to **Streamable HTTP**.
4. Save. Cursor opens a browser window for sign-in.
</Expandable>
<Expandable title="Windsurf" default-open="false">
1. Open Windsurf › **Settings** › **MCP Configuration**.
2. Click **Add Server** and choose the **Streamable HTTP** transport.
3. Paste the MCP Server URL and save. Windsurf opens your browser for sign-in.
</Expandable>
<Expandable title="VS Code and any other MCP client" default-open="false">
1. In your client's MCP configuration, add a new server with the `streamable-http` transport.
2. Set the URL to your MCP Server URL.
3. On first connection, your browser opens for sign-in and authorization.
</Expandable>
</ExpandableGroup>

<Callout kind="alert">
AI features must be turned on for the workspace. If an owner or admin turns off **Allow AI features** in **Settings › Agency › Security**, AI assistants can't connect.
</Callout>

### OAuth Authorization

The AI Connector uses **OAuth 2.1 with PKCE**. When connecting:

1. Your AI tool opens your workspace's consent page, which names the tool and the account you're signed in with.
2. You see what the AI can use. Anything it can't use is marked **Restricted** (your role) or **Not on your plan**, and actions that need your approval are marked **Asks you first**.
3. You click **Authorize**, or **Cancel** to stop.
4. The AI tool receives secure, time-limited tokens.

<Image src="https://eidoncore.com/images/docs/ai-connector-consent.webp" alt="The permission page for a project manager, where Tasks, Projects and Proposals can be read and changed, and Invoices and Clients are marked Restricted." width="1440" height="1620" />

Refresh tokens are single-use and rotate automatically. You can end access at any time (see [Disconnecting](#disconnecting)).

If the page says the request has expired, start again from your AI tool. If your AI tool can no longer sign in, remove the connector there and add it again.

---

## Try These Questions

Once you're connected, ask your AI tool in your own words:

- "Give me a daily briefing"
- "Show me all urgent tasks assigned to me"
- "Log 2 hours on the API integration task"
- "What projects are currently at risk?"
- "List all overdue invoices"
- "Show me all open high-priority tickets"
- "Which billable expenses on this project are not invoiced yet?"
- "Find everything related to this client"

You'll find more examples for each module under **Module Reference** on the AI Connector page.

---

## Available Modules

The AI Connector has **21 modules**, with 278 tools on Enterprise. On the settings page, click any module under **Module Reference** to see its tools and example prompts, and which tools your plan includes.

<Image src="https://eidoncore.com/images/docs/ai-connector-modules.webp" alt="The Module Reference with the Clients module open in a drawer that lists its read and write tools." width="1600" height="900" />

<ExpandableGroup>
<Expandable title="Work Management" default-open="true">

| Module | Capabilities |
|--------|-------------|
| **Projects** | Projects, milestones, budgets, members, updates and project docs, client file and approval requests |
| **Tasks** | Task management, time tracking and timers, checklists, subtasks, lists, statuses and saved views |
| **Automations** | Workflow automation rules, creation and logs |
| **Templates** | Project templates and creating projects from them |

</Expandable>
<Expandable title="Financial" default-open="false">

| Module | Capabilities |
|--------|-------------|
| **Invoices** | Invoice listing, creation, sending, payments, reminders and drafts from unbilled work |
| **Recurring Invoices** | Recurring invoice schedules and creation |
| **Proposals** | Proposal viewing, creation, new versions and reminders |
| **Services** | Your offerings: catalog, client services, orders, quote requests and cart links |
| **Expenses** | Agency expenses, totals, and billable and unbilled spend (read only) |

</Expandable>
<Expandable title="People & Communication" default-open="false">

| Module | Capabilities |
|--------|-------------|
| **Clients** | Client records, contacts, notes, follow-ups, contracts, portal access and portal announcements |
| **Team** | Team members, workload and profiles (read only) |
| **Messaging** | Team and client messaging, direct messages, scheduled messages and search |
| **Tickets** | Support tickets, replies, assignment and triage |
| **Email** | Linked client email threads, the Capture inbox, the log of emails sent and the email switches |
| **Notifications** | View and manage your notifications and your notification settings |

</Expandable>
<Expandable title="Analytics & Utilities" default-open="false">

| Module | Capabilities |
|--------|-------------|
| **Dashboard** | Executive, personal and organization briefings |
| **Reports** | Analytics and financial summaries |
| **Client Reports** | Generate and send client reports |
| **Files** | Document and file management |
| **Search** | Global search across all records |
| **Settings** | Workspace configuration and information (read only) |

</Expandable>
</ExpandableGroup>

### What the AI Connector Can Change

| Plan | Read | Write |
|------|------|-------|
| Pro | Every module | Tasks, and your own notifications |
| Enterprise | Every module | Every module that can be changed, except **Team**, **Settings** and **Expenses**, which are read only |

AI tools always act with the connected person's own permissions. What an AI tool writes (messages, ticket replies, proposal sections, task text, automation emails) is kept to the formatting your own editor supports, and the AI is told when something was simplified.

An AI tool can never change passwords, two-factor authentication or sign-in rules, roles, domains, your plan, payout accounts, the AI Connector's own settings, or its own approvals.

### Emails and Project Docs

- **Emails your workspace sent**: Owners and Admins can ask what was emailed to a client in the last 90 days, and which emails are turned off. The AI can also turn a kind of email off or on for your team, your clients or everyone, or for one client or service. This always needs your approval. It's the same list you see in **Settings › Email › Email log**.
- **Project docs**: the AI can write a new doc in a project, update it, pin it, and share it with the client or hide it. Sharing a doc, changing a doc the client can already see, and deleting one need your approval.

For example: "Which emails did we send Alpha Corp last month?" or "Write a kickoff brief as a doc in the website project."

### Monthly Calls

AI Connector calls count toward a monthly allowance, shown in **Settings › Plan & Billing**:

| Plan | Calls per Month |
|------|-----------------|
| Pro | 5,000 |
| Enterprise | 100,000 |

Calls made by your clients' own AI assistants count toward the same allowance.

---

## AI Approvals

Before the AI Connector deletes something or sends anything to a client, **you** approve it in EidonCore. The AI tool can't approve on your behalf.

<Image src="https://eidoncore.com/images/docs/ai-connector-approval.webp" alt="A request from Claude to send invoice LL-1044 for $890.00 waits for approval, with its line items and the buttons Deny and Approve." width="1600" height="900" />

<Steps>
<Step title="The AI asks" icon="bot">
The request appears in your **notification bell**, in **Settings › Integrations › AI Connector** under **Waiting for your approval**, and in **Notifications** in the phone app.
</Step>
<Step title="You check it" icon="list-checks">
Each request says exactly what will happen: the record, the recipients, the total, the full message, and every link with the site it really opens. Text your client wouldn't be able to read (for example, words in the background color or too small to see) is pointed out.
</Step>
<Step title="Approve or Deny" icon="shield-check">
Click **Approve** or **Deny**. When the AI asks for several things at once, they arrive together: approve them all, or untick the ones you don't want.
</Step>
<Step title="The AI carries on" icon="corner-down-right">
Tell the AI you've approved it. It asks again with the same details, from the same connection, and the action runs once.
</Step>
</Steps>

- An approval works **once**, for that exact request, within **10 minutes**. If the record changes in the meantime, the AI must ask again.
- Up to 20 requests can wait for one person at a time.
- Only you can answer your own requests, signed in as yourself, never while "viewing as" someone.

<ExpandableGroup>
<Expandable title="Actions that need approval" default-open="false">

**Money and sales**

- Sending or voiding an invoice, recording a payment, and sending a reminder or receipt
- Sending a proposal, or a reminder about one
- Changing a recurring invoice in a way that reaches the client
- Publishing an offering, changing one that is live in your store, or changing a client's service

**Clients**

- Sending a message in a client conversation, or to anyone outside your team
- Replying to a ticket (internal notes excepted), or changing a ticket's status when the client is told
- Replying to a client by email, or sending a re-engagement email
- Sending a client report
- Inviting someone to the portal or changing their access, and publishing a portal announcement
- Sharing a project update or doc with a client, and asking a client for files or an approval
- Adding a task comment that clients can read (AI comments are internal by default), or creating a public task link

**Workspace**

- Deleting a record, such as a client, project, task, invoice, doc or file
- Merging clients or tickets, or removing a member from a project
- Turning workspace emails off or on
- Creating an automation with a step that reaches clients, or turning such a rule on

Messages in team-only conversations, internal replies and notes, and turning a rule off don't need approval.

</Expandable>
</ExpandableGroup>

---

## Configuration

Only Agency Owners and Admins can change AI Connector settings; other members see them read-only.

### Exposed Modules

Choose which modules AI assistants can use under **Exposed Modules**. Unchecking a module hides its tools from all connected sessions, even if the person has the permissions. When none are selected, all modules are available.

### Eligible Roles

Choose which agency roles can connect AI assistants under **Eligible Roles**, including your custom roles. Until you change it, **Owner**, **Admin** and **Project Manager** can connect. People with other roles are refused at sign-in and on every request.

The **Clients** row shows whether your clients can connect. You change that with the **Client portal AI** switch (see [Clients and the AI Connector](#clients-and-the-ai-connector)).

### Rate Limit

Set the maximum number of AI tool calls per minute for the whole workspace: **10**, **25** or **60** (the default is 60). Lower values reduce load. If the limit is reached, the AI tool gets a temporary error and can retry shortly.

### AI Instructions

Enter workspace-wide guidance in **AI Instructions**, up to 2,000 characters. These instructions are included in every AI session.

<Callout kind="tip">
Use AI instructions to set naming conventions, tone and preferred workflows. For example: "Always prefix task names with the project code" or "Use ISO date format in descriptions".
</Callout>

---

## Clients and the AI Connector

Your clients can connect their own AI assistant to the portal too. They can when your plan includes the AI Connector, the connector is enabled, and **Client portal AI** is on in **Settings › Agency › Security**.

<Image src="https://eidoncore.com/images/docs/ai-connector-client.webp" alt="The AI Connector page in the client portal with the MCP Server URL and, under Your connections, Claude with a Disconnect button." width="1600" height="900" />

A client finds the MCP Server URL in the portal under **Settings › Integrations › AI Connector** and connects the same way. Their assistant sees only what they see in the portal. It can help them with their projects, tasks, requests, messages, files, proposals, services and, depending on their role, invoices.

A client's assistant can never pay, accept or sign a proposal, delete anything, or upload a file. The client does those in the portal. Clients see their own connections under **Your connections** and can end them with **Disconnect**.

To stop client connections, turn off **Client portal AI**. Your team keeps its own AI.

---

## Active Sessions

View and manage connected AI tools under **Active Sessions**:

- See who is connected, when each session was connected, when it was last active and when it expires
- Revoke one session with **Revoke**, or every session with **Revoke All**

**Recent Activity** lists recent AI tool calls with the person, the tool, the result and the time.

### Disconnecting

- **One connection**: click **Revoke** next to it in **Active Sessions**.
- **Everyone**: click **Revoke All**, or **Disable** next to **Enable AI Connector**. Disabling ends every session, and nobody can connect until you enable it again.
- **In your AI tool**: remove the connector there too, so it stops asking you to sign in.

Resetting your password also signs out your connected AI tools.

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
<Card title="AI Copilot" icon="sparkles" href="../ai-copilot">
The assistant built into EidonCore, and AI in every module.
</Card>
<Card title="Roles & Permissions" icon="lock" href="./roles">
Configure team roles and control access levels.
</Card>
<Card title="Plans & Billing" icon="credit-card" href="./billing">
Compare plan features and manage your subscription.
</Card>
</Columns>
