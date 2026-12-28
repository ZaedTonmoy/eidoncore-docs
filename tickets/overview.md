---
title: "Ticket Basics"
description: "Learn how the ticketing system works — create, assign, and resolve client support requests with structured workflows separate from your task system."
---

# Ticket Basics

The ticketing system provides structured support request management for your agency. Tickets represent **external requests** from your clients — bug reports, questions, feature requests, and support inquiries. They are separate from tasks, which represent internal work for your team.

## Tickets vs Tasks

Understanding the distinction between tickets and tasks is essential:

| Dimension | Tickets | Tasks |
|-----------|---------|-------|
| **Created by** | Clients (Org Owner, Admin, Member), or staff on their behalf | Agency team, and clients in their own projects |
| **Purpose** | External request management | Internal work management |
| **SLA tracking** | First response time, resolution time, breach alerts | No SLA concept |
| **Satisfaction** | CSAT ratings (1–5) from clients | No feedback loop |
| **Conversation** | Public replies + internal notes | Comments (internal/external) |
| **Billing** | Separate support billing pipeline | Project budget billing |

<Callout kind="tip">
  A ticket **can generate a linked task**. When work is needed, use **Convert to Task** to create a task in one of the client's projects. The ticket tracks the conversation and resolution; the task tracks the work.
</Callout>

## Creating a ticket

Tickets can be created from multiple sources:

