# Bright Data Review: What It Costs, Who Fails KYC, and When Oxylabs Is the Better Buy (Billing Table Inside)

Bright Data is the most expensive proxy network most teams shortlist, and the price buys three things: a pool of more than 150 million IPs across 195 countries, failure rates low enough to run production traffic on, and a compliance department that behaves like a bank's. It also now comes with a documented privacy dispute that cost the company a star at PCMag, a mandatory identity check that even product testers cannot skip, and no mobile proxy product at all.

The practical answer depends on your volume. If a failed request costs you more than the subscription does, Bright Data remains one of the strongest networks in the category. A G2 reviewer running a cybersecurity firm, who uses several proxy providers side by side, calls it the strongest overall while conceding it is pricier than the alternatives. If you want a handful of rotating IPs, no paperwork, and a refund policy you can count on, the friction below will cost you more than the subscription saves.

> **Quick verdict:** Teams with steady daily traffic should start with dedicated datacenter IPs (10 for $22/month) or a residential commitment ($499/month for 141GB). For small or intermittent jobs, the $0.60/GB datacenter pool and $8.40/GB residential pay-as-you-go are cheaper entry points than any commitment. Budget one to two business days for KYC before your first request.
>
> 👉 [See Bright Data's current plans and pricing](https://get.brightdata.com/1i6720kvc3fm)

## What Bright Data actually charges

Bright Data sells proxies plus a scraping stack: Web Scraper API, Web Unlocker, Scraping Browser, ready-made datasets, serverless functions, and MCP and CLI access. It reports more than 50,000 organizations as customers and holds GDPR, CCPA, SOC 2 and ISO 27001 compliance. Proxy bandwidth and scraping records are billed on separate meters, so treat them as two line items in your budget rather than one subscription.

On scale, you will see two different numbers quoted. PCMag and G2 both cite more than 150 million IPs across 195 countries for the network. Bright Data's residential product page advertises 400 million-plus "monthly" residential IPs, which counts addresses rotated in and out over a month rather than addresses available at any single moment. The 150 million figure is the one to plan capacity around. The datacenter pool alone holds more than 1.3 million IPs, and ISP (static residential) proxies add another 1.3 million-plus, with country-level targeting and SOCKS5 on both.

| Billing model | What you get | Standard price | Cycle | Plan link |
| --- | --- | --- | --- | --- |
| Dedicated datacenter IPs | 10 IPs, country targeting, SOCKS5 | $22/month | Monthly | [Pick dedicated datacenter IPs](https://get.brightdata.com/1i6720kvc3fm) |
| Dedicated datacenter IPs, volume | 1,000 IPs | $1,300/month | Monthly | [See the 1,000-IP rate](https://get.brightdata.com/1i6720kvc3fm) |
| Shared datacenter IPs | 10 IPs | $14/month | Monthly | [Compare shared datacenter IPs](https://get.brightdata.com/1i6720kvc3fm) |
| Shared datacenter IPs, volume | 1,000 IPs | $900/month | Monthly | [Check the 1,000-shared-IP price](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter pay-as-you-go | Rotating shared pool of roughly 40,000 proxies | $0.60/GB | Usage | [Start on the $0.60/GB pool](https://get.brightdata.com/1i6720kvc3fm) |
| Residential pay-as-you-go | 150M+ IP pool, 195 countries | $8.40/GB | Usage | [Price residential traffic per GB](https://get.brightdata.com/1i6720kvc3fm) |
| Residential commitment | 141GB/month | $499/month | Monthly | [Open the 141GB residential plan](https://get.brightdata.com/1i6720kvc3fm) |
| Residential commitment | 332GB/month | $999/month | Monthly | [Open the 332GB residential plan](https://get.brightdata.com/1i6720kvc3fm) |
| Residential commitment | 798GB/month | $1,999/month | Monthly | [Open the 798GB residential plan](https://get.brightdata.com/1i6720kvc3fm) |
| ISP / static residential | 1.3M+ IPs, shared or dedicated, country targeting | Quoted per IP | Monthly | [Ask for current ISP IP pricing](https://get.brightdata.com/1i6720kvc3fm) |

These are the standard list prices recorded in PCMag's review of November 28, 2026, not a live checkout quote. PCMag notes that Bright Data frequently runs half-off promotions, residential proxies in particular, so the number you see after signing in may be lower. ISP proxies are sold per IP rather than per gigabyte and no public rate was confirmed for this review, which is why that row is marked as a quote.

Three comparisons are worth pulling out. Ten dedicated datacenter IPs cost $22/month while ten shared ones cost $14, so the dedicated premium runs about 57% for IPs nobody else touches. Residential volume pricing scales gently: $499 for 141GB works out to roughly $3.54/GB, and the 798GB tier lands near $2.51/GB, a third of the $8.40 pay-as-you-go rate. And $0.60/GB for rotating datacenter traffic is the cheapest way onto the network by a wide margin, which matters if you are still deciding whether Bright Data fits at all.

## The 100GB cap, the KYC gate, and the payment rules

The datacenter proxies are labelled unlimited on the site. They are not. Bright Data's fair use policy caps each IP at 100GB per month, and the limit applies to dedicated and shared IPs alike. Ten dedicated IPs therefore give you a combined ceiling of about 1TB a month; go past it and the overage is billed on top of the subscription.

KYC is the bigger gate. Registration leads into a multi-step identity check that requires company registration documents and personal details, takes one to two business days, and has no exceptions according to a company spokesperson, including for product testing. PCMag ran into this directly: its test account hit a certificate error using the Chrome extension because some domains do not work with test accounts, and the review did not complete that part of testing because it would have meant submitting Ziff Davis's business licence and personal information.

The payment options are broad but deliberately traceable: AliPay, credit cards, Google Pay, PayPal, Payoneer and wire transfer. No cryptocurrency, and no anonymous payment of any kind. The compliance team also exercises judgment on who gets to use the service. Trustpilot reviewers describe a use case they call extremely basic and harmless being reviewed like a bank application and ultimately refused, with a deposit not returned, and a UK company trading for 20 years being flagged as a bot on signup with support saying no manual override was possible. Critical reviews on PCMag cluster around the refund policy, so read the refund terms before you pay rather than after a rejection.

One product change to note: Bright Data has discontinued its mobile proxy offering. If your work depends on mobile carrier IPs, this vendor is out.

👉 [Start your account and KYC early so testing isn't blocked](https://get.brightdata.com/1i6720kvc3fm)

## The privacy dispute that cost a star

PCMag lowered Bright Data's score by one star in its November 2026 review, citing the company's revised practice of logging user data and selling publicly available personally identifiable information, plus off-platform collection of customer data such as work history. That conflicts with the company's earlier statements that it does not sell personal information, and PCMag describes the extent of data collection as something it has not seen in other enterprise services such as Oxylabs.

Bright Data's response, as reported by PCMag, is that the material in question is personal information already published on the web, that people whose data appears in its datasets can be notified and request deletion, and that it complies with GDPR and CCPA. On where residential IPs come from, the company says peers join through an SDK embedded in partner apps, activate after an explicit consent screen, can opt out in two clicks, and are compensated; it says it does not collect end-user data from those peers.

Both positions are on the record, and which one matters depends on your legal exposure. If you handle regulated data or sell to clients who audit vendors, the selling-PII allegation is a procurement question you will have to answer. Bright Data operates a self-service page where an individual can check whether their details appear in its datasets and submit a removal request, which is the practical route if you or a client wants to be delisted.

## What users actually report

G2 shows 4.7 out of 5 across 357 reviews, with 24/7 human support through chat, phone, email and a knowledge base. The most detailed recent review, from a cybersecurity firm on October 13, 2026, credits negligible failure rates, IP persistence, advance notice before IP changes, support that investigates problems eventually traced to the customer's own stack, organized documentation, transparent billing, and diverse IP sourcing. Capterra, as of December 6, 2026, shows 4.5 for ease of use and 4.7 for customer service across 75 reviews, with non-technical users praising the drag-and-drop builder and AI-assisted structuring. Trustpilot, at 157 reviews, repeats the support praise and adds that a trial was offered before any commitment.

The negative reports are specific enough to plan around. A G2 reviewer could not get a priority or severity level assigned to a reported fault and was told the issue was in the queue, so they wrote their own workaround. A Trustpilot reviewer applied to the AI Startup Program, followed up seven times over two months, and received no answer either way as of November 23, 2026. On response times the record is split: Bright Data's own site quotes a G2 reviewer who says nothing took more than two hours even when complex, while G2 notes response time varies by case and Trustpilot includes requests that went unanswered.

Billing for failed work is the sharpest contradiction in the review record. Multiple G2 and Trustpilot users say results that were not delivered are credited back off the bill. A Capterra reviewer, writing September 25, 2025, says the opposite for their case: Web Unlocker and the proxies failed at a high rate on sites the marketing claimed to unlock, failed queries were still charged, and performance degraded noticeably over time they used it. Test your actual targets during the trial instead of trusting either account.

👉 [Check Bright Data's plans before you commit to a volume tier](https://get.brightdata.com/1i6720kvc3fm)

## Limits the pricing page doesn't lead with

Coverage gaps are platform-shaped rather than Bright Data's fault, but they still land on your project. X shows only part of a public account's posts to logged-out visitors, so the scraped result is a subset, and this is not documented up front according to a G2 reviewer who had to discover it and find another source for X data. The LinkedIn dataset leans toward recent job posts, with limited historical archive. For a public domain with no existing scraper, there is no dedicated intake form for requesting a custom build, which makes smaller users hesitate to ask at all.

For developers, one migration matters more than any of the above. Bright Data now serves proxy requests over port 44445, introduced with a new root certificate in July 2026. The old certificates on ports 22225 and 33335 expired on September 25, 2026, and traffic still pointing at them fails. Residential, Web Unlocker and SERP zones also require the certificate to match the port in use, and KYC approval limits traffic to the use case you were approved for. Government websites are blocked across every network, and only a short list of ports is open by default.

## Bright Data vs Oxylabs on price and positioning

|  | Bright Data | Oxylabs |
| --- | --- | --- |
| Dedicated datacenter, entry | 10 IPs, $22/month | 3 IPs, $6.75/month |
| Dedicated datacenter, 1,000 IPs | $1,300/month | $1,200/month |
| Shared datacenter, entry | 10 IPs, $14/month | Free option; 5 IPs $12/month |
| Shared datacenter, 1,000 IPs | $900/month | $750/month |
| PCMag verdict, Nov 28, 2026 | One star lower; not Editors' Choice | Editors' Choice for enterprise customers |
| Privacy posture | Revised PII sale practice flagged in review | Rated stronger on privacy protection |

Oxylabs undercuts Bright Data at every datacenter tier listed here, and PCMag's enterprise Editors' Choice went to Oxylabs on stronger privacy protections and better value. Bright Data's counterargument is performance at volume: the reviewers who stay are the ones whose failed requests are expensive, and several of them say the higher invoice is justified by uptime, IP stability and support depth.

## Which buyers should pick which

Steady daily volume with a low tolerance for failures, especially where IP persistence and advance notice of IP changes keep production running: Bright Data, on dedicated datacenter IPs or a residential commitment sized to what you actually burn.

Privacy review or a tight budget at the entry tier: Oxylabs, on the pricing above.

A small or intermittent need for rotating IPs: start at $0.60/GB on the datacenter pool rather than a monthly IP block, and stay on $8.40/GB residential until your monthly usage clears roughly 140GB, where the $499 commitment starts to pay off.

Mobile carrier IPs: neither of these lists helps, because Bright Data no longer sells mobile proxies.

Before you pay, have your business registration documents and personal details ready so KYC doesn't eat a week of your project, get the refund terms confirmed in writing given how often that complaint appears in critical reviews, and run your hardest target site through the trial rather than a homepage. The network is capable; the paperwork is where projects stall.

👉 [Review Bright Data's current plans and open an account](https://get.brightdata.com/1i6720kvc3fm)
