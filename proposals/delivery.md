---
title: "Delivery & Tracking"
description: "Review and send proposals, let follow-ups go out for you, see how clients read them, and answer every client response."
---

Once a proposal is written, check it, send it to the right people, and follow it until your client answers. Everything happens on the proposal itself.

---

## Proposal Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> In_review: Send for review
    In_review --> Draft: Changes requested or recalled
    In_review --> Sent: Approve and send
    Draft --> Sent: Send now or scheduled
    Sent --> Viewed: Client opens it
    Viewed --> Accepted: Client signs
    Viewed --> Declined: Client declines
    Viewed --> Changes_requested: Client requests changes
    Viewed --> Expired: Validity ends
    Sent --> Expired: Validity ends
    Changes_requested --> Replaced: You send a new version
    Sent --> Withdrawn: You withdraw it
    Withdrawn --> Sent: Reactivate
    Expired --> Sent: Extend
    Accepted --> [*]
```

### Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Being written. The client can't see it |
| **In review** | Waiting for an Owner or Admin to approve it |
| **Sent** | With the client, not opened yet |
| **Viewed** | The client has opened it |
| **Changes requested** | The client asked for changes |
| **Accepted** | The client signed |
| **Declined** | The client said no, with a reason |
| **Expired** | The validity ended without an answer |
| **Withdrawn** | You pulled it back. The client's link no longer works |
| **Replaced** | A newer version was sent |

---

## Internal Review

Anyone who can edit a proposal but not send it, such as a Project Manager, clicks **Send for review**. Owners and Admins can also require a review for every proposal in **Settings › Proposals**.

<Steps>
<Step title="Send for review" icon="send">
Click **Send for review** and add a note if you like. The proposal is locked while it waits, and Owners and Admins are notified. Need to change something? Click **Recall from review**.
</Step>
<Step title="The reviewer decides" icon="check-circle">
The reviewer sees what changed since the last review, side by side, and chooses **Approve and send**, **Approve**, or **Request changes** with a note.
</Step>
<Step title="Send to client" icon="mail">
An approved proposal is ready to send. If somebody edits it after the approval, it needs a new one.
</Step>
</Steps>

---

## Sending a Proposal

Click **Review & send** (or press `Ctrl`/`⌘` + `Enter`).

<Steps>
<Step title="Checks" icon="list-checks">
The proposal is checked for you. Some points only warn, and others stop the send until you fix them: a line without a price, nobody who can sign, AI text you haven't accepted, or a payment plan that doesn't cover the total. **Fix** takes you to the spot.
</Step>
<Step title="Recipients" icon="users">
Choose who gets it. Everyone gets their own personal link, as a **Signer** or with a **Copy** to read.
</Step>
<Step title="Message" icon="pencil">
Check the subject and message, or let AI write them. The **E-mail preview** tab shows what arrives. The PDF is always attached.
</Step>
<Step title="Send or schedule" icon="send">
Click **Send now**, or **Schedule** a date and time in the client's time zone. You can cancel a schedule until it goes out.
</Step>
</Steps>

Once sent, that version is locked, so you and your client always look at the same document. To change it, [start a new version](#version-history).

### Proposals prepared by AI

If your AI assistant prepares a proposal for sending, it waits for a person. Open it and click **Check & send**, or discard it. Prices set by an outside AI tool need your tick on **I checked these prices** first.

---

## Follow-ups

Every proposal has a **follow-up plan** that writes to your client so you don't have to. The standard plan sends:

- a **nudge** 3 days after sending, if nobody has opened it
- a **reminder** 2 days before it expires
- an **expiry notice** on the day it expires

Follow-ups go out on weekdays between 9:00 and 17:00 in the client's time. Any answer stops the plan, and a question pauses it until you reply.

Change the plan for one proposal with **Change** next to **Follow-up** when you send it, or on the proposal afterwards. You can add steps on a date or a few days after the last open, or get a notification yourself. Change the plan for every new proposal in **Settings › Proposals**.

### Send a reminder yourself

Click **Remind**, pick the people and edit the message. You can remind a client about the same proposal once every 24 hours.

---

## Your Client's Link

After you send a proposal, the **Client link** card on its page shows the link with a **Copy link** button. Anyone with the link can read the proposal without signing in. To answer it, they use the personal link from their email or sign in.

**How long a link works:**

- While the proposal is open, until **120 days after its validity ends**
- After the client signs or declines, for **90 days** after that decision

When a link has ended, the client sees **"This link has ended"**.

### Share links

Click **Manage** next to **Recipients** in the proposal's details to manage the links:

- **Add people**: send it to more people, as a signer or with a copy
- Turn off one person's link, or replace all links
- **Extend 30 days**: keeps the same link working for another 30 days
- **Replace link**: the current link stops working at once and shows **"This link was replaced"**. The new link is copied for you to send

---

## The Proposal Page

A sent proposal opens with four tabs: **Document**, **Activity**, **Engagement** and **Versions**. On the right, the **Next step** card tells you in one sentence where things stand and gives you the best next action:

| What happened | What you can do |
|------|------|
| Sent or opened, no answer | **Remind**, **Extend** or **New version** |
| The client asked a question | **Reply** |
| The client asked for more time | **Give more time**, or reply |
| The client asked for changes | **Start version 2**, **Keep this version**, or reply |
| Expired | **Extend** opens it again, or **Reopen as new version** |
| Declined | **Reopen as new version** |
| Accepted | **Convert to project**, **Issue invoice**, **Send payment reminder** or **Download signed PDF** |

<Image src="https://eidoncore.com/images/docs/proposal-page.webp" alt="A sent proposal with status Viewed, its document on the left, and the Next step and Client link cards on the right." width="1600" height="900" />

The ⋯ menu has the rest: **Duplicate**, **Save as template**, **Archive** and **Withdraw**.

### Withdraw and reactivate

**Withdraw** stops the client's link. Add a reason for your team, and choose whether to email the client. **Reactivate** makes the same link work again, sets the proposal back to **Sent**, and tells everyone who had it.

---

## Client Actions

Your client sees the same page from the link and in their portal, under **To answer**, **Answered** or **Expired**. Org Owners, Org Admins, and contacts marked as approver or primary contact can sign, decline or request changes. Org Members can read, ask questions and ask for more time.

### Accept & Sign

Clients tick the options they want, choose a package or quantity, and see the total change. **Review and sign** takes them through three steps: check the summary, confirm who they are, and sign by typing or drawing their name. They sign in or create an account to do this. Somebody who can't sign clicks **Ask a signer** to email the link to a colleague who can.

If something is due at signing, they can **Pay now** by card or choose a bank transfer. Afterwards they see the next steps and can download the signed copy.

You see the signature with the name, date, IP address, device and a fingerprint of the signed document.

### Decline

Clients choose a reason: price, timing, scope, another agency, or something else. They can undo it within 30 minutes. You can record your own reason too: the proposal asks **What won it?** or **Why was it lost?** for 14 days after it closes, and the answers appear in your [reports](/reports).

### Request Changes

Clients choose **Request changes** and say which parts they'd like to be different. You reply, keep the version as it is, or start a new one. They can also take the request back and sign.

### Ask for More Time

Clients choose **Ask for more time** and can suggest a date. You're notified and click **Give more time** to accept it or pick another date. The client gets an email with the new date. When a proposal has expired, they can ask you to reopen it; the prices are hidden until you do.

### Questions

**Ask a question** starts a conversation on the proposal. You get a notification and answer with **Reply**.

---

## Engagement

The **Engagement** tab shows your team how the proposal is read:

| What you see | When |
|--------|-------------|
| How often it was opened, when, on which device, and through whose link | Always |
| Time per section, options they tried, PDF downloads | Only if the reader allowed it on the page |

For clients in the European Economic Area, the UK or Switzerland, and clients without a country on their record, only opens are recorded.

Visits by your team, by email scanners, and of less than 3 seconds aren't counted. Owners and Admins can switch reading detail off for the whole workspace in **Settings › Proposals**.

### Signals

Signals are plain facts from fixed rules: **Not opened**, **Reading, not answering**, **Pricing focus**, **Tried options**, **Going cold** and **Due at signing unpaid**. Click **Why stalled?** if you'd like AI to sum up what may be holding the client back and draft a follow-up. It only runs when you click it.

---

## Version History

Click **New version** (or **Start version 2** after a change request) to make a draft copy of a sent proposal. Your client hears nothing while you edit, and can still sign the old version until you send the new one. Once you send it, the old one becomes **Replaced** and its page points your client to the new version.

The **Versions** tab compares any two versions: what was added, removed or changed, and what it does to the price.

Archive proposals you no longer need to keep the list tidy. Restore them any time.

> **See also:** [Proposal Basics](/proposals/overview) for creating and building proposals · [Conversion & Billing](/proposals/conversion) for turning accepted proposals into projects and invoices
