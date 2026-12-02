---
title: "Delivery & Tracking"
description: "Send proposals, manage share links, track client engagement, follow the proposal lifecycle, and handle client actions."
---

Once a proposal is built, deliver it to clients, track their engagement, and handle their response — all from the proposal detail page.

---

## Proposal Lifecycle

Proposals follow a structured lifecycle from creation to completion:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Pending_Review: Submit for review
    Pending_Review --> Draft: Rejected (with feedback)
    Pending_Review --> Sent: Approved & sent
    Draft --> Sent: Send directly
    Sent --> Viewed: Client opens
    Viewed --> Accepted: Client accepts
    Viewed --> Declined: Client declines
    Viewed --> Counter: Client counters
    Sent --> Withdrawn: Agency withdraws
    Sent --> Expired: Auto-expire
    Withdrawn --> Draft: Reactivate
    Withdrawn --> Revised: Revise
    Revised --> Sent: Re-send
    Counter --> Draft: Address & edit
    Accepted --> [*]
```

### Statuses

| Status | Meaning |
|--------|---------|
| **Draft** | Work in progress — not yet sent to the client |
| **Pending Review** | Submitted for internal review before sending |
| **Sent** | Delivered to the client and awaiting response |
| **Viewed** | Client has opened and viewed the proposal |
| **Accepted** | Client has accepted and signed |
| **Declined** | Client has declined (with reason) |
| **Counter** | Client submitted a counter-proposal |
| **Expired** | Past the expiry date without a response |
| **Withdrawn** | Agency pulled back the proposal. **Reactivate** returns it to Draft |
| **Revised** | Updated version created (linked to previous version) |

---

## Internal Review

For team oversight, proposals can be submitted for **internal review** before sending to the client:

<Steps>
<Step title="Submit for review" icon="send">
The proposal creator submits it for review. Status changes to **Pending Review**.
</Step>
<Step title="Review & decision" icon="check-circle">
An Owner or Admin reviews the proposal and either **approves** it (ready to send) or **rejects** it with feedback (returns to Draft).
</Step>
<Step title="Send to client" icon="mail">
Once approved, the proposal can be sent to the client.
</Step>
</Steps>

---

## Sending a Proposal

When you send a proposal, the organization's active contacts receive a notification and an email with the proposal attached as a PDF, in their language. Choose **Send now** or schedule it.

### Scheduling

Schedule a proposal to go out at a future date and time. It's sent automatically at that time.

### Reminders

Send a reminder to clients who haven't responded yet.

---

## Share Links

After the first send, **Copy Share Link** gives you the client's link to the proposal. Anyone with the link can open it without signing in.

**How long a link works:**

- While the proposal is open, until **120 days after its validity ends**
- After the client accepts or declines, for **90 days** after that decision

When a link has ended, the client sees **"This link has ended"**.

**Managing the link:** team members who can edit the proposal find a **Share link** card in the **Settings** tab, showing when the link ends:

- **Extend 30 days** — keeps the same link working for another 30 days
- **Replace link** — the current link stops working at once and shows **"This link was replaced"**. The new link is copied for you to send

---

## Client Actions

Org Owners, Org Admins, and contacts marked as approver or primary contact can accept, decline or counter. Org Members can view the proposal and join the discussion.

### Accept & Sign

Clients review the proposal, pick any optional items or package tier, then accept. They always **type their full name**, and can also **draw** a signature.

The acceptance records the name, signature, IP address, time, and a fingerprint of the accepted document for a complete audit trail.

### Decline

Clients can decline a proposal with a reason, which is sent back to you.

### Counter-Proposal

Clients can submit a **counter-proposal** with a message explaining what they'd like changed. Address it by editing the proposal and sending it again.

### Request Extension

When a proposal is close to its expiry date, the client can **Request Extension**, with an optional message. You're notified, and can approve it by adding 1 to 90 days (7 by default). A banner on the proposal shows the request.

### Discussion

Clients and your team can comment on the proposal in its discussion thread.

---

## Analytics

The **Analytics** tab on any proposal shows engagement data:

| Metric | Description |
|--------|-------------|
| **Total Views** | How many times the proposal has been viewed |
| **Time to First View** | How quickly the client opened the proposal after it was sent |
| **Time to Decision** | How long between first view and acceptance or decline |
| **Device Breakdown** | Desktop, Mobile, Tablet or Unknown |
| **View Timeline** | Chart showing when views occurred |

Each view is counted once per browser tab. Views by your team and by email link scanners aren't counted.

---

## Version History

When you **revise** a withdrawn or counter-addressed proposal, a new version is created. The versions stay linked, so you can compare what changed between them.

Archive proposals you no longer need to keep the list tidy; **Unarchive** brings them back.

> **See also:** [Proposal Basics](/proposals/overview) for creating and building proposals · [Conversion & Billing](/proposals/conversion) for turning accepted proposals into projects and invoices
