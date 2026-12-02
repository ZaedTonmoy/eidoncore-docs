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
    In the portal navigation, and as a floating button on portal pages.
  </Card>

  <Card title="Report an issue" icon="alert-circle" horizontal={false}>
    On a project page. Pre-fills the project on the ticket.
  </Card>

  <Card title="Request support" icon="help-circle" horizontal={false}>
    On the portal Home.
  </Card>
</Columns>

Clients who prefer email can get their request address from the sheet and send requests from their inbox.

### Support request form

| Field | Required | Notes |
|-------|----------|-------|
| Subject | ✅ | Short summary of the issue |
| Description | ✅ | Rich text with file upload support |
| Type | ✅ | Support, Bug, Feature Request, Question, Change Request, Work Request, Incident, Other |
| Priority | ✅ | Default: Medium |
| Project | ❌ | Optional project context |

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
  Add an Org Member as a **watcher** on a ticket to let them reply to it and receive its notifications.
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

1. Open the resolved ticket in the portal
2. Click the **star rating** (1–5)
3. Optionally add a **text comment** with feedback
4. Submit — the rating is recorded with the rater's identity and timestamp

CSAT ratings can also be submitted from the resolution notification email link. A ticket can be rated once.

## Reopening tickets

If a resolved issue resurfaces, clients can **reopen** the ticket. It moves back to the status new tickets start in and the assigned agent is notified. SLA time used before it was resolved carries forward.

<Callout kind="info">
  If the workspace is at its plan's open-ticket limit, the reopen is kept as a request and the agency is told, instead of reopening the ticket right away.
</Callout>

## Managing watchers

Org Owners and Org Admins can add or remove **watchers** (CC) on their organization's tickets. Watchers must be agency staff or contacts of the organization. This is useful for:

- Keeping project managers informed on support issues
- Letting an Org Member follow and reply to a specific ticket

## Portal navigation

**Requests** and **New request** appear for all organization roles when the agency has ticketing enabled. The agency can hide portal sections in its portal branding settings.

## Notifications for clients

| Event | Recipients |
|-------|-----------|
| Agency replies | Reporter + watchers |
| Ticket resolved | Reporter (with a CSAT prompt on plans with CSAT) |
| Ticket merged | The merged ticket's reporter |

All ticket notification emails use the agency's branded email template, respecting custom colors, logo, and white-label settings.
