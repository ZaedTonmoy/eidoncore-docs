---
title: "Messaging"
description: "Conversations with your team and clients: project and organization conversations, team channels, group and direct messages, Needs reply, Send later, translation, decisions, acknowledgements, turning messages into work, and chat by email."
---

Messages is where your team and your client contacts talk. Every project and every client organization has its own conversation, and your team can add channels, group messages and direct messages. Open it from **Messages** in the sidebar.

<Callout kind="info">
Since version 9.6.0 every workspace uses the Messages experience described on this page. The only part you switch on yourself is **Chat by email** (see [Clients reading and answering by email](#clients-reading-and-answering-by-email)).
</Callout>

---

## Conversation Types

| Type | How it's created | Who can see it |
|------|-----------------|----------------|
| **Project conversation** | Automatically, with each project | Project members, including the client contacts on the project |
| **Organization conversation** | Automatically, for each client organization | The organization's members and your team |
| **Team channel** | **New channel**, by your team | Public channels: anyone on your team can find and join them with **Browse channels**. Private channels: only the people added |
| **Group message** | **New group message** (three to nine people) | Only the people in it. Use **Make it a channel** when it outgrows a group |
| **Direct message** | Search for a person's name in the conversation list and pick them under **Start new DM** | Only the two people in it |

Team channels and group messages are for your team only. Project and organization conversations keep their membership in sync with the project or organization.

### Start a team channel or group message

<Steps>
<Step title="Open the New menu" icon="plus">
In the conversation list, find the **Team** group and click **New**.
</Step>
<Step title="Choose what to start" icon="list">
Pick **New channel**, **New group message** or **Browse channels**.
</Step>
<Step title="Fill in the channel" icon="hash">
Give a channel a name and, if you like, a topic, and add people. Tick **Private: only the people in it find and read it** to keep it out of **Browse channels**. Then click **Create channel**.
</Step>
</Steps>

You can read a public channel before you join it. Click **Join** to write in it. Archived channels move to **Archived** at the end of the Team group, and can be reopened.

> **Note:** Client contacts cannot start direct messages with other client contacts.

The first time you open Messages, a **What's new in Messages** card offers a short tour.

---

## The Conversation List

The list on the left has four views:

| View | What it shows |
|------|--------------|
| **All** | Every conversation you're in |
| **Unreads** | Conversations with messages you haven't read. A **Mentions you** marker flags the ones where you were mentioned |
| **Activity** | Mentions, replies, reactions, direct messages and reminders for you, each with **Done** and **Snooze until tomorrow**, plus **Clear all** (with Undo). It stays in step with the notifications bell |
| **Needs reply** | Clients who wrote and haven't heard back yet (team only — see [Needs reply](#needs-reply)) |

### Catching up

In **Unreads**, **Catch up** walks you through unread conversations one by one: **Mark read and next**, **Reply**, **Skip**, or **Save the latest**. If AI is available to you, **✨ What did I miss?** summarizes everything unread.

---

## Inside a Conversation

The header of each conversation has:

- **Catch me up** — a short summary of what you missed
- **Ask** — opens the Copilot with **Ask about this conversation**, so you can ask questions about what was said
- **Search in this conversation**
- **Conversation details** — the details panel (see [Conversation details](#conversation-details))

<Image src="https://eidoncore.com/images/docs/messages-conversation.webp" alt="A client conversation with a Waiting 2 hr chip in the header, the filter All, Client-visible and Internal, and an internal note from a colleague." width="1600" height="900" caption="Internal notes are orange, and the client never sees them" />

In client conversations, your team also sees the segments **All · Client-visible · Internal** to filter what's shown, and a **Waiting [duration]** chip when a client is waiting for a reply. Client contacts never see these segments.

While someone is writing, a typing indicator appears under the messages.

---

## Writing Messages

### Who reads this

In project and organization conversations, your team chooses who each message is for:

- **Send to the client** — everyone in the conversation sees it
- **Add internal note** — only your team sees it

A reply to an internal note stays internal. If you put text from an internal note into a client-visible message, EidonCore warns you first and you can choose **Send anyway**.

### Formatting, files and mentions

- Markdown shortcuts work as you type, and the **Formatting** bar has the same options
- Type `@` to mention someone. In a team channel, **@channel** notifies everyone in it and **@here** notifies only the people who are active now
- Press **Enter** to send and **Shift + Enter** for a new line
- Drag files onto the conversation or use the attach button
- Drafts are saved for you and follow you to your other devices

If people post while you're writing, a line tells you **N new messages since you started writing**, so you can read them before you send.

If a message can't be sent, it stays in the conversation marked as failed, with **Try again** and **Discard**.

### ✨ Writing help

The ✨ menu in the composer can change the tone of your message (**Professional**, **Friendly & Warm**, **Short & Concise**, **Urgent Notice** or **Empathetic**), make it **Shorter**, **Fix spelling & grammar**, or **Translate to** another language. Use **Undo last AI polish** to get your own words back. In client conversations your team also gets **Draft a reply**, which writes a reply in the client's language for you to review. Nothing is sent until you send it.

### Send later

Open the send menu and choose **Send later**:

- **Later today** at 17:00 (offered before 16:00)
- **Tomorrow** at 9:00
- **Monday** at 9:00
- **Or pick a time**, up to 120 days ahead

When a client is in another time zone, the menu shows their local time and offers 9:00 on their next working morning.

The message is sent as you, at that time. Client contacts can use **Send later** too. Scheduled messages wait in a **Scheduled** bar above the composer, where you can **Send now** or **Cancel** each one. If a scheduled message can't be sent, you get a notification and can try again from the bar.

### The `/` menu

Type `/` in the composer to see:

| Section | Options |
|---------|---------|
| **Actions** | Remind me about this conversation, Send later, Summarize, Translate my message |
| **Records** | Tasks, projects, organizations, proposals and tickets |

A record you mention shows as a clickable chip in the message. You only see records you have access to.

---

## File Attachments

Drag files onto the conversation or use the attach button. Images, documents, PDFs, spreadsheets, archives and media files are supported. The largest file you can attach depends on your plan (see [Plan Limits](#plan-limits)), and attachments count toward your workspace storage. Every file shared in a conversation is listed under **Files** in the details panel.

---

## Message Actions

Point at a message to see quick reactions, **Reply** and **Reply in thread**. Open its **⋯** menu for everything else:

| Action | What it does |
|--------|-------------|
| **React** | Add an emoji. **More emoji** opens the full picker. You can add several different reactions to one message |
| **Reply** | Quote the message in your answer, in the main conversation |
| **Reply in thread** | Start or continue a thread (see [Threads](#threads)) |
| **Edit** | Change your message while the edit window is open. Edited messages show **edited**; click it to see **Earlier versions** |
| **Delete** | Remove your message. Everyone in the conversation will see that it was deleted. Owners and Admins can delete any message |
| **Copy link** | Copy a link straight to the message |
| **Save for later** | Keep the message in **Saved by you** in the details panel |
| **Remind me…** | In 20 minutes, In 1 hour, In 3 hours, Tomorrow, Next Monday, or pick a time |
| **Translate** | Show someone else's message in your language, marked **Translated by AI**, with **Hide translation** |
| **Mark as decision** | Record the message as a decision (team only) |
| **Ask to acknowledge** | Ask everyone to confirm they've read it |
| **Turn into work…** | Create tasks, tickets or next steps from the message (team only, when AI is available to you) |

How long you can edit is set in **Settings › Messaging** (see [Messaging settings](#messaging-settings)).

### Translate a message

**Translate** is available to your team. Client contacts get it when the client portal's AI features are on for them. A translation is shown only to you; the original message doesn't change.

### Mark a decision

Your team can use **Mark as decision** on any message. It then shows **Marked as a decision by [name] on [date]** and is listed under **Decisions** in the details panel. Use **Remove decision** to undo it.

### Ask for an acknowledgement

Use **Ask to acknowledge** on an important message, such as a change of plan or a deadline. The message shows **Please acknowledge · N acknowledged** with an **Acknowledge** button. Client contacts can acknowledge too. Only your team sees who has acknowledged. Use **Stop asking to acknowledge** to remove the request.

### Turn a message into work

**Turn into work…** opens a dialog where you choose what to create: a **Task**, a **Ticket** or a **Next step** for the organization. It reads the message with AI, so it's shown when your plan and your workspace's AI settings include it.

<Image src="https://eidoncore.com/images/docs/messages-turn-into-work.webp" alt="The Turn into work dialog with two requests from one client message, one set to become a task and one a ticket." width="1600" height="1141" caption="Nothing is created until you click Save selected" />

<Steps>
<Step title="Review the suggestions" icon="list-checks">
What the message asks for appears under **Requests in the message**. More ideas appear under **Also suggested**.
</Step>
<Step title="Edit and choose" icon="pencil">
Under **Make it a**, choose what each item becomes. Adjust the details, such as the project, the person and the date, and leave out anything you don't want.
</Step>
<Step title="Save" icon="check">
Nothing is created until you click **Save selected**. For a ticket made from a client's message, tick **Tell the client** to post a short note in the conversation, such as "Your request is now tracked as ticket #…".
</Step>
</Steps>

To use several messages at once, choose **Turn into work from here…** on the first message and **Turn into work up to here** on the last. You can also start it from a thread, or from an item under **Open loops**.

---

## Threads

Reply in a thread to keep a side discussion out of the main conversation.

- Tick **Also send to the conversation** to post your reply in both places
- **Follow** a thread to be notified about new replies (**Following** when you already do)
- **Summarize thread** gives a quick summary of a long thread

---

## Conversation Details

Click **Conversation details** in the header to open the details panel. Depending on the conversation, it contains:

| Section | What it contains |
|---------|-----------------|
| **Facts** | Key facts about the project, organization or person |
| **About this channel** or **About this group** | The topic, who made it, and **Add people**, **Edit**, **Leave**, **Archive** and, for a group, **Make it a channel** (team channels and group messages) |
| **Looking after this** | Who owns the conversation, **Mark handled** and **Waiting on client** (team only — see [Needs reply](#needs-reply)) |
| **Open loops** | Questions waiting for an answer and promises your team made, with **Find more with AI** (team only) |
| **Decisions** | Messages marked as decisions |
| **Pinned** | Pinned messages |
| **Saved by you** | Messages you saved, with any reminders you set |
| **Files** | Files shared in the conversation |
| **Chat members** | Everyone in the conversation |
| **Notifications** | How much of this conversation notifies you |
| **Personal notes** | Private notes only you can see |

<Image src="https://eidoncore.com/images/docs/messages-details.webp" alt="The details panel of a client conversation with the client's health, the owner, the buttons Mark handled and Waiting on client, and an open question." width="1600" height="900" />

In project conversations, an **Approvals** bar above the composer shows items waiting for approval. Client approvers get a **Review** button.

### Notification level per conversation

Choose how much each conversation notifies you:

- **Every message**
- **Mentions, replies and threads** (default)
- **Mentions only**
- **Nothing**

Direct messages and group messages offer **Every message**, **Mentions only** and **Nothing**, and notify you about every message by default.

---

## Needs Reply

**Needs reply** is your team's list of clients who wrote and haven't heard back, longest wait first. Only your team sees it.

Filter it by **Mine**, **Nobody's** or **Everyone's**.

### Owners

Each client conversation has an owner — the person looking after it. Pick one under **Looking after this** in the details panel (only your team sees this). If nobody is picked, the organization's account manager or the project lead is the owner. Client contacts see "[name] is looking after this conversation".

### Ending a wait

A wait ends when:

- someone on your team sends a client-visible reply
- someone uses **Mark handled** (nothing more is needed)
- someone uses **Waiting on client** (the ball is in the client's court). Use **Stop waiting** to undo it

An internal note does **not** end a wait. The client's next message starts a new one. Clients see a **Waiting on you** chip when your team is waiting on them.

### Sorting what comes in

Each waiting conversation shows what kind of message it is — **Billing**, **Problem**, **Approval**, **Request**, **Question** or **Feedback** — and whether it looks **Urgent**. **✨ Suggest** proposes owners for up to 20 conversations at a time; **Assign** or **Dismiss** each suggestion.

### Response target

If you set a response target (see [Messaging settings](#messaging-settings)), each waiting conversation shows how long is left, and the owner is told once when a wait gets close to the target and once when it passes it.

---

## What Clients See

Client contacts use the same conversations through the [client portal](./client-portal/overview). Depending on your settings, they also see:

- **Seen by your team** under their messages once your team has read them
- your **usual reply time**
- your **office hours**, and an **away message** outside them
- who is looking after the conversation

Client contacts never see internal notes, Needs reply, owner tools or who acknowledged a message.

---

## Clients Reading and Answering by Email

With **Chat by email** on, clients don't have to sign in to keep up.

- When a client contact has had a client-visible message unread for 15 minutes in a project or organization conversation, they get an email titled **New messages in [conversation]** with the latest messages (up to 10)
- They can **reply to the email to answer in the conversation**. The reply is posted for them, with attachments (up to 10 files), and marked **by email**
- Internal notes are never emailed
- Only clients whose notification level for the conversation is **Mentions, replies and threads** or **Every message** get these emails
- The unsubscribe link in the email footer turns these emails off for that person

When you first turn Chat by email on, messages older than three days are not emailed.

<Callout kind="info">
Chat by email needs a plan with inbound email (Pro and above) and is off by default. Turn it on in **Settings › Messaging**.
</Callout>

---

## Messaging Settings

Owners and anyone with the **Manage Channels** permission can change how conversations work in **Settings › Messaging**.

| Card | Setting | Default |
|------|---------|---------|
| **Response target** | Off, 30 minutes, 1 hour, 2 hours, 4 hours, 8 hours or 1 day. Measured in your [business hours](./tickets/overview#priority-levels), set with **SLA** on the **Tickets** page, or around the clock when none are saved. Needs Pro or above | Off |
| **What clients see** | **Seen by your team** | On |
| | **Usual reply time** — your typical reply time over the last 30 days, shown once there are enough replies | Off |
| | **Office hours** — uses the same business hours | Off |
| | **Away message** — up to 280 characters, shown outside office hours | — |
| **Chat by email** | **Email unread messages to clients** | Off |
| **Editing** | How long people can edit **messages clients can read**: 5 minutes, 15 minutes, 1 hour, 24 hours or Always | 15 minutes |
| | How long people can edit **internal notes and team conversations** (same choices) | 24 hours |
| | **Who sees edit history**: everyone who reads the message, or your team only. Clients still see that a message was edited | Everyone who reads the message |

---

## Conversation Automations

[Automations](./automations) can react to conversations. Triggers include **Client sent a message**, **Client waiting too long** and **Team reacted to a message**. Actions include **Post in the conversation** and **Turn the message into a ticket**.

---

## Floating Chat Widget

A chat bubble in the bottom-right corner of every page (except Messages) gives quick access to your conversations without leaving your work. It shows your unread count, lets you search conversations, and opens a compact chat view. In the widget you can also forward and pin messages, and links show previews.

---

## Plan Limits

| Resource | Free | Pro | Enterprise |
|----------|------|-----|------------|
| Chat messages per month | 900,000 | Unlimited | Unlimited |
| Largest file | 5 MB | 25 MB | 50 MB |
| Deleted messages kept for | 30 days | 90 days | Unlimited |
| Response target | — | ✓ | ✓ |
| Chat by email | — | ✓ | ✓ |

Your conversation history itself is never trimmed. The retention period only applies to messages people deleted.

> **See also:** [Settings](./settings/billing#plans-billing) for plan details

---

## Notifications

| Event | Who gets notified |
|-------|-------------------|
| @mentioned | The person mentioned |
| Reply to your message, or in a thread you follow | You |
| Reaction to your message | The message author |
| New direct message | The recipient |
| Any new message (with **Every message** chosen) | You |
| A reminder you set | You |
| A scheduled message couldn't be sent | The sender |
| A client wait is close to or past the response target | The conversation's owner |

### Chat digest

If you have unread messages, a **daily chat digest** email summarizes them. You get it at most once a day.

> **See also:** [Notifications](./notifications/overview) for notification preferences

---

## Permissions

| Permission | What it allows | Default roles |
|-----------|---------------|---------------|
| **View Messages** | See conversations you're in | All roles except Accountant |
| **Send Messages** | Post messages and attachments | All roles except Accountant |
| **Delete Any Message** | Delete anyone's messages | Owner, Admin |
| **Manage Channels** | Create and configure channels, and change **Settings › Messaging** | Owner, Admin |
| **Browse All Channels** | See every project, organization and public team conversation | Owner, Admin |

**Browse All Channels** never includes direct messages, group messages or private channels. Nobody can read other people's direct messages.

> **See also:** [Team](./team) for configuring role permissions · [Projects](./projects) for project conversation membership · [Client Portal](./client-portal/overview) for client messaging access · [Keyboard Shortcuts](./keyboard-shortcuts#conversation) for messaging keyboard shortcuts
