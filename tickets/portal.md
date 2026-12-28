---
title: "Portal & Client Access"
description: "Learn how clients interact with the ticketing system — submitting requests, tracking progress, replying, rating satisfaction, and role-based access in the client portal."
---

# Portal & Client Access

The ticketing system is fully integrated into the client portal, giving your clients a professional support experience under your brand.

## Submitting requests

Clients start every request from the **New request** sheet, which asks "What do you need?":

| Option | What it creates |
|--------|-----------------|
| **Something isn't working** | A support ticket |
| **New work on a service I have** | A work request that uses the hours in their plan |
| **A task on a project** | A task request on that project's task list |
| **A quote for something new** | A quote request |
| **Just a question** | Opens Messages |

They can open the sheet from several places:

<Columns cols="3">
  <Card title="New request" icon="plus" horizontal={false}>
    At the top of the portal navigation, and as a small tab on the right edge of portal pages.
  </Card>

  <Card title="Report an issue" icon="alert-circle" horizontal={false}>
    On a project page. Pre-fills the project on the ticket.
  </Card>

  <Card title="Request support" icon="help-circle" horizontal={false}>
    On the portal Home.
  </Card>
</Columns>

Clients who prefer email can click **Get your request address** in the sheet and send requests from their inbox (when your plan includes client requests by email).

### Support request form

| Field | Required | Notes |
|-------|----------|-------|
| Subject | ✅ | Short summary of the issue |
| Description | ❌ | Rich text with file upload support |
| Type | ✅ | Support, Bug, Feature Request, Question, Change Request, Work Request, Incident, Other |
| Priority | ✅ | Default: Medium |

When the request starts from **Report an issue** on a project page, the ticket is linked to that project.

<Callout kind="tip">
  On Pro plans, ticket types can be linked to [ticket forms](./features#ticket-forms), so clients see type-specific questions like "Steps to reproduce" for bug reports.
</Callout>

When the workspace has reached its plan's open-ticket limit, a new request can't be filed until other tickets are closed.

## The Requests page

**Requests** in the portal navigation lists everything the client's company has asked for in one place: support tickets, work requests, task requests and quotes.

- Filter by **All**, **Waiting on you**, **Open** or **Closed**, and by type
- Each row shows its type, reference (TKT-1 format for tickets) and where it stands, such as **Waiting on you**, **Waiting on** your agency, **In progress** or **Done**
- Work requests on a service show the hours used and their place in the queue

## Role-based access

| Role | Can see | Can reply and rate |
|------|---------|--------------------|
| **Org Owner** | All of the organization's tickets | Any organization ticket |
| **Org Admin** | All of the organization's tickets | Any organization ticket |
| **Org Member** | All of the organization's tickets | Only tickets they created, reported or watch |

<Callout kind="info">
  An Org Member who opens a ticket they aren't part of sees **Watch ticket to participate**. Clicking it lets them reply and sends them the ticket's notifications. You can also add them as a **watcher** yourself.
</Callout>

## Replying to tickets

Clients can reply to tickets from the ticket detail view:

- **Public replies** are visible to both the client and the agency team
- **Internal notes** from the agency team are **never visible** to clients
- Replies support **rich text** and **file attachments**
- Clients can also reply straight from the notification email

<Callout kind="alert">
  Internal notes added by agency team members are completely hidden from all organization roles. This is enforced on the server, not just in the interface.
</Callout>

## Rating satisfaction (CSAT)

On plans with CSAT ratings (Pro and Enterprise), clients are asked to rate a resolved ticket:

1. Open the resolved ticket in the portal and go to **Details**
2. Under **Rate your experience**, click the **star rating** (1–5)
3. Optionally add a **text comment** with feedback
4. Click **Submit Rating** — the rating is recorded with the rater's name and the time

The email about the resolved ticket links straight to it, and a reminder follows after 48 hours if nobody has rated. A ticket can be rated once.

## Reopening tickets

If a resolved issue resurfaces, clients can click **Reopen** on the ticket, or reply to one of its emails. It moves back to the status new tickets start in and the assigned agent is notified. SLA time used before it was resolved carries forward.

<Callout kind="info">
  If the workspace is at its plan's open-ticket limit, the reopen is kept as a request and the agency is told, instead of reopening the ticket right away.
</Callout>

## Watchers

Anyone on your team who can manage tickets can add or remove **watchers** in the ticket's **Details** tab. Watchers must be agency staff or contacts of the ticket's organization. This is useful for:

- Keeping project managers informed on support issues
- Letting an Org Member follow and reply to a specific ticket

Client contacts can't add other people, but they can watch a ticket themselves.

## Portal navigation

**Requests** and **New request** appear for all organization roles when the agency has ticketing enabled. The agency can hide portal sections in **Settings › Branding**, on the client portal tab.

## Notifications for clients

| Event | Recipients |
|-------|-----------|
| Your team opens a ticket for them | Reporter |
| Agency replies | Reporter + watchers |
| Status or priority changes | Reporter + watchers |
| Ticket resolved | Reporter + watchers (with a CSAT prompt on plans with CSAT) |
| Ticket merged | The merged ticket's reporter |

All ticket notification emails use the agency's branded email template, respecting custom colors, logo, and white-label settings.
