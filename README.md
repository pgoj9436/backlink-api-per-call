# Pay per call backlink API: what one call costs, how a single key reaches Moz, Majestic and DataForSEO, and when a monthly subscription still wins (per-call cost table)

Pay-per-call backlink APIs are priced from $0.01 a request up to $4 per 1,000 calls. The spread comes mostly from one number that pricing pages tend to bury: how many rows a single call may return. A $4 call capped at 100 rows works out to $0.04 per 1,000 links. A $0.035 lookup billed at $0.002 per row costs $2.04 for those same 1,000 links.

treg.to works as a switchboard for this market. One key covers 4,300+ endpoints from 140+ providers, including the backlink endpoints from Moz, Majestic and DataForSEO, and each call bills at the provider's rate plus $0.000 markup. Whether that beats a Semrush SEO API at $5,999 a year depends on how many links you pull and whether you need anything besides links.

> Most people building link tools don't need a monthly contract. They need one credential, a per-call price they can forecast, and the option to switch index when a client asks why the authority score moved. 👉 [Open a treg key and check the per-call rates across the catalog](https://go.treg.to/frvps)

## The subscription floor you're trying to get under

Every major SEO suite sells API access as part of a plan, and the plans start well above what a small link tool costs to run.

| Provider | API access | Published price | First-year cost |
| --- | --- | --- | --- |
| Ahrefs | Enterprise plan only | $1,499/month, billed yearly | $17,988 |
| Semrush | SEO API, 1M API units/month | $499.92/month billed yearly, or $599 monthly | $5,999 |
| Moz | API sold separately from Moz Pro | Plans by monthly row volume | A monthly plan |
| DataForSEO | Backlinks API, pay as you go | From $0.02 per request plus a charge per row | $50 minimum top-up |

Prices read from each provider's own pricing page on December 3, 2026.

Semrush's $5,999 buys a million API units a month, and each method spends units by the rows it returns, so the real number of backlink calls sits below a million. Ahrefs doesn't sell API access under Enterprise at all. Moz's API is a separate subscription from the $99/month Moz Pro seat, which catches people who assume the seat includes it.

At $4 per 1,000 backlink calls, you'd need roughly 1.5 million calls a year to spend what Semrush's annual API price costs. At 100 rows a call that's 150 million links, which is far past what a link gap analysis or a competitor comparison actually consumes. The subscription makes sense when you also need rank tracking, keyword data and site audits from the same contract, because that's what the bundle contains.

## What a routing layer sells, and what it doesn't

treg.to holds your credentials, not its own crawl. You carry one `trg_live_` token, and every endpoint in the catalog accepts it. The keys for the underlying providers are injected server-side, so a Moz or DataForSEO credential never sits in your repo or on the machine running your agent. Setup is a single command inside Claude Code, Codex or OpenClaw, pointed at the project's published llms.txt file, and the code itself is open source under Apache 2.0.

The homepage states the billing rule as "provider rate + $0.000 markup = your price," with the company earning on volume pricing from vendors rather than on a per-call markup. In practice the per-call rate for a Moz backlink call is Moz's own API rate, and treg's margin comes from the aggregate volume it commits to those vendors.

Two consequences matter for your decision.

Routing doesn't make an expensive provider cheap. If Moz's API charges a given rate per call, you pay that rate plus essentially nothing. You save the signup, the second invoice and the credential sprawl, not the unit price.

Switching index becomes a parameter change. Link tools get asked why a domain shows 62 in one dashboard and 58 in another, and the honest answer is that the two tools score different graphs. A gateway lets you pull Moz's Domain Authority, Majestic's Trust Flow and Citation Flow, and DataForSEO's rank through the same token, so you can show both numbers and explain the gap instead of defending one.

### Backlink and authority endpoints in the catalog

