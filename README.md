# Best data enrichment MCP: does it match the right company, what 100 lookups really cost, and when one metered key beats five subscriptions

Check the company match before you read any other column. In a 20-company test of five enrichment MCP servers, every server matched at least one website to the wrong company, and no server got employee counts within 30% of the real figure for more than 9 of the 20. Walmart came back as a one-person consultancy. Doctolib came back as a Bordeaux health center from one tool and a one-person naturopath practice from another.

Those results tell you more about whether a server is usable than the length of its provider list. Three numbers decide it: how often the company is right, what a finished record costs once minimums and seat fees are counted, and whether you can show where a contact detail came from. Everything below uses published test data and prices checked against vendor pricing pages on 22 October 2026.

> **Short answer.** If you want enrichment inside Claude, Cursor or Codex without buying five subscriptions, meter it. treg puts 4,300+ endpoints from 140+ providers behind one token, bills the provider's rate plus $0.000 markup, and shows the price before each call. For a few hundred to a few thousand records a month, that usually costs less than any single-vendor plan with a minimum. 👉 [Open the catalog and price your first call](https://go.treg.to/frvps)
>
> If you will push 10,000+ lookups a month through one provider, buy that provider's own annual plan instead. Hunter's Scale tier works out to roughly $0.17 per 100 company lookups.

## What treg sells: a meter, priced per call

treg is a gateway. The catalog lists 4,300+ endpoints from 140+ providers behind a single token, and your agent calls whichever one the task needs. Its own description is "OpenRouter for agent tools and data, pay per call," which is accurate about the shape. You are not buying a database. You are buying metered access to other companies' databases.

Two parts of the billing are unusual. There is no platform fee, and treg states the price of a call as the provider rate plus $0.000 markup, with the company earning on volume pricing from vendors rather than on the customer. Every endpoint is also priced up front, so the agent sees the number before it spends anything.

Setup is one command that points the agent at the service's llms.txt file, and the agent loads its own instructions. Provider credentials are injected server-side and never land on the machine, which removes the usual mess of pasting six vendors' keys into a config file. The catalog and client are open source under Apache 2.0.

The meter runs by catalog section. The "from" column is the cheapest endpoint in that section, not an average, and each specific endpoint shows its own price before it runs.

