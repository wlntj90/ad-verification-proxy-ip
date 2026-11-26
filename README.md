# Ad Verification Proxy: Pool or Residential-IP VPS, What Each Costs per GB, and Why Cloaked Ads Still Slip Through (Plans, Pricing Traps, Setup Checklist)

Most ad verification work runs on rotating residential IPs in the countries you actually buy media in, and the market rate in late 2026 is roughly **$0.60 to $1.60 per GB** for residential, **$1.50 to $3.50 per GB** for mobile. Mobile money is only justified for in-app placements and carrier-targeted campaigns; desktop display checks don't need it.

There is a fourth option that rarely appears in per-GB comparisons: renting a VPS that ships with a residential IP. SixtyNet sells one from **$25/month with 5 TB of traffic**, which works out to about **$0.005/GB**. That number is real, and so is the catch: you get a single static IP in one country, not a pool you can rotate across 195 markets. Which of the two you should buy depends entirely on what your verification job looks like.

> **Quick pick.** If your checks are US-centric and you run your own headless browser: **Residential-STARTER at $25/month (or $260/year)** gives you an AT&T Mobility residential IP plus 5 TB of traffic, enough for hundreds of thousands of page loads. If you need city-level targeting across twenty countries with a new IP per request, this is the wrong product and you should buy a per-GB pool instead.
> 👉 [Check SixtyNet's residential-IP plans and current stock](https://sixtynet.net/aff.php?aff=39)

## What SixtyNet actually sells

SixtyNet is a VPS host, not a proxy network. The residential line is a virtual server on AMD EPYC hardware whose outbound IP sits on AT&T Mobility residential ranges, so traffic leaving it looks like a home broadband connection in the United States rather than a datacenter. One box, one IP, billed monthly or annually.

Two things follow from that architecture. First, your geographic coverage equals one country: there is no Jakarta carrier or Manchester broadband option here. Second, the IP stays the same for the life of the server, which is either exactly what you want (following a click path through five redirects) or exactly what you don't (repeated visits to the same publisher getting fingerprinted).

Every residential plan closes **inbound ports 80 and 443** as an IP risk-control measure. That blocks hosting a public website or running a proxy listener on the standard web ports. Outbound HTTP and HTTPS checks are unaffected, so a verifier that connects out to ad servers and landing pages on 443 works normally; you just run your listener on a high port.

Here is the full current lineup.

| Plan | CPU / RAM / SSD | Traffic | Price | Notes | Order |
| --- | --- | --- | --- | --- | --- |
| Residential-STARTER | 2 core / 2 GB / 40 GB NVMe | 5 TB | $25/mo · $260/yr | AT&T Mobility residential IP; 80/443 closed | [ Order](https://sixtynet.net/aff.php?aff=39) |
| Residential-MICRO | 4 core / 4 GB / 80 GB NVMe | 10 TB | $45/mo · $460/yr | Same | [ Order](https://sixtynet.net/aff.php?aff=39) |
| Residential-MEDIUM | 8 core / 8 GB / 160 GB NVMe | 20 TB | $85/mo · $860/yr | Same | [ Order](https://sixtynet.net/aff.php?aff=39) |
| Residential-LARGE | 16 core / 16 GB / 320 GB NVMe | 40 TB | $165/mo · $1,660/yr | Same | [ Order](https://sixtynet.net/aff.php?aff=39) |
| IRVINE-PRO-STARTER | 2 core / 2 GB / 40 GB NVMe | 5 TB | $350/yr (list $420) | Residential IP + AS9929; inbound locked to whitelist; refunds to site balance | [ Order](https://sixtynet.net/aff.php?aff=39) |
| IRVINE-PRO-MICRO | 4 core / 4 GB / 80 GB NVMe | 10 TB | $550/yr (list $660) | Same | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-STARTER | 2 core / 2 GB / 40 GB NVMe | 5 TB | $200/yr (list $240) | Datacenter IP, DDoS protected | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 core / 4 GB / 80 GB NVMe | 10 TB | $400/yr (list $480) | Same | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 core / 8 GB / 160 GB NVMe | 20 TB | $800/yr (list $960) | Same | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 core / 16 GB / 320 GB NVMe | 40 TB | $1,600/yr (list $1,920) | Same | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-500G | 4 core / 4 GB / 500 GB RAID 10 | 10 TB | $400/yr (list $480) | Datacenter, storage-heavy | [ Order](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-1TB | 8 core / 8 GB / 1 TB RAID 10 | 15 TB | $700/yr (list $840) | Same | [ Order](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | Specs not shown on the price page | Not listed | $2,500/yr (list $3,000) | AS9929, BGP session, 95th-percentile billing | [ Order](https://sixtynet.net/aff.php?aff=39) |

Monthly figures come from the cart page; annual figures from the hosting price page, which lists annual savings of 13–16% on the residential line. Annual billing works out to $21.67/month on the starter plan, and the LAX and IRVINE-PRO lines are only quoted annually.

A separate Mobile VPS line with dynamic mobile IPs and a 50 GB high-speed data allowance also exists. Its price isn't published on the same page as the residential lineup, and 50 GB is a small budget for continuous in-app checks, so confirm the current rate before you plan around it.

## Why a check from your office proves nothing

Ad fraud runs on cloaking: the clean creative and the working landing page are served to anyone who looks like a verification service, a datacenter, or the advertiser's own office, while everyone else gets something different. The same script that hides a malicious redirect from your desktop also hides it from a hosting IP, because a hosting IP is trivially classified as non-human traffic. What comes back is not the ad. It is a substitute: no ad at all, cheaper fill, or a sanitised page that renders perfectly and proves nothing.

Geography compounds it. Campaigns are targeted by location, device, network and time of day, and what gets served changes with every one of those variables. One office, one corporate connection, one version of the truth. A campaign that is broken in Chicago, or that only breaks on a specific carrier's mobile network, will pass every check you run from the same desk.

Mobile is its own problem. In-app and mobile web creatives are frequently different from desktop, and a mobile campaign routed through a desktop browser on a fixed line is not a test of anything. Real 4G or 5G carrier IPs are the only way to reproduce what a user on that network sees.

## Which IP type for which check

Rotating residential covers the standard cases: geographic and creative verification, landing page QA, and large placement sweeps where you need a different consumer-looking IP for each check. If you buy across many countries, this is the default purchase.

Rotating mobile (4G/5G) is for in-app, mobile web and campaigns targeted by carrier or ISP. It costs two to three times residential and there is no reason to pay it for desktop display work.

Static ISP or static residential suits scheduled re-checks and test accounts that must keep one identity, or integrations where a partner whitelists your address. Per-IP pricing makes this cheap: one provider quotes static datacenter at $1/IP/month and static ISP at $2/IP/month.

Datacenter is where published advice contradicts itself, and the contradiction is worth resolving properly. An older writeup from ProxyEmpire (page dated 2021) argues datacenter proxies are unreliable for verification because ad servers and cloaking scripts treat them differently from real users. PSB Proxy, publishing on 4 November 2026, assigns datacenter proxies to "a large number of independent checks when speed and traffic cost matter."

Both positions hold within their scope. Datacenter is fine for pulling public ad libraries at volume, checking whether a landing page resolves, or running a hundred thousand link checks where the question is "does this URL return 200 and the right title." Datacenter is the wrong instrument for the question "what does a real user in this ZIP code see," because that question is precisely the one cloaking scripts answer with a sanitised page. The newer guidance is better only because it splits the task rather than the IP type. SixtyNet's LAX line is datacenter IP, which puts it in the bulk-pull category, not the customer-view category.

## Setup details that decide whether your data is right

**Match targeting to the campaign, not to the country.** If a campaign is bought at city or ZIP level, set the proxy to that city or ZIP. If it's bought on a carrier or ASN, target the same network. Country-level checks miss most of the problems that actually cost money, because a national IP geolocates to a place nobody bought.

**Use a sticky session for the click path.** From the ad impression through every redirect to the final landing page, keep one IP. A new IP mid-chain can change the route or trip a fraud check, and you end up documenting an artefact of your own tooling. One provider's documentation sets session TTL from 1 to 1,000 minutes but recommends staying under 30, which is a sane ceiling for a click path.

**Rotate per request when you're sweeping.** For a large placement list, a new IP per request plus rate control that the site can absorb. Hitting one publisher with hundreds of requests from a single IP is how verification traffic gets blocked.

**Render the page.** Most ad slots are filled by JavaScript. A plain HTTP request returns a skeleton and tells you nothing about which creative was served. Drive a real or headless browser (Puppeteer, Playwright) through the proxy and wait for the ad frame.

**Keep four pieces of evidence per check:** a screenshot, the final URL, the redirect chain, and a timestamp plus the proxy location used. That bundle is what a network, publisher or affiliate manager asks for when you dispute a placement, and it is the only thing that turns a suspicion into a clawback.

SixtyNet's residential VPS is a reasonable place to run that stack from: install the headless browser on the box, and every outbound request carries the AT&T Mobility IP with no proxy client to configure on your own machine.
👉 [Get a residential-IP box to run the checker on](https://sixtynet.net/aff.php?aff=39)

## The real cost per GB: four billing models, one trap

Headline "from" prices hide which tier they belong to. PSB Proxy's rates, published 4 November 2026, apply to the **10,000 GB package**: $0.50/GB datacenter, $0.60/GB residential, $1.50/GB mobile. Buy 50 GB and you will pay multiples of those numbers. Minosphere's page dated 5 October 2026 quotes residential from $1.60/GB and mobile from $3.50/GB without stating the qualifying volume.

| Provider | Residential | Mobile | Other pricing | Page date |
| --- | --- | --- | --- | --- |
| VeritasProxy | from $0.99/GB | $1.50/GB | "Unlimited" residential at $5/hour | Undated |
| Minosphere | from $1.60/GB | from $3.50/GB | Datacenter from $0.54/GB | 5 Oct 2026 |
| PSB Proxy | from $0.60/GB at 10,000 GB | from $1.50/GB at 10,000 GB | Static DC $1/IP/mo; static ISP $2/IP/mo | 4 Nov 2026 |
| ProxyEmpire | Tiered per-GB table | Tiered per-GB table | Datacenter $0.35/GB | 7 Aug 2021, historical only |

That $5/hour "unlimited" figure is a different meter entirely. Five hours costs $25 whether you push 2 GB or 200 GB, so the comparison only works if you know your hourly throughput.

SixtyNet's model is a fourth kind: flat monthly for a machine, with traffic measured against a 5 TB allowance. At $25/month, 5 TB works out to roughly $0.005/GB, and 5 TB at Minosphere's $1.60/GB would bill about $8,192. Even against PSB's 10,000 GB tier, the same volume would run $3,000.

Three qualifications keep that from being a free lunch. You get one IP, so IP reputation is a shared fate across all your checks. Coverage is the United States, so multi-market verification still needs a pool. And throughput is bounded by a 2-core box and a 2 Gbps premium network, not by a provider-side proxy cluster. If you need 200 GB/month across six countries, buy the pool; if you need 3 TB/month of US checks that must look residential, the arithmetic is not close.

## Limits and rules that live in the fine print

Verification tooling is for checking your own campaigns. PSB Proxy's responsible-use terms prohibit artificial impressions and clicks, and ProxyEmpire's page states the same line plainly: built for verification, not for fake traffic. Generating clicks, installs or impressions through a proxy is ad fraud with extra steps, and it will get accounts terminated.

Platform terms still apply when you verify. Ad networks and publishers set technical restrictions on automated access and rate, and GDPR-style data rules apply to anything you capture. Keep request rates modest enough that you look like a visitor, not a scraper.

Port restrictions bite in ways buyers don't expect. Some providers restrict default outbound ports and require KYC before enabling high-risk site categories; SixtyNet closes inbound 80/443 on all residential plans. Plan your listener and your whitelisting around that before you deploy, not after.

## Before you order

Two things to confirm on the checkout page, because both change what you're buying. First, stock: the residential cart has recently shown 0 available on each plan, so inventory on the AT&T Mobility line is limited and worth verifying before you build a workflow around it. Second, payment method and refund terms: card payments have been listed as suspended for fraud prevention, and the money-back window is short at 3 days, with IRVINE-PRO refunds issued as site balance rather than cash. Annual billing makes the per-month number look better and locks you in longer, which matters when the window is that narrow.

The decision rule, condensed:

- US checks, high volume, you run your own browser: Residential-STARTER at $25/month. If you're rendering several sites in parallel, MICRO at $45 buys the extra cores.
- Need the box locked down and only reachable from whitelisted addresses: IRVINE-PRO, annual only.
- Pulling public ad libraries or resolving links at volume, where IP reputation doesn't affect the answer: LAX, datacenter IP.
- Multi-country, city or ZIP targeting, in-app carrier checks: a per-GB pool, not this.

👉 [Start with the $25/month residential-IP plan and confirm stock](https://sixtynet.net/aff.php?aff=39)
