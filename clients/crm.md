---
title: "CRM & Intelligence"
description: "Track client health with reasons, act on what needs attention, log interactions and next steps, and use AI briefs with sources."
---

## Advanced CRM

Every plan includes the Organizations list, search and filters, the table and cards layouts, notes, tags, pins, the activity timeline, health, CSV import and export, merging and custom fields.

**Advanced CRM** is included on **Pro** and **Enterprise**. It adds:

| Feature | Where |
|---------|-------|
| **Pipeline board** and **forecast** | Organizations list |
| **Saved views** | Organizations list |
| **Bulk changes** (status, manager, tags, delete) | Organizations list |
| **Next steps** (follow-ups) | Organization Overview |
| **Interaction logs** (calls, meetings, emails, decisions and more) | Organization Activity |
| **Profitability** | Reports |

Your plan's features are listed in **Settings › Plan & Billing**.

---

## Client Health

Every Active or Paused organization gets a health score from 0 to 100, updated daily. Other stages show **Not scored**, and a new client with no projects, invoices or contact yet shows **Not enough data yet**. Health is available on every plan.

| Health | Score |
|--------|-------|
| ● **Healthy** | 70 or above |
| ● **Watch** | 40 to 69 |
| ● **Churn risk** | Below 40 |

### How the Score Is Worked Out

The score starts at 100 and loses points for each warning sign:

| Sign | Points Lost |
|------|-------------|
| Overdue invoices | 15 each, up to 45 |
| Late payment | 3, 8 or 15 when paid invoices were, on average, more than 7, 14 or 30 days late |
| No contact | 5, 12 or 20 after 30, 60 and 90 days |
| Overdue tasks | 5 each, up to 20 |
| SLA breaches in the last 30 days | 10 each, up to 20 |
| Low satisfaction rating (below 3) | 15 |
| Open tickets past their SLA | 5 each, up to 10 |

Churned and Lost organizations score 0.

### Health With Reasons

Click the health chip on a record (or **Why** in the list's quick view) to see **Why [health]**: the date it was scored and each factor that counted. Editors can **Set manually for 30 days** with a required reason, or **Go back to the rules**.

When the score changes, **Why did it change?** uses AI to put the change into words. The score itself is always rule-based.

<Callout kind="info">
When an organization moves to Watch or Churn risk, agency owners and the account manager are notified. They're told again when it recovers.
</Callout>

---

## Needs Attention

The **Overview** tab of each organization starts with **Needs attention**, a rule-based list marked **Urgent**, **Soon** or **Heads-up**. It flags:

- An overdue next step
- An approval waiting more than 3 days
- A file request past its due date
- An overdue invoice
- An agreement ending within its notice period
- No contact for 30 days (active clients only; paused while there isn't enough data)
- A project at risk or off track, or without an update for two cycles
- A ticket past its SLA
- An onboarding form not submitted 3 days after the contract started
- An upgrade signal
- Overdue tasks

On each item, **Draft with AI** writes a suggested next action. **Snooze** hides it for 7 days with a reason; only you stop seeing it.

To reach out to several quiet clients at once, select them on the Organizations list and choose **Draft re-engagement…** — see [Re-engagement Drafts](./reengagement).

---

## Next Steps

Next steps are the follow-ups you owe a client. Add them from the **Overview** tab or **New › Next step**.

| Field | Description |
|-------|-------------|
| **Title** | What needs to happen |
| **Due date** | When it's due |
| **Owner** | Who does it |
| **Contact** / **Project** | Optional links |
| **Priority** | Low, Medium, High or Urgent |
| **Notes** | Extra context |

Filter by **Open**, **Done**, **Mine** or **All**. **Extract from call notes** turns notes into proposed next steps for you to keep or discard. Your next steps also show in **My Day**, and owners are notified when one is assigned, due today or overdue.

---

## Activity

The **Activity** tab is one timeline for the relationship. Filter it with **All**, **Notes**, **Interactions**, **Emails**, **Tickets**, **Chat**, **Work**, **Invoices** and **System**, or by search, person, date and project. Pinned items stay at the top.

### Logging

The composer at the top has several modes:

| Mode | Use For |
|------|---------|
| **Note** | Internal notes, typed General, Warning or Opportunity |
| **Call** / **Meeting** | Conversations |
| **Email** | An email, with subject, from, to and outcome (Positive, Neutral or Negative) |
| **Decision** | Something agreed |
| **Issue** | A problem that came up |
| **Change request** | A change to scope or requirements |

Add who was involved (**With**), **When**, a project, and **Pin** or **Mark as decision**. You can also **Import .mbox** to bring in emails.

<Callout kind="info">
Logging calls, meetings and other interactions is part of Advanced CRM. Notes are available on every plan.
</Callout>

Notes are internal and never shown to clients. The **AI** menu in the composer offers **Extract from notes**, **Tidy my writing** and **Draft a follow-up email**.

### Last Contact

**Last contact** counts calls, meetings, emails, ticket replies, client chat and portal sign-ins. It feeds the list column, the record header, the no-contact check and the health score.

---

## AI Briefs With Sources

AI on a record is for your team only. Nothing runs until you ask, and every sentence links to the records it came from.

| Tool | What It Does |
|------|--------------|
| **Account brief** | A summary of the account as of now, based on what you can see. **Use as next step** turns a point into a next step |
| **Ask about this client** | Ask a question about the organization |
| **Extract from notes** | Pulls a summary, decisions, next steps, tasks and open questions from notes. You choose what to keep |
| **Draft with AI** | Drafts a next action for a Needs attention item |
| **Why did it change?** | Explains a health change |
| **Portfolio brief** | On the Organizations list, a brief across all clients |

Without Advanced CRM, Extract from notes keeps a summary note and tasks only.

### Client Summary

**AI › Client summary** drafts an update for the client about the last 7 days or last month, written in the client's language. Edit the subject, opening, sections and closing, check the sources, and click **Preview as the client sees it**. Then:

- **Save as [month] report**: saves a draft client report you send from **Delivery › Reports** on the organization, or from [Reports](../reports)
- **Share as update**: posts it as a project update; you pick the project and its health
- **Copy**: copy the text

Nothing reaches the client until you send it. It's available to people who can edit the organization, view reports and use AI drafting.

> **See also:** [Reports](../reports) for client reports · [Notifications](../notifications/overview) for health alerts

---

## Pipeline and Expansion

The facts panel on each record holds deal and growth figures, shown to people with financial access:

| Group | Fields |
|-------|--------|
| **Pipeline** | Deal value, probability, weighted value, close date, deal source, expected budget |
| **Expansion** | Upsell probability, expansion value, notes |

Weighted values add up to the **Pipeline forecast** on the Organizations list (Advanced CRM).
