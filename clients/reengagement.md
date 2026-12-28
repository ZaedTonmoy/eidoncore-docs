---
title: "Re-engagement Drafts"
description: "Select organizations, let AI draft a check-in for each client that needs one, and review and send every message yourself, one card at a time."
---

Re-engagement drafts help you reach out to clients you've gone quiet with, or whose agreement is about to end. You pick the organizations; the rules decide who actually needs a note; AI writes one draft for each; and every draft waits as a card for you to review. **Nothing is ever sent on its own** — a card goes out only when you press its own send button, and there is no "send all".

<Columns cols="3">
  <Card title="Rules decide" icon="filter">
    Only clients with no contact for 30 days, or an agreement ending within its notice period, get a draft.
  </Card>
  <Card title="AI writes" icon="sparkles">
    One draft per client, in the contact's language and your agency's voice. Never about money.
  </Card>
  <Card title="You send" icon="send">
    Review, edit and send each card yourself — as a message, an email reply, or a copy you log.
  </Card>
</Columns>

---

## Drafting for Several Clients

<Steps>
<Step title="Select organizations" icon="check-square">
On the **Organizations** list, select the organizations you want to check on (up to **50** per run).
</Step>
<Step title="Choose Draft re-engagement…" icon="sparkles">
In the bulk bar, choose **Draft re-engagement…**. A sheet explains what happens next. Nothing runs until you start it.
</Step>
<Step title="Start the run" icon="play">
Click **Draft for N organizations**. Progress shows as it goes; you can **Stop** at any time, and what's already drafted stays in your queue. If the run pauses (for example at the per-minute AI limit), it carries on by itself, or click **Try again**.
</Step>
<Step title="Review the drafts" icon="inbox">
When it finishes, the sheet shows how many were drafted, written from a template, skipped or failed. Click **Review drafts** to open the queue.
</Step>
</Steps>

### Who Gets a Draft

The rules — not the AI — pick who needs a note and who it goes to:

| Rule | When it applies |
|------|-----------------|
| **No contact** | An active client with no contact recorded for 30 days. Contact counts emails, calls, tickets, client chat and portal sign-ins |
| **Agreement ending** | The organization's agreement ends within its notice period |

The draft is addressed to the organization's **active primary contact**. Organizations that don't qualify are listed as skipped, with the reason:

- No rule asks for a note
- No contact recorded yet, so the no-contact rule is paused
- No active primary contact
- Already waiting in your queue
- No longer in this workspace

### How Drafts Are Written

- Built only from the rule's own facts: the last contact date, or the agreement's end date and notice period
- Written in your agency's voice and in the contact's own language (or the organization's or workspace's language if theirs isn't set)
- No prices, amounts or promised dates — every date and name comes from your records

Each AI draft uses one run of your monthly [AI allowance](../ai-copilot#your-ai-allowance). If AI is unavailable or the allowance is used up, you get a plain template instead, clearly labelled as one.

---

## The Review Queue

Open the queue from the **Re-engagement drafts** button on the Organizations list, or after a run with **Review drafts**. The button shows how many cards are waiting, and appears once there is at least one. The queue is yours: you only see the drafts you created.

Each card shows the client, the reason (for example *No contact for 42 days* or *Agreement ends 31 Jan*), the facts used, and the draft's **To**, **Language**, **Subject** and **Message**. Click **Review** on a card to open it.

### Editing a Draft

Edit the subject and message directly and click **Save and close**. To have AI rework it, use **Shorter**, **Warmer**, **More formal** or **Rewrite**. AI never rewrites words you've edited yourself.

### Sending

Each card offers the ways that are available for that client right now:

| Action | What happens |
|--------|--------------|
| **Send as message** | Posts the message in the organization's conversation. Everyone in it sees it, including client users. Only available if you're a member of that conversation — nobody is added for you |
| **Reply in thread** | Replies by email in the client's linked email thread that's waiting on you, to the last person who wrote on it |
| **Copy** | Copies the text so you can send it from your own email. Nothing is sent |
| **Log as interaction** | After you've sent your copy yourself, records it on the organization's **Activity** as an email and counts it as contact. Needs Advanced CRM |
| **Skip…** | Removes the card, with an optional reason. **Undo skip** brings it back while it hasn't expired |

Everything on a card acts on that card only. Unsent cards expire after **7 days** and leave the queue. The queue shows your latest 200 cards, with a summary of how many were sent, logged, skipped and still to review.

<Callout kind="info">
If something changed since the draft was written — the contact, the thread or the conversation — the card won't go out, and your words are kept so you can try another way.
</Callout>

---

## Who Can Use It

- **The queue** — agency team members with permission to view organizations
- **Drafting, editing and sending** — members who can also edit organizations, while AI is on for the workspace and your plan includes it. Not available while viewing as another member

Clients never see re-engagement drafts.

---

## Related

- [CRM & Intelligence](./crm#needs-attention) — the same no-contact and agreement rules power **Needs attention**
- [AI Copilot](../ai-copilot) — AI in each module and your allowance
- [Messaging](../messaging) — organization conversations
- [Email & Gmail](../email-integration) — linked email threads
