# ScraperAPI Geotargeting Complete Guide: How It Works, Which Plan Unlocks Full Country Access, Standard vs. Premium Geo Explained — Plus Real Credit Costs, Code Examples, and Every Plan Compared

You're scraping Amazon prices across five European markets. Your script runs clean, your requests go through, and the data comes back. The problem: every single price is in US dollars, every product page is showing US-only shipping, and your French competitor listing doesn't even appear. That's not a proxy failure — that's a geotargeting problem. And it's exactly what ScraperAPI's geotargeting feature is built to fix.

This guide covers everything that actually matters about **ScraperAPI geotargeting**: how the `country_code` parameter works under the hood, what the real difference is between Standard Geo and Premium Geo, which plan you need for which countries, how to avoid burning through credits accidentally, and a full breakdown of every current plan with pricing and purchase links.

---

**Why Websites Serve Different Content by Location**

Before getting into the implementation, it's worth understanding why geotargeting matters in the first place — because the answer shapes every decision you'll make about which plan you need.

Most production websites at scale don't serve a single universal version of their content. They detect the geographic location of each incoming request — usually via the IP address — and customize what they return. An e-commerce platform shows localized currency, shipping options, and product availability. Google Search returns completely different organic rankings for the same query in different countries. A travel booking site shows different prices depending on whether the request appears to come from London, São Paulo, or Bangkok. A news portal surfaces regional headlines.

When you're scraping without geotargeting, every request looks like it's coming from wherever your server is hosted. If that's a data center in Virginia, every target website sees a Virginia IP and responds accordingly — US pricing, US search results, US content. That's fine for US-focused data collection. For everything else, you're getting a distorted picture.

**ScraperAPI geotargeting** routes your requests through proxy IPs located in your specified country. From the target website's perspective, the request looks like a real local user visiting from that country. The content returned reflects what that local user would actually see.

The use cases where this matters most are consistent across industries:

- **Price intelligence** — Monitoring product prices as they appear in Germany, Japan, or Brazil independently rather than seeing a single US-facing price
- **SERP tracking** — Capturing keyword rankings for `google.co.uk`, `google.de`, or `google.co.jp` rather than google.com results
- **Market research** — Understanding how products, competitors, and brand presence look in different regional markets
- **Ad verification** — Checking how display ads and promotional content appear to audiences in specific countries
- **Travel and hospitality data** — Monitoring airfares and hotel rates that vary by the booking location, not just the destination

---

**How ScraperAPI Geotargeting Actually Works: The `country_code` Parameter**

The implementation is deliberately straightforward. When you make a request through ScraperAPI, you add a `country_code` parameter set to the two-letter ISO code of the country you want to appear to be requesting from. ScraperAPI's infrastructure routes that request through a proxy IP from that country automatically.

Here's what a basic geotargeted request looks like in Python:

python
import requests

api_key = 'YOUR_API_KEY'
target_url = 'https://www.amazon.de/dp/B08N5LNQCX'

request_url = (
    f'https://api.scraperapi.com?'
    f'api_key={api_key}'
    f'&country_code=de'
    f'&url={target_url}'
)

response = requests.get(request_url)
print(response.text)


That `country_code=de` tells ScraperAPI to route the request through a German IP. The Amazon page returned shows German pricing, German shipping options, German customer reviews sorted by regional relevance — exactly what a user browsing from Germany sees.

Here's the part that surprises most people: **the `country_code` parameter itself costs zero extra credits**. It's essentially a free addition on top of whatever base request type you're running. A 1-credit standard request with `country_code=de` still costs 1 credit. A 10-credit JavaScript-rendered request with `country_code=jp` still costs 10 credits. The routing is included in the base cost.

That said, *which* countries you can target depends entirely on your plan tier — and this is where it gets more nuanced.

---

**Standard Geo vs. Premium Geo: Understanding the Two Tiers**

ScraperAPI divides its geotargeting into two distinct tiers, and understanding the difference saves you both money and frustration.

**Standard Geo** provides access to 60+ countries using a mix of datacenter and residential proxies from the most commonly requested locations. These are the stable, well-supported country codes that cover the vast majority of commercial scraping use cases. Standard Geo access starts at the Business plan.

**Hobby and Startup plans** are limited to only two options:
- `us` — United States
- `eu` — Europe (regional, not country-specific)