| Capability | Provider behind it | What going direct costs | Call it through the key |
| --- | --- | --- | --- |
| Backlinks and anchors | Moz | $99/month | [Run Moz backlink calls without a Moz signup](https://go.treg.to/frvps) |
| Trust and citation flow | Majestic | $50/month | [Call Majestic on the same key](https://go.treg.to/frvps) |
| Referring domains | DataForSEO Backlinks | Pay as you go | [Route DataForSEO backlink calls](https://go.treg.to/frvps) |
| Broken-link audit | Crawl endpoints | Depends on the crawl provider | [See the crawl endpoints in the catalog](https://go.treg.to/frvps) |

The monthly figures are the vendors' own subscription prices, listed so you can see what going direct would cost before deciding whether per-call suits you. treg has no subscription tiers, no seats and no monthly minimum.

Adjacent endpoints under the same key cover keyword volume and ideas, live SERP results, rank tracking and Search Console pulls. That range is what makes the setup useful to an agent running a whole SEO task rather than a single lookup.

## The number that decides your bill: rows per call

SpecStream publishes $4 per 1,000 backlink calls and caps a call at 100 rows, with offset limited to 10,000. Apify's plainrows backlink API charges $0.035 per target lookup plus $0.0012 to $0.002 per row, and allows up to 10,000 rows per target. Same job, two billing units.

Here is what 1,000 links costs on each, using the published rates.

| Route | How it's billed | Cost for 1,000 links |
| --- | --- | --- |
| SpecStream, 100 rows per call | $4 per 1,000 calls | $0.04 |
| Apify/DataForSEO, Starter | $0.035 lookup + $0.002 per row | $2.04 |
| Apify/DataForSEO, Scale | $0.035 lookup + $0.0016 per row | $1.64 |
| Apify/DataForSEO, Business | $0.035 lookup + $0.0012 per row | $1.24 |
| Semrush SEO API | API units by method and rows | Not computable from the published price |

The arithmetic is mine, run on the rates each provider publishes; Apify shows the same three totals as its own worked example. RankParse, at $0.01 a request with 100 free credits on signup, doesn't publish a rows-per-request figure, so it can't be slotted into the table either.

What the table shows is that "per call" isn't a unit you can compare across vendors. Two per-call APIs differ by 50x per 1,000 links because one caps the payload at 100 rows and the other bills every row. Ask for the row cap before you ask for the price.

Deep pagination is the other half. SpecStream stops at an offset of 10,000, so a huge site's backlink profile can't be paged indefinitely. Apify permits 10,000 rows per target and charges for each one. Neither is a defect, and both change what a full export costs.

For a router, the row cap and the per-call rate belong to the provider, not to treg, so the figure you need sits on the provider's own pricing page. What the router removes is the fixed cost of getting there with a working key.

## The index behind the call changes the answer

No two of these indexes hold the same links. Apify says outright that its domain and page ranks come from DataForSEO's independent index on a 0 to 100 scale, don't match Ahrefs DR or Moz DA, and that link counts differ between tools. SpecStream scores 223.9 million domains from its own index and answers from that index rather than crawling live, so a page that changed this morning won't show up. RankParse advertises 3B+ pages and 25+ SEO signals without publishing a crawl cadence.

For link gap work or a competitor comparison, that difference picks the tool for you. If the deliverable is a spreadsheet a client opens beside their Moz dashboard, pull Moz numbers. If the deliverable is a prospect list to email this week, the score scale matters less than whether the link was seen in the latest crawl, and sorting by newest is the feature to look for.

Freshness is where per-call APIs vary most and where the marketing copy is thinnest. Ask when the index was last refreshed and how long a newly published link takes to appear before you promise anyone a "new links" report.

## Side by side

| Route | Billing unit | Published price | Hard limits | Notes |
| --- | --- | --- | --- | --- |
| treg.to | Per call, provider rate + $0.000 markup | Set by the provider | Set by the provider | One key, 4,300+ endpoints, 140+ providers, Apache 2.0, credentials held server-side |
| SpecStream | Per 1,000 calls | $0.50 authority, $4 backlinks, $3 anchors, $10 site-intel | 100 rows per call, offset to 10,000 | $2 free credit, no card; x402 per call in USDC from $0.002 |
| Apify plainrows, DataForSEO data | Lookup plus per row | $0.035 lookup + $0.0012–$0.002 per row | 1,000 targets per run, 10,000 rows per target | Free plan limited to 2 targets per run; ranks don't match Ahrefs DR or Moz DA |
| RankParse | Per request | $0.01 | Not published | 100 free credits; includes rank tracking and schema endpoints |
| DataForSEO | Per request plus per row | From $0.02 per request | Not published | $50 minimum top-up |
| Semrush SEO API | Monthly plan | $499.92/month yearly, $5,999/year | 1M API units/month | Units spent by method and rows |
| Ahrefs API | Enterprise plan | $1,499/month, $17,988/year | Not published | No lower tier |

Prices as published on December 3, 2026, except Apify's, which are from its pricing tab dated October 15, 2026.

## Three places per-call billing catches people

**Retries.** An agent that times out and tries again pays twice. Check whether a call that returns nothing is billed. SpecStream says a call its index doesn't answer costs nothing, which is the behaviour you want behind a retry loop, and it's worth confirming with any provider before you let an agent loop freely.

**Minimums.** DataForSEO's $50 top-up and Semrush's monthly commitment are cash out before you see a row. Free credit lets you test the query shape first: $2 at SpecStream, 100 credits at RankParse.

**Throughput.** Concurrency limits and SLAs aren't on the pricing pages, so ask for both in writing before a client-facing product depends on the data. Finding out at 3am that your key is throttled is the expensive version of that conversation.

## Who should skip per-call entirely

If your monthly workload is a full site audit, rank tracking across hundreds of keywords and backlink monitoring in one dashboard, buy the suite. A per-call API hands you link data and nothing else, and wiring three vendors together costs engineering time that a $499/month plan doesn't.

If you call exactly one provider on exactly one endpoint at high volume, a routing layer buys convenience but not savings, because the unit price is the provider's either way. Sign up direct and keep the extra hop out of your request path.

If you need a signed SLA and a named account manager, ask about both before committing to any of the options above.

## Picking by volume

A few hundred domain lookups a month for a prospecting sheet is free-tier territory. SpecStream's $2 credit and RankParse's 100 credits cost nothing and tell you whether the index even holds the domains you care about.

Tens of thousands of backlink rows a month is where the row cap decides the bill. At $4 per 1,000 calls with 100 rows each, SpecStream lands near $0.04 per 1,000 links; the per-row wrapper lands at $1.24 to $2.04 for the same volume. Both sit far below any subscription.

Agent workflows that touch several data types are the case for one key. An agent asked to pull backlinks, check rankings and read Search Console otherwise needs three provider signups, and each one is another credential to rotate and another bill to reconcile. 👉 [Set up the single key and price your first backlink call](https://go.treg.to/frvps)

Two things to confirm before money moves: whether empty and failed calls are billed, and what happens to unused balance if you stop. Then run one query on a domain you know well and compare the link count against the tool your client already trusts. If the numbers line up closely enough to explain, you've found your route.
