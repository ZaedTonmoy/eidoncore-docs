---
title: "AI Copilot"
description: "Work faster with EidonCore's role-aware AI Copilot — conversational assistance, 1-click workspace actions, and smart in-app automations across 18 modules."
---

## Overview

EidonCore features a deeply integrated, role-aware **AI Copilot** designed specifically for agencies. Unlike generic chatbots, the Copilot is context-grounded in your active workspace — understanding your clients, projects, tasks, invoices, time logs, and support tickets while strictly respecting your role's permissions and financial data boundaries.

```mermaid
graph TD
    A["Workspace Context (Active Page, Role, Permissions)"] --> B{"EidonCore AI Copilot"}
    B --> C["Conversational Copilot (Cmd+K Modal)"]
    B --> D["Embedded Micro-Interactions (Tickets, Tasks, Proposals)"]
    B --> E["Autonomous Automations (AI Triage, Routing)"]
    C --> F["1-Click Workspace Execution (with Human Confirmation)"]
    D --> F
    E --> G["Automated Triage & Routing"]
```

<Columns cols="3">
  <Card title="Conversational Modal" icon="message-square" href="#conversational-copilot">
    Access anywhere with Cmd+K or the floating launcher for multi-turn planning and queries.
  </Card>
  <Card title="1-Click Actions" icon="zap" href="#1-click-workspace-actions">
    Generate tasks, draft proposals, create invoices, and log time with human review before saving.
  </Card>
  <Card title="Embedded AI" icon="sparkles" href="#in-app-embedded-ai">
    Smart draft replies in tickets, autonomous ticket triage, and task breakdown generators.
  </Card>
</Columns>

---

## Dual AI Access Surfaces

EidonCore delivers AI capabilities through two distinct interfaces:

<Tabs>
  <Tab title="Conversational Modal" icon="message-square">
    The central Copilot modal can be opened from any page in the platform:

    - **Keyboard Shortcut** — Press `Cmd+K` (macOS) or `Ctrl+K` (Windows/Linux)
    - **Floating Launcher** — Click the floating ✨ AI button in the bottom-right corner of your screen

    The modal features a continuous multi-turn chat thread, persistent bottom composer, interactive follow-up suggestion chips, and full awareness of your current screen.
  </Tab>

  <Tab title="In-App Micro-Interactions" icon="sparkles">
    Targeted AI assistants embedded directly into your daily workflow:

    - **Ticket Drawer** — ✨ **AI Draft Reply** analyzes ticket history and suggests polished client responses
    - **Automations Engine** — Autonomous **AI Ticket Triage** classifies incoming support requests
    - **Task Drawer** — Subtask breakdown and description enhancement
    - **Proposal Builder** — Executive summary and deliverables generator
    - **Invoicing** — Intelligent payment reminders and invoice summaries
  </Tab>
</Tabs>

---

## Conversational Copilot

The Copilot modal provides an interactive chat interface that understands both broad workspace questions and pinpoint operational requests.

### Key Capabilities

- **Multi-Turn Threading** — Maintain context across turns. The Copilot remembers earlier questions and refines its answers as you chat.
- **Relative Entity Resolution** — Natural language references are resolved automatically. Phrases like *"assign that to Sarah"*, *"create a subtask for it"*, or *"invoice them for the unbilled hours"* correctly target the previously mentioned entity.
- **Interactive Follow-up Chips** — After answering, the Copilot suggests relevant next steps as clickable chips so you can take action without typing.
- **Page Context Awareness** — When you open the Copilot on a project or client page, it automatically scopes its analysis to that entity.

```mermaid
sequenceDiagram
    participant User
    participant Copilot as EidonCore Copilot
    participant Engine as AI Subsystem
    participant Workspace as Workspace Database
    User->>Copilot: "What tasks are overdue on the Acme redesign?"
    Copilot->>Engine: Resolve page context & fetch tasks
    Engine->>Workspace: Query tasks (Scoped by user role)
    Workspace-->>Engine: Overdue tasks data
    Engine-->>Copilot: Grounded answer + Action Chips
    Copilot-->>User: Lists tasks + [Create Follow-up] [Reassign Tasks] chips
```

---

## 1-Click Workspace Actions

The Copilot is not just an advisory tool; it can perform real workspace operations on your behalf. To ensure complete safety, every write operation uses **human-in-the-loop confirmation**.

<Steps>
  <Step title="Ask the Copilot" icon="message-square" titleType="p">
    Describe what you want to achieve in natural language:
    > *"Create a high-priority task in Website Redesign called 'Update SSL Certificates' assigned to Alex, due Friday."*
  </Step>

  <Step title="Review the Action Card" icon="eye" titleType="p">
    The Copilot parses your request, checks permissions, and presents a visual **Action Card** showing the exact fields to be created or updated.
  </Step>

  <Step title="Confirm & Commit" icon="check-circle" titleType="p">
    Click **"Confirm & Create"** (or make inline adjustments). The action commits directly to the database and provides an instant link to the new record.
  </Step>
</Steps>

### Supported 1-Click Actions

| Action | What the Copilot Can Do | Required Role Permission |
|--------|-------------------------|--------------------------|
| **Create Task** | Create tasks with assignees, priorities, due dates, and tags | `TASKS_CREATE` |
| **Log Time** | Record billable or non-billable time entries on tasks or projects | `TIME_LOG` |
| **Create Ticket** | Open client support tickets with categorization and priority | `TICKETS_CREATE` |
| **Draft Proposal** | Generate structured client proposals with milestone scopes | `PROPOSALS_CREATE` |
| **Create Invoice** | Generate draft invoices with line items and payment terms | `INVOICES_CREATE` |
| **Add CRM Note** | Record meeting notes, call summaries, or follow-ups on organizations | `CLIENTS_EDIT` |
| **Update Status** | Change task, project, or ticket statuses | Respective `*_MANAGE` permission |