This is a hard limitation. If you're on a Hobby plan and want to target Germany specifically, you can't do it — you get a European IP, but you don't control which European country. For many use cases, that's a dealbreaker. German-specific Amazon data is genuinely different from French-specific Amazon data, even though both are "EU."

**Premium Geo** extends Standard Geo with Residential and Mobile proxies from 150+ additional countries — locations that are either less commonly requested or require residential-quality IPs for reliable access. Countries like Bolivia, Cambodia, Bermuda, Sri Lanka, Zimbabwe, and hundreds of others fall into this tier.

To use Premium Geo, you add both `country_code` and `premium=true` to your request:

python
request_url = (
    f'https://api.scraperapi.com?'
    f'api_key={api_key}'
    f'&country_code=lk'
    f'&premium=true'
    f'&url={target_url}'
)


Unlike the standard `country_code` parameter, `premium=true` does carry a credit cost — it applies a 10× multiplier to the request. So a base 1-credit request becomes 10 credits, and a 10-credit JavaScript-rendered request becomes 25 credits when combined with `premium=true` (the combined rate for `premium=true` + `render=true` is 25 credits, not 20 — the non-linear stacking is a documented behavior worth knowing before you run a batch job).

Premium Geo is available on Business plan and above.

---

**Standard Geo: The Full Country List**

For Business plan users and above, these are the countries available via Standard Geo (using the exact `country_code` values to pass in the API):

| Region | Countries Available |
| --- | --- |
| **North America** | `us` United States, `ca` Canada, `mx` Mexico |
| **Europe** | `uk` United Kingdom, `de` Germany, `fr` France, `es` Spain, `it` Italy, `nl` Netherlands, `pl` Poland, `pt` Portugal, `at` Austria, `be` Belgium, `ch` Switzerland, `se` Sweden, `no` Norway, `dk` Denmark, `fi` Finland, `gr` Greece, `ro` Romania, `cz` Czechia, `hu` Hungary, `sk` Slovakia, `bg` Bulgaria, `hr` Croatia, `lt` Lithuania, `lv` Latvia, `ee` Estonia, `si` Slovenia, `cy` Cyprus, `mt` Malta, `is` Iceland, `li` Liechtenstein, `ie` Ireland, `ua` Ukraine |
| **Asia-Pacific** | `jp` Japan, `kr` South Korea, `au` Australia, `sg` Singapore, `hk` Hong Kong, `tw` Taiwan, `in` India, `id` Indonesia, `my` Malaysia, `ph` Philippines, `th` Thailand, `vn` Vietnam, `nz` New Zealand, `cn` China, `bd` Bangladesh, `pk` Pakistan |
| **Middle East** | `ae` UAE, `sa` Saudi Arabia, `il` Israel, `eg` Egypt, `jo` Jordan |
| **Latin America** | `br` Brazil, `ar` Argentina, `cl` Chile, `co` Colombia, `pe` Peru, `ec` Ecuador, `ve` Venezuela, `pa` Panama |
| **Africa** | `za` South Africa, `ng` Nigeria, `ke` Kenya |

There's also a specialized **Amazon ZIP Code geotargeting** feature that lets you target specific US ZIP codes — useful for hyperlocal e-commerce data like location-specific pricing and delivery timeframes on Amazon.

---

**Real-World Use Case: Country-Level SERP Tracking That Actually Works**

Here's a concrete scenario where geotargeting makes or breaks a project. Say you're running SEO for a European SaaS company and need to track keyword rankings in four markets — UK, Germany, France, and Spain — on a weekly basis.

Without geotargeting, all your Google SERP requests come from the same IP location, and you're getting whatever results Google serves to that location. With ScraperAPI geotargeting, you run the same keyword queries four times, each with a different `country_code`. You get four genuinely distinct SERP snapshots — `google.co.uk`, `google.de`, `google.fr`, `google.es` — reflecting what real users in each country actually see.

The implementation is minimal. The same Python function, called four times with a different `country_code` parameter, returns four completely independent datasets. No separate proxy subscriptions, no IP management, no per-country infrastructure. Just one API with a two-letter parameter change.

