# make.com free vs core: is 1,000 credits enough, how many scenarios can you run, and when does $12/month pay for itself? (full plan comparison)

Make's Free plan covers one or two automations. From the third one onward, or as soon as a workflow has to fire more often than every 15 minutes, Core at **$12/month billed yearly** ($16 month to month) is cheaper than the workaround. The rest of this page is the arithmetic behind that: what each plan actually caps, why credits are rarely the thing that stops a small business, and what a polling trigger quietly costs before it does any useful work.

> **Quick pick**
> - **Most small businesses:** Core, $12/month billed annually ($144/year) for 10,000 credits, unlimited active scenarios, scheduling down to one minute.
> - **One or two webhook-driven flows:** stay on Free. Webhooks fire instantly on every plan and cost nothing while no data arrives.
>
> 👉 [See the current Core price on Make's pricing page](https://www.make.com/en/pricing?pc=mation)

## Every Make plan at a glance

Prices below are the US pricing page as of 13 November 2026, in US dollars. Annual billing takes 25% off the monthly rate.

| Plan | Price/month (annual / monthly) | Credits/month | What it adds over the plan below | Start |
| --- | --- | --- | --- | --- |
| **Free** | $0 | 1,000 | Visual builder, 3,500+ apps, routers and filters, 2 active scenarios, 15-minute minimum interval | [Open a free Make account](https://www.make.com/en/pricing?pc=mation) |
| **Core** | $12 / $16 | 10,000 | Unlimited active scenarios, one-minute scheduling, Make API, 5 GB data transfer | [See the Core plan](https://www.make.com/en/pricing?pc=mation) |
| **Pro** | $21 / $28 | 10,000 | Priority execution, custom variables, full-text execution log search, annual credits pooled over 12 months | [Compare the Pro plan](https://www.make.com/en/pricing?pc=mation) |
| **Teams** | $38 / $51 | 10,000 | Team roles, shared scenario templates | [See the Teams plan](https://www.make.com/en/pricing?pc=mation) |
| **Enterprise** | Contact sales | Custom | Custom functions, enterprise app integrations, SSO, audit logs, overage protection, 24/7 support | [Ask about Enterprise pricing](https://www.make.com/en/pricing?pc=mation) |

Two things the table doesn't show. Core, Pro and Teams all start at 10,000 credits and you can buy more on the same plan, so the tier you pick buys features rather than volume. And prices vary by country: on the same date, 10,000 Core credits cost $144/year in the US and $132/year in Germany and the UK, while India and Australia get a single "Make Plan" with no Core, Pro or Teams split at all.

## Free vs Core, line by line

Core keeps everything in Free and removes the two structural caps. Here is the full comparison.

| Limit | Free | Core |
| --- | --- | --- |
| Active scenarios | 2 | Unlimited |
| Shortest schedule interval | 15 minutes | 1 minute |
| Longest single run | 5 minutes | 40 minutes |
| Execution history kept | 7 days | 30 days |
| Data transfer | 512 MB/month | 5 GB per 10,000 credits |
| Buy extra credits mid-month | No | Yes |
| Make API access | No | Yes |
| Price | $0 | $12/mo annual, $16/mo monthly |

Sources matter here, because plan pages blend marketing copy with the fine print. Credit allowances, the two-scenario cap, the 15-minute interval, the 512 MB and 5 GB data transfer figures, API access and the prices all come from Make's own pricing page (checked 13 November 2026). The 5-minute and 40-minute run ceilings, the 7-day and 30-day log retention, and the rule that Free cannot buy extra credits come from Make's help documentation and were re-verified in a third-party audit of the plans on 29 September 2026.

The data transfer line deserves a note: it scales with credits at 5 GB per 10,000, and it's about files, not records. A lead row is a few kilobytes. A scenario that shuttles PDFs or images between apps is the one that will notice 512 MB.

## The wall most people hit is the second scenario, not the 1,000 credits

A third-party audit ran 21 realistic small-business blueprints against the Free limits. Nineteen of them came in under 400 credits a month at typical volumes, well inside the 1,000 allowance. Take three flows a small business actually needs: a lead alert at 300 credits, an invoice reminder at 71, a weekly report at 25. That's 396 credits, comfortably free on paper. It's also three scenarios, and Free runs two at a time.

So the third automation sits switched off, or gets folded into another scenario with a router. The router version works, and it's harder to read, harder to hand to someone else, and harder to debug at 9pm when one branch silently stops. That's the real cost of staying on Free past two workflows, and it's why $12 is the easier number to accept.

Count scenarios before you count credits. If you're at three or more live workflows, Core is the answer even when your credit total is nowhere near 1,000.

## The polling bill nobody calculates

"Watch Gmail" and "watch Google Sheets" are polling triggers. Make checks on a schedule, and every check costs a credit whether or not something new arrived.

On Free's 15-minute minimum, that's 96 checks a day, or about **2,976 credits a month**, roughly three times the entire Free allowance before the scenario has done a single useful thing with the data it found. Drop the schedule to hourly and you're near 744 credits a month; once a day, about 31.

Core makes this worse if you're careless. One-minute polling is 1,440 checks a day, close to **43,200 credits a month**. At Make's published Core rate of $1.20 per 1,000 credits on annual billing, an 80,000-credit tier works out to roughly $96 a month, and that's with a schedule nobody needs.

Three habits fix this without changing plans:

1. **Use webhooks wherever the other app can call out.** A form submission, an order, a Stripe payment: all can POST to a Make webhook, which fires instantly on every plan including Free and consumes nothing while idle.
2. **Stop asking Make to watch a spreadsheet.** Have whatever writes the row call Make instead. Same result, one credit per event rather than 96 checks a day.
3. **Schedule date-driven work daily.** Invoice reminders, overdue-task nudges and weekly digests don't need a 15-minute heartbeat. A daily search over 20 rows costs about 71 credits a month.

> If your worry is running out mid-month rather than the plan fee, Core removes the cliff: you can top up in 1,000 or 10,000 bundles, or switch on auto-purchase of 10,000 credits before the balance hits zero.
>
> 👉 [Start on Core at $12/month billed yearly](https://www.make.com/en/pricing?pc=mation)

## What typical workflows cost

Every module in a scenario counts as one credit per run, including the trigger. So the bill tracks module count × runs, not the number of scenarios you've built.

| Workflow | Credits per run | Runs/month | Credits/month | Plan that fits |
| --- | --- | --- | --- | --- |
| Website form → CRM contact → Slack alert | 3 | 300 | 900 | Free on paper, Core for headroom |
| New order: find customer, update deal, create invoice, notify team | 5 | 1,000 | 5,000 | Core (10,000) |
| Weekly sales summary: search closed deals, aggregate, one email | 3 | 4–5 | 12–15 | Free |
| Small team running three or four flows | — | — | 500–700 | Core, because of scenario count |
| Agency, ten-plus client scenarios | — | — | 1,000–5,000+ | Core plus credit top-ups |

Free genuinely fits the weekly summary and the light lead alert. It stops fitting the moment a third live workflow joins them, or the volume on a 3-credit flow passes roughly 330 runs a month, which is where 1,000 credits runs out.

## Three credit rules that change the math

**Extra credits are not always the better buy.** Pro with 10,000 credits costs about the same as Core with 20,000 (Core's rate is $1.20 per 1,000 credits on annual billing, Pro's is $2.10). If you only need more volume, buy credits on Core. Pro's money buys priority execution, custom variables and full-text log search.

**Annual billing works differently by tier.** Core's annual plan still resets 10,000 credits every month. Pro and Teams annual plans turn the same 10,000-credit allowance into a 120,000-credit pool for the year, which expires at the end of the 12 months. If your usage is seasonal, that pooling is worth more than the features list suggests.

**AI and code steps multiply.** With your own OpenAI or Anthropic key, Make charges one credit per operation and the model provider bills you for tokens. With Make's AI Provider you pay for tokens too, and the help centre quotes GPT-5 mini at 3,616 input tokens or 452 output tokens per credit, so a long prompt with a long answer can consume several credits per run. The Make Code app charges 2 credits per second of execution. Budget AI steps separately from your regular modules, then add them to the total.

Free has no escape hatch on any of this. Run out on the 20th and the scenarios wait until the 1st. Incoming webhooks queue up (up to your queue storage) and polling scenarios resume from the last successful run once credits are added, so nothing is lost, but nothing moves either.

## Do you need Pro or Teams?

For one person running three flows, no. Pro's additions (priority execution, custom variables, full-text log search) matter when you're debugging high-volume scenarios during peak hours, and Teams' additions (roles, shared templates) matter when several people build in the same account.

A three-flow workflow on 500 credits a month gets nothing from either. Put the difference into credits on Core instead. Enterprise enters the picture only at the point where you need SSO, audit logs and custom functions, which is an IT conversation rather than a pricing one.

Make also lists a Start-up Plan for teams under 20 employees, at 50% off, with eligibility conditions; check the current wording on the pricing page before counting on it.

👉 [Compare Pro, Teams and Enterprise on one page](https://www.make.com/en/pricing?pc=mation)

## Make vs Zapier on the same order workflow

One trigger plus four actions, 1,000 orders a month, both priced on 13 November 2026:

|  | Make Core | Zapier Professional |
| --- | --- | --- |
| Units counted | 5,000 credits (trigger included) | 4,000 tasks (trigger excluded) |
| Plan needed | Core, 10,000 credits | Professional, 5,000 tasks |
| Price | $12/month billed yearly | $89/month billed yearly |

Make's per-unit price is far lower on that comparison. Zapier's counterarguments are real, though: it advertises 9,000+ app integrations against Make's 3,500+, it doesn't charge for the trigger step, and a simpler builder means less time learning the tool. Zapier's own comparison of the two argues that Make's per-step billing climbs quickly on complex scenarios and that teams should expect roughly 19 hours of Make Academy training before building production workflows, which is a competitor's view but a fair warning about the ramp-up.

If your stack includes a niche or legacy app, confirm Make supports it before paying. If it doesn't, the price difference is irrelevant.

## FAQ

**How many scenarios can the Free plan run at once?**
Two active scenarios. You can build more, but only two can be on. Merging workflows with routers keeps you inside the limit at the cost of readability.

**How many runs do 1,000 credits actually buy?**
Divide by the module count. A 3-module scenario gets about 330 runs, a 5-module scenario about 200. Polling triggers burn credits on empty checks, so a Gmail watch on a 15-minute schedule can exhaust the month without processing anything.

**Can I buy more credits on Free?**
No. Top-ups in 1,000 or 10,000 bundles are for paid plans, and Core, Pro and Teams can enable automatic purchase of 10,000 credits. On Free, scenarios simply pause until the cycle resets.

**How much does annual billing save?**
25%. Core drops from $16 to $12 a month ($48 a year), Pro from $28 to $21, Teams from $51 to $38.

**What happens if I downgrade or cancel?**
On a downgrade, any active scenario that relies on higher-tier features is stopped, and Make says it notifies you first; unused credits transfer to the new subscription and stay valid for the new billing period. On cancellation, the paid plan runs to the end of the term and the organisation switches to Free, unless that owner already has another Free organisation, in which case the subscription is removed entirely and no credits run until a plan is added.

**Does the trigger count as a credit?**
Yes. Every module action, including the trigger, costs one credit per run; some AI features cost more.

## The decision, in one place

- **One or two webhook-driven workflows:** Free. It's not a trial, it's a working plan, and webhooks are instant on it.
- **A third live workflow, or any schedule tighter than 15 minutes, or polling an inbox:** Core at $12/month billed yearly. The $48 annual saving is a formality at that point.
- **Seasonal volume:** Pro's annual plan, because 120,000 credits pool across the year instead of resetting monthly.
- **Several people building together:** Teams. **SSO, audit logs, custom functions:** Enterprise.

Before you pay, confirm three things. Open the pricing page from your own country, since the US, Germany, UK, India and Australia don't show the same tiers or the same number. Decide annual versus monthly knowing that the difference on Core is $48 a year. And read the cancellation terms rather than assuming a refund: Make's public pricing FAQ describes running to the end of the billing term but doesn't publish a refund window, so treat the period you choose as committed.

👉 [Open Make's pricing page and pick the plan that matches your scenario count](https://www.make.com/en/pricing?pc=mation)