---

## 18-Module Deep Integration

The Copilot connects to 18 workspace modules, allowing you to cross-reference data that normally spans multiple screens:

<ExpandableGroup>
  <Expandable title="Executive & Project Management" default-open="true">
    - **Dashboard** — Summarize revenue velocity, project completion rates, and outstanding blockers
    - **Projects** — Audit milestones, budget consumption, delivery timelines, and risk factors
    - **Tasks** — Identify bottleneck assignees, stale tasks, missing estimates, and sprint velocity
    - **Time Tracking** — Calculate team billable utilization, overtime hours, and unbilled time
  </Expandable>

  <Expandable title="Client Relations & Commerce" default-open="false">
    - **CRM & Clients** — Review client health scores, recent interactions, contract expiry, and deal value
    - **Proposals** — Synthesize intake form briefs into comprehensive statement-of-work proposals
    - **Offerings** — Recommend catalog services and pricing packages based on client needs
    - **Intake Forms** — Analyze form submissions and extract requirements into project tasks
  </Expandable>

  <Expandable title="Support & Communication" default-open="false">
    - **Tickets** — Identify recurring client bugs, summarize support ticket history, and track SLA health
    - **Messaging** — Catch up on unread channel threads and extract actionable task briefs
    - **Files & Assets** — Locate relevant project documents, briefs, and deliverables
  </Expandable>

  <Expandable title="Finance & Governance" default-open="false">
    - **Invoices & Billing Hub** — Identify aging receivables, draft payment reminder emails, and check retainer MRR
    - **Automations** — Create and troubleshoot event-condition-action workflow rules
    - **Settings & Roles** — Explain permissions, member access levels, and security audit logs
  </Expandable>
</ExpandableGroup>

---

## In-App Embedded AI

Beyond the conversational modal, targeted AI assistants are embedded across specific workspace surfaces:

### 1. ✨ AI Draft Reply in Tickets

When reviewing a support ticket in the TicketDrawer, click **"✨ AI Draft Reply"**:

- Analyzes the ticket subject, description, client conversation history, and linked service terms
- Suggests a comprehensive, empathetic response
- Allows you to adjust tone (**Professional**, **Friendly**, **Technical**, or **Concise**)
- Drafts appear in the reply composer for review before sending

<Callout kind="tip">
  The AI Draft Reply never sends messages automatically. You always have full editorial control before the reply is published to the client portal or sent via email.
</Callout>

### 2. Autonomous AI Ticket Triage

The automations engine includes the `ai_triage_ticket` action:

- Evaluates incoming ticket descriptions for intent, complexity, and sentiment
- Suggests category classification (`BUG`, `QUESTION`, `FEATURE_REQUEST`, `INCIDENT`)
- Detects urgent frustration signals and auto-escalates priority to `HIGH` or `URGENT`
- Posts an internal diagnostic note for the support team and can assign the ticket to the appropriate team pool

### 3. Task Breakdown Generator

When creating complex tasks, use **"AI Task Breakdown"** to decompose broad project deliverables into actionable subtasks with checklist items and estimated hours.

### 4. AI Strategic Delivery Briefings

On the Projects portfolio page (`/projects`), the **AI Delivery Pulse** provides high-level executive briefings on delivery velocity, upcoming milestones, and potential delivery bottlenecks. Opening the **AI Intelligence Drawer** surfaces a 0–100 Delivery Health Score with 1-click Copilot action recommendations.

### 5. Team Assistant & Onboarding Briefs (`TeamAiBrief`)

In the Team workspace (`/team`), agency leaders can launch contextual Copilot prompts to generate:
- Role responsibility definitions and performance expectations
- Structured 5-day new-hire onboarding checklists
- Project handoff guides when reassigning team members

---

## Role-Aware Security & Financial Masking

EidonCore's AI operates under strict multi-tenant isolation and 8-role security boundaries:

```mermaid
graph LR
    A[User Request] --> B[AI Security Gatekeeper]
    B -->|Check Membership| C{Role & Permissions}
    C -->|Agency Owner / Admin| D[Full Access including Financial Margins & Rates]
    C -->|Project Manager| E[Delivery & Task Data, Masked Profit Margins]
    C -->|Team Member| F[Assigned Work & Delivery, Financials Completely Hidden]
    C -->|Client Portal Users| G[Client-Scoped Requests, Internal Notes & Rates Redacted]
```

- **Strict Tenant Scoping** — The AI can only access data belonging to your authenticated agency. Cross-agency data leakage is architecturally impossible.
- **Financial Masking** — Team members without `INVOICES_VIEW` or `REPORTS_VIEW` cannot query profit margins, team hourly costs, or agency billing secrets.
- **Client Redaction** — If a client accesses portal AI features, internal notes, staff hourly costs, team assignments, and non-client projects are completely excluded from context.

---

## Plan Availability

| AI Feature | Free Plan | Pro Plan ($29/mo) | Enterprise ($79/mo) |
|------------|:---------:|:-----------------:|:-------------------:|
| **Conversational Copilot** | Limited (25 runs/mo) | Included (1,000 runs/mo) | Unlimited |
| **1-Click Workspace Actions** | ✓ | ✓ | ✓ |
| **✨ Ticket AI Draft Reply** | ✗ | ✓ | ✓ |
| **Autonomous AI Triage** | ✗ | ✓ | ✓ |
| **External AI Connector (MCP)** | ✗ | ✓ | ✓ |

> **See also:** [AI Connector (MCP)](./settings/ai-connector) for connecting external editors like Claude, Cursor, and Windsurf to your workspace.
