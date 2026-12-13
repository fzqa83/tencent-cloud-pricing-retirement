# po0.io pricing: what each Tencent Cloud plan costs, how much sbbbbb really saves, and why this lineup is being retired (full plan table)

PO0's Tencent Cloud Hong Kong T1 plans run from ¥59.99 to ¥189.99 a month; the Guangzhou BGP line starts at ¥147.89. Those are the sticker prices, and they are still the prices today. The thing that should decide your timing is a notice the operator published on 4 December 2026: the current models are officially end-of-life, only a small amount of stock remains, nothing gets restocked once it sells out, and the plans that replace them will cost more.

Below is the full list the store shows right now, the three plans the `sbbbbb` code actually covers, the add-on costs and port blocks that only appear once you reach the order page, and a rule for choosing between the Hong Kong line and the mainland BGP line.

> **Quick pick.** Cheapest way in: Hong Kong T1 MICRO at ¥59.99/month, or roughly ¥35.99 with `sbbbbb` if the code still applies at checkout. If you need a mainland-China entry point rather than an overseas endpoint, Guangzhou BGP NANO is ¥147.89/month. Both are end-of-life stock. 👉 [Check current Hong Kong T1 stock and prices](https://console.po0.io/aff.php?aff=333)

## Full plan list and prices

All prices are CNY, billed monthly, one dedicated IPv4 per instance. Traffic is metered in one direction only.

### Hong Kong T1 (Tencent Cloud)

| Plan | Specs | Transfer / port | Price | Order |
| --- | --- | --- | --- | --- |
| T1 HK MICRO | 2 vCore / 2GB / 20GB SSD | 300GB / 100Mbps | ¥59.99/mo | [Order MICRO](https://console.po0.io/store/tencentcloud-hongkong/teng-xun-yun-t1-xiang-gang-micro?aff=333) |
| T1 HK NANO | 2 vCore / 2GB / 20GB SSD | 500GB / 200Mbps | ¥91.99/mo | [Order NANO](https://console.po0.io/store/tencentcloud-hongkong/teng-xun-yun-xiang-gang-nano?aff=333) |
| T1 HK PRO | 2 vCore / 2GB / 20GB SSD | 1TB / 500Mbps | ¥139.99/mo | [Order PRO](https://console.po0.io/store/tencentcloud-hongkong/teng-xun-yun-t1-xiang-gang-pro?aff=333) |
| T1 HK LARGE | 4 vCore / 4GB / 20GB SSD | 2TB / 1Gbps | ¥189.99/mo | [Order LARGE](https://console.po0.io/store/tencentcloud-hongkong/teng-xun-yun-large?aff=333) |

The three lower tiers share the same CPU, RAM and disk. What you're buying as you move up is port speed and monthly volume, until LARGE jumps to 4 cores and 4GB.

### Guangzhou BGP

| Plan | Specs | Transfer / port | Price | Order |
| --- | --- | --- | --- | --- |
| Guangzhou NANO | 2 vCore / 2GB / 20GB SSD | 100GB / 200Mbps | ¥147.89/mo | [Order NANO](https://console.po0.io/store/tencent-can-bgp/teng-xun-yun-yan-zhou-nano?aff=333) |
| Guangzhou TINY | 2 vCore / 2GB / 20GB SSD | 200GB / 500Mbps | ¥258.90/mo | [Order TINY](https://console.po0.io/store/tencent-can-bgp/gzbgp-tiny?aff=333) |
| Guangzhou SMALL | 2 vCore / 2GB / 20GB SSD | 500GB / 500Mbps | ¥358.90/mo | [Order SMALL](https://console.po0.io/store/tencent-can-bgp/gzbgp-small?aff=333) |
| Guangzhou MEDIUM | 2 vCore / 2GB / 20GB SSD | 1TB / 700Mbps | ¥558.90/mo | [Order MEDIUM](https://console.po0.io/store/tencent-can-bgp/gzbgp-medium?aff=333) |
| Guangzhou LARGE | 2 vCore / 4GB / 20GB SSD | 2TB / 1Gbps | ¥858.90/mo | [Order LARGE](https://console.po0.io/store/tencent-can-bgp/gzbgp-large?aff=333) |
| Guangzhou TITAN | 4 vCore / 8GB / 50GB SSD | 5TB / 1Gbps | ¥2,058.90/mo | [Order TITAN](https://console.po0.io/store/tencent-can-bgp/teng-xun-yun-yan-zhou-ultra?aff=333) |
| Guangzhou ULTRA | 4 vCore / 8GB / 50GB SSD | 10TB / 1Gbps | ¥4,058.90/mo | [Order ULTRA](https://console.po0.io/store/tencent-can-bgp/teng-xun-yun-yan-zhou-ultra-1?aff=333) |

Every Guangzhou plan shows a "鸡险" (ChickenSure) line in its spec list on the store page, and the instance carries a dedicated Guangzhou BGP address.

Two lines the store page doesn't settle:

**Shanghai BGP.** Third-party listings from late November put the same tiers about 15–20% above Guangzhou, from ¥169.89 for the NANO up to ¥4,858.90 for the 10TB tier. I could not confirm those numbers against the official store group, so treat them as a range to check rather than a quote.

**US T1 NANO.** ¥98.99/month for 2 vCore, 2GB, 20GB SSD, 500GB one-way and 200Mbps, per the store page as recorded in late October. It is one of the three plans the discount code below applies to.

## Can you still order, and what happens to the machines people already have?

Stock is the constraint now, not price. The 4 December notice says upstream Tencent Cloud has stopped supplying the current models, PO0 is down to its last units, and whatever is left sells at the existing price with no last-minute increase. Once it's gone, the product comes off the shelf and does not come back. The replacement plans carry higher purchase and provisioning costs, so their pricing will be higher when announced.

That notice also draws a line that matters if you already own one: **end-of-life affects new purchases only.** Existing instances keep running and can be renewed as normal.

There's a nuance worth knowing before you buy for the long term. In a 26 November FAQ, the operator answered a question about retired plans by saying a product that reaches end-of-life cannot be renewed indefinitely, and that compensation or migration options were provided at the time. The 4 December notice says renewals are fine. Both statements come from the same team a week apart, so plan on the instance working through its current term and don't build a multi-year dependency on a plan that is already past its lifecycle.

The operator has also said plainly that it opposes reselling instances at a markup, and that the premium never reaches them while the buyer ends up expecting service levels the plan was never priced for. With a retired product line, paying extra on the second-hand market for the same hardware is the worst version of this.

👉 [See what is still listed before the replacement pricing arrives](https://console.po0.io/aff.php?aff=333)

## What the sticker price leaves out

Four things sit between the number in the table and a machine you can actually use.

**Real-name verification.** You register with your own ID. Using someone else's identity, or buying an account, is what PO0's November enforcement was aimed at: unverified instances were given 24 hours to either complete a second identity check or buy ChickenSure, after which they were powered off and locked.

**ChickenSure is mandatory on new orders.** It is a paid add-on billed alongside the instance, prorated to the remaining term. When PO0 launched it in July 2026 the published price was ¥9.9/month or ¥99/year; that is the only figure the operator has put out, and the checkout total is what you actually pay. Extra slots cost ¥100, ¥300 and ¥500 for the first three, then ¥1,000 each for the fourth and fifth. Read what it buys before you assume it's insurance: PO0 describes it as one opportunity to reactivate a machine after a report, explicitly not a guarantee that no report will happen.

**No refunds.** The order page states it in red: no refunds for any reason. The operator repeated the same line in its November FAQ. There's no trial period to fall back on.

**Blocked ports and one-way metering.** Ports 80, 443, 8080, 8443, 8000 and 1080 are blocked by default in both TCP and UDP. That rules out serving HTTP or HTTPS, so no websites, no panels on 443, no reverse proxy on 8080. The product is built for landing, relay and front-end roles. Using it to route traffic back into mainland China is also prohibited. On metering, only one direction counts (the listing says uplink), so a 300GB allowance is not the same as 300GB each way.

👉 [Open an order page to see the add-on line and the terms in full](https://console.po0.io/aff.php?aff=333)

## sbbbbb: three plans, monthly only, twelve billing cycles

The code takes 40% off three plans and nothing else:

| Plan | List price | With `sbbbbb` | Year one at the discounted rate |
| --- | --- | --- | --- |
| T1 HK MICRO | ¥59.99/mo | ~¥35.99/mo | ~¥431.88 |
| T1 HK NANO | ¥91.99/mo | ~¥55.19/mo | ~¥662.28 |
| US T1 NANO | ¥98.99/mo | ~¥59.39/mo | ~¥712.68 |

On the MICRO that's roughly ¥288 less over twelve months than the list price. The boundaries matter more than the percentage:

- **Monthly billing only.** No annual prepay.
- **Twelve billing cycles.** From cycle 13 you pay whatever the list price is then. With a price increase already announced for the replacement lineup, the post-discount rate is an open question.
- **Not valid on Guangzhou or Shanghai BGP.** Those are full price.

The code's status is the part nobody states clearly. It has been circulating since mid-November; one aggregator page dated 14 November now carries an "ended" label on the promotion, while a page dated 29 November still lists it. PO0's own position on limited-time codes is that renewing them or not is a routine business decision, which is a polite way of saying don't count on it. Enter it at checkout and look at the total before paying. If the link you follow lands on a different tier, pick the plan by name in the store rather than trusting the shortcut.

👉 [Open the Hong Kong T1 MICRO order page and test sbbbbb at checkout](https://console.po0.io/store/tencentcloud-hongkong/teng-xun-yun-t1-xiang-gang-micro?aff=333)

## Hong Kong T1 or Guangzhou BGP?

The store page for the T1 line describes it as internationally optimized with no mainland-China optimization. That single sentence decides the use case. T1 Hong Kong and T1 US are overseas endpoints: a landing point, an exit, or the far end of a relay. Buying one expecting low latency from inside China is buying against the spec sheet.

The Guangzhou and Shanghai BGP plans are the opposite: a domestic BGP address with low latency inside mainland China, positioned as a front-end that forwards to overseas nodes. PO0 sells these alongside RFCHost's Hong Kong and Japan presence, which is also where the T1 overseas line fits as the far end.

So:

- **Users in mainland China, need a China-facing entry point** → Guangzhou BGP. NANO's 100GB is thin for anything beyond testing; TINY at ¥258.90 doubles both the allowance and the port speed.
- **Need an overseas exit or relay endpoint** → Hong Kong T1. MICRO for light use, NANO if 100Mbps is the bottleneck.
- **Need both ends** → Guangzhou NANO plus Hong Kong MICRO comes to ¥207.88/month before the ChickenSure add-on, which is the cheapest two-node setup in the lineup.

On the Hong Kong ladder, PRO is the tier to think twice about. For ¥50 more than PRO, LARGE doubles cores, RAM, port speed and monthly volume. If ¥189.99 fits, PRO at ¥139.99 is hard to justify; if it doesn't, NANO at ¥91.99 is the better place to stop. MICRO to NANO is a straightforward ¥32 for double the port speed and 200GB more, worth it only if you'd actually saturate 100Mbps.

## Before you pay

Two checks, both quick. First, whether the specific tier is still in stock, because the end-of-life run does not get replenished and the store is the only live counter. Second, the number on the checkout page, which includes ChickenSure, shows whether `sbbbbb` applied, and is final in the sense that there is no refund path afterward.

Everything else follows from the use case: China-facing → Guangzhou BGP from ¥147.89; overseas endpoint → Hong Kong T1 from ¥59.99; both → one of each at about ¥207.88/month. If you only want the cheapest working machine on this platform and the code lands, the MICRO at roughly ¥35.99 is it, for as long as the stock lasts.

👉 [Check stock and the final checkout price on the PO0 store](https://console.po0.io/aff.php?aff=333)
