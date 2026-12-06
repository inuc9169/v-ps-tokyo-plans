# V.PS Tokyo VPS: Cloud, Mini or Performance? Why Tokyo Runs Two Separate Networks, and What a Year Actually Costs (Full Plan Table)

Tokyo has three V.PS lines and two separate networks underneath them. Cloud KVM starts at **€6.95/month** for 2 vCPU with 1 TB of traffic on a 1 Gbps port, Mini KVM at **€39.95/year** for a single core, and Performance KVM at **€59.95/month** on AMD EPYC hardware. The Cloud and Mini servers sit on a different routing setup than the Performance servers, each with its own looking glass, so a latency test run against the wrong one tells you nothing about the machine you're about to buy.

That split is the thing to understand before you compare prices, because it changes which plan is "enough" for a China-facing or Japan-facing workload.

> **Quick picks**
> - **Cheapest monthly entry:** Cloud KVM Starter, 2 vCPU / 1 GB / 20 GB NVMe / 1 TB at 1 Gbps, €6.95/month.
> - **Small production or dev box:** Cloud Essential, €7.95/month. One extra euro doubles the RAM to 2 GB.
> - **Lowest sticker price:** Mini KVM at €39.95/year, but it's 1 vCPU / 15 GB / 500 GB at 400 Mbps, VAT is added on top, and stock moves around.
> - 👉 [Check V.PS Tokyo plans and live pricing](https://vps.hosting/?affid=2751)

## Every Tokyo plan, side by side

All Tokyo plans ship with 1 IPv4 and 1 IPv6 address, a 99.9% SLA, and a 14-day refund window on VPS products. Prices are quoted in euros and exclude VAT.

| Plan | vCPU / RAM / Disk | Traffic & port | Price | Order |
| --- | --- | --- | --- | --- |
| Cloud Starter | 2 / 1 GB / 20 GB NVMe | 1 TB @ 1 Gbps | €6.95/mo | [Order Starter](https://vps.hosting/?affid=2751) |
| Cloud Essential | 2 / 2 GB / 30 GB NVMe | 1 TB @ 1 Gbps | €7.95/mo | [Order Essential](https://vps.hosting/?affid=2751) |
| Cloud Pro | 4 / 4 GB / 40 GB NVMe | 1 TB @ 1 Gbps | €9.95/mo | [Order Pro](https://vps.hosting/?affid=2751) |
| Cloud Premium | 8 / 8 GB / 80 GB NVMe | 1 TB @ 1 Gbps | €19.95/mo | [Order Premium](https://vps.hosting/?affid=2751) |
| Cloud Pro, AMD variant | configuration listed on the AMD plan page | **2 TB @ 1.5 Gbps** | €19.95/mo | [See the AMD plans](https://vps.hosting/?affid=2751) |
| Mini | 1 / 1 GB / 15 GB | 500 GB @ 400 Mbps | €39.95/yr + VAT | [See Mini stock](https://vps.hosting/?affid=2751) |
| Mini Pro | 1 / 1 GB / 15 GB | 600 GB @ 500 Mbps | shown on the plan page | [See Mini plans](https://vps.hosting/?affid=2751) |
| Mini Pro Max | 1 / 2 GB / 20 GB | 1 TB @ 1 Gbps | shown on the plan page | [See Mini plans](https://vps.hosting/?affid=2751) |
| EPYC Fleet Gen 2 | 4 / 16 GB / 120 GB | 4 TB @ 2 Gbps | €239.95/mo | [See Performance plans](https://vps.hosting/?affid=2751) |
| EPYC Formula Gen 2 | 8 / 32 GB / 240 GB | 8 TB @ 2.5 Gbps | €495.95/mo | [See Performance plans](https://vps.hosting/?affid=2751) |
| EPYC Flash Gen 2 | 2 / 4 GB / 30 GB | 1 TB @ 1 Gbps | Performance entry tier, "from €59.95/mo" on the Tokyo page | [See Performance plans](https://vps.hosting/?affid=2751) |

Two rows need a note. The Intel Cloud plans all cap at 1 TB of traffic; if you need 2 TB and a 1.5 Gbps port, the AMD Pro variant at the same €19.95 is the only Cloud configuration that gets you there. And for the Mini Pro pair, V.PS shows the price inside the plan page rather than in the product listing, so treat the checkout figure as the number.

One more thing about that table: stock is not stable. V.PS restocks in batches, the Mini line has been showing out of stock on the order screen while third-party trackers list it as available, and the Cloud Starter has been described as in stock and out of stock by different listings in the same month. Check the order page for the plan you want rather than trusting any table, including this one.

## Mini KVM: what €39.95 a year actually buys

The Mini is the cheapest way onto the Tokyo network, and it is genuinely small. One core, 1 GB of RAM, a 15 GB disk, 500 GB of transfer on a 400 Mbps port, billed annually at €39.95 plus VAT. That's roughly €3.33 a month before tax.

It handles a static site, a monitoring probe, a Telegram bot, a WireGuard endpoint, a CI runner that mostly idles. It will not handle a database-backed application, and the 400 Mbps port means bulk transfers take noticeably longer than on the Cloud plans. Mini Pro and Mini Pro Max raise the traffic allowance to 600 GB and 1 TB and the port to 500 Mbps and 1 Gbps; both keep the single core.

If the Mini is out of stock when you look, the realistic entry point is Cloud Starter at €6.95/month. For the same money over a year, roughly €83, you get twice the RAM, a 1 Gbps port and twice the traffic.

## Performance KVM: EPYC Gen 2, and a price that has been climbing

The Performance line is where the money and the hardware are. EPYC Fleet Gen 2 gives you 4 cores, 16 GB of RAM, 120 GB of disk, 4 TB of traffic at 2 Gbps, for **€239.95/month**. Formula Gen 2 goes to 8 cores, 32 GB, 240 GB, 8 TB at 2.5 Gbps, for **€495.95/month**.

Those prices moved recently, and not downward. Fleet Gen 2 was recorded at €49.95/month on 9 October 2026, jumped to €191.95, then to €239.95 on 12 November. Formula Gen 2 went from €383.95 to €495.95 on the same day. Three price changes in ninety days on the Fleet plan is not the behaviour of a promotional product line. If your plan depends on a Performance tier staying at a particular price for two or three years, that assumption has already failed once this quarter.

The official entry point for the line is €59.95/month, which is what the Tokyo page advertises as the starting price. Third-party trackers have listed the smallest EPYC plan below that figure at various points, so confirm the number in the cart.

## V.PS Tokyo runs two networks, and you can test both before paying

This is the detail most Tokyo VPS listings skip. V.PS operates two distinct routing configurations in Tokyo and publishes a separate looking glass for each:

- **tok-premium.lg.xtom.com** tests the network behind Performance KVM VPS.
- **tok-sb.lg.xtom.com** tests the network behind Cloud KVM VPS and Mini KVM VPS.

They are not the same path with a different label. Results from one do not transfer to the other, and the Performance line is where the China-optimised routing pitch actually lives. Buying a Cloud plan and expecting the routes you measured on the premium glass is a common way to end up disappointed.

Practical use, from wherever you actually are:

1. Open both looking glasses and run a ping and a traceroute to your own IP or your nearest PoP, not to a random US test node.
2. Run it again between 19:00 and 23:00 local time in China, when the difference between a good path and a mediocre one shows up.
3. Read the return path. AS4809 in the trace points at China Telecom CN2, AS9929 at China Unicom's premium routing, AS58807 at China Mobile's CMIN2. A trace that only shows AS4134, AS4837 or AS9808 is on the ordinary backbone, whatever the marketing page says.

Ten minutes with both glasses tells you more than any review of "Tokyo latency", including this one. Your local ISP's peering decides the answer, and it can differ by tens of milliseconds between two users in the same city.

## What sits at NTT East Komagome

The Tokyo servers are hosted at NTT East Komagome, specifically the NTT East Komagome Second Building, 3-40-3 Sendagi, Bunkyo City, Tokyo 113-0022. That address is listed on PeeringDB under AS3258, so you can verify the facility rather than accepting a "Tokyo, Japan" label on a plan page.

The network runs on **AS3258** with five upstreams: Global Secure Layer, Softbank, China Telecom, China Unicom and China Mobile. Peering happens at BBIX Tokyo, JPNAP Tokyo and Equinix IX.

What that means in practice: Japanese traffic stays on local peering, and mainland Chinese traffic has a direct upstream option to each of the three Chinese carriers rather than being handed off to a transit provider somewhere else. Third-party write-ups consistently describe the Tokyo line as SoftBank-backed, and China Unicom users come up repeatedly as the ones who benefit most. Traffic to Europe or the US is unremarkable, which is normal for a Tokyo box with this upstream mix.

V.PS itself is a KVM brand launched in 2022 by xTom, a German hosting and network company founded in Düsseldorf in 2012. xTom sells transit to other hosting providers, which is why the upstream list and the PeeringDB entry are this transparent. Deployment is one-click with the server online in seconds, no ticket required. Images cover Debian Stable, Ubuntu LTS, CentOS Stream, Rocky Linux and AlmaLinux, with anything else installable through netboot.xyz. Reboots, rebuilds and rescaling happen in the client area or through the API, and you can request a BGP session if that's your use case.

## What a year actually costs

There are no coupon codes. V.PS's own FAQ answers the question directly, and the discount lives in the billing term instead. Pay monthly for Cloud Starter and a year costs €83.40. The annual term is listed at €69.95, and the five-year term at €299.95, which works out to about €5/month. Longer commitments are cheaper per month and lock up more cash up front, and the same pattern runs across the catalogue.

VAT is added at checkout for EU customers, so the number you see in the plan list is not always the number on the invoice. The Mini page, for instance, shows "Total Due Today" with VAT noted separately.

Worth weighing against the discount: this year's Performance price moves. A five-year prepayment on a line that repriced twice in five weeks is a bet on the operator's pricing staying flat, and nothing in the last quarter supports that. Long terms make sense on the Cloud and Mini tiers, where the entry prices have been stable. They make much less sense on EPYC tiers.

👉 [See the current Tokyo terms and annual pricing](https://vps.hosting/?affid=2751)

## Matching the plan to the job

**A page, a bot, a probe, a tunnel endpoint:** Mini at €39.95/year if it's in stock, Cloud Starter at €6.95/month if it isn't. Nothing above Starter buys you anything for this workload.

**A dev box or a small site with real users:** Cloud Essential. The €1/month gap over Starter doubles the RAM to 2 GB, which is the difference between a comfortable PHP or Node stack and constant swapping. Cloud Pro at €9.95 is the next step if you're running a database and an app server on the same machine.

**Several services, or real monthly transfer:** Cloud Pro, or the AMD Pro variant at €19.95 if the 2 TB allowance and 1.5 Gbps port matter. The Intel plans stop at 1 TB at every price point, so paying more for Intel cores doesn't buy traffic.

**Sustained CPU work, large datasets, or a workload where a mid-month throttle is unacceptable:** Performance. That's the €239.95-and-up bracket, and most readers of a Tokyo VPS article don't need it. The gap between €6.95 and €239.95 is a factor of thirty-four, and the Cloud plans are fine for anything that isn't pushing cores hard all day.

One limit worth knowing before you pick: third-party reviews of the plan terms describe a single-core average CPU cap on the Cloud tier in the region of 30% to 50%, lower on Mini, higher on Performance. Sustained full-core loads on a cheap Cloud plan will hit that ceiling before they hit the traffic cap. Confirm the current wording in the terms if your workload is CPU-bound rather than idle-heavy.

👉 [Compare the Cloud and Performance tiers side by side](https://vps.hosting/?affid=2751)

## Where V.PS Tokyo loses

V.PS is not the cheapest Tokyo IP, and it is not the CN2 GIA specialist.

| Provider | Plan | Config | Price | What it's for |
| --- | --- | --- | --- | --- |
| ByteVirt | VPS-512 Tokyo | 1 vCPU / 512 MB / 15 GB NVMe / 500 GB @ 500 Mbps | $16.88 per 6 months | Absolute lowest entry; half the RAM of the Mini |
| BandwagonHost | The Tokyo Plan v2 | 2 vCPU / 2 GB / 40 GB / 1 TB class, 5 Gbps port | around $99/yr, limited edition | Better specs per dollar when in stock; CMI-oriented routing; sells out constantly |
| BandwagonHost | CN2 GIA Tokyo, entry tier | 2 vCPU / 2 GB / 40 GB / 500 GB class | around $90/mo band | Committed CN2 GIA return path |
| HostDare | JSSD3 (Japan) | 3 vCPU / 4 GB / 80 GB / 1500 GB | $45.99/mo | "Premium Japan optimised" with an 80 Mbps port |

If your only requirement is the smallest possible Japanese IP and 512 MB is genuinely enough, ByteVirt undercuts the Mini over a year. If you specifically need China Telecom CN2 GIA into Tokyo and the route is the product, BandwagonHost's dedicated CN2 GIA machines are built for that at roughly thirteen times the Cloud Starter price. If you want the best specs per dollar and can wait for a restock, The Tokyo Plan v2 is the value outlier in this class when it exists.

V.PS's case is the middle: a verifiable facility and upstream list, two networks you can test before buying, and a €6.95 entry point that isn't a first-year teaser.

## Before you click order

- **Stock.** Check the order page for the specific plan. Restocks are batched and the tracker sites disagree with the shop.
- **VAT.** EU billing addresses pay it on top of the listed price.
- **The refund window is 14 calendar days with a list of exceptions.** The published list covers more ground than the headline: one refund per account lifetime, no refund once traffic passes 10 GB, no refund on cryptocurrency or bank transfer payments, nothing on renewal orders, nothing on flash-sale or promotional purchases, and a blocked or blacklisted IP at refund time removes eligibility even if the block came from the Great Firewall rather than from you. Test the network before you burn the window, not after.
- **Payment method.** PayPal, credit card, Alipay and Apple/Google Pay are all supported. Crypto is cheaper for some buyers but forfeits the refund, which matters more on a first order than on a renewal.
- **Two IPs, not one.** Every plan includes 1 IPv4 and 1 IPv6, so an IPv6-only service is viable out of the box.

## The rule

Light, always-on, single-purpose workload → Mini at €39.95/year if it's available, otherwise Cloud Starter at €6.95/month. Anything with users, a database, or a deploy pipeline → Cloud Essential, and Cloud Pro once you're running more than one service. Sustained compute or big transfer → the AMD Pro variant, then Performance above that.

Before paying, run both Tokyo looking glasses at your own peak hour, and confirm the plan is actually in stock on the order page rather than on a tracker.

👉 [Start with the Tokyo plan list and current stock](https://v.ps/locations/tokyo?affid=2751)
