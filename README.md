# Cal.com vs TidyCal: Is the Free Plan Enough, What a 4-Person Team Pays by Year Two, and When the $79 Lifetime License Is the Wrong Buy (Full Plan Table)

If you're one person who needs a booking link and a way to take payment, Cal.com's free plan covers it at $0 and you can stop reading. If you're a 2–4 person team that needs round robin, TidyCal's Agency license is $79 once, while Cal.com Teams costs $576 a year for four seats at $12 per user per month on annual billing.

Which of those two numbers is right for you depends on three things: whether you need routing forms or SSO, how much money you push through Stripe, and whether you're willing to pay per seat for as long as you use the tool. Below are all four Cal.com tiers, the multi-year math on both sides, and the cases where the one-time price turns out to be the more expensive choice.

> **Quick pick:** Solo consultants, coaches and one-person shops should start on the Cal.com free Individual plan, which includes unlimited event types, unlimited calendar connections, Stripe and PayPal payments, and two-way Salesforce and HubSpot sync at $0. Teams that need round robin, routing forms or a HIPAA-covered vendor pay for Cal.com Teams or Organizations. 👉 [See Cal.com's current plans and pricing](https://refer.cal.com/frvps-hb3z)

## Cal.com plans and prices, all four tiers

Cal.com publishes per-seat prices for two tiers and quotes the fourth. Every number in the table is annual billing, shown as a per-user monthly rate; Cal.com advertises 25% savings against paying monthly.

| Plan | What you get | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| **Individuals (Free)** | 1 user, unlimited event types and calendar connections, no booking cap, 100+ integrations, Stripe and PayPal, two-way Salesforce and HubSpot sync, mobile apps | $0 | Free forever | [Start free](https://refer.cal.com/frvps-hb3z) |
| **Teams** | Round robin, collective and managed event types, routing forms, booking analytics, branding removal, custom email and SMS | $12 per user/month | Annual | [Choose Teams](https://refer.cal.com/frvps-hb3z) |
| **Organizations** | Unlimited sub-teams, routing by custom variables, company subdomain, SAML SSO and SCIM, SOC 2 / HIPAA / ISO 27001 coverage | $28 per user/month | Annual | [Choose Organizations](https://refer.cal.com/frvps-hb3z) |
| **Enterprise** | Custom quote, SLA, dedicated database, Active Directory, on-premises deployment through sales | Custom | Quoted | [Request pricing](https://refer.cal.com/frvps-hb3z) |

Two things sit outside the table. The 14-day free trial applies to Teams and Organizations only, not to a paid upgrade from the free tier. And Cal.com's terms state that paid subscription fees are non-refundable except where the law requires it, so the trial is the part of the purchase you should actually use.

## Is the free plan actually enough?

For one person selling their own time, yes, and it doesn't expire or cap bookings. A free Cal.com account gives you unlimited event types, unlimited calendar connections, email and SMS notifications, 100+ app integrations, Stripe and PayPal payments, workflows, webhooks, Calendly event import, and mobile apps on iOS and Android plus desktop apps for macOS, Windows and Linux.

The two-way Salesforce and HubSpot sync on the free tier is the unusual part. Most schedulers charge for CRM sync or route it through Zapier; here it's included at $0, and it's the reason a one-person sales operation can stay on the free plan indefinitely.

What you don't get until you pay:

- **Round robin and collective events.** Distributing a booking across several people is a Teams feature. On a free account the routing, the shared availability and the team page simply aren't there.
- **Routing forms.** The qualify-then-book flow, where answers decide which event type or team the visitor lands on, starts at Teams.
- **Branding removal.** Your booking page keeps the Cal.com logo until you upgrade. If a client-facing page with someone else's brand on it bothers you, that's a paid feature, not a setting.
- **Booking insights.** Analytics sit behind the same wall.

If your business is "send the link, get on a call, invoice afterward," none of those four items changes your revenue. Stay free. 👉 [Start on the free Individual plan](https://refer.cal.com/frvps-hb3z) and only upgrade when you hit one of the walls above.

## The real cost, including the parts the sticker price hides

Per-seat pricing compounds and one-time pricing doesn't. Here's what each option costs a small team over time, at list prices.

| Setup | Year 1 | Year 3 |
| --- | --- | --- |
| Cal.com Teams, 4 users | $576 | $1,728 |
| Cal.com Organizations, 4 users | $1,344 | $4,032 |
| TidyCal Agency (up to 4 people) | $79 | $79 |
| TidyCal Pro | $99 | $297 |

A five-person team on Cal.com Teams pays $12 × 5 × 12 = $720 a year; TidyCal Pro covers the same headcount at $99 a year with no seat fees. For a 4-person team with no compliance requirements, the gap in year one is $497, and it repeats every year you keep the subscription.

The comparison stops being that simple in two places.

**The 1% platform fee.** TidyCal charges 1% on Stripe payments taken through its Free and Lifetime plans, on top of Stripe's own processing fee. Pro doesn't charge it. That changes which TidyCal plan is cheaper: Agency is $79 once and Pro is $99 a year, a $20 gap, so once you're processing more than about $2,000 a year in card bookings, the 1% on Agency ($20 at that volume) has already erased the difference and Pro becomes the cheaper TidyCal option in year one. At $10,000 a year in bookings, the lifetime license costs $100 annually in fees alone. Cal.com's public pricing doesn't list a per-booking platform fee, so on the Cal.com side the seat price is the whole cost.

**Compliance.** Add SSO, SCIM or a HIPAA business associate agreement and the arithmetic reverses completely. Four people on Organizations is $1,344 a year, against $79 once for TidyCal, which doesn't offer any of those controls.

## When you have to stay on Cal.com

Some requirements eliminate TidyCal outright, and it's worth checking whether you have one before you chase the lower price.

- **Routing forms.** If leads need to be qualified before they see a calendar, this is a Teams feature on Cal.com. TidyCal doesn't offer routing forms at all, and no workaround in its settings reproduces them.
- **SAML SSO, SCIM and sub-teams.** Organizations territory. TidyCal has no SSO and no sub-team structure, so any company with an IT review will fail it there.
- **SOC 2 Type II, ISO 27001, HIPAA.** Cal.com lists all three; TidyCal advertises GDPR only and no SOC 2, HIPAA or ISO 27001 certification. On the BAA specifically, Cal.com includes it on Organizations and Enterprise. Third-party plan breakdowns list a $300/month add-on for Teams and smaller Organizations, so if you're handling patient data below the Organizations tier, get the BAA scope and price confirmed in writing before you pay.
- **Self-hosting.** The Cal.diy community edition is real but limited: it's built for personal, non-production use and deliberately excludes team features. Running round robin on your own servers means going through sales for an on-premises deployment, not downloading the community build.
- **Embedding booking into your own product.** Cal.com exposes REST API v2 and React Atoms components for embedding flows in an application. TidyCal does offer an API, webhooks and Zapier on every plan, including a connection for Claude and ChatGPT, so "has an API" isn't the differentiator. Component-level embedding is.

Setup time is worth budgeting for. A personal booking link takes about 15 minutes. A team rollout with routing forms, managed event types and CRM sync is realistically a few days of configuration and testing, which is why the 14-day trial exists. 👉 [Check current Organizations pricing](https://refer.cal.com/frvps-hb3z) if SSO or a BAA is on your requirements list.

## When TidyCal is the better buy

Three situations, and I'd take TidyCal in all of them.

**You sell sessions, not meetings.** Packages, subscriptions, discount codes, ratings and reviews, a storefront page and guest invites are on TidyCal's free plan and its lifetime licenses. Cal.com's pricing page doesn't list session packages or discount codes at any tier. A coach selling a five-session bundle needs the commerce layer more than the scheduling infrastructure.

**You're 2–4 people who need round robin and nothing else.** $79 once versus $576 a year is not a close call, and if card volume stays under roughly $2,000 a year the 1% fee doesn't erase it.

**You run several brands.** TidyCal's Agency tier lets you run multiple brands, each as a team with its own name, logo and page URL. On Cal.com that structure lives in Organizations at $28 per user per month.

The trade is real: TidyCal's free and lifetime plans cap you at 1 calendar connection and carry TidyCal branding, with full branding removal reserved for Pro. Paid TidyCal plans allow up to 10 calendar connections. There's no mobile app and no self-hosted version.

## Switching in either direction costs an afternoon

Neither tool imports the other. TidyCal has a one-click Calendly importer and no Cal.com importer; Cal.com imports from Calendly and not from TidyCal. Whichever direction you move, you rebuild event types by hand: name, duration, availability, price and intake questions. Most hosts run two to five event types, so it's a short job, but it's manual.

Keep the old account live until the last meeting already booked on it has happened. New bookings go to the new tool; existing ones don't migrate.

## Trials and refunds, before you commit

Cal.com gives you 14 days on Teams and Organizations, and its terms state paid subscription fees are non-refundable except where required by law. TidyCal refunds Pro in full within 7 days of purchase, and AppSumo handles refunds on its lifetime licenses under AppSumo's own policy.

That asymmetry matters for a team purchase. On Cal.com, the trial is your only safety net, so use it to run a real test: build the routing form, connect the CRM, invite the whole team and book something through the round-robin link. If it doesn't work in 14 days, it won't work on day 30.

## Which one to pick, by headcount and requirement

- **One person, booking calls and taking deposits:** Cal.com free. Nothing to buy, no expiry, no booking cap.
- **Two to four people who need round robin, no compliance requirement, low card volume:** TidyCal Agency at $79 once beats $576 a year, and it isn't close until your Stripe volume passes about $2,000 annually.
- **Two to five people who need routing forms or two-way CRM sync:** Cal.com Teams at $576–$720 a year. TidyCal has no routing forms, so there's no cheaper version of this.
- **Anyone who needs SSO, SCIM, sub-teams, SOC 2, HIPAA or self-hosting:** Cal.com Organizations at $28 per user per month. TidyCal doesn't compete here.

Before you pay, confirm two things at checkout: that the price shown is the annual-billing rate (monthly billing costs more), and, if you're handling health data, the exact BAA terms for your tier. Prices above were checked against vendor pricing pages in early December 2026 and can change.

👉 [See Cal.com's current plans and pricing](https://refer.cal.com/frvps-hb3z) to start on the free tier or price out Teams for your headcount.
