# RackNerd review: is $21.99 a year real, will renewal cost more, which plan fits, and can you get a refund?

RackNerd sells annual KVM VPS plans starting at $21.99, and that price stays the same on every renewal for as long as you keep the server. The company is real: founded in 2012, headquartered in Rancho Cucamonga, California, with about 20 datacenter locations and four consecutive years on the Inc. 5000 list through 2026. What the price tag doesn't tell you is that refunds are decided case by case and usually refused, and that a bad route into China is not treated as a service defect. Everything below is about picking the right plan, understanding the renewal math, and knowing which uses this provider handles badly.

> **Quick pick:** most readers should take the **2 GB plan at $35.99/year**. It adds a CPU core, 75% more storage and roughly double the bandwidth over the 1 GB entry plan for $14 more per year. If you only need a personal proxy, a status page, a bot or a DNS node, the **1 GB at $21.99/year** is enough and anything above it is wasted money.
> 👉 [Check current RackNerd specials and choose a datacenter](https://my.racknerd.com/aff.php?aff=22782)

## All five annual specials, side by side

Every plan in this table is billed annually only, runs on KVM, and includes full root access, one dedicated IPv4 address, a 1 Gbps port, SSD storage in RAID-10, a choice of locations, and deployment within minutes of payment. All of them are unmanaged: RackNerd handles platform problems around the clock, while the operating system, security patches and everything you install are your job.

| Plan | RAM | Price (USD/year) | Billing | Best for | Order |
| --- | --- | --- | --- | --- | --- |
| 1 GB | 1 GB | $21.99 | Annual only | Personal proxy, VPN endpoint, bot, DNS, learning Linux | [Get the 1 GB plan](https://my.racknerd.com/aff.php?aff=22782) |
| 2 GB | 2 GB | $35.99 | Annual only | Small sites, n8n, Coolify, low-traffic WordPress | [Get the 2 GB plan](https://my.racknerd.com/aff.php?aff=22782) |
| 4 GB | 4 GB | $59.99 | Annual only | Docker multi-service setups, self-hosted AI tools | [Get the 4 GB plan](https://my.racknerd.com/aff.php?aff=22782) |
| 6 GB | 6 GB | $89.99 | Annual only | Six cores for concurrent containers, CI jobs, small game server | [Get the 6 GB plan](https://my.racknerd.com/aff.php?aff=22782) |
| 8 GB | 8 GB | $119.99 | Annual only | OpenClaw, media-heavy sites, 20 TB/month of traffic | [Get the 8 GB plan](https://my.racknerd.com/aff.php?aff=22782) |

The 6 GB tier is the only one that gets six CPU cores. The 8 GB tier is the only one rated for 20 TB of monthly transfer. Between the two cheapest plans the step up is easy to justify: one more core, 75% more disk, and close to double the bandwidth for $14 a year.

Two things to keep straight before you order. First, these specials are not the same product as RackNerd's standard KVM line, which has flexible billing but different economics. The standard KVM-512MB costs $26.99/year with half the RAM and a sixth of the bandwidth of the 1 GB special, and the standard KVM-1GB runs $17.99/month if you want monthly terms. Second, the lifetime price guarantee applies to the specials, so order from the specials page and not from a general VPS listing.

Payment is PayPal, credit card or Alipay, which matters if you're buying from Asia and don't want to use a card. Operating system choices are CentOS, Rocky Linux, AlmaLinux, Fedora, Debian and Ubuntu; custom ISOs go through a support ticket. The ctrl control panel handles reboots, OS reinstalls, an HTML5 VNC console, firewall rules and one-click app installs.

## What renewal actually costs

RackNerd's own FAQ describes the specials as "lifetime recurring" and states that "you can renew at the same rate for as long as you decide to keep the service." The $21.99 you pay in year one is the $21.99 you pay in year five. On the 2 GB plan, three years comes to $107.97. On the 1 GB, three years is $65.97. On the 4 GB, $179.97. There is no step-up year waiting at month thirteen.

Renewal invoices are generated 14 days before the due date and emailed to you. Payment is manual by default, so nothing gets charged to your card without action on your side. You can also generate the invoice early from the client area under Services, then My Services, then Generate Renewal Invoice.

One rule catches people who treat the first-year price as a permanent discount: promotional codes apply to new orders only and cannot be applied to a renewal invoice. If you found a coupon somewhere, it lowers the first payment and nothing after that. Budget the renewal at the listed price.

Support speed is the other half of the cost picture. A reviewer who let a renewal slip through without noticing asked support and sales for help and received a courtesy refund, and the same reviewer put RackNerd's typical ticket reply at around 30 minutes, against roughly a week at OVH.

👉 [Lock in the 2 GB plan at its renewal price](https://my.racknerd.com/aff.php?aff=22782)

## Should you wait for Black Friday or New Year?

RackNerd runs two large sales a year, one around Black Friday and one around New Year, and the 2025 Black Friday round was the cheapest on record: 1 GB at $10.60/year, 2.5 GB at $18.66, 4 GB at $29.98, 6 GB at $44.98 and 8 GB at $62.49. Those sold out, and restock timing is not announced in advance. Black Friday plans follow the same lifetime renewal rule, with a lower first-year price and slightly trimmed traffic allowances, and they generally can't be combined with promo codes.

If you need a server this week, the standard specials are the price you can actually get. If you can wait and you're flexible about configuration, the seasonal round has historically been cheaper. Don't buy a plan you don't need on the assumption that a sale price will be honored later; the page price at checkout is the contract.

## The refund policy, and one case worth reading in full

RackNerd's terms are explicit: "Refunds are issued on a case-by-case basis since by default no refunds are provided once payment is received." There is no 30-day money-back window on an annual special. Once you pay, the money is generally gone.

A documented dispute from November 2026 shows how that plays out. A customer in China on China Unicom home broadband bought three Black Friday 1 GB KVM instances (Los Angeles, San Jose, Seattle) for $47.94 total to run a personal VPN. Outbound speed from the servers was fine. The route was not: peak-hour packet loss to Los Angeles measured 75% on the evening of purchase and 93% two days later. On November 27, during evening peak and on a direct connection with no VPN, MTR showed 59.4% loss at the Los Angeles destination over 1,628 packets and 27 minutes, 57.3% to Seattle, and 6.2% to San Jose, while the first three hops on his own network and his ISP's local network showed 0.0%. A separate US provider on the same home connection ran at 48 Mbps in the same hours.

He requested a refund on November 26 and was refused twice, on the 26th and again on the 28th. Support offered prorated store credit, an IP change or a migration, and attributed the loss to a submarine cable repair, "the China side" and the national firewall, classifying route quality as "not a service defect." When the case reached management, the reply implied the request came "after more than a week of use"; the customer's own traffic records showed all three servers carrying only tens of megabytes a day after November 24, and that the only activity after the refund request was the MTR testing support had asked for.

RackNerd's public response to the same complaint points out that every location has a public looking glass so buyers can test routing before ordering, that they replace IPv4 addresses free of charge when the firewall targets a specific IP, and that store credit or migration was offered in this case. Another reader on the same page made the technical argument: peak-hour loss on cross-border VPN traffic from mainland China is a known result of the firewall and congestion on the Chinese side, outside any international host's control, and the servers themselves showed full outbound speed.

Both descriptions can be true at once. The server performed to spec and the path into China did not, and the refund policy does not cover the second one. If you are in mainland China and your use depends on a stable route back, test with the looking glass for your city and ISP before paying, and assume a bad transit path is your risk, not a warranty claim. If you are not connecting from China, this entire problem may never touch you.

There is a cheaper way to de-risk the purchase. The standard KVM line supports monthly billing at $17.99/month, so you can spend about $18 to validate the location, the route and your workload for a month before committing $60 or more to an annual special.

👉 [See current specials, locations and stock before you commit](https://my.racknerd.com/aff.php?aff=22782)

## Limits the top reviews skip

**IP reputation and ASN blocks.** All US locations (Los Angeles, New York, Seattle, Dallas) sit on AS36352; the French location uses AS29066. One buyer picked up an annual plan and found Crunchyroll blocking AS36352 outright and ChatGPT logins failing repeatedly. Support confirmed that switching to another US datacenter would not change the ASN, and the French alternative was out of stock and carried a $5.99/year surcharge with no guarantee of a fix. If your project depends on how a service treats your IP range, check the ASN before you order.

**Email sending.** A HostAdvice reviewer's shared IP kept landing on blacklists. RackNerd's position was that mail goes out through Mailchannels and that blacklisting "doesn't matter", while the reviewer's clients had mail bounce. A dedicated IP was offered only after he threatened to cancel, with no refund. On Hacker News, two commenters report running self-hosted mail servers on cheap RackNerd VPS instances for years without trouble. Both can be accurate; deliverability depends on the IP segment you land on and the receiving side's policies. Treat outbound email as a gamble, not a feature.

**DMCA handling.** A 2026 reviewer summarized their experience as "DMCA report = Service Disconnected": the server went offline after a complaint, with the takedown apparently happening before any conversation. If you host anything that might attract a complaint, plan for minimal due process.

**IPv6 only in six locations.** Each VPS can get up to 100 free IPv6 addresses, but only in Los Angeles DC-02, Los Angeles DC-03, Utah, Toronto, Strasbourg and Dublin. You request them through a support ticket; they are not configured at deployment, and they come as individual addresses inside the node's /64 rather than a contiguous subnet. Everywhere else, including San Jose, Dallas, Chicago, New York, Ashburn and Seattle, the infrastructure is IPv4 only. A LowEndTalk reviewer also notes that changing an IP, v4 or v6, costs extra.

**Stability varies by location.** The same LowEndTalk reviewer, running a Black Friday 2024 2.5 GB plan at $18/year, found the benchmarks fair for the money and support helpful enough to run tests and swap his instance, but described transfer speeds as mediocre, measurable micro-drops on a VPN, and a status page with incidents recorded most days (16 days of uptime at the time of writing). A HostAdvice reviewer reported two outages in July 2026 that affected client sites. KVM allocates your RAM and cores, but the physical hardware is shared, so the entry tiers can run into noisy neighbors.

## Which plan fits which job

The ctrl panel's one-click app catalog gives a clean way to size this, because RackNerd publishes the memory each app needs. n8n and Coolify are comfortable from 2 GB. AnythingLLM, Ollama, LibreChat and Hermes Agent want at least 4 GB. OpenClaw wants 8 GB minimum.

That maps to the lineup without much guessing:

- **1 GB, $21.99/year:** a proxy, a VPN endpoint, a monitoring probe, a DNS box, a small bot, or a first Linux server you don't mind breaking.
- **2 GB, $35.99/year:** one small site, a couple of lightweight services, n8n or Coolify, a low-traffic WordPress or CloudPanel install.
- **4 GB, $59.99/year:** the entry point for Docker stacks and self-hosted AI tooling, and the best value per gigabyte on the page.
- **6 GB, $89.99/year:** six cores for workloads that run in parallel, such as several containers, CI jobs or a small game server.
- **8 GB, $119.99/year:** OpenClaw, media-heavy sites, or anything that genuinely pushes past 12 TB a month.

Location choice matters for two groups. Readers in Europe, or in China on China Unicom, should look at Strasbourg: independent testing showed a native French IP with Netflix FR, Prime Video FR and ChatGPT working, and China Unicom latency averaging around 200 ms, though China Mobile performed noticeably worse. Readers who need bulk IPv6 should order in Los Angeles DC-02 or DC-03, Toronto, Strasbourg or Dublin, then open a ticket. Bandwidth is 1 Gbps everywhere; what changes between locations is latency to your users, not port speed.

RackNerd also sells dedicated servers, starting at $139/month for an E3-1230 v2 with 16 GB RAM and 35 TB of transfer, all unmanaged and without backups included. That's a different product for a different buyer; nothing in this review's pricing applies to it.

## How to read the ratings

Aggregated third-party data from early November 2026 put RackNerd at 4.3 stars from 384 Trustpilot reviews, 4.5 from 37 on HostAdvice and 5.0 from a single WHTop review, for 4.3 across 422 reviews and a composite score of 6.8/10. Trustpilot's own page, when checked, was displaying 44 reviews rather than 384, so the two numbers are different samples of the same profile rather than a contradiction.

The positive themes are consistent: low price, fast support, servers that behave. One reviewer described getting "the same 99% uptime as DigitalOcean at a fraction of the cost." Nine first-hand posts on Hacker News, from January 2025 through October 2026, were all positive, mentioning stable VMs, competitive pricing and no heavy overselling. The negative themes are equally consistent: unexpected downtime, poor network performance in some locations, support that struggles with complex technical problems, and slow communication when something has already broken.

Weigh those against what you're buying. At $35.99 a year there is no SLA cushion and no managed hand-holding; the provider's job is to keep the hypervisor and the network port up, and your job is everything above that.

## Before you order

Match the plan to the workload and stop there. Proxy, VPN endpoint or hobby box: 1 GB at $21.99. A site or a handful of services: 2 GB at $35.99. Docker or self-hosted AI tools: 4 GB at $59.99. Parallel containers or a game server: 6 GB. OpenClaw or heavy traffic: 8 GB. Need monthly billing, or want a paid test month before committing: the standard KVM line, at a higher price for less hardware. Need bulk IPv6 or a European IP: Los Angeles DC-02/03, Toronto or Strasbourg, then a ticket.

Then confirm two things about yourself, not about RackNerd. If your project sends email or hosts anything that could draw a DMCA complaint, this is the wrong provider, and the complaints above explain why. If losing the annual fee would bother you when the route to your ISP turns out to be bad, buy a month of the standard plan first and test from the location you actually intend to use.

Both checks passed, the plan becomes simple: pick the smallest tier that fits, pay annually, and keep the invoice date in your calendar.

👉 [Pick the RackNerd plan that matches your workload](https://my.racknerd.com/aff.php?aff=22782)