<Tabs>
  <Tab title="Agency Side" icon="briefcase">
    Agency team members with permission to create tickets can create them **on behalf of a client**:

    1. Navigate to **Tickets** in the sidebar
    2. Click **New Ticket** (or press `N`)
    3. Fill in the subject and the description. You can drag files into the description
    4. Choose the **Organization**, **Type** and **Priority**
    5. Click **Create Ticket**
    6. Open the new ticket and use its **Details** tab to pick an assignee and add watchers

    <Callout kind="info">
      This is useful for capturing support requests received via phone calls, emails, or Slack messages outside the portal.
    </Callout>
  </Tab>

  <Tab title="Client Portal" icon="globe">
    Clients submit tickets from the portal's **New request** sheet:

    - **New request** at the top of the portal navigation, or the small tab on the right edge of portal pages
    - **Report an issue** on a project page (pre-fills the project)
    - **Request support** on the portal Home

    The form includes: Subject, Description (rich text with file upload), Type and Priority (default: Medium). Some types can ask extra questions (see [Ticket forms](./features#ticket-forms)). See [Client Portal Tickets](./portal) for the client's view.
  </Tab>

  <Tab title="Inbound Email" icon="mail">
    Turn incoming client emails into support tickets automatically (**Pro** and **Enterprise**):

    - Forward your agency's support address to your dedicated support mailbox
    - When a client sends an email, a ticket is created in your default status
    - Mail from someone EidonCore doesn't know waits on the Tickets page. Click **N emails to route** to turn it into a ticket or dismiss it
    - Email attachments are uploaded and linked directly to the ticket
    - See [Email Integration](../email-integration) for full setup details
  </Tab>

  <Tab title="Messaging" icon="message-circle">
    Create a ticket from a conversation:

    1. Open a message's **⋯** menu and choose **Turn into work…**
    2. Under **Make it a**, choose **Ticket** and check the details
    3. Tick **Tell the client** if you want a short note with the ticket number posted in the conversation
    4. Click **Save selected**

    **Turn into work…** is for your team, and is shown when AI is available to you. See [Messaging](../messaging#turn-a-message-into-work). [Automations](../automations) can also turn a message into a ticket.
  </Tab>
</Tabs>

## Working with the ticket list

The **Tickets** page has two tabs for people who can manage tickets: **Triage** (new requests, see [below](#triage)) and **All tickets**. Everyone else goes straight to the list.

- Switch between **List** and **Board**. The board has one column per status. Your choice is remembered
- Search (press `/`), and filter by priority, type or status
- Click a ticket to open it. **Replies** holds the conversation, **Details** holds the status, priority, type, assignee, watchers, tags and actions, and **Time** (your team only) holds logged time
- Changes made by other people appear without a refresh

People who can't manage tickets, such as an Agency Member by default, see and work on the tickets assigned to them.

## Ticket numbering

Every ticket receives a sequential, human-readable number formatted as **`TKT-{N}`** (e.g., TKT-1, TKT-104). Numbers are sequential per workspace.

## Ticket lifecycle

Every ticket follows a structured lifecycle through configurable statuses. Six default statuses are provided:

<Steps>
  <Step title="Open" icon="circle" titleType="p">
    The initial status when a ticket is created. The SLA clock starts ticking immediately.
  </Step>

  <Step title="Triaged" icon="search" titleType="p">
    The team has reviewed the ticket and determined priority and assignment. Still counts toward SLA time.
  </Step>

  <Step title="In Progress" icon="play" titleType="p">
    An agent is actively working on the ticket. SLA clock continues.
  </Step>

  <Step title="Waiting on Client" icon="clock" titleType="p">
    The agent needs information from the client. **The SLA clock pauses automatically** in this status.
  </Step>

  <Step title="Resolved" icon="check-circle" titleType="p">
    The issue has been addressed. The client receives a notification and, on plans with CSAT, a rating prompt, with one reminder after 48 hours. Resolved tickets close automatically after 7 days. The SLA clock stops while a ticket is resolved.
  </Step>

  <Step title="Closed" icon="lock" titleType="p">
    The ticket is confirmed complete. No further action expected.
  </Step>
</Steps>

<Callout kind="tip">
  On **Pro** and **Enterprise**, you can create **custom statuses** beyond the 6 defaults (with custom names, colors, SLA pause behavior and display order) under **Settings › Tickets › Statuses**.
</Callout>

## Ticket types

Every ticket has a type that categorizes the nature of the request:

| Type | Description |
|------|-------------|
| **Support** | General support or assistance needed |
| **Bug** | Something is broken or not working correctly |
| **Feature Request** | Client suggests a new capability |
| **Question** | Client needs clarification or information |
| **Change Request** | Client wants modifications to existing work |
| **Work Request** | Client asks for new work to be done |
| **Incident** | Something is down or seriously affected |
| **Other** | Anything that doesn't fit the above categories |

## Priority levels

Five priority levels determine SLA targets and notification urgency: **Low**, **Medium**, **High**, **Urgent** and **Critical**.

SLA targets are set per priority on **Pro** and **Enterprise**: click **SLA** on the **Tickets** page. The panel has two tabs, **SLA Targets** and **Business Hours**. Until you save targets, it offers these starting values:

| Priority | First Response | Resolution |
|----------|----------------|------------|
| **Critical** | 15 minutes | 2 hours |
| **Urgent** | 30 minutes | 4 hours |
| **High** | 1 hour | 8 hours |
| **Medium** | 4 hours | 24 hours |
| **Low** | 8 hours | 48 hours |

<Callout kind="info">
  Suggested values apply to nothing until you save them. A Critical ticket without its own saved target is held to the Urgent target. If you save **Business Hours**, the SLA clock only counts time on your working days, inside your office hours and in your timezone; otherwise it runs 24/7.
</Callout>

## Assignment

Tickets can be assigned to any agency team member:

- **Manual assignment** — pick the assignee in the ticket's **Details** tab
- **Auto-assignment rules** (Enterprise) — route tickets automatically based on type or priority using Specific User, Round Robin, or Least Busy, under **Settings › Tickets › Assignment Rules**
- **Triage** — review new requests and accept suggested assignees (see below)

When a ticket is assigned, the assignee is notified.

### Who hears about new tickets

Choose the people who are told about every new ticket under **Settings › Tickets › General**, in **Default Ticket Responders**. If you pick nobody, the Owner and Admins are told.

## Watchers & CC

Add stakeholders as **watchers** on a ticket. Watchers receive all public-facing notifications (new replies, status changes, resolution) without being the reporter or assignee. Watchers must be agency staff or contacts of the ticket's organization. People who can manage tickets add and remove watchers in the ticket's **Details** tab. Client contacts can choose to watch a ticket themselves.

## Ticket sources

Tickets can originate from multiple channels:

| Source | Description |
|--------|-------------|
| **Portal** | Submitted via the client portal |
| **Email** | Created from inbound email (Pro and Enterprise) |
| **Messaging** | Created from a chat message |
| **Pay page** | A question asked on an invoice's pay page |
| **On behalf** | Created by an agency team member for a client |
| **Internal** | Created by the agency for internal follow-up |

Automations can also create tickets (see [Automations](../automations)).

## Triage

**Tickets › Triage** collects new asks from clients in one inbox: tickets, work requests, support emails, task requests from the portal and quote requests. It's available to people who can manage tickets.

<Image src="https://eidoncore.com/images/docs/tickets-triage.webp" alt="The Triage tab with four requests on the left and one open on the right, with a suggested priority, a question for the client and the button to accept the checked suggestion." width="1600" height="1258" />

Filter the inbox by where requests came from, and sort it by newest, oldest or **Reply due first**. For each request, Triage suggests the **organization**, **project**, **list**, **assignee** and **priority**, flags possible **duplicates** and missing information, and shows the evidence for each suggestion. Suggestions come from your own rules first; click **Suggest for new requests** to have AI read requests too. Support emails always stay rule-based.

From Triage you can:

- **Accept** suggestions one by one or all checked ones at once (press `A`), or **Change** any field
- **Merge** a duplicate into the original, or mark it **Not a duplicate**
- **Ask the client** a question or **Decline…** with a message (both go out as a public reply)
- **Convert** a request to a task in a project, or a feature or change request to a proposal (Pro and Enterprise)
- **Snooze** a request for a few days (only for you) or **Remove from Triage**
- Look back at **Snoozed** requests and those **Declined this week**

<Callout kind="info">
  Nothing changes until you click. Every Triage action is recorded in the audit log, with what AI suggested.
</Callout>
