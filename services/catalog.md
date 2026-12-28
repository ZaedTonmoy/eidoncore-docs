---
title: "Store & Checkout"
description: "Your public store, storefront settings, cart and checkout, cart links, embeds, assigning offerings, and what clients see after they buy."
---

Your store is where visitors and clients browse your offerings and buy them. This page covers the store itself, how you set it up, how people pay, and what they see afterwards.

<Callout kind="info">
The store, cart and checkout are available on the **Pro** and **Enterprise** plans. On Enterprise, a custom domain can serve your portal and store.
</Callout>

---

## The Store

The store lives at `/catalog/offerings`. Two shortcut views list only one kind of offering: `/catalog/offerings/services` and `/catalog/offerings/digital-products`. Each offering has its own page at `/catalog/offerings/{slug}`, and family pages use the same address pattern.

### Who Sees What

| Visitor | What they see |
| --- | --- |
| Anyone (not signed in) | **Public** offerings only |
| Signed-in clients | **Public** and **Private** (members-only) offerings |
| Your team | The store as clients see it, without buy buttons |

**Hidden** offerings never appear in the store. They can still be sold through a [cart link](#cart-links), as an add-on, or by assigning them.

### The Store Home

<Image src="https://eidoncore.com/images/docs/store-home.webp" alt="The store home page for a visitor who isn't signed in, with a headline, Browse offerings and Request a quote buttons, and the first two design services." width="1600" height="900" />

- **Hero** with your headline, subtext, image and up to two buttons
- **Trust lines** — short reassurance lines under the hero
- **Featured** — up to 6 offerings you pick
- **Sections** — your categories, or sections you arrange yourself
- **All offerings** with search and filters for **Type**, **Billing**, **Price** and **Sort**
- **Your services** — signed-in clients also see what they already have, with hours or credits left
- **How it works** — three steps
- **Help me choose** (optional) — up to 3 questions; the answers recommend offerings or families. It uses no AI and stores nothing.

A [family](/services/families) shows as one card with a "from" price, for example "from $X / month".

### The Offering Page

The page shows the sections you switched on in the Studio: what's included and not included, how it works, what you need from the client, delivery and turnaround, the licence (products), FAQ, reviews, your policy and related offerings.

A sticky buy box shows the price and period, the allowance, the deliverables, **Due today** and **Then renews**, plus **Add to cart**, **Buy now**, and **Ask a question · Book a call** when you've set up contact details.

- **Priced on request** offerings show "Priced for your project", what affects the price, and **Request a quote** instead of buy buttons. Quotes arrive under [Quote requests](/services/sales#quote-requests).
- A client who already has the offering sees "In your plan since…".
- Your team sees a bar with **Edit**, **Copy link**, **Create cart link** and **Open offering**.
- An offering that's gone shows "This offering is no longer available".

---

## Storefront Settings

Go to **Offerings › Storefront** to set up the store. You need to be the owner or have the **Edit services** permission. A **Preview** beside the settings shows the top of your store with your unsaved changes. Click **Save changes** to put them live, or **View store** to open the store.

| Section | What you set |
| --- | --- |
| **Identity** | Store title (up to 40 characters), your website (your logo links there), and light or dark |
| **Hero** | Headline, subtext, image, primary and secondary button (browse, request a quote, book a call, or none) |
| **Trust lines** | Up to 4 short lines |
| **Sections** | Which sections appear and in what order |
| **Featured** | Up to 6 offerings |
| **How it works** | Three steps |
| **Default policy** | Cancellation and refund policy, shown on every offering page that has no policy of its own |
| **Contact** | Email, phone, booking link and reply promise |
| **Quote requests** | Turn quote requests and questions on or off, and set up to 6 budget choices |
| **AI voice** | A tone (plain, friendly, premium or technical) and up to 3 sample paragraphs the AI writer follows. Never shown to visitors |
| **Help me choose** | Up to 3 questions, and the offerings or families each answer points to |
| **Embeds** | Up to 10 domains allowed to show your pricing table, and the [embed codes](#embeds) |

---

## Cart & Checkout

<Steps>
<Step title="Browse" icon="search">
The client finds an offering in the store, or opens a cart link you sent
</Step>
<Step title="Add to cart" icon="shopping-cart">
**Add to cart** keeps shopping; **Buy now** goes straight to checkout. The cart is at `/cart`
</Step>
<Step title="Check out" icon="credit-card">
The client pays on the secure payment form ("Secure payment processed by Stripe"). Free orders go through without payment
</Step>
<Step title="Confirmation" icon="check-circle">
A "What happens next" page shows the new project and onboarding form, or the download for products
</Step>
</Steps>

### Guest Checkout

Visitors without an account can buy too. Someone who already has an account is asked for their password and carries on with the same purchase. Checkout starts with their email, then first and last name, an optional company, and an optional **Create a password now**. If they skip the password, they get an emailed link to set one. Their account and organization are created for them, and they accept your terms before paying.

- **One currency per cart.** Offerings in a different currency can't share a cart.
- **Price lock.** A guest checkout charges and records the price shown at checkout.
- **Add-ons.** An add-on-only offering is sold only with its parent in the same cart, in the same currency and billing period. Removing the parent removes its add-ons.

### What Happens After Purchase

- A **project** is created for each service that has project creation on, with your default team added and a channel opened
- The client moves from **Lead** to **Active** if needed
- The client receives the onboarding form, if the offering has one
- Owners are notified of the sale, and it appears under [Sales](/services/sales)
- Digital products are delivered for download and never create a project

---

## Assigning an Offering

You can give a client an offering without a checkout. Click **Assign to client** on the offering's page or on its row in the workspace, then choose the client organization, a project template (or **Use default templates**), and optional internal notes. The client moves from Lead to Active if needed. Assigned sales show the source **Assigned** in Sales.

---

## Cart Links

A cart link is a ready-made cart you send to one client or share with anyone. Go to **Offerings › Cart links** (owner or **Edit services**) and click **New cart link**.

<Steps>
<Step title="Name it" icon="tag">
The client sees the name as the cart's title
</Step>
<Step title="Add offerings" icon="list">
Search and filter **All**, **Services** or **Products**. Add up to 15 offerings in one currency, and pick add-ons and the billing period for family plans. The **In this link** panel shows **Due at checkout** and **Then renews**
</Step>
<Step title="Choose who can use it" icon="users">
**Anyone with the link** (including people without an account), or **Only for** one organization, whose contacts sign in first
</Step>
<Step title="Set an expiry and message" icon="calendar">
**Expires (optional)** ends the link at the end of that day, up to 365 days ahead. **Message to the client (optional)** shows on the cart page
</Step>
<Step title="Create and copy link" icon="link">
The link is copied, ready to send
</Step>
</Steps>

You can't add an offering that's not published, priced on request, has no price, or isn't priced in the link's currency. A link can include Hidden and Private offerings; they're unlocked through the link while it's usable.

<Callout kind="tip">
Cart links sell at your catalog prices. For custom prices or a signature, send a [proposal](/proposals/overview) instead.
</Callout>

**What the client sees:** a branded page, "Prepared for you by" your agency, your message, "Offer valid until…", the items, **Due today** and **Then renews**, and **Continue to checkout**. If their cart already holds another currency, they can **Replace my cart and continue**.

**Tracking:** the list shows each link's state (**Active**, **Expired**, **Revoked**), who it's for, the expiry, opens, purchases and the last buyer, with **Copy link** and **Revoke**. Opens are counted once per browser tab and never for your team. Your team can open a link to see the client view, but can't buy through it.

---

## Embeds

Put your store on your own website. Copy the code from **Share › Embed** on an offering, or from **Storefront › Embeds**, and paste it where it should appear.

- **Buy button** — opens the offering in a new tab. Add `data-action="checkout"` to the code to go straight to checkout.
- **Pricing table** — shows a published family: the tier cards, the period switch and the comparison. It appears only on websites you allow, so add your domain under **Allowed domains** first (for example `agency.com`, or `*.agency.com` for every subdomain).

The offering has to be published and public. Embeds set no cookies.

Embeds are part of **Pro** and **Enterprise**.

---

## The Client's Offerings Page

Clients find everything they bought under **Offerings** in the portal. Products and services are grouped, and past purchases stay folded until they click **Show past services**.

Each service has its own page with:

- **Header** — price (for people with billing access), renewal or start date, and the delivery clock
- **Usage** — this period and up to 5 earlier ones, top-ups, and **Pay** where needed
- **Your requests** — **Request work**, with the cost shown first (for example "Uses 1 task — you have 3"), a title, details and up to 10 attachments; the queue can be reordered with **Move up** / **Move down**
- **Onboarding form**, **Plan** (**Change plan**, **Cancel service**), **Invoices** and **Review**

Products show download instructions, **Download file**, and licence keys with **Show** and **Copy**.

Org Owners, Org Admins and Org Members can view the page. Prices, plan changes, cancelling and paying need billing access (Org Owner or Org Admin).

<Callout kind="info">
See also: [Client Portal](/client-portal/overview) for the full client experience
</Callout>
