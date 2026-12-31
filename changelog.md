---
title: "Changelog"
description: "All notable changes, new features, improvements, and bug fixes across every EidonCore platform release."
---

All notable changes to the EidonCore platform.

<Update label="2026-12-29" description="Pick a Role in the Demo & Safer Client Updates" tags={["Projects", "Invoicing"]}>

> The public demo now opens as any of the eight roles, and clients never see the team version of a project update.

### ✨ Improved
- Public demo: choose who you want to be, from Agency Owner to a client's team member, and switch roles at any time ([Try the Demo First](./getting-started#try-the-demo-first))
- Project updates: sharing with a client needs a client version. An older update shared without one is hidden from the client ([Status Updates](./projects#status-updates-and-health))

### 🐛 Fixed
- Recurring revenue: a recurring invoice's interval is counted, so invoices sent every two weeks or every six months add the right amount
- Invoices: lines added from **To bill** show straight away
- Proposals: descriptions from your catalog are added as plain text
- Dates: calendar days show as the day they were set, and years are written without a comma

</Update>

<Update label="2026-12-28" description="A Simpler Settings Menu & a Demo You Can Try" tags={["Settings", "Email"]}>

> Related settings now sit together, and anyone can try EidonCore in a private copy of a sample agency before signing up.

### 🚀 New
- Public demo: open a private copy of the sample agency Lumen Lane Studio, with no sign-up. Your copy is deleted when you leave ([how it works](./getting-started#try-the-demo-first))

### ✨ Improved
- Settings: **Email** (Sending, Design, Email log), **Team & roles** (Members, Roles & Permissions) and **Security** (Policies, Audit Log) are one menu item each, with tabs at the top
- Settings: the email look of your brand moved from Branding to **Email › Design**, and the default language and project defaults moved to **Agency profile**
- Settings: search opens the right tab, and the branding preview and mail server pages are translated in all six languages

</Update>

<Update label="2026-12-27" description="See Every Email Sent, Turn Off the Rest & Write Docs in Your Projects" tags={["Email", "Projects", "AI"]}>

> Owners and Admins can see every email the workspace sent and stop the ones nobody needs, and your team and clients can write documents inside a project.

### 🚀 New
- Email log: every email your workspace sent in the last 90 days, who it went to and whether it arrived ([Emails your workspace sends](./notifications/config#emails-your-workspace-sends))
- Turn off emails by kind, service or client, for the client's people, your team or everyone, and turn them back on at any time. Sign-in, security and plan emails, emails sent by hand and notices before a charge always go out
- Project docs: write, share and download documents in a project, as PDF or Word. Clients can write their own ([Writing Docs](./projects#writing-docs))
- AI Connector: your AI assistant can read the email log and, with your approval, turn emails off or on. It can also write and share project docs

### 🐛 Fixed
- A file dropped into a list or a second line of a comment no longer stays on "Uploading…"
- Closing a menu with **Esc** no longer closes the panel behind it

</Update>

<Update label="2026-12-21" description="Clearer Reminders, Translations & AI Briefs" tags={["Billing", "Messaging", "Proposals"]}>

> Small fixes to reminders, AI translation and proposals.

### ✨ Improved
- Proposals: the client's link has its own card with **Copy link** on the proposal's page
- AI Connector: your AI assistant can correct a task comment it wrote

### 🐛 Fixed
- Invoices: every short code in the reminder composer shows the value the email will carry
- Messages: AI Translate answers in the language you chose
- Proposals: a new proposal from an **AI brief** is drafted as expected, and tells you when it couldn't be
- Comments: **Send** waits until a pasted file has finished uploading

</Update>

<Update label="2026-12-17" description="Bigger Files" tags={["Files", "Plans"]}>

> Files can now be as large as your plan allows, up to 50 MB.

### ✨ Improved
- Upload files of up to 5 MB on Free, 25 MB on Pro and 50 MB on Enterprise. Large files upload straight to storage, so they are quicker and more reliable

### 🐛 Fixed
- Buttons with an outline stay visible when your brand color is close to the background

</Update>

<Update label="2026-12-15" description="A More Reliable AI Copilot" tags={["AI", "Team"]}>

> Copilot actions keep every detail you gave, and answers point at the right record.

### ✨ Improved
- Copilot: conversations in **History** can be carried on, and answers are about the record you have open
- Team: each member shows when they were last active

### 🐛 Fixed
- Copilot: tasks, tickets, messages and invoice drafts it prepares keep their priority, dates, people, clients and rates

</Update>

<Update label="2026-12-11" description="v9.17.0 — Richer Portal Announcements, Bug Reports From Your AI Assistant & Phone Permissions That Match the Web" tags={["Client Portal", "AI", "Mobile", "Services"]}>

> Portal announcements take formatting and links and open the client home, your AI assistant can post them and report bugs, the phone app follows the same role rules as the web, and Write with AI drafts a whole offering, cover included.

### 🚀 New
- Portal announcements use the rich text editor: bold, lists and links (which open in a new tab), up to 20,000 characters; older plain-text announcements keep their line breaks
- AI Connector: your AI assistant can post, change or delete portal announcements (Clients module, with your approval), and report a bug or read your bug reports as the Report a bug button does
- Offerings: Write with AI suggests a cover image in your brand colour, added only when you apply it

### ✨ Improved
- Announcements now open the client home, full width above everything else, instead of sitting at the bottom of the side column
- Offerings: Write with AI drafts the whole offering in one go for your review: category, a full What you get, How it works, FAQ, Not included, policy, delivery instructions or an intake form, and add-on ideas (created as private drafts without a price)

### 🐛 Fixed
- Phone app: people without access to invoice amounts no longer see them in invoice lists and stats, proposals or purchases; Project Managers and Team Members see the total of the invoices they created
- Phone app: the Revenue and Time reports, editing or deleting an organization, the timer project picker, turning a ticket into a task and the automation switch follow the same permissions as the web
- Phone app: client contacts can no longer open team-only conversations, and a client never sees a staff member's email address on a ticket
- Offerings: Write with AI no longer falls back to the offline draft so often, and no longer copies your notes into the Summary and Description
- Offerings: in Quick create, typing in Describe the offering no longer moves the cursor to Name

</Update>

<Update label="2026-12-09" description="A New Way to Write Proposals & a Wider AI Connector" tags={["Proposals", "AI"]}>

> Proposals are written on the page your client will read, follow up by themselves and show how they are read, and AI assistants can work in more of your workspace.

### 🚀 New
- Proposals: a page editor with blocks, saved sections, starters, package choices and payment plans ([Proposals](./proposals/overview))
- Proposals: follow-ups that go out for you, reviews before sending, versions you can compare, and personal links for each signer ([Delivery](./proposals/delivery))
- Proposals: a list with table, board and cards, a quick view, **Chase today**, engagement and signals
- Reports: the **Proposals** view shows what you win, what you lose and why
- AI Connector: more tools for projects, tasks, tickets, messages, offerings and proposals, with approvals you can answer together

### ✨ Improved
- Audit log: a **via AI** tag and a **Via AI only** filter show what was done through an AI assistant

</Update>

<Update label="2026-11-30" description="v9.16.1 — Phone Notifications Follow the Phone" tags={["Mobile", "Notifications"]}>

> After an iPhone is reinstalled or a phone is handed to someone else, its notifications move to the account now signed in, once the updated app confirms the phone.

### 🐛 Fixed
- Phone app: a phone's notifications can only be moved or switched off by its own account, and after a reinstall they follow the account now signed in once the updated app confirms the phone

</Update>

<Update label="2026-11-30" description="v9.16.0 — Fair Limits for New Workspaces, Clients' AI Share & A Grace Period After Downgrades" tags={["Plans", "AI", "Email"]}>

> New workspaces send a limited number of emails in their first two weeks, clients have their own share of the AI, push and Slack volumes have sensible caps, and a downgrade gives you 14 days before features above your new plan switch off.

### ✨ Improved
- After a downgrade, custom email server, white label and full branding keep working for 14 days with a notice, then switch off; nothing is deleted, and upgrading again brings them back at once
- Clients using AI in the portal have their own share (20% of your plan's monthly AI runs), shown on Settings › Plan, so they can never use up your team's AI
- New workspaces send up to 50 emails a day to people outside the workspace during their first 14 days (sign-in and invitation emails never count; your own email server is exempt), and the send drawer shows what is left
- Push notifications and Slack messages are capped at 1,000 and 200 an hour per workspace to stop runaway automations; the in-app bell is never capped
- Invoices: the send drawer flags a `{{name}}` that is not a merge field while you type it

### 🐛 Fixed
- Project documents count toward your plan's storage, and a client report is sent only once even when Send is pressed twice

</Update>

<Update label="2026-11-30" description="v9.15.0 — One AI Allowance, AI Usage by Feature & Refunds That Say How" tags={["AI", "Plans", "Billing"]}>

> Every AI feature, email AI included, now draws on one monthly AI allowance, Settings › Plan shows where your AI went this month, and recording a refund says how the money went back.

### ✨ Improved
- AI: every AI feature, the email AI included (email analysis, reply drafts, invoice-reply triage), now counts toward your plan's monthly AI token allowance; past it, email triage and reply drafts fall back to their rules and templates
- Settings › Plan shows this month's AI tokens by feature, largest first, for owners and anyone who can view the plan

### 🐛 Fixed
- Refunds: recording a refund asks how the money went back (through Stripe, bank transfer, cash or other), and only a refund through Stripe is matched with one made in your Stripe Dashboard

</Update>

<Update label="2026-11-30" description="v9.14.0 — Client Screens in Formal German & Sturdier Sign-Outs" tags={["Localization", "Security"]}>

> The screens your clients see now speak formal or neutral German, and signing people out keeps working even when a step fails or the live-updates service is slow.

### ✨ Improved
- German: the client portal, pay and shared pages, a client's billing and the parts of the app clients share with your team now use the formal Sie or neutral wording; your team's own screens keep their voice

### 🐛 Fixed
- Signing someone out or removing them still ends their open live connections when an earlier step fails, and adding people to a project's chats stays quick when the live-updates service is slow
- Paused seats and account deletions end live connections within their job's time, even for many people at once

</Update>

<Update label="2026-11-29" description="v9.13.0 — Faster Sign-Outs, Friendlier German Emails & Exact AI Summaries" tags={["AI", "Localization", "Tasks"]}>

> Removing client users now ends their live connections within seconds even when the live-updates service is slow, more German notifications suit clients, a single overdue task reads in the singular in every language, and AI Connector repeats your approval summaries word for word.

### ✨ Improved
- German notification titles a client can receive, the notification bell and the unsubscribe pages use neutral wording, and clients always see the bell's plain wording whatever your workspace's notification voice
- AI Connector: the summary your AI tool repeats before you approve an action matches the words you approve exactly, and long answers never cut an emoji in half

### 🐛 Fixed
- Removing client portal users or changing a project's client ends their live connections within seconds, even when the live-updates service is slow to answer
- Overdue task emails say "1 overdue task" in the singular in every language, and project status changes are translated in non-English emails, push notifications and digests

</Update>

<Update label="2026-11-29" description="v9.12.0 — Safer Password Resets, Invoice Emails in Your Name & Clearer Automation Errors" tags={["Email", "Billing", "Security"]}>

> A password reset always signs your AI tools and add-ons out, signing out of every device closes open live connections, invoice emails name your company like every other client email, more German client emails use the formal Sie, and an automation with invalid steps is refused with what to fix.

### ✨ Improved
- Phone app: Sign out of all devices also closes live connections that are already open
- Invoice emails name your company the same way as every other client email (your brand name when your plan includes custom branding, otherwise your workspace's name); your legal name stays on the invoice and its PDF
- More German client emails use the formal Sie or neutral wording

### 🐛 Fixed
- Password resets and sign-outs: your AI tools and add-ons are always signed out, even when the live-updates service is slow to answer, and the security alert is always sent
- Automations: a workflow with invalid steps is refused with the list of what to fix instead of a server error, and AI Connector shows every issue it found

</Update>

<Update label="2026-11-28" description="v9.11.0 — Steadier Sign-Out, One Name in Every Email & Lighter Background Work" tags={["Billing", "Email", "Mobile"]}>

> Signing out or removing someone now ends their phone access everywhere within seconds, every client email names your company the same way, refunds round the way each currency does, long billing lists say when they are cut, and the app's background work uses far less of its shared services.

### ✨ Improved
- Phone app: signing out, a password change or removing a team member ends that sign-in on every server within 5 seconds, and a signed-out phone can no longer reconnect to live chat updates
- Client emails name your company the same way on every line (your brand name when your plan includes custom branding, otherwise your workspace's name); your From name appears only as the sender
- The work list, Reports › Financial and the Billing hub say when a very long list shows only part of your work
- Typing indicators stay steady, and bulk task changes say plainly which tasks may not have been sent
- AI Connector: what your AI tools write is checked faster and more safely, automations it builds are checked against your workflow rules before you approve them, and long styled emails are kept
- Background jobs (console) shows this month's count of the app's rate-limit and job service use against its free allowance

### 🐛 Fixed
- Refunds: the amount is rounded once in the invoice's currency (whole yen, for example), and an amount too small to pay back is refused with a clear message
- Fixes across email wording (German client emails now speak consistently), the phone app's task status, the sending-domain check and notifications

</Update>

<Update label="2026-11-27" description="v9.10.0 — Team Notices, Faster Reports & Safer Refunds" tags={["Billing", "Reports", "Tasks"]}>

> Notices meant for your team reach everyone with the right access again, reports load with far less waiting, refunds made in Stripe and in the app are counted once, bulk task changes arrive, long lists are searched and paged on the server, and more of the app speaks your clients' language.

### 🚀 New
- Work: change the status, priority, assignee, milestone or list of up to 25 tasks, or delete them, in one step; each task follows the same rules as when you change it alone, and the board accepts any status your workspace uses

### ✨ Improved
- Reports: Financial, Proposals, Expenses and the support charts are worked out in one pass and load much faster; Invoices › To bill tells you when it shows only part of a very long list
- A paid order that cannot be fulfilled now alerts your team instead of waiting silently, and contract time left unbilled at a cancellation is noted on the draft for your team only
- Paid notices and account-deletion emails use the reader's language and your agency's branding; invoice PDFs name your agency as their creator; a written-off late fee shows as open and a refunded one is hidden
- AI approvals: a person's name is shown as a mention only when it displays in full, automation notices show your rule's whole message in the bell, and large task descriptions (long checklists, big tables) from your AI tools are kept
- Automation run history, the client report library and the triage queue are searched and paged on the server, so long histories open quickly
- Your clients' language: proposal PDFs, the proposal page and its email, and portal invitation, welcome and password-reset emails follow the client's language; the audit log and notification history name every action and notice type in your language
- Clearer messages when something cannot be done (creating a project, accepting a proposal, timers, AI features), in every language

### 🐛 Fixed
- Notices meant for your team (new tickets, invoices to approve, payments and refunds, proposals, plan and integration alerts) reach every teammate whose role gives them access again, not only the workspace owner
- Refunds: a refund made in the Stripe Dashboard and the same refund recorded in the app count once, in either order, and the client is told once; an amount too small to pay back is refused with a clear message
- Fixes across invoices, pay pages, late fees, statements, the AI Connector and notifications

</Update>

<Update label="2026-11-27" description="v9.9.0 — Safer AI Connector, VS Code Sign-In & Smoother Messaging" tags={["AI", "Messaging", "Billing"]}>

> What your AI tools write now uses your editor's formatting, every tool tells your AI which formatting it can use, edits to a published offering wait for your approval, AI tools in VS Code can connect, messaging and invoices update with less waiting, and money rounds the way each currency does.

### 🚀 New
- AI approvals: an AI change to an offering that is live in your store, or switching one back on, now waits for your approval and shows every changed field in full
- AI tools in VS Code (and VS Code Insiders) can now connect to the AI Connector, alongside Cursor and Windsurf

### ✨ Improved
- AI Connector: what your AI tool writes (messages, ticket replies, proposal sections, task text, automation emails) is kept to the formatting your own editor uses, so nothing in it can be hidden from the person approving it; your AI is told which formatting each field supports and is told when something was simplified
- AI mentions use the person's name as stored in EidonCore, and automation notices keep your rule's own words in every copy (bell, email, push and Slack), however long the filled-in values are
- Messaging: on the phone, the chat list and badge update as soon as you read a conversation; the people pickers search on the server, so you find the right teammate even with hundreds of client contacts
- An open invoice refreshes when something changes instead of re-reading everything every 20 seconds, and the task board shows 60 cards per column at a time with Show more
- Branded emails follow your plan's branding the same way your pages do, and password-reset and sign-in emails always go out

### 🐛 Fixed
- Amounts round the way each currency does (for example whole yen), and screens no longer fall back to "USD" or "$" when your workspace uses another currency
- Tasks and proposals the Copilot creates follow the same rules as the ones you create on the page, and new tasks start in your workflow's open status
- Fixes across messaging, invoices, the phone app, notifications and the AI Connector

</Update>

<Update label="2026-11-26" description="v9.8.1 — Clearer AI Approvals" tags={["AI"]}>

> AI approvals now point out anything your client won't be able to read, list every link with the site it really opens, and the automatic clean-up announced in 9.8.0 starts running.

### ✨ Improved
- AI approvals point out text your client won't be able to read, such as words in the colour of their background, too small to read, pushed off the page or covered by something else, so you approve exactly what they'll see
- Links in an AI approval are listed after the message, each with the site it really opens, and your client's words are shown quoted, so nothing in the message can pass as the app's own notes
- An AI request whose formatting browsers would show differently is declined with a note asking for plainer text

### 🐛 Fixed
- The automatic clean-up of old notifications, activity and records announced in 9.8.0 now runs

</Update>

<Update label="2026-11-26" description="v9.8.0 — AI Approvals, Advanced CRM, Read-Only &quot;View As&quot; & Safer Payments" tags={["AI", "Billing", "CRM"]}>

> The AI Connector now asks you before it deletes or sends anything, Advanced CRM gathers the pipeline board, saved views, bulk changes and forecasts, "view as" shows exactly what a teammate sees without changing anything, scheduling later payments needs the client to sign in, a clearer guide to what each plan includes, faster background work, and automatic clean-up of old activity.

### 🚀 New
- AI approvals: before the AI Connector deletes something or sends anything to a client, you approve it in EidonCore (Approve / Deny in the bell, or Settings › AI Connector). Each request says exactly what will happen, including the record, the recipients, the total, the full message and where every link goes, and works once, within 10 minutes
- Chat by email: a new setting in Settings › Messaging lets clients read and answer conversations by email (off by default for new workspaces)
- A clearer plan page: Settings › Plan says what each plan includes, area by area, with what Advanced CRM covers

### ✨ Improved
- Advanced CRM (Pro and up) now covers the pipeline board and summary, saving new views, bulk changes and forecasts, alongside follow-ups, call and email logs. The client list, one-at-a-time edits, notes, tags, health, import, export, merging duplicates and custom fields stay on every plan, and views you saved keep working
- Advanced reports cover the projection, run rate, pipeline value and profitability; the revenue trend, period comparison and cash flow are on every plan
- "View as" is read-only: see exactly what a teammate or client sees, with nothing changed while you look
- Automations act with their author's permissions: a rule stops when its author can no longer do what it does, and the owners are told
- Payment links: anyone with the link can pay now; scheduling a later payment, turning on autopay or saving a card for later needs the client to sign in
- A partly refunded invoice becomes due again while money is still owed, and access to digital products follows what is paid
- Client emails on plans without branding show your agency's name
- Email captures (web, .eml, the extension and the add-on) count toward your monthly inbound emails; stored email doesn't count toward storage
- Permanent public file links can be published by members who manage files (pictures and proposal attachments excepted)
- Faster background work: notifications and reminders reach every workspace on time, even on busy days
- Automatic clean-up: notifications and activity older than 180 days, security events older than a year, automation history older than 90 days, older AI records and ended phone sessions are removed

### 🐛 Fixed
- Fixes across the AI Connector, the client portal, automations, file uploads and email

</Update>

<Update label="2026-11-25" description="v9.7.0 — Plans, Lifetime Deals, Custom Domains & a Faster, Safer Platform" tags={["Plans", "AI", "Performance"]}>

> Lifetime plans you can redeem with a licence code, every monthly allowance shown clearly on your plan page, your own domain for your client portal on Enterprise, uploaded files checked for viruses before clients see them, your installable app under your own name, faster pages and background jobs, and a long list of reliability and security improvements across the web, the phone and the AI Connector.

### 🚀 New
- Lifetime plans: redeem a licence code at the redeem page and your workspace moves to its lifetime tier, with the licence shown in Settings › Plan
- Clear monthly allowances: Settings › Plan shows what your plan includes and how much you've used this month (AI, platform emails, PDFs, file scans, chat messages, AI Connector calls and automation runs), and you're told when one runs out
- Custom domains (Enterprise): serve your client portal and store from your own domain, with a guided DNS check and secure HTTPS
- File safety: new uploads are checked for viruses, and a file stays hidden from clients until it's confirmed clean
- Your app, your name: the installable app carries your agency's name and icon, and your clients see your brand and your own terms and privacy links everywhere they look
- Team and portal seats follow each person's role, so the right people count toward the right seats

### ✨ Improved
- Plans now work exactly as the plan page describes, the same on the web, the phone app and the AI Connector
- Faster pages and fairer background work: busy workspaces no longer slow down everyone else, and accounting sync, reminders, digests and scheduled sends keep pace with large accounts
- Payment receipts are retried automatically if sending one fails, and proposal share links end on the same rule as pay links, with staff able to extend them
- Phone app: the new organization records, project workspace, client screens and conversations; sign-in survives a weak connection, and a plan change confirms the price you saw
- Security: longer recovery codes, a second factor that locks after repeated wrong codes, and clearer suspended-account handling
- A public account-deletion page lets anyone request their account's deletion without the app

### 🐛 Fixed
- Hundreds of fixes across invoices, proposals, offerings, files, chat and the phone app found in a full platform review

</Update>

<Update label="2026-11-13" description="v9.6.0 — Organizations 2.0, Projects 2.0, Client Portal 2.0 & Messaging 2.0" tags={["Projects", "Messaging", "CRM"]}>

> Rebuilt organization and project records with AI briefs you can trust, a project workspace with milestones, time and budget, Calendar and Timeline views, a new client portal built around what clients need to do, ticket triage, and a new messaging experience with Needs reply, Send later, email replies for clients, translation and Turn into work.

### 🚀 New
- Organizations 2.0: a new record page with tabs for everything about a client, what needs attention, health with the reasons behind it, and Ask AI briefs that cite their sources
- List workspace: organization and project lists remember your filters, let you choose columns, save views, preview a record without leaving the list, switch to a board and act on many at once
- Projects 2.0: a project workspace with Work (lists, tasks and milestones), Time & budget, status updates with comments and reactions, and billing time straight from the work
- Calendar and Timeline views for tasks, and a portfolio timeline across all your projects
- Client portal 2.0: a Home that shows clients what needs them, one Requests list for everything they've asked for, and a Company page for their people, services and billing
- Preview the portal as a client sees it, read-only, before you share it
- AI for client work: a monthly client summary to review and publish, and reply drafts in tickets and chat
- Ticket triage: every incoming request in one place, matched to the right project and person
- Messaging 2.0: new conversation screens with Needs reply and owners, Mark handled, Waiting on client and Send later
- Clients can read and answer your messages by email, and the reply lands back in the conversation
- Translate a message, mark a decision, ask for an acknowledgement, turn a message into tasks, and ask the Copilot about a whole conversation

### ✨ Improved
- Every 2.0 feature is now on for every workspace
- Authenticator codes are accepted for a few seconds after they roll over, and each code works only once

</Update>

<Update label="2026-11-03" description="v9.5.0 — Offerings 2.0, Shareable Cart Links & Complete Translations" tags={["Offerings", "Localization", "Plans"]}>

> A rebuilt offerings catalog and storefront with plan families, add-ons and package choice in proposals, a My services hub where clients see usage, request work and change plans, shareable cart links with a price lock, and every screen translated in all six languages.

### 🚀 New
- Offerings 2.0: offering families with tiers, family pages in your store, and package choice in proposals so clients pick one tier
- Add-ons are sold only with the offering they belong to, at checkout and on renewal
- Plan changes a client schedules take effect at the end of the current period
- My services: one place for clients to see usage, request work with the cost shown first, top up, and change plan, with request limits you set per offering
- Shareable cart links: send a ready-made cart with a locked price, shown on a branded storefront page

### ✨ Improved
- AI help on every Offerings page, and a store order you control in Storefront settings
- Every screen, email and document is translated in all six languages: English, Spanish, German, French, Japanese and Bengali
- The phone app has the new offering pages, buy box, add-ons and My services

### 🐛 Fixed
- Hours on contracts without a set quota are recorded and invoiced correctly
- Checkout fixes for guest carts and prices shown on shared carts

</Update>

<Update label="2026-10-31" description="v9.4.0 — Invoicing 2.0: Payment Schedules, Discounts, Refunds & Notifications 2.0" tags={["Billing", "Notifications", "Plans"]}>

> Split invoices into instalments and milestones, agree payment plans with clients, reward early payment, charge late fees only when you opt in, refund Stripe payments from the app, let clients pay with wallets and bank debit, send statements with Pay all, and a rebuilt notification inbox with actions right in the bell.

### 🚀 New
- Payment schedules: split an invoice into instalments or milestones, and agree a payment plan with a client after it's issued, including plan requests from the client
- Early-payment discounts: reward clients who pay before a date you choose
- Late fees, opt-in and disclosed to the client before the due date (turn them on in Settings › Invoices)
- Refund Stripe payments from the invoice, fully or in part
- Autopay for instalments, client-chosen payment dates, and bank-debit and Link mandates
- A faster online payment page with Apple Pay, Google Pay, Link and bank payments built in
- Statements of account and Pay all, so a client can settle every open invoice at once
- Design rules choose the right invoice design per client or document automatically
- Notifications 2.0: read, snooze and act on notifications right from the bell, with a new email design

### ✨ Improved
- These new payment documents flow into QuickBooks and Xero, and work on the phone app

### 🐛 Fixed
- Notifications that could silently fail to send now always arrive or report why

</Update>

<Update label="2026-10-23" description="v9.3.0 — Invoicing 2.0: Tax, Compliance & Xero" tags={["Billing"]}>

> Invoice numbers assigned on issue from your own number series, pro forma, advance and final invoices, tax on every line with exemption reasons and service periods, country packs, Revise for issued invoices, an invoice archive, and Xero sync alongside QuickBooks.

### 🚀 New
- Number series: choose how invoice numbers look, and numbers are assigned when an invoice is issued, never skipped
- Pro forma, advance and final invoices, with advances deducted on the final invoice
- Tax on every line: named rates, exemption reasons, service periods, HSN / SAC codes, tax-inclusive prices and place of supply
- Country packs set the right invoice wording and tax rules for your country
- Revise: an issued invoice changes only through Revise or an adjustment, with a clear record of what changed
- Xero sync, next to QuickBooks Online, with the same accounting rules for both
- An invoice archive you can download

### ✨ Improved
- Sharper invoice documents: new fonts, long statements split over pages, and US Letter credit notes on one page

</Update>

<Update label="2026-10-20" description="v9.2.0 — Invoicing 2.0: Collections, Credit Notes, Autopay & QuickBooks" tags={["Billing", "AI"]}>

> A collections workspace that shows who owes what, credit notes as real documents with client credit, deposit requests, card autopay, more invoice designs, AI reply suggestions for client replies, and QuickBooks Online sync with Stripe fees captured.

### 🚀 New
- Collections: see what's overdue and who owes what, with collections metrics and reminder policies
- Credit notes are proper documents, with an Adjust wizard and client credit you can apply to future invoices
- Deposit requests before work starts
- Card autopay: clients save a card and invoices are paid automatically
- QuickBooks Online sync, with Stripe fees recorded
- AI reply suggestions when a client answers an invoice email

### ✨ Improved
- More invoice designs, new money emails (receipts, reminders, credit notes), and invoices sent from your own address on higher plans
- Everything new here also works in the phone app

</Update>

<Update label="2026-10-15" description="v9.1.0 — Invoicing 2.0: A New Look & More Ways to Get Paid" tags={["Billing", "AI", "Mobile"]}>

> A redesigned invoice workspace and pay page, bank transfer and "I've paid" claims, receipts, a true Viewed status that link scanners can't trigger, smarter reminders, invoice AI, and an upgraded phone app.

### 🚀 New
- The new invoice workspace: list, detail, draft and design screens rebuilt, with keyboard shortcuts and ⌘K sections
- A new pay page and client invoice portal, in six languages
- More ways to get paid: bank transfer, an option to hide card payment, and "I've paid" claims you can confirm
- Receipts sent automatically when an invoice is paid
- A Viewed status you can trust: only a real person opening the invoice counts, never an email link scanner
- Invoice AI: draft invoices and lines from your work, with numbers checked

### ✨ Improved
- Reminders rebuilt, and new clients inherit your invoice defaults
- Project managers and team members can edit and send the invoices they created
- Recurring invoices use the same schedules, units and invoice types as one-off invoices
- Phone app upgraded to the latest platform, with invoice PDFs you can share

### 🐛 Fixed
- Sign-in reliability fixes

</Update>

<Update label="2026-09-27" description="v9.0.0 — A New EidonCore: Redesigned Workspace, AI Copilot, Gmail & Smarter Onboarding" tags={["AI", "Email", "Notifications"]}>

> A redesigned workspace from top to bottom, an AI Copilot you can talk to that acts across 18 modules, guided onboarding on every page, rebuilt notifications with branded emails, Gmail integration with an add-on, capture addresses and a browser extension, profitability reports, capacity planning, a client credentials vault and a rebuilt automation studio.

### 🚀 New
- A redesigned workspace: organizations, projects and proposals rebuilt as command centers, with a new page header for global search, shortcuts, language and your account
- AI Copilot: a conversational assistant that knows where you are, works across 18 modules, runs actions in one click and keeps your conversation history
- Guided onboarding on every page, with walkthroughs you can replay from your profile settings
- Gmail integration: a Gmail add-on, personal capture addresses, a browser extension and a Capture inbox that turn emails into tasks and tickets, privacy-safe
- Notifications rebuilt: smarter delivery, links straight to the right place, branded emails and new notifications for what matters
- Profitability reports per client and project, expense tracking and team hourly rates
- Resource capacity planning and a secure client credentials vault
- The automation studio, rebuilt, with duplicate events handled for you
- Proposals can be private or public, and an accepted proposal always becomes a project

### ✨ Improved
- A live operations board on the dashboard with trends, and renewal dates in the MRR breakdown
- A refreshed phone app with an action-first Home, gestures, search and drafts
- Security hardening across the platform, and the new EidonCore logo

</Update>

<Update label="2026-08-31" description="v8.10.0 — The Phone App, Complete" tags={["Mobile", "Billing", "Messaging"]}>

> The EidonCore phone app now covers the whole platform: projects, tasks, invoices, proposals with e-signatures, tickets, time tracking, offerings, forms, reports, messaging and settings, with push notifications, offline drafts, light and dark themes and instant updates.

### 🚀 New
- Every module on the phone: organizations, projects and milestones, tasks and checklists, invoices, proposals with e-signatures, tickets, time and timesheets, offerings, intake forms, reports and automations
- Push notifications, grouped and colour-coded by priority
- Work offline: changes are queued and sent when you're back online
- Signature pad, document previews and live activity updates
- The client portal on the phone, adapted to each role

### ✨ Improved
- Light and dark themes, profile pictures in messaging, and a refreshed design on every screen
- Messaging on the phone: pinned messages, search inside a channel and channel details
- Instant updates: improvements reach the app without a store update

</Update>

<Update label="2026-07-09" description="v8.9.0 — Full Platform Localization, Observability Stack & Invoice Overhaul" tags={["Billing", "Localization", "AI"]}>

> 6-language localization with next-intl across all modules, 4-tier observability stack with Sentry SDK v10 and structured logging, atomic invoice numbering with self-healing retry, consolidated InvoiceEditor, multi-contact CSV import, interactive dashboard donut charts, AI Connector expanded to 112 tools with role-aware consent, Emailit rate limiting with retry-on-429, and 16 bug fixes for cron reliability, MCP sessions, and Turnstile compatibility.

### 🚀 New
- Full platform localization — 6 languages via next-intl with translated auth, cart, invoices, proposals, tickets, account, offerings, timer, PWA, onboarding, command palette, and email modules
- Observability stack — 4-tier structured logging (financial → communication → infrastructure → auxiliary) with Sentry SDK v10 migration, 18 formerly-silent catch blocks instrumented with logger.error
- Sentry Cron Monitors — all 15 cron jobs report heartbeat check-ins with maxRuntime synced to route maxDuration for automatic failure detection
- Atomic invoice numbering — centralized utility with self-healing retry (withInvoiceNumberRetry) across all 12 invoice creation paths, eliminating duplicate invoice numbers under concurrent load
- Multi-contact CSV import — import contacts in bulk with template download, validation preview, and contactsAdded tracking per organization
- Unified time & billing modals — consolidated time entry and billing interfaces with compact date pickers and contextual InfoPopovers
- Interactive dashboard donut charts — clickable chart segments with shared Tooltip component for revenue, project, and cash flow breakdowns
- AI Connector update_proposal — create and update proposals with structured blocks via MCP, expanding tool catalog to 112 across 19 modules
- AI Connector role-aware consent — consent page now filters scopes by user role with padlock icons on inaccessible modules in the Module Reference
- Resend Email action — resend previously sent invoices with one click from the invoice action bar
- Unified time entries view — cross-project time entry list with role-based access control and CSV export in Reports
- Premium invoice email template — standardized billing contact resolution across 9 invoice delivery paths with branded email layout
- CI security guards — automated vulnerability scanning and security guard checks in the CI pipeline
- Ticket reply visual differentiation — Organization and Team replies now have distinct colors derived from branding variables, with labeled badges and a redesigned original description section

### ✨ Improved
- InvoiceEditor consolidation — merged invoice create and edit flows into a single shared component, reducing code duplication
- Dashboard cash flow — merged Outstanding into Upcoming segment for clearer financial forecasting
- Emailit rate limiter — added retry-on-429 with inter-email throttling to prevent API rate limit exhaustion during bulk operations
- Bank details on invoices — bank/wire transfer details now render on invoice print view, PDF export, and HTML email surfaces
- MCP session display — sessions now show correct tool count (based on granted scope types) and session expiry date instead of access token expiry
- MCP revoke endpoint — now accepts form-urlencoded request bodies per RFC 7009 for broader client compatibility
- Startup environment validation — degraded security variables (ENCRYPTION_KEY_V2, Upstash, Turnstile, VirusTotal) now log warnings instead of blocking startup
- Ticket drawer expanded — wider drawer (680px), extracted CSS to dedicated stylesheet, fixed missing translation key

### 🐛 Fixed
- Cron timeout failures — added maxDuration export to all 15 cron routes and Sentry.flush() to cron monitor, resolving false-positive timeout check-in failures
- CSP nonce propagation — fixed blank page and hydration mismatch caused by missing nonce in Content-Security-Policy headers
- Invoice numbering collisions — wrapped all 4 proposal conversion mutations and convertMultiInvoice in withInvoiceNumberRetry to prevent duplicate numbers
- Ticket SLA cron — corrected stale field name (responseMinutes → firstResponseMinutes) that was silently skipping SLA deadline calculations
- Service Worker stale data — removed API response cache from SW to ensure mutations immediately reflect in the UI without manual refresh
- Turnstile on custom domains — bypassed Cloudflare Turnstile for custom domain workspaces (free tier hostname limit), updated security whitepaper to v2.2
- Proposals share page — exempted /proposals/share/* from middleware fast auth gate, fixing blank page for unauthenticated proposal recipients
- MCP scope alignment — fixed permission key mismatches between OAuth scopes and actual PERMISSIONS constants, preventing 403 errors on valid tools
- MCP update_proposal registration — registered update_proposal in tier-filter WRITE_TOOLS and MODULE_MAP for proper plan-gated access
- i18n Turbopack compatibility — switched message JSON imports to relative paths to resolve Turbopack module resolution failures
- i18n TypeScript errors — synced package-lock, fixed type errors in localized modules, and updated stale test expectations
- Reports type error — typed reduce accumulator as number in reports/page.tsx, resolving TS2365 build error
- Invoice collision log level — downgraded invoice number collision logs from error to warn since they self-heal via retry
- Database migrations — added missing migration files for MCP, inbound email, portal, and Sprint 2 tables with 6 remaining columns

</Update>

<Update label="2026-04-23" description="v8.8.0 — Email Replies, Credit Notes, Ticketing Upgrades & Security Hardening" tags={["Billing", "Email", "AI"]}>

> Reply to tickets and tasks directly from email, credit notes on invoices, AI Connector expanded to 111 tools across 19 modules, portal announcements for client communication, overhauled Roles & Permissions editor, premium portal invite emails, Turnstile bot protection, Plan page with resource usage and billing history, and 20+ bug fixes for caching, notifications, and email reliability.

### 🚀 New
- Inbound email replies — reply to ticket notifications and task comments directly from your email client without logging in. Replies are automatically threaded back to the correct ticket or task
- Email threading — unique reply-to addresses per conversation with Message-ID/References headers for proper email thread grouping in all mail clients
- Credit Notes — create, apply, and track credit notes on invoices with remaining balance, applied allocations, and contextual tooltips
- AI Connector Phase 5–6 — expanded from 66 to 111 tools across 19 modules with admin-configurable write modules per plan
- Portal announcements — agency-wide or per-client announcements with dismissible banners, scheduling via DatePicker, and admin CRUD management
- Ticket @mentions — mention team members in ticket replies with autocomplete, triggering in-app and email notifications
- Default ticket responders — configure automatic assignees for new tickets, plus assignee dropdown in TicketDrawer
- TicketDrawer actions — delete tickets, change priority, update SLA, and edit descriptions with Rich Text Editor directly from the drawer
- Roles & Permissions editor — split into Agency Roles and Organization Roles sections, sorted by power level, with all 85 permissions visible across 15 groups and assigned member counts per role
- Premium portal invite emails — redesigned welcome and account setup email templates with distinct visual layouts for new contacts vs. invited users
- Plan page — resource usage dashboard, cancel/reactivate subscription, billing history, and data export all on a single settings page
- Proposal bulk action bar — multi-select proposals with floating action bar for bulk status updates
- Proposal extension banner — notification banner for proposals nearing expiry with quick-extend action
- Cloudflare Turnstile — bot protection on login, registration, and forgot-password forms
- Centralized HMAC utility — unified token signing and verification for password resets, impersonation, and email unsubscribe links
- Session enforcement on all API routes — consistent authentication checks across all 20+ REST endpoints
- Settings template tabs — Project Templates and Proposal Templates split into dedicated tab components for cleaner navigation

### ✨ Improved
- AI Connector module reference — replaced bulky accordion layout with compact searchable grid and slide-out drawer for detailed tool information
- Invoice action bar — all action buttons (edit, send, void, refund, record payment, delete) now permission-gated per role with proper visibility controls
- Service Worker v4 — improved real-time cache invalidation with Pusher task event listeners and cross-query invalidation for ticket and task data
- Ticket settings typography — replaced hardcoded font sizes with design system variables for consistent branding
- Session section descriptions — clearer wording on Security and AI Connector pages explaining active session management
- Notification delivery — all delivery channels (in-app, email, push, Slack) now run in parallel via Promise.allSettled for faster, more reliable delivery
- PWA push subscription auto-healing — automatically re-subscribes to push notifications when the subscription expires or is lost
- Mobile bottom nav badges — unread notification and message count badges now appear on mobile tab bar items
- Dead code cleanup — removed 4 unused backend procedures (updateStripeKeys, getInvoicePrintSettings, updateInvoicePrintSettings, searchForMention) reducing codebase size

### 🐛 Fixed
- Case-insensitive login — email addresses are now normalized to lowercase on login, preventing 'user not found' errors for mixed-case emails
- Double email on contact invite — prevented duplicate welcome + notification emails when adding a contact to an organization
- Inbound email sender detection — replies from client contacts now correctly identified as client replies using role-aware detection instead of treating all replies as staff
- TicketDrawer cache flickering — fixed stale data flashing by using gcTime instead of placeholderData for cache hydration
- Ticket edit button visibility — edit button now shows label + border instead of icon-only, positioned closer to description text
- Ticket description editing — upgraded from plain textarea to Rich Text Editor for consistent formatting
- InfoPopover nested button error — resolved DOM nesting violation by rendering as span when inside button contexts
- Pusher live updates on tickets — TicketDrawer now receives real-time updates via Pusher instead of requiring manual refresh
- PWA auto re-fetch on focus — app data now refreshes when returning to a backgrounded PWA tab or waking from screen lock
- MobileBottomNav useEffect — removed unnecessary window guard that could cause hydration mismatches
- Email delivery reliability — Emailit HTTP API routing with correct per-agency API keys and 10-second timeout for custom SMTP
- Webhook signature verification — corrected Svix-format HMAC verification for inbound email webhooks
- Connection pool stability — removed non-default pool option causing TypeScript errors, restored default non-pooled behavior
- Roles page sort order — roles now display sorted by power level (most powerful first) in both Agency and Organization sections
- Hidden internal markers — org:* internal permission markers no longer visible in the Roles & Permissions editor
- Resource usage counts — Plan page now counts resources directly instead of going through checkLimit, showing accurate current usage

</Update>

<Update label="2026-04-15" description="v8.7.0 — AI Connector, Client Portal, PWA & Mobile Overhaul" tags={["AI", "Mobile", "Tickets"]}>

> Landmark release — AI Connector with 66 MCP tools and OAuth 2.1 for Claude/Cursor/Windsurf integration, Client Portal Sprints 1-3 (action-first dashboard, approval workflows, file requests, milestone celebrations), PWA with Web Push notifications and offline support, Ticketing Phase 4 (intake forms, message-to-ticket, merge, convert to proposal), Client Reports with branded PDF delivery, CRM Tiers 1-5 with Docs & Files tab, comprehensive mobile responsiveness sweep, Settings restructured into 5 role-based sections, edge middleware for instant auth, and 30+ critical bug fixes including Stripe webhook reliability, timer race conditions, and connection pool exhaustion.

### 🚀 New
- AI Connector (MCP) — connect Claude, Cursor, Windsurf, and any MCP client to your workspace via OAuth 2.1. 66 tools across 15 modules: tasks, projects, invoices, proposals, clients, tickets, reports, messaging, services, files, search, dashboard, team, automations, and client reports
- MCP OAuth 2.1 — industry-standard authentication with PKCE, dynamic client registration, RFC 9728/8414 discovery endpoints, single-use refresh token rotation with reuse detection, and branded consent screen
- AI Connector settings — master toggle, exposed modules control, eligible roles, configurable rate limits (10/25/60 per min), workspace-level AI instructions, active session management, audit trail, and Module Reference with example prompts
- Client Portal Sprint 1 — action-first dashboard transformation with task-centric widgets and streamlined client experience
- Client Portal Sprint 2 — approval workflows with Approve/Request Changes email buttons, file requests, project timeline, and work requests
- Client Portal Sprint 3 — per-client welcome messages, quiet hours with timezone support, and milestone celebration animations
- PWA foundation — installable Progressive Web App with app shell caching, background sync, Web Push notifications via VAPID, share target, and badging API
- Service Worker v3 — navigation preload for instant page loads, cache-first statics, LRU image cache, stale-while-revalidate API responses, and offline fallback
- PWA install banner — mobile install prompt encouraging users to add the app to their home screen
- Ticketing Phase 4 — settings page with status pipeline management, canned response template picker, ticket merge modal, and convert ticket to proposal
- Intake forms on tickets — dynamic form mapping to ticket types with field configuration
- Create ticket from message — convert chat messages into support tickets directly from the messaging interface
- Client Reports — generate, send, and track branded client reports with milestone queries, PDF delivery, and CLIENT_REPORT_SENT notifications
- CRM Tiers 1-5 — Docs & Files tab with file upload, link creation, rich text documents, type-specific icons, image thumbnails, lightbox preview, file pinning, and PDF inline preview
- Organization Member role expansion — project-work permissions added for Org Members to participate in assigned projects
- Last Worked By column — see who last worked on each task in list views
- Last month & custom date range filters — new time period options for dashboard and reports
- Health endpoint — /api/health keep-alive to prevent Vercel cold starts
- InfoPopover shared component — platform-wide contextual help tooltips with portal rendering
- Refundable badge — info popover on tasks showing refund eligibility, gated behind TASKS_DELETE permission
- Unviewed report badge — sidebar notification badge for org users when new client reports arrive
- Project file request badges — visual indicators in sidebar, project sidebar, and list page for pending file requests

### ✨ Improved
- Settings restructured into 5 role-based sections — Account, Agency Settings, Workspace, Billing, and About with per-item permission filtering
- AI Connector read-only mode — non-admin users see Module Reference, Connection Details, Compatible Tools, and Security sections without admin controls
- Reports sidebar navigation — collapsible sidebar replacing tab bar for better navigation across report types
- Comprehensive mobile responsiveness — platform-wide sweep across all pages with proper KPI cards, filter dropdowns, action buttons, and table layouts on small screens
- Edge middleware fast auth — skip cold start for unauthenticated users, root redirect moved to edge layer
- Login page renders immediately — no longer blocks on branding API call
- Page layout standardization — Automations, Intake Forms, and Bug Reports modernized to consistent layout pattern
- ProjectSidebar nav grouping — organized into TASKS, PROJECT, and ADMIN sections with visual dividers
- SVG icon migration — replaced all remaining emoji icons (CRM, locks, badges) with consistent SVG icons
- Collapsed OrgSidebar dividers — visual separators between icon groups when sidebar is collapsed
- Ticket UI branding compliance — branded fonts, display preference support, and SLA audit fixes
- Dark logo on auth pages — better contrast on dark backgrounds for login and signup
- PWA skyline logo — new icon design with maskable variants to remove Chrome badge overlay on Android

### 🐛 Fixed
- Stripe webhook notifications never fired — critical FK crash on audit log prevented all webhook-triggered notifications
- Connection pool exhaustion — lastActiveAt fire-and-forget updates causing deadlocks, fixed with 5s timeout and pool increase (2 → 5)
- Login timeout — idle_in_transaction_session_timeout added to prevent abandoned transaction locks
- Timer vanishing on start — use mutation response instead of refetch to eliminate race conditions
- Timer widget positioning — now renders above chat bubble to prevent overlap
- PWA navigation preload — cancelled preload causing false offline page on resume from screen lock
- PWA HTML page caching reverted — was causing auth/session failures after login
- Financial data gating — Total Spent/Outstanding stripped from client insights for PM role, Activity Timeline invoice data gated behind canViewFinancials
- Tenant scoping — agencyId added to all Sprint 2 queries to prevent cross-tenant data access
- React hydration mismatches — fixed #418, #310 (Decimal object), viewMode localStorage read, and dashboard quote
- Org switcher and project switcher dropdowns no longer clipped on mobile phones
- Filter dropdowns no longer overflow off-screen on mobile
- Chat line breaks preserved — white-space: pre-wrap applied to message content
- System user ID lookups — replaced all userId: 'system' with real user lookups to prevent FK constraint violations
- Client Report milestone query — use COMPLETED status instead of nonexistent completedAt, correct field names
- MobileBottomNav clearance — fixed across 4 pages where fixed elements were overlapping the bottom navigation

</Update>

<Update label="2026-04-03" description="v8.6.0 — Project Sidebar, Task Lists, Messaging Upgrades & Column Resizing" tags={["Messaging", "Tasks", "Projects"]}>

> Major update — project sidebar with collapsible task hierarchy tree, sections and lists with drag-and-drop reordering, 12+ messaging upgrades (floating chat widget, pinned messages, message search, forwarding, slash commands, personal notes), task column resizing with sticky frozen columns, project templates, URL unfurling, task bulk actions, and proposal auto-checkout with PDF export.

### 🚀 New
- Project sidebar — collapsible sidebar with task hierarchy tree, section views, list navigation, project switcher, and URL state management
- Task lists & sections — organize tasks into lists within sections, drag-and-drop reorder, cross-container drag from kanban/list view to sidebar lists
- Floating chat widget — Messenger-style floating chat bubble with channel search, message actions, optimistic sending, and display preferences compliance
- Message search — server-side full-text search across all channels with results list and jump-to-message
- Pinned messages — pin important messages to channels for quick reference
- Message forwarding — forward messages to other channels via picker modal
- Slash command entity mentions — /task, /project, /org, /proposal commands to link entities in chat
- Personal notes per channel — private notes with RichTextEditor, per-channel storage, and confirm-before-clear
- Notification sound & mute toggle — audio alerts for new messages with per-channel mute control
- Channel info side-drawer — unified channel info panel with member list, accessible via ⓘ button
- Task column resizing — drag column headers to resize widths with per-group independent sizing and localStorage persistence
- Sticky frozen columns — drag handle, checkbox, and title columns stay fixed during horizontal scroll with shadow indicator
- Task bulk action bar — multi-select tasks with floating action bar for bulk status change, assignment, priority, and deletion
- Project templates — save and reuse project structures with task lists, sections, and custom statuses for consistent project setup
- URL unfurling — link preview cards with title, description, and thumbnail for URLs shared in chat and rich text editors
- Proposal auto-checkout — automatic Stripe checkout on proposal acceptance with deferred service provisioning
- Proposal PDF — download, print, and email proposals as PDF with smart date labels, recurring badges, and cursive signature font
- Proposal auto-save — optimistic debounced auto-save in proposal builder with visual save indicator
- 11 proposal transactional emails — dedicated email templates for sent, viewed, accepted, declined, expired, counter-proposal, review, and reminder events
- HIDDEN service visibility — mark service templates as internal-only, invisible on the public catalog
- Dashboard lifetime filter — view all-time KPI stats with new Lifetime period option
- Auto-linkify URLs — URLs in chat messages are automatically converted to clickable links

### ✨ Improved
- Project name initials — replaced project lead avatar with project name initials and hashed accent colors for consistent project identification
- Sidebar collapse/expand — single chevron toggle in header, hidden back-to-projects link when collapsed, standardized 56px rail width
- Configurable invoice defaults — set default payment terms, notes, and footer text in branding settings for all new invoices
- Cross-section list dragging — drag lists between sections in the project sidebar

### 🐛 Fixed
- Org-role users seeing 0 projects — fixed project query scoping for Organization Owner/Admin/Member roles
- Proposal-generated invoices now support the full payment flow and recurring billing
- OrgService provisioning via webhook when proposal invoice is paid through Stripe fallback path
- YouTube/Vimeo embeds — added to CSP frame-src for video embed support
- RTE upload hang + click-to-open links in rich text editor
- DnD conflict resolution — fixed dnd-kit vs native drag conflicts for task and list dragging

</Update>

<Update label="2026-04-03" description="v8.5.5 — PM Role Restrictions, Billing Fixes & Email Reliability" tags={["Email", "Billing", "Tasks"]}>

> Comprehensive PM/Team Member financial data gating across all pages, Stripe renewal fixes for all payment method types, signed URL expiry fix for avatars and branding, email digest deduplication, task assignment email refactor, and multiple UX improvements.

### 🚀 New
- Keyboard shortcuts expanded — added shortcuts to Projects, Invoices, and Organizations pages with G→O quick navigation
- File details panel — view file metadata, download history, and tracking in the file manager
- File Browser Picker — browse and select from existing uploaded files (owner-only)
- File manager bulk actions — floating action bar for multi-select file operations

### ✨ Improved
- PM financial data gating — hide financial KPIs, revenue columns, invoices tab, time tracking data, and Generate Invoice button from PM/Team Member roles across dashboard, reports, projects, and organizations pages
- Backend time entry filtering — enforce server-side filtering for non-financial roles to prevent data leaks
- PM team management restricted — removed MANAGE_TEAM_MEMBERS from PM role defaults
- PM/Team Member own-invoice access — PMs and Team Members can only view invoices they personally created
- Role rename — Owner → Agency Owner, Team Member → Agency Member for clarity
- CSS architecture — split features.css (5,951 lines) into 7 focused domain-specific stylesheets
- Task Status vs Column Settings buttons visually differentiated for clarity
- Email branding — role-aware wording, enriched digests, and consistent proposal email formatting

### 🐛 Fixed
- Signed URL expiry breaking avatars and branding images — switched to permanent public URLs
- Renewals cron now supports all Stripe payment method types (card, link, etc.) — not just card
- Catalog checkout now saves card for recurring renewals and persists stripeCustomerId
- Chat digest emails — only notify about NEW messages since last digest, fixed dedup and subject count
- Task assignment email refactor — moved to server-side fire-at-assignment, prevents duplicate emails, respects user email preferences
- Upload placeholder text no longer persists to database
- Org owner can now view invoices correctly — fixed requireAnyPermission OR logic
- Payment link uses correct relation name and centers agency logo
- Workload view filtered to agency staff only — org-role members excluded
- MRR KPI now uses active subscriptions instead of catalog prices
- OverviewTab audit — pinned notes priority, field dropdowns, and other corrections
- Chat digest cron SQL error — ungrouped column in subquery
- Custom domain support in chat-digest, Slack deep links, and top-up checkout
- Collapsed sidebar logo area height aligned to match expanded state
- Reaction swap, reply buttons on replies, RTE drag-drop upload fixes
- Replace native confirm() with styled useConfirm hook in proposal detail
- Stripe customer ID saved on proposal conversion payment
- Line item billing badges and custom domain redirect for proposal auto-checkout

</Update>

<Update label="2026-03-23" description="v8.5.0 — Proposals — Block-Based Proposal Builder & Client Delivery" tags={["Proposals", "Billing", "Projects"]}>

> Complete proposal management system — create professional proposals with an 18-block visual builder, send to clients for review, track views and engagement, accept signatures, and convert accepted proposals to projects or invoices.

### 🚀 New
- Proposal builder — drag-and-drop block editor with 18 content types: headings, rich text, images, pricing tables, deliverables, timeline, terms, signature, testimonials, case studies, attachments, video embeds, team bios, and interactive pricing configurator
- Proposal lifecycle — full status workflow from Draft → Pending Review → Sent → Viewed → Accepted/Declined/Expired with withdraw, revise, and counter-proposal support
- Client acceptance — clients can review proposals via a branded public share link, accept with e-signature, decline with reason, or submit counter-proposals
- Proposal-to-project/invoice conversion — convert accepted proposals to projects, invoices, or both with a single click
- Proposal analytics — track view counts, unique viewers, average view duration, completion rate, device breakdown, and time-to-decision
- Internal review workflow — submit proposals for team review before sending, with approve/reject feedback loop
- Version history — track changes across proposal revisions with total difference comparison
- Proposal templates — save and reuse proposal structures for consistent client communications

### ✨ Improved
- Proposals tab on organization detail page — view all proposals for a client with status, amount, and quick-create button
- Proposal notifications — new 'Proposal activity' category in notification settings for sent, viewed, accepted, declined, and expired events

### 🐛 Fixed
- Fixed organization list not loading in create proposal modal — limit parameter exceeded backend maximum

</Update>

<Update label="2026-03-21" description="v8.4.0 — Keyboard Shortcuts, Command Palette & Smart Invoicing" tags={["Billing", "Tasks", "Email"]}>

> Power-user productivity with ⌘K Command Palette and 20+ keyboard shortcuts, partial invoice payments, time-to-invoice generation, email-first guest checkout with inline login, Slack integration, intake form nudges, deferred task creation, and display preferences.

### 🚀 New
- ⌘K Command Palette — universal search across pages, tasks, projects, invoices, and settings with instant navigation
- Keyboard shortcuts — J/K to navigate lists, X to complete tasks, E to edit, G→ for quick navigation, ⌘⇧N new task, ⌘D duplicate, ⌘\\ toggle sidebar
- Shortcuts help overlay — press ? to see all available shortcuts for your role, with OS-aware modifier keys (⌘ on Mac, Ctrl+ on Windows)
- Partial payments — accept and track multiple partial payments per invoice with running balance
- Generate invoice from time entries — convert tracked project time into invoice line items
- PM & Team Member invoice access — can create invoices and view only the ones they personally created
- Timer controls in project header — Start, Pause, and Stop buttons directly on project pages with budget integration
- Email-first guest checkout — enter email, get matched to existing account or continue as guest
- Inline login on checkout — existing members can log in without leaving the checkout page, with seamless cart transfer
- Intake form reminders — progressive nudges for pending submissions with in-page popup and dashboard alerts
- Intake form submission tracking — see which buyers have completed their forms in the sales tracker
- Slack integration — receive notifications in Slack channels with rich formatting
- Auto-create messaging channel — optionally create a conversation channel when a service is purchased
- Deferred task creation — enter a title before the task is saved (no more blank tasks)
- Custom task status colors — pick colors for task statuses in the status manager
- Configurable task list columns — choose which columns appear in task list view
- Font size & UI density preferences — customize text size and interface spacing in Settings
- Delete comments — agency owners and admins can delete task comments

### ✨ Improved
- Auto-assign project when creating tasks from the global Tasks page
- Board vs. list view preference is now remembered across sessions
- Shortcut badges on search bar and New Task button hint at available keyboard shortcuts
- Confirmation dialog before deleting time entries
- Agency user sidebar menu — Documentation, Help, and Logout grouped in a popover

### 🐛 Fixed
- Organization users now only see data belonging to their organization across dashboard, team, and onboarding
- Buttons for invoicing, time tracking, and admin functions hidden from users without permission
- Organization owners can now view invoices correctly
- Chat @mention notifications now correctly trigger bell and email notifications
- Improved email delivery reliability for batch notifications
- Hourly unread message digest emails restored
- Collapsed sidebar header now matches the page header height
- Mobile bottom navigation no longer overlaps sidebars, modals, or drawers
- Timer pause no longer resets the displayed time to zero
- Fixed inline editing double-submit and Escape key issues
- Improved file upload timeout handling and progress feedback
- Organization name hidden on project cards for org users (redundant info)

</Update>

<Update label="2026-03-14" description="v8.3.0 — Performance Boost & Modular Architecture" tags={["Performance", "Billing", "Tasks"]}>

> Server-side caching for branding and config data, composite database indexes for faster queries, ~300KB bundle reduction via dynamic imports, service query pagination, and modular component architecture across the organization, service, invoice, and dashboard pages.

### 🚀 New
- Server-side branding cache — branding data cached with 5-min TTL and tag-based invalidation, eliminating redundant DB lookups on every page load

### ✨ Improved
- Organization page modularized — split into 6 focused tab components (Overview, Notes, Communications, Documents, Settings, Contacts) for faster rendering
- Component architecture overhaul — icons, project tabs, service builder, and intake form builder split into focused modules for better code organization
- Service list pagination — service queries now bounded to prevent slow unbounded fetches on large catalogs
- ~300KB bundle reduction — jsPDF dynamically imported only when generating invoice PDFs instead of loaded on every page
- 3 composite database indexes — Task (assignee + status), Notification (user + read state), OrgService (org + status) for faster filtered queries
- Task status config caching — lookups now use server-side cache with tag-based invalidation instead of per-request DB queries

</Update>

<Update label="2026-03-12" description="v8.2.0 — Digital Products Sales Tracker, Invoice PDF & Org Self-Service" tags={["Billing", "Services", "CRM"]}>

> New digital products Sales Tracker with sortable table and slide-out management panel, proper PDF invoice email attachments, styled confirmation dialogs replacing browser prompts, organization self-service member management, chat member panel with auto-join, and invoice preview enhancements.

### 🚀 New
- Digital Products Sales Tracker — dedicated page with MRR, revenue, active sales, and churn stats cards, status filter pills, search, and sortable table (A-Z/Z-A on all 7 columns)
- Sale Detail Panel — slide-out drawer for managing digital product sales: change status, fulfillment, dates (styled DatePicker), auto-renew toggle, internal notes, intake form display, and sale timeline
- Invoice PDF attachment — emails now include a proper PDF invoice instead of an HTML file, generated via jsPDF with accurate layout matching the print template
- Styled confirmation dialogs — replaced all native browser confirm() prompts with a polished modal component across the entire app
- Organization self-service member management — org owners can now invite, edit roles, and remove their own team members
- Chat member panel — view channel members in messaging, with org contacts auto-joined to project channels on link
- Multi-page invoice preview — InvoicePreview now shows page break indicators for long invoices and scales to 1:1 match with the print version
- Auto-sync showPoweredBy and hideFooterCredits toggles for consistent branding control

### ✨ Improved
- Internal note toggle hidden from organization users — only agency staff can see the internal note option in messaging
- Invoice email subject now uses the client company name for easier identification
- Invoice signature field and logo positioning — logo moved to billed-from position, signature line added to preview and print

### 🐛 Fixed
- Organization page tabs no longer invisible — fixed min-height and CSS scoping issues
- Team sidebar item and restricted pages now properly hidden from organization roles with page-level access guards
- Print dialog title shows invoice number instead of generic 'Dashboard'
- Preserve newlines in agency address on invoice preview and print
- PDF logo format — WebP and SVG logos automatically converted to PNG for PDF compatibility
- showPoweredBy toggle now respected in print invoice view

</Update>

<Update label="2026-03-10" description="v8.1.0 — Live Messaging, Reactions, Read Receipts & Real-Time UX" tags={["Mobile", "Notifications", "Messaging"]}>

> Complete real-time messaging system — live chat via Pusher Channels, message reactions & thread replies, Facebook-style read receipts, typing indicators, optimistic message sending, unread badges (sidebar + favicon dot), inline DM search, notification grouping, settings search, reports UX upgrade, and mobile responsive layouts.

### 🚀 New
- Live Messaging (Phases 1–8) — real-time chat via Pusher Channels with private/presence channels, channel sync, DM finder, message retention cron, chat digest emails, plan gating, and 90-day retention
- Message reactions — emoji reaction bar with one-per-user swap logic, hover action bar (😊 react, ↩️ reply, ⋮ more), and click-to-open emoji picker
- Thread replies — reply-to with swipe gesture, reply preview in chat, and CHAT_REPLY notifications
- Facebook-style read receipts — tiny avatar circles at bottom-right of your sent messages showing who's seen them, readReceipts tRPC query with 10s polling
- Typing indicator — 'Name is typing...' with animated dots, client-typing Pusher events with 2s throttle, auto-clear after 3s
- Optimistic message sending — messages appear instantly (opacity 0.6), matched by clientId on server confirmation, ~200ms perceived send time
- Favicon unread dot — branded primary-color dot overlay on tab favicon using 32×32 canvas, polls in background even when tab is inactive
- Sidebar unread badge — count pill next to Messages nav item (expanded: number badge, collapsed: dot), globalUnreadCount query with background polling
- Inline DM search — replaced '+New DM' button with search box that filters existing channels and shows DM candidates
- @mention autocomplete — type @ in chat to see org member suggestions with avatar and name
- Drag-and-drop file uploads — drop files anywhere in the chat area to attach
- Settings search — deep keyword search across 13 settings pages with 200+ terms, flash-highlight on navigate, collapsible plan table
- Reports page UX upgrade — tooltips, data caching, CSV export, KPI trends
- Mobile responsive CSS — kanban board, filter bar, and table layouts adapt to small screens
- Integrations hub — refactored sub-pages pattern for Stripe and Slack integrations with search routing
- Bell notification on onboarding completion

### ✨ Improved
- Fire-and-forget message send — notifications, Pusher broadcast, and unread updates run in background for instant response
- Notification grouping — CHAT_REPLY and CHAT_REACTION now grouped by type + same day (batch threshold ≥2)
- Auto-focus message input — editor focuses on channel load and reply click for instant typing
- Bell notification deep links — clicking a chat mention notification navigates directly to the mentioned channel

### 🐛 Fixed
- Fix React hooks violation — globalUnreadCount query moved before early return in Sidebar (rules of hooks)
- Fix favicon distortion — use fixed 32×32 canvas to prevent SVG natural dimension stretch
- Fix message order — newest messages now correctly at bottom, oldest at top
- Fix full page scroll on messages — constrain chat panel height
- Fix unread badge clearing + send button active state
- Fix sender's channel showing unread after sending own message
- Fix emoji picker z-index stacking on column-reverse layout
- Fix bubble squeeze — 65% max-width with proper action bar positioning
- Fix agency security page infinite loading for PM role
- Scope settings audit log by role — team members see only their own changes

</Update>

<Update label="2026-03-07" description="v8.0.0 — Service Pricing Engine, Quota System & Catalog Redesign" tags={["Major Update", "Tasks", "Services"]}>

> Major release — complete service pricing architecture overhaul with 4 quota types (Standard, Time-Based, Credit-Based, Usage-Based), dual-ledger quota engine with 105 edge cases covered, inline task creation pattern, field tooltips and conditional form logic, slug availability checking, and a premium catalog service page redesign with glass cards, animations, and gallery lightbox.

### 🚀 New
- 4 Quota Types — STANDARD (task count), TIME_BASED (hours with overtime), CREDIT_BASED (credits per task), USAGE_BASED (metered billing) with full lifecycle support including rollover, expiry, and top-ups
- Dual-ledger quota engine — base balance + top-up balance with SELECT...FOR UPDATE row-locking, Stateful Ledger Memory (deductedFromBase/deductedFromTopUp stamps), and atomic spillover deduction
- Inline task creation — '+ New Task' now instantly creates a task and opens the full TaskDrawer with comments, reactions, attachments, and activity. TaskCreateDrawer deprecated
- Quota top-ups — manual top-ups for agency/org owners with QuotaTopUp model, Stripe webhook handler (fulfillQuotaTopUp), state-machine idempotency, and separate balance columns
- Time entry overtime split — splitTimeEntryMinutes() calculates regularMinutes/overtimeMinutes with billedHourlyRate/billedOvertimeRate snapshotted onto each TimeEntry for invoice accuracy
- USAGE_BASED auto-invoicing — renewals cron generates DRAFT invoices with usage line items at period end, sweeps unbilled TIME_BASED overtime entries, and stamps entries with invoiceId
- Cancellation final invoice sweep — auto-stops running timers, sweeps unbilled USAGE_BASED + TIME_BASED overtime, generates closing DRAFT invoice before setting CANCELLED status
- Config snapshot isolation — 12+ fields snapshotted from Service to OrgService at purchase time, so agency template changes never affect active client contracts
- Project quota status bar — visual progress bar in project OverviewTab showing base + top-up usage for all 4 quota types, with '+ New Task' disabled when quota exhausted
- Gallery lightbox — click-to-open full-screen lightbox on catalog service page with blur backdrop, prev/next navigation arrows, and close button
- Slug availability check — real-time debounced (500ms) slug uniqueness validation in the Service Builder with ✅/❌ indicators and clickable suggestions for conflicts
- Convert catalog gallery from grid to responsive slider
- Phase 1 catalog detail enhancements
- Add reusable demo services seed script
- Guest cart for public visitors
- Make pricing card '+N more included' clickable to expand all deliverables
- Add Enterprise plan lock overlay to SMTP settings page
- Add Email Logo upload to Brand Identity tab

### ✨ Improved
- Catalog service page premium redesign — taller hero with gradient overlay and frosted-glass category pill, content cards with staggered fade-in animation, gradient accent section titles, deliverable hover highlights, animated FAQ accordion, review cards with accent border
- Pricing sidebar upgrade — gradient stripe header, elevated shadow, structured detail rows for included hours/credits, shimmer CTA button on hover, active subscriber and in-cart badges
- Service Builder tooltips — explanatory FieldHint tooltips on all pricing and quota fields with contextual descriptions and profit calculation examples
- Conditional form fields — Included Hours shown only for TIME_BASED/USAGE_BASED, Included Credits only for CREDIT_BASED, Max Rollover Periods only for CAPPED rollover, Credits Per Task only for CREDIT_BASED
- Shared service-utils.ts — extracted 13 helper functions from 6 duplicate locations into a single shared module with backward compatibility for both pricingModel and billingType/quotaType
- Automation quota gate — automation engine's create_task action now routes through checkAndDeductQuota(), preventing unlimited task creation that bypassed tRPC quota gate
- Renewals cron upgraded — migrated from hardcoded RECURRING_MONTHLY to billingType: RECURRING, added rollover logic per RolloverPolicy, dual-sweep for USAGE_BASED + TIME_BASED overtime
- Harden admin panel — strip spoofable header + enforce 2FA at tRPC level
- Deduplicate email sender fields — SMTP page is single source

### 🐛 Fixed
- Fixed Lazarus re-activation exploit — isRefunded flag prevents refunded tasks from being re-activated without re-checking quota
- Fixed subtask promotion bypass — parentTaskId null transitions now run checkQuota() to prevent creating free subtasks then promoting to root-level
- Fixed billed time immutability — timeEntryUpdate and timeEntryDelete throw FORBIDDEN if invoiceId is set, preventing modification of invoiced entries
- Fixed active timer ghost on cancel/pause — auto-stops all running timers (endTime: null) when OrgService status transitions to PAUSED or CANCELLED
- Hero quote picks best review (highest rated + has comment + newest)
- CTA button - remove icon, solid color using branding var(--accent-primary)
- Related services grid stretches to fill width (auto-fit)
- PublicCategoryList now includes _count for published+public services
- Darken hero overlay for better text readability on cover images
- Center FAQ collapse minus icon in pill toggle
- Admin sidebar not loading on login + block /admin on non-admin subdomains
- Use hard navigation after admin login to force layout re-render
- Sidebar logo now reactively switches on theme toggle
- Use live DB query for SMTP plan gate instead of stale session JWT
- Add programmatic file type validation to ImageUpload component

</Update>

<Update label="2026-02-19" description="v7.6.0 — Intake Form Builder v2 — Multi-Page, Repeater & Preview" tags={["Major Update", "Projects", "Services"]}>

> Major intake form upgrade — multi-page forms with step wizard, repeater/group fields with dynamic rows, full-screen preview modal, public catalog redesign with share links and SEO, and field type expansion to 27 types.

### 🚀 New
- Multi-page intake forms — add pages via page tabs in the builder; clients see a step wizard with numbered indicators, Previous/Next navigation, and per-page validation
- Repeater / Group fields — new field type for repeatable data (e.g. team members, project phases); clients can dynamically add and remove rows, each with configurable sub-fields
- Form Preview modal — full-screen preview in the builder showing exactly how clients will see the form, with multi-page navigation and all 27 field types rendered
- Public service catalog redesign — refreshed catalog grid with share links, SEO metadata (title, description, Open Graph), and improved service detail pages
- Restructure intake forms - page-based builder, 18 field types, draft support

### ✨ Improved
- Expanded to 27 field types — all types now fully rendered on the client success page, in the form preview, and in the generated HTML document (buildIntakeDocHtml)
- All icons now use proper SVG components from the icon library — replaced 25+ emoji and inline SVG instances with consistent IconX, IconEye, IconStar, etc.
- Uplift intake form builder UI - premium visuals

### 🐛 Fixed
- Fixed API field type validation — Zod enum was limited to 18 types, silently rejecting forms with newer field types like address, currency, toggle, color_picker, and slider
- Fixed repeater data display in generated documents — submitted repeater rows now render as a clean nested table in the HTML document
- Sidebar cutoff, button consistency, branding vars + add conditional logic
- Sidebar lifts off bottom when scrolling - remove alignSelf flex-start
- Sidebar gap at bottom when scrolling - split into outer wrapper + inner sticky
- Move bottom padding from flex parent to canvas only - fixes sidebar gap

</Update>

<Update label="2026-02-14" description="v7.5.1 — Kanban Redesign, Task Drag-and-Drop & Custom Statuses" tags={["Major Update", "Billing", "Tasks"]}>

> Visual Kanban board overhaul with shadow cards and priority badges, drag-and-drop task reordering in list view, project-scoped custom task statuses, guest checkout for public catalog, and invoice discount safety.

### 🚀 New
- Kanban board redesign — shadow-elevated cards with colored status pills, priority badges, progress bars, project names, due date pills, grip handles, and card overflow menu
- Task list drag-and-drop — drag tasks between status groups in the grouped list view with full-row drag overlay, scroll position preservation, and optimistic updates
- Project-scoped custom task statuses — define custom status columns per project with drag-and-drop reordering on the Kanban board
- Guest checkout — public catalog now supports purchases without requiring login, streamlining the client onboarding flow
- Kanban card context menu — right-click or overflow menu on cards for quick actions

### ✨ Improved
- Tasks view mode persists via URL hash (#board, #list, #workload) — survives page reloads and browser back/forward
- Service gallery — extracted shared ServiceBuilderForm component with image gallery support on the service detail page

### 🐛 Fixed
- Fixed discount safety — fixed discounts now clamped to prevent negative invoice totals
- Fixed duplicate file entries and enforced storage quota limits on all upload paths
- Fixed pricing validation blocking progression and cover image display issues in service builder

</Update>

<Update label="2026-02-12" description="v7.5.0 — Typography Refactor & SF Pro Display Default Font" tags={["Major Update", "UI/UX"]}>

> Comprehensive typography standardization across the entire codebase — replaced 1,476 inline font declarations with CSS design tokens, introduced utility classes, and switched the default system font from Plus Jakarta Sans to SF Pro Display.

### 🚀 New
- SF Pro Display is now the default system font — loaded via @font-face (Regular 400, Medium 500, Bold 700) with system-ui fallback. Replaced Plus Jakarta Sans (Google Fonts).
- Admin direct password change + impersonation token-based auto-login
- KanbanBoard visual redesign — shadow cards, progress bars, project names, priority icons, date pills, column add-task button
- Persist Tasks view mode in URL hash (#board, #list, #workload) — survives page reload
- Add drag-and-drop to GroupedTaskList — drag tasks between status groups in list view
- Add platform admin security log page
- Add functional kanban card context menu & polish board icons
- Project-scoped task statuses with optimistic DnD
- Guest checkout flow for public catalog

### ✨ Improved
- Typography design tokens — 17 font-size tokens (--text-2xs through --text-7xl), 5 font-weight tokens (--fw-normal through --fw-extrabold), 3 letter-spacing tokens, and 26 utility classes in globals.css
- Full inline style tokenization — converted 985 inline fontSize declarations and 491 inline fontWeight declarations to CSS variable references across 82+ TSX files
- Letter-spacing standardization — unified all letter-spacing values from pixel units to em units across dashboard and admin CSS
- Extract shared CreateOrganizationModal component
- Extract shared ServiceBuilderForm + add gallery to detail page

### 🐛 Fixed
- Fixed non-standard font-weight: 650 to 700 in .svc-card-title and font-size: 12.5px to 13px in .svc-card-desc
- Fixed bare-number letterSpacing values (e.g. 0.5 → '0.04em') that browsers could misinterpret as pixel values
- KanbanBoard card refinements — task title on top, always-show progress/counts/menu
- Make progress bar track visible at 0% — use border-primary instead of bg-tertiary
- Drag overlay now renders full card instead of partial 3-row preview
- List view drag overlay shows full row — title, priority, assignee, due date, status
- Preserve scroll position after drag-and-drop in list view — await refetch + double-rAF
- Capture scroll position before drag mutation — use ref for reliable scroll preservation
- Re-enable autoScroll for list DnD + capture/restore scroll in handleDragEnd to prevent jump
- Use table-layout:fixed on grouped task list — aligns columns across all status groups
- Clamp fixed discounts to prevent negative invoice totals
- Duplicate file entries, storage quota enforcement, and doc updates
- Pricing validation blocks progression + cover image display

</Update>

<Update label="2026-02-02" description="v7.4.0 — Invoice Form Redesign — Live Preview, Edit Parity & Print Template" tags={["Major Update", "Billing", "UI/UX"]}>

> Redesigned invoice creation with a 55/45 form+preview split layout, live A4-proportioned preview panel, unified edit page, aligned line-item sub-rows, and pixel-perfect print template matching the preview.

### 🚀 New
- Live invoice preview — InvoicePreview component shows a real-time A4-proportioned mirror of the invoice form with accent-colored headers, dashed dividers, and branded footer

### ✨ Improved
- Invoice form layout — 55/45 split with consolidated 'Details' card on the left and sticky preview panel on the right
- Edit Invoice parity — edit page now mirrors the new invoice form exactly with same layout, preview, and compact styling
- Line item alignment — Tax % label and input split into separate grid columns aligning perfectly with Qty and Price fields above
- Print template redesign — PrintableInvoice rewritten with identical inline styles as InvoicePreview for pixel-perfect matching when printing

### 🐛 Fixed
- Fixed edit invoice crash — added missing totals, billToCompany, billToAddress, and paymentTerms props to InvoicePreview
- Fixed extra blank page in print — removed spacer div that pushed content past A4 boundary
- Sidebar display name duplication, dashboard greeting uses live profile, mobile header layout

</Update>

<Update label="2026-01-30" description="v7.3.0 — Dashboard Greeting Enhancements & Daily Motivational Quotes" tags={["Tasks", "Analytics", "UI/UX"]}>

> Time-aware greeting with contextual icons, daily motivational quotes that rotate through 345+ curated entries, and polished header layout with quote and greeting side-by-side.

### 🚀 New
- Daily motivational quotes — 345 curated business, productivity, and inspirational quotes displayed on the dashboard, rotating daily with a year-shifted pattern so the same date never shows the same quote across years

### ✨ Improved
- Time-aware greeting — dashboard now shows 'Good Morning' (before noon), 'Good Afternoon' (noon–5 PM), or 'Good Evening' (after 5 PM) with matching sun/moon icon
- Dashboard header layout — motivational quote displayed on the left side of the info bar alongside the greeting on the right, with prominent italic styling
- Page component — description prop now accepts ReactNode for custom styling; non-detail pages render description and actions side-by-side in a horizontal bar

### 🐛 Fixed
- Removed tinted background color from project page summary card icons for visual consistency
- Build error — getDashboardStats → getOverview + docs updates

</Update>

<Update label="2026-01-28" description="v7.2.0 — Bug Reports Button, Tasks Filter Bar & UI Polish" tags={["Security", "Tasks", "Analytics"]}>

> Restored missing Report a Bug button on the bug reports page, moved the List/Board/Workload view toggle into the tasks filter bar alongside filters and New Task, and fixed several layout and overflow issues.

### 🚀 New
- Add PlatformAdmin dashboard (Phase 1 — read-only)
- Phase 2 — administrative actions
- Phase 3 — impersonation via signed redirect URL
- Phase 4 — Revenue & Analytics + Onboarding Insights
- Mandatory 2FA with 3-day grace period
- Phase 6 — Bug Report System
- Phase 6b — Bug Report Notifications (bell + email)
- Phase 6c — Screenshot capture in bug reports
- Global Bug Report FAB — floating bug button on all pages
- Bug report notifications clickable — navigate to /bug-reports/[id]
- 2FA setup countdown banner in admin panel
- Add image upload to BugReportFAB
- Add all platform admin notification triggers
- Auto-include full page URL in bug reports (strip query params for privacy)
- Auto-prefix https:// on website/URL fields
- Bulk actions on admin agencies page

### ✨ Improved
- Tasks page — moved List/Board/Workload view toggle into the filter bar on the same line as search, filters, and '+ New Task' button
- Tasks page — '+ New Task' button now uses compact sizing to match the other buttons in the filter bar
- Unify bug report modals — page & FAB now share the same BugReportModal

### 🐛 Fixed
- Bug Reports page — restored the '+ Report a Bug' button in the page header (was missing due to a rendering issue with the Page component)
- Bug Reports — status dropdown on the last row no longer goes off-screen; it now opens upward when near the bottom of the viewport
- Bug Reports — sort icons now display beside column headings instead of below them
- Isolate PlatformAdmin auth from per-agency passwords
- Verify Now button — wrong PlatformAdminLog fields
- Replace browser confirm() with inline confirmation for Verify Now button
- Admin.eidoncore.com — use NEXT_PUBLIC_APP_DOMAIN in Edge middleware
- Admin.eidoncore.com 'Workspace Not Found' — login page didn't exclude admin subdomain
- BugReportFAB modal stays centered after screenshot, add close X button
- Submit button always visible in BugReportFAB modal — disabled state uses opacity instead of transparent bg
- Replace emoji icons with SVG icons in contact modal
- Restructure admin layout — bell in header, user info in sidebar footer
- Add debug logging to bugReport notification catch + cleanup
- Make invoice rows clickable on org detail page → navigates to /invoices/:id

</Update>

<Update label="2026-01-16" description="v7.1.0 — Monetization Fixes, Consolidated Invoice Settings & UI Polish" tags={["Security", "Billing", "Notifications"]}>

> Aligned monetization plan data with spec, merged duplicate Invoice Settings into Branding, removed misleading email badge, and relocated team invite button to filter bar.

### 🚀 New
- Replace all alert() with showToast() toast notifications
- Email-confirmed agency registration + workspace-not-found
- Enforce branded email PRO+ gate & portal branding PRO+
- 7-day unverified agency cleanup + 2-min resend cooldown
- Add 'Change email' option on registration check-email screen
- Move 2FA fields to OrganizationMember for per-tenant isolation

### ✨ Improved
- Plan settings page — updated all plan cards and comparison table to match platform_monetization.md spec (corrected team members, storage, services, automations, intake forms)
- Consolidated Invoice Settings — merged the standalone Invoice Settings page into the Branding → Invoices tab, eliminating 4 duplicate fields and adding Print & Display Options section (show/hide logo, payment history, bank details, notes + paper size)
- Team page — moved 'Invite Member' button from page header into the filter bar (right-aligned) with UserPlus icon, matching the Projects page pattern
- Removed misleading 'Email Unverified' badge from profile page — email verification is handled at the organization level, not per-user
- Updated platform_monetization.md — documented intakeForms limits, serviceTemplates, fullBranding flags, and corrected exportData description
- Scope session cookie per-subdomain — remove shared .eidoncore.com domain
- Fix cross-tenant password leakage in authorize + settings

### 🐛 Fixed
- Fixed FREE plan automations limit — was 1, now correctly set to 0 per spec
- Added intakeForms checkLimit enforcement — intake form creation now respects FREE:1 / PRO:10 / ENTERPRISE:∞ limits
- Fixed sidebar lock icon — replaced emoji with proper IconLock SVG component
- File downloads — add Supabase to CSP, force download disposition, error handling
- Cross-tenant profile data isolation via per-membership overrides
- Sidebar live-updates after profile save + per-agency profile isolation
- Per-agency password consistency across all password flows
- Set per-agency nickname on team invite and client invite memberships
- Per-agency password for reauth + mfaDisable; update all docs
- Clarify addContact comment — membership created in resendContactInvite
- Wrap login page useSearchParams in Suspense boundary for build
- Validate subdomain slug matches session in dashboard layout — prevent cross-subdomain auto-login
- Set invoiceReminders=true for FREE plan, update docs
- Consistent action button placement in filter bar across tasks, projects, organizations
- Tenant isolation sweep — scope dashboard queries by organizationId
- Scope resolveOrgScope userId lookup + getSecurityEvents by organizationId
- Scope file operations in project.ts by organizationId
- Scope email-digest cron by organizationId per membership
- Scope exportAccountData and requestAccountDeletion to current org
- Close 5 remaining v2 audit tenant isolation gaps
- Scope team.ts getWorkload assignedTasks by organizationId
- Align plan data with spec, enforce intakeForms limit, use IconLock SVG

</Update>

<Update label="2026-01-03" description="v7.0.0 — Redesigned Headers, Cleaner Settings & Sidebar Polish" tags={["Major Update", "Billing", "Settings"]}>

> Major UI overhaul — simplified settings page, more compact sidebar, redesigned page headers that align with the sidebar, and consistent styling across all pages.

### 🚀 New
- Password toggle, folder icon, trial banner fix, file upload fix
- Show trial days on plan page, always show trial banner, sidebar avatar
- Improve Files page UI, fix delete modal
- Add detailed plan comparison table to Plan & Billing page
- Flat file list with filter sidebar, remove confusing folder hierarchy
- Add bulk download button for selected files
- Add styled file type icons (PDF/DOC/XLS/generic) to icons.tsx and FileThumbnail

### ✨ Improved
- Simplified the Settings page — removed redundant settings cards since buttons for each setting already exist in the sidebar
- More compact sidebar — tightened spacing between menu items to feel cleaner and match the settings sidebar style
- Redesigned page headers — headers are now minimal with only the page title, shopping cart, and notification bell
- Headers now perfectly align with the sidebar logo section — the divider line runs straight across for a polished, consistent look
- Action buttons (like 'New Project' and 'Add Organization') moved from the header into the filter bar alongside search and filters
- Header shows a subtle border line at rest, which smoothly transitions to a shadow when you scroll — giving a cleaner feel
- Standardized button sizes across Organizations and Projects pages for visual consistency
- View toggle icons (grid/list) on Projects page now use proper icons from the icon library instead of inline SVGs, matching the style of other filter icons
- Remove redundant settings cards grid, keep audit trail as landing page content
- Compact main sidebar — tighter padding, smaller font, reduced section gaps
- Minimal page headers — smaller title, white bg, scroll shadow, info bar for detail pages

### 🐛 Fixed
- Fixed view toggle icons showing reversed colors — default and hover states were swapped
- Show actual upload error message for debugging
- Remove test script breaking build
- Sidebar flex-direction column for vertical filter stacking
- Download button now triggers real file download instead of opening in new tab

</Update>

<Update label="2025-12-26" description="v6.9.0 — Platform Monetization — Subscription Billing, Plan Gating & Security Hardening" tags={["Security", "Billing", "Services"]}>

> Full platform monetization system with FREE/PRO/ENTERPRISE tiers, Stripe subscription billing, plan-gating middleware, quantity limits, billing lifecycle management, global status banners, and comprehensive security hardening across auth, rate limiting, and encryption.

### 🚀 New
- 3-tier subscription plans (FREE/PRO/ENTERPRISE) — self-serve Stripe Checkout with monthly and annual pricing, 14-day PRO trial for new agencies
- Plan management page — Settings → Plan with tier comparison cards, usage bars, upgrade/downgrade flow, billing portal link, billing history, and data export
- requirePlan() middleware — 16 plan gates across 10 routers blocking feature access by tier (PRO+ for recurring invoices, automations, reports; ENTERPRISE for SMTP, domains, impersonation)
- checkLimit() enforcement — 9 quantity limits (team members, clients, projects, services, automations, recurring invoices, custom roles, intake forms, storage) with live COUNT queries
- 5 Stripe webhook handlers — checkout.session.completed, subscription.updated, subscription.deleted, invoice.paid, invoice.payment_failed with plan status sync and pausedBySystem management
- Plan status lifecycle — ACTIVE → PAST_DUE → FROZEN with global PlanStatusBanner (amber warning for payment issues, red critical for frozen accounts)
- Billing sync cron — daily Stripe subscription reconciliation and trial expiry enforcement with automatic downgrade to FREE
- 5 plan notification types — PLAN_UPGRADED, PLAN_DOWNGRADED, PLAN_PAYMENT_FAILED (P1 critical), PLAN_CANCELLATION_SCHEDULED, PLAN_TRIAL_ENDING with icons and email deep-links
- Sidebar plan badges — 🔒 lock icon on Reports, Automations, and Intake Forms for agencies below required tier
- Soft downgrade behavior — existing data never deleted, excess automations and recurring invoices auto-paused with pausedBySystem flag, auto-restored on re-upgrade
- Branding field stripping — updateBranding silently strips tier-restricted fields (portal/white-label for non-ENTERPRISE, email/invoice for FREE) instead of blocking
- Cancel with reason tracking — 6 structured reasons (too expensive, missing features, switching competitor, business closed, temporary pause, other) with reactivation before period end

### ✨ Improved
- Security hardening — rate limiting on registration/login/2FA, AES-256-GCM encryption for SMTP passwords and 2FA secrets, HMAC-signed impersonation cookies, timing-safe cron secret comparison
- Password strength enforcement — minimum 8 chars with uppercase, lowercase, number, and special character required on registration, change password, and contact password reset
- Contact invite security — cryptographically random passwords with password-reset-link flow replacing hardcoded temporary passwords
- Fix 9 audit findings (IDOR, XSS, open redirect, email escaping)

### 🐛 Fixed
- Fixed TRIALING missing from PlanStatus enum — registration would fail when setting planStatus to TRIALING
- Fixed webhook planStatus sync — handleSubscriptionUpdated now correctly maps Stripe subscription status (active/past_due/canceled/trialing) to internal PlanStatus
- Fixed PlanStatusBanner CTA — 'Upgrade' button now correctly links to /settings/plan instead of /billing
- Security hardening and domain management improvements
- Custom domain DNS verification, routing, auth cookies, and docs

</Update>

<Update label="2025-12-18" description="v6.8.0 — Task Assignment Emails, Team Invitations & Agency Name in Sidebar" tags={["Tasks", "Projects", "Team"]}>

> Rich task assignment email on drawer close, branded team invitation email with password-setup link and workspace URL, and agency name now displays in sidebar from registration.

### 🚀 New
- Task assignment email — rich branded email sent on TaskDrawer close with task title, description, priority badge, due date, project, and direct link to the task
- Team invitation email — branded email with inviter name, agency name, role, workspace URL (custom domain if available), and a 'Set Your Password' button for new users
- Agency name now appears in the sidebar — registration sets brandName from organizationName so agencies see their real name instead of 'Agency'
- Limit changelog notifications to 7-day rolling window
- Service slug-based URLs, edit multi-step form, fix Save & Continue icon

### ✨ Improved
- Notification docs reorganized — task assignment email documented as 'Rich Email Supplement' alongside the existing bell notification
- HTML sanitization added to task description on create, update, public share, and assignment email rendering

### 🐛 Fixed
- Handle FK errors in notification changelog dismissal gracefully
- Multi-tenant auth — subdomain-aware login, tRPC context validation, forgot-password routing
- SignOut uses redirect:false + manual redirect to stay on agency subdomain
- Defer task_created automation + notification for placeholder tasks, fix record payment modal overlay

</Update>

<Update label="2025-12-14" description="v6.7.0 — Multi-Tenant Workspaces — Subdomains, Onboarding & Welcome Emails" tags={["Tasks", "Projects", "Settings"]}>

> Full subdomain-based tenant resolution with automated provisioning, post-registration onboarding questionnaire, workspace finder, welcome emails with SMTP fallback, wildcard domain support, and logout fix for agency portals.

### 🚀 New
- Subdomain-based tenant resolution — each agency gets its own subdomain (agency.eidoncore.com) with middleware slug extraction via x-workspace-slug header
- Automated subdomain provisioning — registration auto-creates Cloudflare CNAME + Vercel domain for each new agency workspace
- Post-registration onboarding questionnaire — 5-step animated survey (team size, agency type, experience, tools, referral source) with progress bar and auto-advance
- Workspace finder page — register.eidoncore.com/find-workspace lets users look up their agency URL by email
- Welcome email on registration — branded email sent to agency owner with workspace URL and getting started tips
- Platform-level SMTP fallback — agencies without custom SMTP config fall back to platform-wide SMTP settings for transactional emails
- Wildcard domain support — Vercel Pro wildcard domain (*.eidoncore.com) for instant subdomain resolution without per-subdomain DNS setup
- Clickable AUTOMATION_FAILED notifications → edit modal
- Add 4 new dashboard alert types + dashboard alerts documentation
- Sync account page tabs with URL hash (#subscriptions, #payments, #billing)
- Add email notifications (instant + digest + per-category control)
- Implement provider-specific SMTP support (SendGrid, Postmark, Mailgun, Resend, Emailit)
- Wire sendInvoice to actually send email via SMTP
- Add resend invitation email button to organization contacts tab
- Add forgot-password flow with branded reset email, HMAC tokens, and login link

### ✨ Improved
- Onboarding icons migrated from emojis to inline SVG components in icons.tsx for consistent styling across all themes
- Replace automation modal with page-based create/edit
- Use IconEmail/IconNotifications from global icons file

### 🐛 Fixed
- Fixed register.eidoncore.com routing — middleware now correctly rewrites register subdomain requests to the /register path
- Fixed cross-subdomain session cookie — session now persists across agency subdomains with .eidoncore.com domain cookie
- Fixed Vercel CNAME target — auto-provisioning now uses project-specific CNAME target instead of generic cname.vercel-dns.com
- Fixed logout redirect — signing out now returns to the current agency's login page instead of always redirecting to app.eidoncore.com
- Fixed invite modal role dropdown — now shows placeholder text while roles are loading instead of empty state
- Wrap otplib.verifySync in try/catch for recovery code login
- Create_comment automation action validates required fields
- Deduplicate saved cards on billing tab & show saved cards at checkout
- Move Invoices to Finance section, remove Cart from sidebar (header has CartButton)
- Remove custom save-card checkbox — Stripe CustomerSession handles it natively
- Complete remaining email notification items
- Add 14 missing notification categories to settings UI + update docs
- Add paymentFailed to Org Owner notification visibility
- Email toggle icon no longer overlaps main toggle
- Move email/bell icons to column headers above toggles
- Use title child element instead of title prop on SVGs
- Enlarge column header icons (20px) and align to toggle columns
- Move invoice email sending to correct procedure (invoice.send)
- Add resend invite button inside ContactProfileModal
- Send invite for no-account contacts, remove redundant button for existing accounts, update docs
- Show temp password only for new accounts, existing users see forgot-password link
- Wrap reset-password page in Suspense for Next.js 16 build
- Use CSS variable overrides for branding color on auth pages to prevent flash

</Update>

<Update label="2025-11-29" description="v6.6.0 — Automation Engine — Full Wiring & UI Upgrade" tags={["Billing", "Notifications", "Tasks"]}>

> Fixed 4 critical automation engine bugs, wired executeAutomations() into all 6 routers (11 triggers), added edit modal and enhanced execution logs with expandable detail rows and filtering, and added config forms for all 7 action types.

### 🚀 New
- AUTOMATION_FAILED notifications — P1 critical notification fired to agency owners when the automation engine encounters an error, bypassing digest and quiet hours
- Automation engine wiring — executeAutomations() now called from task, invoice, project, client, comment, and team routers as fire-and-forget (11 triggers total)
- Edit automation modal — 'Edit' button on each automation card opens pre-populated modal with name, description, trigger, and action config; saves via update mutation
- Enhanced execution logs — expandable rows showing error messages, action results, and trigger payloads; filter by status (All/Success/Failed) and by automation
- Harden agency catalog model — strip internal data, add CTA, fix visibility
- Shared PageLayout template — enhance Page.tsx, migrate orgs & projects list
- Migrate org detail page to shared Page component with breadcrumb, tabs, headerMeta
- Match catalog filters to services page — category pills + filter bar
- Add missing catalog features — links section, pricing model badge, included hours/credits
- Add seed-catalog-content script — 10 demo services with full catalog data
- Clickable active service cards + RichTextEditor for review form
- Redesign cart success page + add service/cart notifications
- Add My Account page for org owner/member roles
- Add Stripe saved payment methods to My Account
- Subscription cancellation with reason + agency notification
- Complete branding system — portal tab, audit fixes, docs
- Email SMTP transport + branding polish
- Allow re-purchasing active services + use logo as favicon fallback
- Optional save-card checkbox + subscription auto-renewal cron
- Add Intake Forms feature — schema, backend, frontend, docs

### ✨ Improved
- Action config forms for all 7 types — added UI fields for send_email (to/subject/body), update_task_status (status dropdown), update_project_status (status dropdown), and log_activity (message)
- Execution log limit increased from 20 to 50 for better debugging visibility
- Uplift service catalog card design — better spacing, hover effects, mobile proportions
- Catalog detail page — proper padding, hero margins, pricing card polish, mobile fixes
- Remove Reports Billing tab, enhance My Account with full spending

### 🐛 Fixed
- Fixed automation log status enum mismatch — changed from 'FAILURE' to 'FAILED' to match AutomationStatus enum
- Fixed send_notification action — now uses createNotification() helper with organizationId, cooldown, priority tiers, and Slack integration
- Fixed send_email action — now uses sendBrandedEmail() with organization SMTP settings and graceful fallback when SMTP is not configured
- Client catalog shows all published services, not just assigned ones
- Block client roles from internal /services management page
- Use SERVICES_CREATE/EDIT permission check instead of isRestrictedUser
- Catalog detail page works for services without slugs
- Project detail mobile header broken after Page migration
- Show notification bell on mobile detail headers (inline, no flex-grow)
- Scroll listener uses window fallback for mobile header collapse
- Eliminate header collapse flickering — hysteresis + grid-row transition
- Use display:none for header extras collapse — eliminates white space
- Review form layout — proper flex-column structure with labeled fields
- Seed script targets correct org via owner email instead of findFirst()
- Hide project creation UI from org roles
- Migrate Stripe Connect from OAuth to API-based Express onboarding
- Remove invalid Stripe API version + update docs
- Remove audit log from callback route (foreign key violation on userId: system)
- Pass stripeAccountId to Elements provider for Connect direct charges
- Keep cart visible during checkout by including CHECKOUT status in queries
- Make Stripe payment element theme-aware for light/dark mode
- Include CHECKOUT status in all cart mutations (addItem, removeItem, clear)
- TS build error (undefined in Tab bg) + cart orderBy for consistency
- Remove invalid COMPLETED enum value from OrgService queries
- Wrap OrgService spending query in try-catch, use select instead of include
- DatePicker positioning flash on first click after page load
- Remove setup_future_usage to hide Stripe save-card consent text
- Terms.card expects string not object for PaymentElement
- Eliminate branding FOUC with localStorage cache + blocking inline script
- Hide sidebar logo/name during hydration to prevent FOUC
- Add sidebar skeleton to prevent nav items loading in stages
- Prevent white flash when dark mode is active on page refresh
- 2FA login flow, addContact password overwrite, auth docs
- Prevent favicon reverting to default on client-side navigation

</Update>

<Update label="2025-11-07" description="v6.5.0 — Intake Forms — Client Onboarding Data Collection" tags={["Tasks", "Projects", "Services"]}>

> Custom intake forms that agency owners can create and assign to services. Clients fill them post-purchase on the success page, generating a pinned project document for the team.

### 🚀 New
- Intake Form builder — standalone /intake-forms page with drag-reorderable fields, 8 field types (text, textarea, email, phone, URL, number, dropdown, checkbox), required/optional toggle, and placeholder text
- Service assignment — assign one form to multiple services via checkbox selection; form auto-appears on the success page after purchase
- Success page integration — IntakeFormSection renders dynamically after the 'What happens next' stepper for services with assigned forms; validates required fields before submission
- Auto-generated ProjectDoc — form submission creates a pinned document in the project with formatted HTML table of all responses
- Submission tracking — IntakeFormSubmission model records who submitted, when, and links to the generated ProjectDoc

### ✨ Improved
- Sidebar gating — Intake Forms menu item visible only to Agency Owner, Admin, and Project Manager via SERVICES_EDIT or SERVICES_VIEW_ALL permissions
- Owner notification — agency owner receives INTAKE_FORM_SUBMITTED notification when a client completes an intake form

</Update>

<Update label="2025-11-05" description="v6.4.0 — Dual Service System — Client Catalog & Review Moderation" tags={["Tasks", "Services", "CRM"]}>

> Complete internal/external service separation with client-facing catalog, review moderation, visibility controls, slug-based routing, and per-user access grants

### 🚀 New
- Client service catalog — /catalog/offerings grid page showing published services with category filters, 'My Active Services' dashboard, and subscription badges
- Client service detail — /catalog/offerings/[slug] landing page with hero, description, deliverables, FAQ accordion, gallery, reviews, and pricing sidebar
- Service reviews — clients can submit star ratings and comments; agency moderates via Reviews tab with approve/reject queue and pending count badge
- Client visibility controls — 5 toggles in Edit Service modal (Pricing, FAQ, Deliverables, Gallery, Reviews) controlling what clients see on catalog pages
- Service slug editing — URL-friendly slugs with live preview, regex validation, and uniqueness enforcement per agency
- Per-user service access — ServiceAccess model with canView/canEdit/canAssign grants for agency staff without view_all permission
- Reviews tab on internal service detail — average rating summary, pending moderation queue with approve/reject, approved reviews list
- Threaded comment replies & subtask descriptions in TaskDrawer
- Mobile TaskDrawer resizable sidebar panel
- Clicking task notification opens TaskDrawer directly
- Comment interaction notifications + one-reaction-per-user + mobile sidebar 20%
- @mention support in task descriptions, comments, and replies
- Project file upload + fix RTE isEmpty for attachments
- ClickUp-style grouped collapsible task list
- File preview modal in project Files tab
- Image lightbox with zoom for all uploaded images
- Settings tab CSS uplift + save fix + backfill slugs
- V6.1 notification expansion — 10 new types, cron route, mutation triggers
- Notification Intelligence v7 — priority tiers, cooldown engine, escalation logic
- File pinning, file type icons, tab hash persistence, task list layout fixes
- Project URL slugs, docs/files hash, file styling, expanded settings
- Slug edit field in settings, replace date inputs with DatePicker

### ✨ Improved
- Role-based API scoping — clients see only published/assigned services; agency staff without services:view_all see only explicitly granted services
- Security hardening — all mutations verify organizationId, client roles blocked from create/edit/delete, slug-based endpoints strip all internal fields
- Sidebar routing — client roles automatically routed to /catalog/offerings instead of internal /services management page
- Rename /clients route to /organizations
- Refine TaskDrawer Details tab visual hierarchy
- Add gap between comment editor and first comment
- Rename Client → Organization across entire codebase
- Split TaskDrawer.tsx (93KB) into 6 focused components

### 🐛 Fixed
- Changelog notifications show 'just now' for today's entries
- Settings sidebar sticky behavior restored
- Service detail notification bell positioned top-right on desktop
- RichTextEditor list items now display bullets and numbers
- Notification bell now inline with action buttons on project/org pages
- Remove Enter-to-send, redesign comment/reply thread UI
- Change reaction button from laughing emoji to thumbs-up icon
- Kanban drag snap-back + changelog v5.8.0
- RTE link validation, attachment button, public HTML, print dark mode, heading dropdown
- Quote button now toggles off when clicked again
- Stricter link validation (TLD required) + link editing support
- Time entry form with hours + minutes inputs
- Move sort headers inside each status group table
- Allow org owners and members to upload project files
- TaskDrawer crash, code toggle, and RTE toolbar position
- Move hooks above early returns to fix React error #310
- Description blank on tab switch, PDF in attachments tab, PDF preview
- Kanban DnD middle columns, RTE code toggle, link Enter, services pricing
- Align columns consistently across task status groups
- Replace all remaining user-facing 'client' text with 'organization'
- Resolve all remaining client→org rename inconsistencies
- Resolve runtime bugs - CSS class mismatches and p.org guard
- Add 'as const' to entityType literals in notification arrays
- Project task list health column, dynamic title width, view URL persistence
- Settings tab crash from wrong router response shape, update docs
- Slug save overwritten by name - only regenerate from name if name changed
- Org slug auto-regeneration only when companyName actually changes
- Task list column cropping — switch from tableLayout fixed to auto
- Redirect to new slug URL after project rename
- Use cuid (not slug) for all task operations on project page
- Pin icon visual state + truncate long file names
- File name ellipsis now visible with proper flex layout

</Update>

<Update label="2025-10-13" description="v6.3.0 — Slug URLs, Hash Tab Persistence & File UX" tags={["Tasks", "Projects", "CRM"]}>

> Human-readable slug URLs for projects and organizations, hash-based tab and view persistence, file list UX polish, task list column fix, and settings improvements

### 🚀 New
- Project slug URLs — projects accessible via /projects/my-project-slug instead of cuid; slug auto-generated from name, editable in settings
- Organization slug URLs — organizations accessible via /organizations/company-slug; getById accepts both cuid and slug with automatic fallback
- Hash-based tab persistence for projects — URL hash (#tasks-board, #docs-files, #settings, etc.) persists active tab and view across reloads and browser navigation
- Hash-based tab persistence for organizations — URL hash (#contacts, #invoices, #settings, etc.) persists active tab across reloads
- URL slug field in project settings — editable slug input with /projects/ prefix, real-time sanitization (lowercase, alphanumeric, hyphens)
- Pinned files — toggle pin on project files with visual pin icon state (colored when pinned, dimmed when unpinned)

### ✨ Improved
- Slug-change redirect — renaming a project or organization automatically redirects to the new slug URL, preserving the current tab hash
- File name truncation — long file names in project file list truncated with visible ellipsis (...) instead of wrapping to multiple lines
- DatePicker integration — project settings Start Date and Due Date now use the global DatePicker component instead of raw date inputs

### 🐛 Fixed
- Fixed task list column cropping — switched to tableLayout auto with fixed pixel widths on non-title columns; title column takes remaining space
- Fixed slug rename breaking project data — task queries and mutations now use the resolved cuid instead of the URL slug, preventing 'Project not found' errors
- Fixed organization slug auto-sync — custom slugs no longer overwritten when saving settings without changing the company name

</Update>

<Update label="2025-10-09" description="v6.2.0 — Notification Intelligence v7" tags={["Billing", "Notifications", "CRM"]}>

> Priority tier system (P1-P4), notification cooldown engine, invoice escalation logic, PAYMENT_REMINDER downgrade, client-facing status filtering, and priority accent UI in the notification panel

### 🚀 New
- Priority tier system — 4-tier classification (P1 Critical, P2 Risk, P3 Action Required, P4 Informational) stored at creation time on every notification, controlling delivery behavior and visual weight
- Notification cooldown engine — prevents duplicate notifications (same type + entity + user) within 24 hours; P1 critical events bypass cooldown for escalation support
- Invoice escalation logic — cron checks for Day 7+ and Day 30+ overdue invoices, upgrading severity to P1 with stronger copy and Slack alerts to agency owners
- Priority accent UI — notification panel items now display colored left borders: red (P1 critical), orange (P2 risk), blue (P3 action required)

### ✨ Improved
- PAYMENT_REMINDER downgraded from critical to P2 — reminders now respect quiet hours for org users instead of bypassing them
- PROJECT_STATUS_CHANGED client filtering — org users only notified on meaningful status shifts (Delayed, Completed, On Hold, Blocked, Cancelled), not internal workflow transitions
- PriorityTier enum (P1-P4) and priorityTier field added to Notification model in schema

</Update>

<Update label="2025-10-07" description="v6.1.0 — Notification System — Full Coverage" tags={["Notifications", "Tasks", "Projects"]}>

> 10 new notification types with mutation-based triggers, cron-driven time-based alerts, and 2 new preference categories (timeTracking, projectDocs)

### 🚀 New
- Task intelligence — TIME_LOGGED notifies assignees when someone else logs time; SUBTASK_COMPLETED alerts parent task owners; CHECKLIST_COMPLETED fires when all items are done; MENTION detects @[Name](userId) in comments
- Project awareness — SERVICE_ASSIGNED notifies project lead when a service is linked; DOC_CREATED and DOC_UPDATED types registered for future project document mutations
- Organization — NEW_ORG_CREATED notifies agency owners when a new client organization is created
- Cron-based alerts — /api/cron/notifications runs daily checks for TASK_DUE_TOMORROW, FOLLOW_UP_DUE/OVERDUE, CONTRACT_EXPIRING, PAYMENT_REMINDER, and PROJECT_DEADLINE_APPROACHING with built-in deduplication

### ✨ Improved
- PAYMENT_REMINDER added to critical events list — bypasses digest batching for urgent invoice reminders
- Two new preference categories (timeTracking, projectDocs) added to all role configs and visibility arrays

</Update>

<Update label="2025-10-05" description="v6.0.0 — Comprehensive Notification System Expansion" tags={["Billing", "Notifications", "Projects"]}>

> 18 new notification types covering project lifecycle, CRM & client management, invoice awareness, team operations, and operational intelligence — with role-based visibility and per-type icons

### 🚀 New
- Project lifecycle notifications — PROJECT_COMPLETED, PROJECT_STATUS_CHANGED, MILESTONE_COMPLETED trigger for all project members when statuses change
- Project membership notifications — PROJECT_MEMBER_ADDED and PROJECT_MEMBER_REMOVED notify affected users with project name and role context
- Invoice awareness — INVOICE_VIEWED notifies creator + agency owners when a client views an invoice; INVOICE_VOIDED alerts client contacts
- Team operations — ROLE_CHANGED notifies users when their role is updated (with from/to names); MEMBER_REMOVED alerts the member and agency owners
- Budget threshold alerts — BUDGET_THRESHOLD warns agency owners when project budget reaches 80%+ utilization
- File upload notifications — FILE_UPLOADED notifies project members when new files are added
- CRM notifications — FOLLOW_UP_DUE, FOLLOW_UP_OVERDUE, CONTRACT_EXPIRING, CLIENT_HEALTH_CHANGED types registered for future CRM automation
- Operational intelligence — TASK_DUE_TOMORROW and AUTOMATION_FAILED types registered for future cron-based triggers

### ✨ Improved
- 4 new critical event types — CONTRACT_EXPIRING, CLIENT_HEALTH_CHANGED, BUDGET_THRESHOLD, AUTOMATION_FAILED bypass digest batching
- 10 new notification categories with per-role visibility and default preferences configured for all 7 roles
- 16 new SVG icons in NotificationPanel for visual distinction of each notification type

</Update>

<Update label="2025-10-01" description="v5.9.0 — Grouped Task List, File Preview & Image Lightbox" tags={["Tasks", "Projects", "Files"]}>

> ClickUp-style collapsible task list grouped by status, file preview modal for project files, image lightbox with zoom/pan across all uploaded images, and rich text editor improvements

### 🚀 New
- Grouped Task List — tasks organized into collapsible sections by status (To Do, In Progress, In Review, Done) with colored borders, chevron toggle, and task count badges
- Sortable column headers — Task, Priority, Health, Assignee, Due Date, Project columns with A→Z / Z→A sort toggle, sorting within each status group
- File Preview Modal — click any file name in project Files tab to preview images inline, PDFs in iframe, video/audio with native controls
- Image Lightbox with Zoom — click any uploaded image in comments, descriptions, or project files to open full-screen modal with zoom in/out (25%–500%), mouse wheel zoom, drag-to-pan
- RTE Link Editing — click link button while cursor is inside an existing link to edit it in-place; link button highlights when active
- RTE Attachment Support — file picker for images (embed inline) and other files (download links); Send button enables with attachment-only content

### ✨ Improved
- URL validation now requires a valid TLD (e.g. example.com) — random strings are rejected with user-friendly alert
- Time Entry form upgraded to dual Hours + Minutes inputs; duration column shows 'Xh Ym' format
- Reusable GroupedTaskList component shared across All Tasks page and Project Tasks page

### 🐛 Fixed
- RTE isEmpty — editor no longer considered empty when only images, file attachments, or @mentions are present
- Quote button now toggles off properly when clicked again

</Update>

<Update label="2025-09-27" description="v5.8.0 — Smart Notifications, Kanban Polish & Mobile UX" tags={["Security", "Mobile", "Notifications"]}>

> Comment interaction notifications, Kanban drag-and-drop fix, mobile TaskDrawer resizable sidebar, reaction system improvements, and notification deep-linking

### 🚀 New
- Notifications for comment replies — parent comment author is notified when someone replies
- Notifications for comment reactions — comment author is notified when someone reacts with an emoji
- Mobile TaskDrawer resizable sidebar — drag handle between description and metadata panel; default 20% height
- Clicking a task notification now opens the TaskDrawer directly instead of just navigating to tasks list

### ✨ Improved
- Reaction system enforces one reaction per user per comment — new emoji overwrites the previous one
- Reaction button changed from smiley emoji to a cleaner thumbs-up outline icon
- Service detail header actions (Assign, Edit, Archive) and notification bell aligned to the right on desktop

### 🐛 Fixed
- Fixed Kanban board drag-and-drop snap-back — tasks no longer visually return to original position after being dropped

</Update>

<Update label="2025-09-24" description="v5.7.0 — Mobile UI Polish & Team Page Upgrade" tags={["Mobile", "Major Update", "Billing"]}>

> Comprehensive mobile responsiveness fixes across Service Detail, Invoice Analytics, Team cards, and Reports pages, plus team page filter modernization

### 🚀 New
- Stack project dropdown items vertically
- Safe rich paste in RichTextEditor
- Use RichTextEditor in project docs
- Revamp RichTextEditor to premium Asana-level editor
- Sortable columns in task list view
- Auto-populate bill-to on org change in edit form + remove Company Name
- Replace all native date inputs with DatePicker component
- Clicking pinned docs in project overview navigates to Docs tab

### ✨ Improved
- Service Detail mobile layout — header now stacks vertically: breadcrumb, title, badges, action buttons; notification bell positioned top-right
- Service description moved from header to dedicated card in Overview tab for cleaner mobile layout
- Invoice analytics cards now stack into single column on mobile instead of overflowing
- Team member cards — removed duplicate Owner badge, name on its own line, badges grouped on same row, metrics stay inline
- Team page filters upgraded from inline selects to shared FilterIconBtn component with icon dropdowns for Role, Department, and Status
- Move RichTextEditor to components/shared/

### 🐛 Fixed
- Reports page notification bell no longer pushed off-screen by date range buttons on mobile
- Team card actions moved to dedicated bottom row to prevent cramped horizontal layout
- Changelog summary text clipping
- Render comments as HTML instead of markdown
- Add rich-text styles for comment/description HTML rendering
- Notification system for all user roles
- Notify client contacts on invoice edit-after-send + hide Record Payment for org roles
- Align invoice edit form with create form
- Restore Pay button for org users + rename to Pay
- Line items CSS layout and handle-only drag
- DatePicker dropdown overflow in narrow containers
- DatePicker now uses position:fixed to escape overflow clipping
- Mobile responsive fixes for all pages
- Project detail stat cards and overview grid stacking on mobile
- Task drawer description and fields un-editable on mobile
- Services page search input too large and filters not compact on mobile
- Client detail header - add left padding to clear hamburger menu
- Add spacing between CHURNED badge and tags row
- Restructure contact cards into 3 clear rows

</Update>

<Update label="2025-09-12" description="v5.6.0 — Task Visibility Scoping & Assignee Improvements" tags={["Tasks", "Projects", "Team"]}>

> Role-based task visibility, project-scoped assignees, mandatory project selection, and bug fixes

### 🚀 New
- Role-based task visibility — Agency Owner sees all tasks, Agency Staff sees assigned/created tasks, Org Owner/Member sees tasks in their organization's projects
- Project-scoped assignee dropdown — shows only project team members + Agency Owner when editing tasks within a project
- Mandatory project selection — new tasks now require a project via a searchable dropdown in the task drawer sidebar
- Auto-cleanup of untouched tasks — closing a task with default title and no description automatically deletes it
- Role-specific dashboards, settings for all, org reports
- View As / Impersonation for agency owners
- Contact profile modal on clients page
- Password reset for contacts in profile modal
- Add per-project invoice tracking with projectId on Invoice
- Add full header actions to CreateTaskDrawer matching TaskDrawer
- Convert RichTextEditor to true WYSIWYG

### ✨ Improved
- WYSIWYG comment/description editor — real-time formatting with bold, italic, links, lists, code blocks, and blockquotes
- Org Owner & Org Member can now create, edit, assign, and change status on tasks
- Delete CreateTaskDrawer, use instant-create + TaskDrawer

### 🐛 Fixed
- Fixed double placeholder text in the comment editor
- Fixed negative 'Avg Completion' hours caused by tasks with null completedAt dates
- Fixed tasks page not showing newly created tasks due to default 'My Tasks' filter and client scoping
- Auto-migrate old role names in database on load
- Dashboard crash for org owner — category was a relation object
- View As now fully switches to target user's experience
- Auto-sync permissions on existing system roles
- Strictly separate Team (agency staff) from Organization (client contacts)
- Impersonation bugs — settings respects client role, View As for pending users
- Hide agency-only buttons from org owners on invoice page + fix edit grid
- Replace old Add Task modal with Asana-like CreateTaskDrawer on project page
- Invoice page — hide drafts, simplify stats & analytics for org users
- Remove misleading per-project invoice stats (same values for all projects)
- Scope getAnalytics to client for org users — stats were showing agency-wide totals
- Restore financial strip on project cards with client-level fallback
- Repair CreateTaskDrawer CSS — use correct td-* class names
- Notification panel empty state + hide service buttons for org users
- Scope task analytics to client projects for org owners
- Add error handling to +New Task button to surface failures
- Render markdown formatting in task comments
- Link modal z-index — use position:fixed with z-index:10000

</Update>

<Update label="2025-08-30" description="v5.5.0 — Multi-Layer Permission System & Public Task Sharing" tags={["Major Update", "Billing", "Tasks"]}>

> Complete permission architecture overhaul with per-item sidebar filtering, role-based access aligned to the multi-tenant hierarchy (Agency → Team → Organization → Client), public shared task pages, and rich text editor fix

### 🚀 New
- Per-nav-item sidebar filtering — each menu item is shown/hidden based on the user's actual permissions instead of binary all-or-nothing
- NAV_PERMISSION_MAP — centralized permission map for sidebar items: Billing (owner-only), Team (manage_team), Reports (reports_view), etc.
- Public shared task page at /shared/task/[token] — read-only view with no login required, premium card layout for external sharing
- Add Asana-style rich text toolbars to task description & comments
- Fix task print, Asana close icon, and public share toggle
- Multi-layer permission system v5.5.0

### ✨ Improved
- Role defaults aligned to spec — PM gets invoice view/edit + team management, Team Member gets invoice create only, Client gets services view + task status change
- Settings restricted — non-admin users only see Account + About sections; org management sections hidden

### 🐛 Fixed
- Rich text editor toolbar — fixed blur/focus conflict preventing formatting buttons from inserting markdown
- Role label display — sidebar now shows actual role name from session instead of hardcoded 'Member'

</Update>

<Update label="2025-08-27" description="v5.4.0 — Updated Task Details Panel" tags={["Major Update", "Tasks"]}>

> Complete redesign of task details from a basic 520px drawer to a premium 860px two-column detail panel inspired by Asana/Linear, with rich metadata, tabbed content, and modern micro-interactions

### 🚀 New
- Two-column detail panel — main content area (65%) with tabbed interface and metadata sidebar (35%) replacing the narrow drawer
- Three-tab interface — Details (description, checklist, dependencies, comments), Subtasks (progress bar, inline creation), Activity (time tracking, timeline)
- Custom status pill selector — colored dot indicators with dropdown, replacing native select elements
- Custom priority pill selector — directional icon-based selector with color coding
- Dependency visualization — blocking/blocked-by chips with task status indicators
- Inline subtask creation — dashed-border input with progress bar and completion counter
- Labels and tags display — colored tag pills from task labels with per-label color theming
- Time tracking stats in sidebar — logged and billable time displayed with formatted hours/minutes
- Add portal password field to Add Contact form
- Suppress browser print headers, add org tagline, inline org creation on invoices
- World-class task details panel redesign

### ✨ Improved
- Glassmorphic backdrop — blur(6px) overlay with smooth fade-in animation
- Gradient accent bar — primary → secondary → info gradient at panel top
- Spring-like slide animation — cubic-bezier(0.16, 1, 0.3, 1) easing for premium feel
- Searchable assignee dropdown — avatar-based team member selector with search filtering
- Rich comment section — avatar bubbles, relative timestamps, Enter-to-send
- Health badge — visual health status indicator in header (On Track, At Risk, Overdue, Blocked, Stalled)
- Responsive layout — two-column on desktop, stacked with grid sidebar on tablet, single column on mobile
- Keyboard shortcut — Esc to close the detail panel

### 🐛 Fixed
- Blank print page — use visibility trick instead of nuclear display:none
- Add display:block to print-invoice in @media print
- Rename Organization to Agency in settings, add contact permission gating, sync tagline column to DB

</Update>

<Update label="2025-08-19" description="v5.3.0 — Printable Invoices Revamp" tags={["Major Update", "Billing", "CRM"]}>

> Dedicated premium print template with agency branding, professional layout, and configurable print settings

### 🚀 New
- Premium print template — dedicated branded header (logo, agency info, invoice number, status badge, dates), two-column bill-to/org block, enhanced line items table, totals section, payment history, notes, legal footer
- Invoice Print Settings page — configure what appears on printed invoices (logo, payments, bank details, notes, paper size) from Settings > Organization > Invoice Settings
- Organization branding integration — printed invoices pull logo, legal name, address, tax ID, registration number, footer note, bank details, and payment instructions from org settings

### ✨ Improved
- Template-based print approach — hides all app chrome and shows only the dedicated print template, ensuring clean paper output
- Configurable paper size — A4 and US Letter supported

</Update>

<Update label="2025-08-17" description="v5.2.0 — New Printable Invoices" tags={["Major Update", "Billing", "Notifications"]}>

> Complete overhaul of invoice print styles — clean, paper-ready layout with all app chrome hidden and professional typography

### 🚀 New
- Professional print layout — A4 page setup with proper margins, clean black-and-white typography
- All app chrome hidden in print — sidebar, hamburger menu, notifications, buttons, Activity Timeline, back links
- Professional printable invoice styles (v5.2.0)

### ✨ Improved
- Single-column layout — 2-column grid collapses for clean paper output
- Professional table formatting — uppercase headers, clean borders, proper alignment
- Totals section — bold amounts, clear visual hierarchy for subtotal/total/paid/due
- Page break control — sections avoid splitting across pages

</Update>

<Update label="2025-08-15" description="v5.1.0 — Organizations Rename & Contact Stakeholders" tags={["Major Update", "Billing", "Team"]}>

> Renamed 'Clients' to 'Organizations' across the entire UI for clarity, and upgraded contacts into operational stakeholders with billing, approver, and status flags

### 🚀 New
- Renamed 'Clients' → 'Organizations' across sidebar, list page, detail page, invoices, and permissions
- Contact stakeholder flags — isBilling and isApprover booleans for operational role assignment
- Contact status — ACTIVE/INACTIVE enum for soft-disabling contacts without deletion
- Contact business title field — separate from role for clearer stakeholder identification
- Flexible socials storage — JSON field supporting any number of social/communication channels
- Replace all native date inputs with premium DatePicker component
- Rename Clients → Organizations + upgrade contacts to stakeholders (v5.1.0)

### ✨ Improved
- Email uniqueness constraint per organization prevents duplicate contacts
- Contacts tab upgraded with toggle actions for Billing, Active/Inactive, and badge indicators
- Organization detail page shows Primary, Billing, Approver, and Inactive badges on contacts

</Update>

<Update label="2025-08-12" description="v5.0.0 — Service Builder & Financial Intelligence" tags={["Billing", "Tasks", "Services"]}>

> Multi-step service creation wizard with draft/publish lifecycle, flexible billing intervals (monthly/quarterly/yearly), normalized ARR/MRR dashboard reporting, and in-app changelog

### 🚀 New
- Multi-step Service Builder — 4-step wizard at /services/new (Basics, Description, Pricing, Review & Publish) replacing the single modal
- Draft/Publish lifecycle — services start as drafts, publish requires name + pricing validation, drafts blocked from client assignment
- Flexible billing intervals — monthly, quarterly, and yearly recurring options with per-interval pricing
- Rich service content — cover images, gallery (up to 8), shareable links (up to 10), FAQ entries (up to 15)
- Normalized MRR — dashboard MRR now includes yearly÷12 and quarterly÷3 equivalents alongside monthly direct
- ARR KPI — annual recurring revenue card with breakdown (fromMonthly, fromYearly, fromQuarterly)
- Changelog settings tab — full version history with timeline layout, type-colored badges, and release stats

### ✨ Improved
- Service cards now show Draft/Published status badges on the services list
- Server-side publish validation — recurring services must specify billing interval, all services need pricing
- Extended Prisma schema with BillingType, BillingInterval, ServiceStatus enums and 8 new Service fields

</Update>

<Update label="2025-08-09" description="v4.0.0 — CRM Command Center" tags={["Billing", "Projects", "CRM"]}>

> Comprehensive client relationship management with financial intelligence, follow-ups, communication logs, document hub, contract tracking, health scoring, and lead pipeline

### 🚀 New
- Financial intelligence panel — 6 stats: revenue, active projects, unpaid (with invoice count), overdue count, avg payment delay, on-time payment %
- Contract & renewal tracking — start/end dates, renewal type, notice period, SLA tier, approaching-expiry warnings
- Lead pipeline card — expected value, deal probability, weighted value, close date, source (visible for LEAD/CONTACTED/PROPOSAL_SENT)
- Follow-up engine — create/complete/delete follow-ups with priority levels, due dates, inline forms on Overview tab
- Communication log tab — log calls, meetings, emails, decisions, issues, change requests with pin-as-decision support
- Document hub tab — upload contracts, NDAs, SOWs, brand assets with categorization and team attribution
- Health scoring engine — deterministic server-side computation from overdue invoices, payment delays, activity gaps, overdue tasks
- Enhanced client list — Revenue, Unpaid, Health badge, Last Activity columns + 8 sort options
- Unified timeline API — aggregated events from audit logs, follow-ups, and communication logs
- Recurring invoice system + financial metric hardening
- Role-based defaults, critical events, scoped prefs, history, Slack webhook
- Advanced organization branding system
- Team page revamp

### ✨ Improved
- Client contact upgrades — role type (Decision Maker/Finance/Technical/Ops), preferred channel, timezone fields
- All mutations update lastActivityAt for accurate recency tracking
- Server-side permission checks on all 23 procedures with strict org-scoping
- Replace all emoji icons with minimalistic SVG icons across 18 files

### 🐛 Fixed
- Populate changelog entries in notification panel
- Team member profile 500 error — invalid ProjectStatus enum + unsynced schema

</Update>

<Update label="2025-08-02" description="v3.10.0 — Team Management Hub" tags={["Tasks", "Projects", "Team"]}>

> Full operational team hub with member profiles, workload analytics, pending invites, and department management

### 🚀 New
- 7-stat analytics strip — total, active, invited, active tasks, avg tasks/member, overloaded, overdue (all server-computed)
- Member profile modal — identity, 6 work metrics (assigned/completed/overdue/completion rate/active projects/billable hours), activity timeline
- Pending invites panel — separate section with resend and cancel actions
- Department management — assign departments to members, filter by department
- Member status system — active/invited/suspended with visual badges
- Employment type tracking — full-time, contractor, intern
- Team description block — editable org-level text above analytics
- Completion rate rings — SVG donut per member card
- Activity pulse indicator — green/yellow/gray dot based on last activity

### ✨ Improved
- 11 backend procedures with server-computed metrics, audit logging, and overload detection

</Update>

<Update label="2025-07-30" description="v3.9.0 — Team Page Revamp" tags={["Major Update", "Tasks", "Team"]}>

> Complete team page rewrite with analytics, search, role management, member removal, and workload capacity bars

### 🚀 New
- Team Analytics Strip — total members, active tasks, overdue tasks, avg tasks per member
- Search & Role Filter — search by name or email, filter by role
- Inline Role Management — change member roles directly from the member card dropdown
- Member Removal — remove button with confirmation modal, owner protection
- Workload Capacity Bars — color-coded indicators (green light / yellow medium / red heavy) per member

### ✨ Improved
- Enhanced member cards with joined date, active/overdue counts, task pills with overdue warnings

</Update>

<Update label="2025-07-28" description="v3.8.0 — Advanced Organization Branding System" tags={["Billing", "CRM", "Automations"]}>

> Centralized branding engine with 5-tabbed settings, email/invoice/portal identity, white label controls, and live preview

### 🚀 New
- Brand Identity — secondary color, semantic colors (success/warning/danger), font family selector (system/Inter/Poppins/Roboto/Outfit), border radius preference (sharp/medium/rounded)
- Email Branding Engine — from name/email, reply-to, header/footer logos, HTML signature, footer text, social links
- Invoice & Document Branding — invoice logo, accent color, footer note, bank details, payment instructions, signature image, tax ID display, registration number, powered-by toggle
- Portal Branding — background, headline, subtext, welcome message, 404 message, footer, default landing page selector
- White Label Control Panel — hide platform name/logo/footer credits, custom page title format, support email/URL

### ✨ Improved
- 5-tabbed branding settings UI with live color preview and unsaved changes warning
- 40+ new Organization schema fields with full server-side validation (hex colors, email format, enum values)

</Update>

<Update label="2025-07-26" description="v3.7.0 — Notifications System Enhancement" tags={["Billing", "Notifications", "Tasks"]}>

> Role-aware defaults, critical event system, scoped preferences, notification history, Slack webhook integration, and digest improvements

### 🚀 New
- Role-Based Notification Defaults — new users inherit preferences based on role (Owner/Admin/Finance/PM/Member)
- Critical Event System — INVOICE_OVERDUE, PAYMENT_FAILED, PROJECT_DELAYED, TASK_OVERDUE_BATCH bypass digest and quiet hours
- Scoped Notification Preferences — per-category scope selector (All / Only mine / My projects)
- Notification History Page — paginated log with type/unread/critical filters, mark-read, and delete
- Slack Webhook Integration — org-level incoming webhook URL, per-category toggles, test button

### ✨ Improved
- 5 new NotificationType values: INVOICE_OVERDUE, PAYMENT_FAILED, PROJECT_DELAYED, TASK_OVERDUE_BATCH, RECURRING_GENERATED
- Notification model enhanced with isCritical flag and deliveryChannel tracking
- Digest formatter groups notifications by project/entity, sorts critical-first
- Expanded notification categories: invoice overdue, payment failed, project delayed, recurring generated, deadline approaching

</Update>

<Update label="2025-07-23" description="v3.6.0 — Invoicing System Upgrade" tags={["Security", "Billing", "Automations"]}>

> Financial metric hardening and native recurring invoice creation with template-based MRR computation

### 🚀 New
- Recurring Invoice Creation — toggle in invoice form to create recurring templates with frequency, dates, lead days, auto-send/charge
- Recurring Template Management — list, get, pause, resume, cancel recurring templates with audit logging
- Invoice Generation Engine — idempotent generation from templates with line item cloning, dedup, and next-date computation

### ✨ Improved
- Collection Rate fixed — now uses total_collected / total_issued (excluding draft/void/bad debt) instead of paid/(paid+outstanding)
- Avg Days Late metric — new collection discipline metric showing 'X days early' or 'X days late' with color coding
- MRR recomputed from active recurring templates with monthly-equivalent conversion (weekly×4.33, quarterly÷3, yearly÷12)
- Monthly Collection Rate — this-month variant alongside lifetime rate
- Recurring stats in analytics — active templates count, recurring clients, upcoming invoices
- Recurring badge on invoice detail page for invoices generated from templates
- Forecast now includes SCHEDULED status invoices alongside unpaid

</Update>

<Update label="2025-07-20" description="v3.5.0 — Settings Security Upgrade" tags={["Security", "CRM", "Settings"]}>

> Comprehensive security hardening with re-auth gating, org policies, audit log, account deletion, and data export

### 🚀 New
- Re-authentication modal — password + TOTP verification before sensitive actions (2FA disable, backup code regen, account deletion)
- Backup codes regeneration — generate new recovery codes with re-auth, one-time display, copy-all support
- Security activity log — user-level append-only event feed with 15+ event types and icons
- Organization Security Policies page — enforce 2FA with member compliance table, session idle/max timeouts, domain restrictions
- Organization Audit Log page — paginated, filterable by event type, with actor details and change metadata
- Account deletion with 7-day grace period — request/cancel flow, owner transfer check, scheduled deletion countdown
- Data export — download profile, memberships, preferences, and security log as JSON
- Settings security upgrade v3.5.0 — reauth, org policies, audit log, account deletion, data export

### ✨ Improved
- Email verification badge on profile page — shows Verified/Unverified status
- Sign Out All Sessions — requires re-authentication, revokes all devices including current
- Sessions now show created timestamp alongside last active

</Update>

<Update label="2025-07-16" description="v3.4.0 — Task Management System Upgrade" tags={["Tasks", "Automations"]}>

> Transformed the task board into an agency-grade operations engine with health intelligence, time tracking, workload view, and operational safeguards

### 🚀 New
- Task Health Intelligence — auto-computed ON_TRACK / AT_RISK / OVERDUE / BLOCKED / STALLED status with colored indicators
- Task Detail Command Center — tabbed panel with details, time tracking, checklist, and activity timeline
- Time Tracking — start/stop timer, manual time logging, logged vs billable hours
- Checklist System — nested items with auto-progress bar calculation
- Task Dependencies — circular detection, blocking safeguards, lock icons on blocked tasks
- Workload View — per-team-member capacity bars, active/overdue counts, hours tracking
- Analytics Strip — 7 real-time metrics (active, overdue, due today/this week, completion rate)
- Activity Timeline — auto-logged events for all task mutations
- Changelog Notifications — new versions broadcast to all team members via notification bell
- Task management system upgrade v3.4.0 — health intelligence, time tracking, workload, checklists, analytics, changelog notifications

### ✨ Improved
- Advanced task filters — health status, priority, project, date range, stale days, dependency presence
- Operational safeguards — block DONE if deps incomplete, soft-delete tasks with time logs, prevent overlapping timers

</Update>

<Update label="2025-07-12" description="v3.3.0 — Invoicing System Upgrade" tags={["Billing", "Tasks", "CRM"]}>

> Full finance control center with analytics, recurring invoices, credit notes, refunds, and activity timeline

### 🚀 New
- Finance Analytics Dashboard — MRR, collection rate, avg days to pay, aging buckets, revenue by client
- Recurring Invoice Engine — templates, auto-generation on schedule
- Credit Note System — issue and apply credit notes to invoices
- Refund Processing — partial/full refunds with audit trail
- Invoice Timeline — chronological view of all invoice events
- Invoice system upgrade v3.3.0 — analytics, recurring, credit notes, refunds, timeline

### ✨ Improved
- Bad Debt marking capability with financial impact tracking
- Invoice type badges and enhanced status management

### 🐛 Fixed
- Settings cards + mobile hamburger alignment + notification bell fix
- Mobile notification dropdown now visible — removed conflicting CSS

</Update>

<Update label="2025-07-09" description="v3.2.2 — Settings Cards + Mobile Hamburger Fix" tags={["Performance", "Mobile", "Billing"]}>

> Added missing Integrations & Billing cards to settings, fixed mobile hamburger to sit beside page title

### 🐛 Fixed
- Mobile hamburger now sits beside the page title instead of floating above it
- Added missing Integrations and Billing & Plans cards to settings dashboard
- Removed duplicate Settings title (layout provides it via page-header)
- Notification bell on mobile now has proper 40x40 touch target and z-index for reliable taps

</Update>

<Update label="2025-07-08" description="v3.2.1 — Inline Breadcrumbs + Settings Header" tags={["Notifications", "Projects", "Settings"]}>

> Breadcrumbs now sit inline with page titles, settings pages get a proper header with notification bell

### ✨ Improved
- Breadcrumb back links now display inline with page titles (← Projects / Project Name) instead of floating on a separate row
- Settings layout now has a proper page-header with title, description, and notification bell

</Update>

<Update label="2025-07-07" description="v3.2.0 — Project Workspace Header Upgrade" tags={["Notifications", "Projects", "Services"]}>

> Upgraded single project page header to match the polished service detail layout, added notification bell to detail pages

### ✨ Improved
- Project detail page header now matches the service detail layout — back link, title with inline status/health badges, metadata row (client, dates, PM)
- Project header uses page-header class for consistent sticky positioning and background

### 🐛 Fixed
- Notification bell now present on single project and single service detail pages
- Notification deep links — clicks go to specific entity pages
- Mobile UI polish — inline header, sidebar logo, responsive bell

</Update>

<Update label="2025-07-05" description="v3.1.1 — Mobile UI Polish" tags={["Performance", "Mobile", "Notifications"]}>

> Fixed mobile header layout and sidebar logo overlap for a clean responsive experience

### ✨ Improved
- Smaller buttons and bell icon on mobile for better touch targets
- Subtitle/description hidden on mobile to save space

### 🐛 Fixed
- Page header stays as single row on mobile — title truncates, actions stay right
- Sidebar logo no longer hidden by hamburger close button on mobile
- Notification dropdown properly fills mobile width with correct z-index

</Update>

<Update label="2025-07-04" description="v3.1.0 — Notification UX + Mobile Polish" tags={["Mobile", "Billing", "Notifications"]}>

> Fixed notification click navigation, full-width mobile dropdown, and responsive header layout across all pages

### 🚀 New
- Relocate notification bell to top-right + seed test notifications
- Reviewer micro-upgrades — client pill, PAID tag, invoice action

### ✨ Improved
- Mobile page headers reorganized: notification bell, actions, and hamburger menu no longer overlap
- Notification bell moved inline into every page header — consistent position beside action buttons
- Client names now display as clickable pill badges linking to client detail page
- Green PAID ✓ tag appears on project cards when all invoices are fully settled

### 🐛 Fixed
- Clicking a notification now navigates to the relevant page (tasks, projects, invoices, clients)
- Notification dropdown now appears correctly on mobile — full-width with proper z-index
- Projects page UI issues — header bg, search alignment, card styling

</Update>

<Update label="2025-07-01" description="v3.0.0 — Projects → Agency Command Center" tags={["Billing", "Tasks", "Projects"]}>

> Transformed the All Projects page into an intelligent agency control center with financial visibility, automated health scoring, and rich project intelligence

### 🚀 New
- Circular progress rings replacing linear bars — color-coded by completion rate with smooth animated transitions
- Financial metrics strip on each card: Invoiced, Paid, and Outstanding amounts with formatted currency
- Automated project health scoring (On Track / At Risk / Delayed) computed server-side from overdue tasks, deadline proximity, and completion rate
- Activity pulse indicators: green (active), yellow (stale 3+ days), red (inactive 7+ days) — computed automatically from task activity
- Urgency timeline with days remaining counter: color-coded from neutral → warning → high alert → critical/overdue
- Hover-reveal quick action buttons on each project card for instant navigation
- In-app notification system: bell icon in sidebar with unread badge, dropdown panel, mark-as-read, and clickable notifications
- Auto-notifications: task assigned, invoice paid/sent, new team member joined, and comment on task

### ✨ Improved
- Enhanced table view with Health, Budget, Activity columns and priority border accents
- Priority-based left border accent on all project cards for instant visual differentiation
- Team avatars with member count badges on each card for ownership visibility
- All enrichment data (financial, overdue, time, activity, health) computed server-side with batched queries — zero N+1 issues

</Update>

<Update label="2025-06-27" description="v1.1.0 — Service Page UX + Categorization Upgrade" tags={["Major Update", "Projects", "Services"]}>

> Redesigned the All Services page with structured categorization, visual card improvements, and enhanced filtering capabilities

### 🚀 New
- Service Categories: create named categories with custom colors and workspace-scoped slugs to organize your service catalog
- Category pills filter bar: horizontal scrollable row with color dots and count badges for instant filtering
- Redesigned service cards: gradient cover areas (driven by category color), status/pricing badges, category labels, and footer metadata
- Category creation modal with 10-color picker, accessible inline from the service creation form
- Status filter (Active/Inactive) and pricing model dropdown alongside search and sort controls
- Replace project page emoji icons with minimalistic SVG vectors
- Service page UX + categorization upgrade (v1.1.0)

### ✨ Improved
- Service cards now show client count and project count in a styled footer with icons
- Search input has integrated icon and focus ring; filters row is compact and responsive
- Empty state uses SVG icon instead of emoji; messaging adapts to active filters

### 🐛 Fixed
- Hide logo entirely when sidebar collapsed
- Redesign sidebar collapse/expand button
- Remove border from sidebar collapse button, match nav icon style

</Update>

<Update label="2025-06-22" description="v1.0.0 — Executive Dashboard" tags={["Major Update", "Billing", "Notifications"]}>

> Complete dashboard redesign — strategic executive control center with financial intelligence, project health, workload visibility, and smart alerts

### 🚀 New
- Executive KPI snapshot: Total Revenue, MRR, Outstanding, Overdue, Active Clients, Active Projects, At Risk, Tasks Due This Week — all with trend indicators
- Revenue & Cash Flow: 6-month revenue trend bar chart, outstanding vs overdue split, upcoming payments due in 14 days
- Project Health Matrix: server-side health scoring (Green/Yellow/Red) based on deadline proximity, task completion %, overdue tasks, and milestone status
- Workload & Team Utilization: tasks by status breakdown, team load by assignee, top 5 overdue tasks
- Intelligent Alerts: auto-detects overdue invoices, critical projects, stale tasks (3+ days overdue), and inactive clients (30+ days) — clickable and dismissible
- Time period filtering (This Month, Last 30 Days, This Quarter, This Year) with previous-period trend comparison
- Portfolio dashboard revamp for All Projects page
- Stripe Connect integration in Settings > Integrations
- Full Stripe payment flow — Checkout, webhook, public pay page
- Add comprehensive Reports module with 5 tabs
- Reports page header/padding + collapsible sidebar
- TOTP Multi-Factor Authentication
- Replace emoji icons with SVG vectors, fix collapsed sidebar logo
- Executive Dashboard v1.0.0 — complete redesign

### ✨ Improved
- MRR now correctly calculated from active RECURRING_MONTHLY services instead of dividing total revenue by 12
- All financial and risk calculations are server-side with batched queries for performance
- Every KPI card is clickable and routes to the relevant filtered page

### 🐛 Fixed
- Wire up Invite Member button with modal on team page
- Changelog Next button now advances to next entry instead of staying in place
- Remove max-width constraint on settings page content area
- Stripe Connect auth — use tRPC instead of API route
- Add Stripe env vars + speed up integrations page
- Reports page responsiveness - mobile layout, KPI grid, donut charts

</Update>

<Update label="2025-06-14" description="v0.4.1 — Icon Overhaul & UI Refinement" tags={["Major Update", "Settings", "UI/UX"]}>

> Replaced all emoji icons with minimalistic SVG vector icons and fixed collapsed sidebar

### ✨ Improved
- Replaced all emoji icons across sidebar navigation, settings sidebar, and settings overview with clean, minimalistic SVG vector icons (Lucide-inspired stroke style)
- Created shared icon library (icons.tsx) with 22 reusable SVG icon components
- Hamburger menu, close button, and collapse toggle now use SVG icons instead of text characters

### 🐛 Fixed
- Fixed logo peeking through when sidebar is collapsed (added overflow clipping)

</Update>

<Update label="2025-06-13" description="v0.4.0 — Security & UI Polish" tags={["Security", "Settings", "UI/UX"]}>

> Two-Factor Authentication, collapsible sidebar, and page consistency improvements

### 🚀 New
- TOTP Multi-Factor Authentication: enable 2FA via authenticator app (Google Authenticator, Authy, etc.) from Settings → Security
- QR code setup flow with manual secret key fallback and 8 one-time recovery codes
- Login now supports two-step verification: enter email/password, then 6-digit TOTP code
- Collapsible sidebar: toggle button to collapse to icon-only mode (64px), state saved across sessions

### ✨ Improved
- Reports page now uses the shared Page component for consistent header background, sticky header, and padding
- Smooth CSS transitions on sidebar width and main content area when collapsing/expanding

</Update>

<Update label="2025-06-11" description="v0.3.2 — Stripe Payment Flow" tags={["Billing", "CRM"]}>

> End-to-end payment collection via Stripe Checkout

### 🚀 New
- Stripe Checkout integration: send invoice pay links to clients, they pay via Stripe-hosted checkout
- Public pay page (/pay/[token]): branded invoice summary with line items, totals, and Pay with Stripe button
- Stripe webhook handler: auto-records payments and updates invoice status (PAID/PARTIALLY_PAID) on checkout completion
- Copy Pay Link button on invoice detail page — share a payment link with clients
- Pay with Stripe button on invoice detail page for quick staff-initiated payments

### ✨ Improved
- Payment model extended with Stripe session and payment intent IDs for audit trail

</Update>

<Update label="2025-06-10" description="v0.3.1 — Stripe Integration" tags={["Major Update", "Billing", "Tasks"]}>

> Connect your Stripe account to accept payments

### 🚀 New
- Stripe Connect integration: link your Stripe account to accept invoice, subscription, and one-time payments
- Stripe status dashboard showing account ID, onboarding status, and payouts state
- One-click connect and disconnect with audit logging

### ✨ Improved
- Integrations page redesigned with Stripe card and upcoming integrations preview
- Settings page now uses full width layout to match other pages

</Update>

<Update label="2025-06-09" description="v0.3.0 — Project Management System" tags={["Tasks", "Projects", "Team"]}>

> Full project workspace, portfolio dashboard, and team management

### 🚀 New
- 8-tab Project Workspace: Overview, Tasks, Timeline, Docs & Files, Team, Budget & Time, Activity, and Settings
- Portfolio dashboard with executive summary bar showing total, active, completed, overdue, on hold, and at-risk projects
- Project card grid view with real-time progress bars, urgency indicators, and quick action menus
- Bulk actions: multi-select projects to change status, archive, or delete in one click
- Project documents system with create, edit, pin, and delete support
- Milestone tracking with status, due dates, ownership, and task counts
- Budget and time tracking: budget configuration (fixed/hourly/retainer), time entry logging, and billable/non-billable breakdowns
- Project team management: add/remove members, assign roles (Lead, Member, Viewer)
- Comprehensive activity log with filtering for all project changes
- Project archiving (soft-delete) with restore capability

### ✨ Improved
- Server-side at-risk detection: projects with 20%+ overdue tasks or due within 3 days at under 50% progress
- Enhanced table view with column sorting, inline status editing, and multi-filter search
- Editable project header with inline status, health, dates, and PM controls
- Full audit logging on all project mutations with old/new value tracking

</Update>

<Update label="2025-06-04" description="v0.2.1 — What's New Popup" tags={["Mobile", "Major Update", "Billing"]}>

> Stay in the loop with every update

### 🚀 New
- In-app changelog popup that appears when you log in
- Missed updates stack so you never miss a release
- Phase 1 - Agency Management Platform foundation
- Phase 2 (Billing & Client Portal) + Phase 3 (Automations)
- Premium UI overhaul - light/dark mode, Plus Jakarta Sans, responsive design
- Task system overhaul — drag-and-drop Kanban, task drawer, assignee picker
- Agency CRM upgrade — client profiles, notes, contacts, activity
- Services overhaul + schema fixes + new routes
- Upgrade invoicing module — full agency-grade system

### ✨ Improved
- Version tracking with semantic versioning across the platform

### 🐛 Fixed
- Prisma v7 adapter with pg.Pool for Supabase pooler
- Layout full-width, add Page wrapper, Tasks sidebar + /tasks route
- Core platform bugs - client creation, optional project/client, task visibility, Add Task button

</Update>

<Update label="2025-06-02" description="v0.2.0 — Major Platform Upgrade" tags={["Major Update", "Tasks", "Projects"]}>

> Services catalog, Kanban tasks, and much more

### 🚀 New
- Full services catalog with 5 pricing models (recurring, one-time, credit packs, hourly blocks, hourly rate)
- Client service management with balance tracking, rollovers, and credit ledger
- Kanban board view for tasks with drag-and-drop support
- List ↔ Board view toggle on the tasks page
- Service templates for quick project creation

### ✨ Improved
- Redesigned services page with detailed service profiles
- Active services now visible on client detail pages
- Enhanced project page with service linkage

### 🐛 Fixed
- Fixed task creation foreign key constraint error
- Resolved build errors across all platform modules
- Fixed tRPC router name collisions

</Update>