| Catalog section | What your agent can do with it | From, per call |  |
| --- | --- | --- | --- |
| Search & rankings | keyword volume, SERPs, rank tracking, backlinks, AI-answer visibility, your own Search Console | $0.00015 | [Price a search call](https://go.treg.to/frvps) |
| Social listening | creators, trends, posts, hashtags and comments across LinkedIn, Instagram, TikTok, X and Reddit | $0.00019 | [Price a listening call](https://go.treg.to/frvps) |
| Advertising intelligence | what a competitor is running, what a domain bids on | $0.0012 | [Price an ad-intel call](https://go.treg.to/frvps) |
| Web & scraping | fetch any page as structured data | $0.00015 | [Price a scrape](https://go.treg.to/frvps) |
| E-commerce, local, finance | Amazon and app-store product data, local business reviews, quotes and fundamentals | $0.00015 | [Price a data call](https://go.treg.to/frvps) |
| YouTube & video | transcripts, channel stats, comments | $0.0009 | [Price a video call](https://go.treg.to/frvps) |
| Workspace & publishing | read and post in team tools, publish to accounts you own | $0.0009 to $0.015 | [Price a publishing call](https://go.treg.to/frvps) |
| Analytics & campaigns | GA4, Google Ads and Meta Ads on accounts you already own | free, your account | [Connect an owned account](https://go.treg.to/frvps) |

The enrichment section is where most readers of this page will spend money, and it is the one section where treg sets no price at all. Each provider sits in the catalog next to its own list price.

| Enrichment provider | What comes back | Provider list price shown in the catalog |
| --- | --- | --- |
| Hunter | find and verify a work email, deliverability check | $34/mo |
| Lusha | person enrichment | $49/mo |
| Apollo | contact search | $59/seat |
| People Data Labs | profile and role history | credit packs |
| Crunchbase | funding and investors | $99/mo |
| Diffbot | knowledge-graph lookup | $299/mo |
| LeadMagic | mobile and social lookup | credits |

Read that third column as context. It is what the provider charges when you buy direct, which is the number to beat once your volume is predictable. Metering wins at low and spiky volume because nothing is prepaid and no seat is reserved. A bundled plan wins when one provider covers most of your lookups.

## How accurate is enrichment data inside an agent?

Five servers, 20 companies, every field checked one at a time. Hunter published the test in November 2026, and it is the most useful public accuracy data in this category, partly because it lists its own misses.

**Company matching:** Hunter 19 of 20, Clay 19 of 20, Prospeo 17, Crustdata 17, FullEnrich 16. Hunter's single miss was x.com, matched to Alphabet's research lab. Correctness when a tool answered at all ran from 70% to 93%, with Clay at 93% and Hunter at 75%.

Field reliability splits cleanly in two. Headquarters and industry held up: Hunter and Clay each got headquarters right for 18 of the 20, and Clay got industry right for all 20. Employee counts did not hold up. No tool came within 30% of the real number for more than 9 of the 20 companies. Funding history was worse, at 10 of 20 for Hunter and 8 of 20 for Prospeo and Crustdata.

Some errors were shared, which is the part that should worry you. Pipedrive's 2018 round showed as $10M instead of $50M in more than one tool. Four of five placed lemlist in New York when it is based in Paris. All five used Unilever's headcount from before the ice cream business was split off. Two tools agreeing does not prove they are right. It often means the same stale file reached both.

So score the company match on your own list before you trust a single field. Ten domains you know well, check the returned company, then decide whether the rest of the record is worth reading.

That test measured five enrichment MCP servers. treg is a different layer: it meters the provider's own endpoint, so the accuracy you get on a Hunter or Lusha call is that provider's accuracy, and nothing in the gateway improves it. The practical advantage of metering is that a second opinion costs one call. Run five records through two providers, compare the answers, then commit the list. 👉 [Price a single test call on a provider you already use](https://go.treg.to/frvps)

## What 100 lookups actually cost

These are vendor pricing pages checked on 22 October 2026. For anyone still testing, the "smallest purchase" column matters more than the headline rate, because it decides how much money sits idle while you decide.

| Route | Smallest purchase | Lowest price per 100 company lookups |
| --- | --- | --- |
| Hunter | free for 250 a month; paid $49/mo for 10,000 | $0.17 (Scale, billed yearly) |
| FullEnrich | free for 200; paid $29/mo for 2,000 | $0.79 |
| Prospeo | free for 100 a month; paid $49/mo per user for 2,000 | $0.90 |
| Apollo | free for 75 a month; paid $65/mo per seat for 2,500 | $1.50 |
| Explorium (Vibe Prospecting) | $29.90 for 900 | $1.50 |
| Clay | free plan; paid $185/mo | from $1.97 for company enrichment |
| Lusha | free for about 20 to 38 a month; paid $49.90/mo for 200 to 384 | $8.27 in bulk, $15.90 one at a time |
| Amplemarket | $7,200 a year for 2 users | $13.33 |
| ZoomInfo | free for 1,000; paid from $20 | $25.00 on pay-as-you-go credits |
| Crustdata | $20 in free credits | not published |

The spread between the cheapest and the most expensive route is roughly 150x, and much of that gap comes from packaging rather than data quality. Lusha charges $8.27 per 100 in bulk and $15.90 one at a time on the same account. Amplemarket only sells a $7,200 annual contract for two users.

Two vendors do not publish a number that survives cross-checking. ZoomInfo shows up at $25.00 per 100 lookups on pay-as-you-go credits in one review, while another puts the entry contract at $15,000+ a year. Those describe different products, and no public list price reconciles them. Apollo appears as $65 per seat for 2,500 credits in one place and $49 to $119 per user with a three-seat minimum in another. Budget from a quote.

Metered access removes the minimum, not the per-record cost. At 300 records a month spread across four sources, four subscriptions is the wrong shape and per-call billing is the right one. At 10,000 lookups a month on a single provider, that provider's bundled rate per lookup is the number to beat.

One cost trap applies to every route: a "lookup" and a "finished record" are different units. In a multi-provider cascade, Clay's published tiers burn 6 to 20 data credits per fully enriched record depending on which providers fire. Price the finished record, not the call. 👉 [See per-call pricing in the enrichment catalog](https://go.treg.to/frvps)

## Can you tell someone where a contact detail came from?

Under GDPR Article 14, when you collect someone's personal data from a third party, you have to tell them where it came from. Of the five servers in the test, one shows the pages where each email address it returns was found, with dates. None of the five shows where individual company facts come from.

How much that matters depends on your exposure. A US team selling to US companies has little to worry about. An agency working for EU clients, or anyone who has to answer a data subject request, needs the trail per record, and most enrichment MCPs will not produce it. If that is your situation, the source-transparency column belongs in your evaluation ahead of coverage.

treg does not change what a provider discloses about a record's origin. It does change how credentials are held: one token for the agent, provider keys injected server-side, nothing sitting in a config file on a laptop. When a contractor leaves, you revoke one token instead of chasing six vendor dashboards. 👉 [Look at how treg holds provider credentials](https://go.treg.to/frvps)

## Scale: server-side batches, token ceilings and limits buried in the docs

Volume is where the servers diverge technically. Explorium says its hosted server runs up to 1,000 entities per call at 100 QPS server-side, and that in-context MCPs such as Clay and FullEnrich cap useful runs at 20 to 100 records before token overflow. That is a vendor claim about competitors and has not been independently verified, but the mechanism is real: records that travel through the model's context window consume tokens, and long lists do not fit.

Other limits live in documentation rather than on pricing pages:

- Databar caches enrichment results for 24 hours and does not charge credits on a cache hit. Results from asynchronous jobs are kept for 24 hours after completion, then discarded.
- Clay's MCP is read-only over data already loaded in Clay. It cannot trigger a live waterfall from the agent.
- ZoomInfo's MCP is read-only and entitlement-aware, returning only what your package licenses, with no CRM writeback.
- LeadOcean charges a flat monthly fee with no credits, does not refund bounced emails, and offers no CRM sync or sequencing.

treg's version of this problem is billing granularity. Every step is a metered call, and the service's own worked example of a verified B2B lead list is seven calls, each with its price shown before the agent spends it. Seven calls per list is fine at 200 records and worth checking at 20,000.

## When treg is the wrong purchase

Being clear about this saves everyone a refund request.

- **One provider, high volume.** 10,000+ lookups a month on a single source is a bundled-plan conversation. Metering has no answer to a provider's own per-record rate at that scale.
- **You need a managed waterfall with CRM writeback.** Clay, Databar and SyncGTM all do this, and treg does not assemble a cascade or write to your CRM for you.
- **You need to send from the same tool.** Hunter, Apollo and Amplemarket run sequences alongside enrichment. treg is a data layer.
- **You need a contract, SSO and seat entitlements for 50 people.** That is enterprise procurement territory, and the enterprise vendor will sell you the governance along with the data.
- **You want someone accountable for accuracy.** Nobody is. Every tool in the test got a company wrong at least once.

## Questions that come up before buying

**Is there a free way to test enrichment inside Claude or Cursor?**
Several. Hunter gives 250 lookups a month free, FullEnrich 200, LeadOcean 1,000 records for life with no card, and Databar runs a 14-day trial with 100 credits. treg has no subscription to trial, since billing starts at the first call, and category floors start at $0.00015 per call.

**Can an agent run a few thousand rows in one go?**
It depends on whether the work runs server-side or through the context window. A server-side batch endpoint handles lists that an in-context server cannot. On a metered gateway, every record is a separate call, so set a spend ceiling before the agent starts. Databar, for comparison, checks your credit balance before each enrichment by default and lets you cap the cost of a single request.

**Will it hand me the wrong company?**
Sometimes, and without a warning. When a tool matches a website to the wrong company, every field after that describes a different business. Verify the company first, then the fields.

**Do I have to give the agent my vendor API keys?**
With a gateway like treg, no. The agent holds one token, and provider credentials are injected server-side rather than stored on the machine. If you connect five providers directly, you are managing five keys and five billing relationships.

**Which option is safest for GDPR?**
Only one of the five tested servers shows the pages where each email was found, with dates. If you need that trail, it narrows the field to one, and none of them will tell you where a company fact came from.

## Pick by situation

Under about 1,000 records a month spread across several sources, metered access with one token is the cheapest correct answer, and it is the only route with no minimum. Running 10,000+ lookups a month on one provider, buy that provider's annual plan. Needing a managed waterfall with CRM writeback points at an all-in-one enrichment server. Needing to send from the same tool points at a server with sequences. Working for EU clients or doing agency work, pick the one that shows email sources.

Two things to confirm before you pay anything: what a finished record costs rather than a lookup, since a cascade can burn 6 to 20 credits per record, and whether the endpoint you plan to lean on has a bundled plan that undercuts metering at your volume.

👉 [Start with one metered call and a five-record test](https://go.treg.to/frvps)
