---
title: "Intake Forms"
description: "Build onboarding forms with multi-page support and conditions, assign them to your offerings, and turn answers into a project brief."
---

Collect requirements, preferences and onboarding details from clients after they buy a service or digital product. Build a form once, assign it to your offerings, and the answers land in the client's project.

---

## How Intake Forms Work

1. **You create a form** with the questions you need answered
2. **You assign it** to services or digital products
3. **A client buys the offering** from your store, or you assign it to them
4. **The client answers the form** right after checkout or later from their portal
5. **The answers are saved** as a pinned document in the project, and the delivery clock starts
6. **You're notified** and can draft a project brief from the answers

---

## Creating a Form

Open **Intake Forms** in the sidebar (under Tools) and click **New Form**. Give the form a name and an optional description shown to the client. Then click a field type on the left, or drag it into the form.

When the form is ready, click **Save as Draft** to keep working on it later, or **Review & publish** and then **Confirm & publish** to make it live.

### Generate With AI

Click **Generate with AI** and describe what the form should ask, or start from a quick template: brand identity and logo discovery, SEO and organic growth audit, web development project scope, or monthly content retainer brief. The draft picks question types and help text; review it before you publish. If the form already has questions, you're asked before the draft replaces them.

### Form Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Being built; clients can't see it |
| **Published** | Live on its assigned offerings |
| **Archived** | Retired; no new answers. Archived forms don't count toward your plan's limit |

A published form needs at least one question, and every question needs its own label: two questions can't share the same one.

---

## Field Types

The builder has **27 field types** in five groups.

### Text

| Type | What It Collects |
|------|-----------------|
| **Short text** | A one-line answer |
| **Long text** | A longer answer |
| **Email** | An email address |
| **Phone** | A phone number |
| **URL** | A web link |
| **Number** | A number |
| **Address** | A postal address |
| **Currency** | An amount of money |

### Selection

| Type | What It Collects |
|------|-----------------|
| **Dropdown** | One choice from a list |
| **Multi-select** | Several choices from a list |
| **Checkbox** | A single tick |
| **Radio group** | One choice from visible options |
| **Yes / No** | A yes or no answer |

### Date and Time

| Type | What It Collects |
|------|-----------------|
| **Date** | A date |
| **Time** | A time |
| **Date and time** | Both together |

### Rich

| Type | What It Collects |
|------|-----------------|
| **File upload** | A document or file |
| **Image upload** | An image |
| **Star rating** | A rating out of 3, 5, 7 or 10 stars |
| **Signature** | The client's full name, typed as a signature |
| **Colour picker** | A colour |
| **Slider / range** | A number between a minimum and maximum you set |

### Layout

| Type | Purpose |
|------|---------|
| **Section heading** | Organizes the form |
| **Description text** | Context or instructions |
| **Divider** | Separates sections |
| **Hidden field** | A value the client doesn't see |
| **Repeater group** | Rows the client can add and remove, each with its own sub-fields |

---

## Field Settings

<Image src="https://eidoncore.com/images/docs/intake-form-conditional.webp" alt="The form builder on page two of a form, with the settings of a short text field that only shows when the answer to another question is Yes." width="1600" height="1000" />

| Setting | Description |
|---------|-------------|
| **Label** | The question shown to the client |
| **Required** | Whether an answer is needed |
| **Placeholder** | Hint text inside the input |
| **Help text** | Guidance below the field |
| **Width** | Full or half width, for side-by-side fields |

Choice fields have their own options. Star ratings set the number of stars, sliders set a minimum and maximum, and hidden fields have a default value.

Use a field's buttons to move it up or down, move it to another page, duplicate it or delete it.

### Conditions

Turn on **Conditional** to show or hide a field based on another field's answer. Pick the field, an operator (**equals**, **does not equal**, **is empty**, **is not empty**) and, where needed, a value.

Example: show a "Custom budget" field only when "Budget range" equals "Custom".

---

## Multi-Page Forms

Split longer forms into pages:

- Add a page with **+ Page** in the builder, and move fields between pages. An empty page can be removed
- Clients see numbered steps and must answer required fields before moving on
- **Submit** appears on the last page

Click **Preview** to try the form as a client sees it, including pages and conditions.

---

## Assigning Forms to Offerings

In the builder, click **Settings** to open **Offering Assignment** and choose which offerings use the form:

- **By type**: all services or all digital products
- **By category**: every offering in a category
- **Individual**: pick offerings one by one

One form can serve many offerings, but each offering has one form. If an offering already uses another form, you're asked before it's moved.

Intake forms can also be used for ticket types, so clients answer the right questions when they open a ticket. Link them under **Settings › Tickets › Forms** (Pro and Enterprise).

> **See also:** [Services](./services/builder#intake-forms) for how forms fit into delivery

---

## Client Experience

Clients can answer the form:

- On the confirmation page right after checkout
- From **Needs you** on their portal Home
- From **My services**, with **Answer now**
- From a reminder pop-up, which they can snooze for 24 hours

Anything the client already told you, in a quote request or at checkout, is filled in for them so they're never asked twice. Each purchase takes one submission.

<Callout kind="info">
In the mobile app, clients can't answer file and image questions or repeater groups. A form that requires them has to be answered in the web portal.
</Callout>

### Reminders

If the form isn't answered, the client's Owners and Admins get reminder emails after 24 and 72 hours. Three days after the contract starts, an unanswered form also shows under **Needs attention** on the organization.

---

## What Happens After Submission

1. **The answers become a pinned project document** (when the purchase has a project)
2. **The delivery clock starts**
3. **Digital products are delivered**, unless the offering is set to manual fulfillment
4. **Agency owners and the project lead are notified**

The notification opens **Draft brief with AI**. It drafts a **Project brief** from the answers: summary, goals, scope, constraints and open questions. It flags answers that are missing or vague and proposes kickoff tasks from the offering's task template. Edit what you need and click **Apply** to add the brief to the project's docs and the tasks you ticked to the project. Adding the brief needs the **Manage Docs** permission, and the client can read project docs that are shared. Amounts and anything that looks like a login are never sent to AI.

---

## Managing Intake Forms

The Intake Forms page lists each form with its status, number of fields and submissions, assigned offerings and last update. Filter by status or search by name.

| Action | Description |
|--------|-------------|
| **Edit** | Change questions, pages and assignments |
| **Duplicate** | Copy a form as a starting point; assignments aren't copied |
| **Delete** | Removes a form with no submissions. A form with submissions is archived instead, so the answers are kept |

### Who Can Use Intake Forms

| Role | Access |
|------|:------:|
| Owner | ✓ |
| Admin | ✓ |
| Project Manager | View only |
| Accountant | ✗ |
| Agency Member | ✗ |
| Client portal users | ✗ |

Creating and changing forms needs permission to edit services, and deleting them needs permission to delete services. To let a Project Manager build forms, add those permissions under **Settings › Team & roles › Roles & Permissions**.

### Plans

Intake forms are included on **Pro** (up to 10 forms) and **Enterprise** (unlimited). On the Free plan the page shows an upgrade prompt.

---

## Notifications

| Event | Who Gets Notified |
|-------|-------------------|
| Intake form submitted | Agency owners and the project lead |
| Form not yet answered | The client's Owners and Admins (after 24 and 72 hours) |

> **See also:** [Services](./services/builder#intake-forms) · [Projects](./projects#files-and-docs) for where answers are saved · [Settings](./settings/billing#plans-billing) for plan features