The cost calculation for this case: Google SERPs cost 25 credits per request (domain-based pricing, applied automatically). Four countries, weekly tracking of 50 keywords each = 4 × 50 × 4 weeks = 800 SERP requests per month × 25 credits = 20,000 credits per month. On a Business plan with 3 million credits, this is a rounding error.

---

**The Credit Math: What Geotargeting Really Costs You**

The `country_code` parameter is free. But the features you'll realistically need alongside it aren't always free. Understanding the credit multiplier system before you commit to a plan is the single most important thing this guide can tell you.

ScraperAPI applies credit multipliers based on both the target domain and the feature flags you enable:

| Request Type | Credits per Request |
| --- | --- |
| Standard request (simple HTML) | 1 |
| `render=true` (JavaScript rendering) | 10 |
| `premium=true` (Premium proxy) | 10 |
| `screenshot=true` | 10 |
| `premium=true` + `render=true` combined | 25 |
| `ultra_premium=true` | 30 |
| `ultra_premium=true` + `render=true` combined | 75 |

Domain-based pricing, applied automatically regardless of parameters:

| Target Domain | Credits per Request |
| --- | --- |
| Standard websites | 1 |
| Amazon | 5 |
| Google / Bing SERP | 25 |
| LinkedIn | 30 |

The `country_code` parameter itself: **0 extra credits**.

The practical implication: a geotargeted request to a simple news site costs exactly 1 credit. A geotargeted JavaScript-rendered request to the same site costs 10. A geotargeted Premium Geo request to that same site costs 10 (for `premium=true`). Add JavaScript rendering to the Premium Geo request and it's 25 — not 20, because `premium=true` + `render=true` is billed at the combined rate of 25.

Before you select a plan, do this calculation with your actual use case:

1. What's the base domain cost of your target sites?
2. Do your targets require JavaScript rendering to return useful content?
3. Do your targets block datacenter proxies, requiring `premium=true`?
4. Multiply your monthly request volume by the combined credit cost.
5. Find the plan that covers that number.

A Business plan advertising 3 million credits delivers only 40,000 SERP requests if you're scraping Google (25 credits each). Know this before you sign up.

---

**Full ScraperAPI Plan Comparison: Pricing, Credits, Geotargeting Access**

Every current plan, nothing omitted. Annual pricing reflects the 10% discount applied to monthly rates.

| Plan | Monthly Price | Annual (per mo) | API Credits | Concurrent Threads | Geotargeting | Pay-As-You-Go | Purchase |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | 1,000/mo | 5 | US & EU only | No | [ Start for Free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | ~$44/mo | 100,000 | 20 | US & EU only | No | [ Get Hobby Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | ~$134/mo | 1,000,000 | 50 | US & EU only | No | [ Get Startup Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | ~$269/mo | 3,000,000 | 100 | Global (60+ Standard Geo + 150+ Premium Geo) | No | [ Get Business Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** | $475/mo | ~$427/mo | 5,000,000 | 200 | Global + PAYG overage | Yes | [ Get Scaling Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/mo | ~$877/mo | 10,500,000 | 300 | Global + PAYG + Priority support | Yes | [ Get Professional Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | ~$1,777/mo | 21,500,000 | 500 | Global + PAYG + Priority routing | Yes | [ Get Advanced Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22M+ | 500+ | Global + Dedicated support + Slack + PAYG | Yes | [ Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

**Key things to notice in this table:**

**The Business plan at $299/month is the minimum for real geotargeting.** If your use case requires targeting specific countries beyond the US and EU — even major markets like Germany, Japan, or Brazil — Hobby and Startup simply don't support it. There's no partial access or workaround; those country codes return errors on lower tiers.

**Pay-As-You-Go availability changes the game at the Scaling tier.** On Hobby, Startup, and Business, if you exhaust your monthly credits before the billing cycle ends, you're locked out. No overage option — you either upgrade your plan or wait for renewal. From the Scaling plan upward, you can continue running with PAYG credits at a fixed per-credit rate.

**Annual billing saves 10% on all paid plans.** If you know you'll use the service for a year, that's real money — the Business plan drops from $299 to roughly $269 per month, saving about $360 annually.

**Credits do not roll over.** Unused credits expire at the end of each billing cycle with no accumulation. If your usage is seasonal or inconsistent, factor this into your plan selection.

---

**Combining Geotargeting with Other ScraperAPI Features**

The `country_code` parameter works alongside every other ScraperAPI feature without conflict. Some common combinations and their real credit costs:

**Geotargeting + JavaScript rendering** (`country_code=de&render=true`): 10 credits per request. Use this for JS-heavy sites — SPAs, dynamically loaded content, sites that don't return useful HTML without a browser render — while appearing to be a local German user.

**Geotargeting + Premium proxy** (`country_code=jp&premium=true`): 10 credits per request. Uses residential or mobile IPs from Japan instead of datacenter IPs — more reliable for sites that detect and block datacenter traffic.

**Geotargeting + Premium proxy + JavaScript rendering** (`country_code=fr&premium=true&render=true`): 25 credits per request. The highest-reliability combination for well-protected, JavaScript-heavy sites in a specific country. This is the configuration to reach for when standard datacenter geotargeting fails.

**Geotargeting with Async requests**: ScraperAPI's asynchronous service supports the `country_code` parameter. The async endpoint (`https://async.scraperapi.com/jobs`) lets you fire bulk requests and collect results via webhook — useful for large-scale geotargeted data collection where you don't need to wait on each individual response.

**Geotargeting with Proxy Mode**: If you're integrating ScraperAPI as a traditional HTTP proxy rather than calling the API directly, geotargeting still works. You encode the country code into the proxy username:


proxy-server.scraperapi.com:8001
username: scraperapi.country_code=de
password: YOUR_API_KEY


---

**Who Should Upgrade to Business for Geotargeting — And Who Might Not Need To**

The Business plan is the right call if:

- Your data collection involves markets outside the US and EU (Japan, Brazil, Germany specifically, Australia, any other country-level target)
- You're doing SERP tracking across multiple national Google indexes
- Your e-commerce price intelligence covers more than two regions
- You need residential IPs (Premium Geo) for any market

You might not need the Business upgrade if:

- Your only geotargeting need is US vs. European pricing in aggregate — the Startup plan's `eu` code is sufficient for that
- You're doing US-only scraping at high volume — Startup's 1 million credits at $149 is significantly more cost-efficient per credit than Business at $299
- Your target sites don't require country-level precision (you care about "European" pricing, not "German" pricing specifically)

> "ScraperAPI was extremely easy to use out of the box. We are able to get around website blocks easily." — Verified Trustpilot review

The Capterra ease-of-use rating is 4.9/5 across 62 reviews — that's not marketing copy, it reflects a genuine user experience. The API really is that simple to integrate. The friction isn't the implementation; it's the pricing calculus before you get there.

---

**Practical Tips for Geotargeting Without Burning Through Credits**

A few things that make the actual experience smoother:

**Test on the free trial first.** The 7-day trial with 5,000 credits doesn't require a credit card. Use it to test your specific target sites with the exact country codes you need. Check whether your targets actually need `premium=true` or whether standard datacenter geotargeting works fine — this one check alone can dramatically change your cost projection.

**Use the `urlcost` endpoint before batch runs.** Hit `https://api.scraperapi.com/account/urlcost?api_key=YOUR_KEY&url=YOUR_TARGET&render=true` to see exactly how many credits a specific request configuration will cost. Do this before you launch any large-scale job.

**Check the `sa-credit-cost` response header.** Every API response includes this header showing the actual credit cost for that request. Log it during your initial testing runs to build a real picture of your per-request consumption rate.

**Standard Geo before Premium Geo.** Many target sites work perfectly well with datacenter proxies. Premium Geo (residential/mobile IPs) is most valuable for sites that specifically detect and block datacenter traffic. Test standard geotargeting first; escalate to `premium=true` only when you consistently hit blocks.

**Set a credit spend cap in the dashboard.** ScraperAPI lets you limit your API credit expenditure from the billing settings. If you're running automated jobs, this prevents runaway costs from an unexpected multiplier or a loop bug.

---

**Where ScraperAPI Geotargeting Performs Well and Where It Doesn't**

Based on independent benchmarks (Scrapeway, April 2026) combined with documentation and user reviews, here's an honest breakdown:

**Strong performance with geotargeting:**
- Amazon (98% success rate) — the structured data endpoints for Amazon return parsed JSON with 18+ fields, supports 21 regional marketplaces
- Zillow (100% success rate) — genuinely excellent for real estate data collection
- Etsy (99% success rate)
- Google SERP (strong, 25 credits per request)
- Walmart (93% success rate)

**Weak or zero performance (geotargeting doesn't help if the underlying scraping fails):**
- Instagram — 0% success rate in independent testing
- Twitter/X — 0% success rate
- Booking.com — 0% success rate
- Realtor.com — 12% success rate

The honest framing: ScraperAPI's geotargeting infrastructure is solid, but geotargeting is a routing feature, not an anti-bot feature. If a target site completely blocks ScraperAPI's proxy pool regardless of geographic origin, adding `country_code` won't fix it. The tool excels at e-commerce, real estate, and search engine data — and that's where geotargeted scraping is most commonly needed.

---

**Getting Started with ScraperAPI Geotargeting Today**

The actual setup from zero to a working geotargeted request is genuinely quick:

1. Start the free trial — no credit card required, 5,000 credits for 7 days. [👉 Sign up here](https://www.scraperapi.com/?fp_ref=coupons)
2. Grab your API key from the dashboard.
3. Make a test request with `country_code` set to your target country.
4. Check the `sa-credit-cost` response header to verify the per-request cost.
5. Test both with and without `premium=true` to see whether residential IPs are necessary for your targets.
6. Run the monthly credit math based on your actual usage pattern, then select the plan that fits.

If your use case requires country-level targeting beyond US and EU, the Business plan is where global geotargeting starts. Annual billing knocks 10% off the monthly rate — worth clicking if you're committing to the year.

[👉 Start Your Free ScraperAPI Trial](https://www.scraperapi.com/?fp_ref=coupons) — 5,000 credits, no card, 7 days to test your exact targets with your exact country codes.

---

**Frequently Asked Questions About ScraperAPI Geotargeting**

**Does adding `country_code` cost extra credits?**

No. The `country_code` parameter itself adds zero extra credits. The only cost increase comes from other parameters you might need alongside it — `premium=true` (10× multiplier) for residential IPs, or `render=true` (10× multiplier) for JavaScript rendering. Standard geotargeting with just `country_code` is effectively a free feature on top of your base request type.

**Which plans support country-level geotargeting?**

The Free, Hobby, and Startup plans support only `us` (United States) and `eu` (Europe — regional, not country-specific). Full Standard Geo access — 60+ specific countries including Germany, Japan, Brazil, Australia, and others — starts at the Business plan ($299/month). Premium Geo (150+ additional countries via residential/mobile IPs) also starts at Business.

**What is the difference between Standard Geo and Premium Geo?**

Standard Geo uses datacenter and residential proxies from commonly requested countries and is included with Business plan and above. Premium Geo uses specifically Residential and Mobile proxy IPs for less commonly available locations. To activate Premium Geo, add `premium=true` alongside your `country_code` — this applies a 10× credit multiplier to the request.

**Can I target specific cities or states, not just countries?**

Country-level targeting is the standard option. The one exception is Amazon US, which supports ZIP code-level geotargeting for granular regional pricing and delivery availability data within the United States.

**Does geotargeting work with the async API and proxy mode?**

Yes — the `country_code` parameter works across all three integration methods. In proxy mode, you encode it into the proxy username: `scraperapi.country_code=de:YOUR_API_KEY@proxy-server.scraperapi.com:8001`. In the async API, it's passed as part of the JSON payload.

**What happens when I run out of credits mid-month?**

On Hobby, Startup, and Business plans, you're locked out until renewal — there's no Pay-As-You-Go overage option on these tiers. Starting with the Scaling plan ($475/month), you can continue using the API on a per-credit PAYG rate when your monthly allowance runs out. Professional and Advanced plans also include PAYG.

---

The bottom line on ScraperAPI geotargeting: it's one of the simpler implementations in the scraping API space to actually use — one parameter, zero extra credit cost, solid country coverage at the Business tier. The main thing to plan around is that full global access requires at least the $299/month Business plan, Premium Geo adds a 10× multiplier per request, and the credits-consumed-vs-requests-made math deserves attention before you commit. Test your exact use case on the free trial, run the numbers, and then make the call.

[👉 Explore ScraperAPI Plans and Start Free](https://www.scraperapi.com/?fp_ref=coupons)
