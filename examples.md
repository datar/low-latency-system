---
title: "Real-World Examples & Benchmarks"
description: "Published latency numbers from audited bare-metal benchmarks, exchanges, trading firms and cloud venues — with what each number measures and how far to trust it."
permalink: /examples/
translation: /zh/examples/
nav: examples
---

# Real-World Examples & Benchmarks

*What latency do real systems achieve? Compiled December 2026 from audited reports, exchange disclosures, vendor tests and trading firms' own talks.*

**Trading firms almost never publish their tick-to-trade latency** — it is the thing they compete on. What is public falls into four groups: audited benchmarks of the servers and network cards they buy, measurements by the exchanges they trade on, vendor tests, and engineering talks. This page collects the best of each.

## Contents
{:.no_toc}

* TOC
{:toc}

## How to read these numbers {#how-to-read}

Two latency figures are only comparable if they measure the same thing. Check three points first:

- **Where the clock starts and stops.** A network-stack test (application to application), an FPGA test (last bit in to first bit out) and an exchange round trip cover very different paths.
- **Which statistic.** A *minimum* says what the hardware can do; the *median* what usually happens; *P99* and *max* what happens in the moments that cost money.
- **Who measured it.** The overview table uses these labels:

| Label | Meaning |
|---|---|
| **Audited** | Tested to a public standard and checked by a third party (STAC). Usually still paid for by the vendor. |
| **Exchange** | Published by the venue about its own platform. |
| **Research** | Academic or regulator study. |
| **Firm** | Said by a trading firm about its own systems. |
| **Vendor** | The seller's own test or case study. Useful, but best-case. |

## The numbers at a glance {#at-a-glance}

Fastest to slowest. Rows measure **different paths**, so use this for orders of magnitude, not as a ranking.

| System | Latency | What is measured | Evidence |
|---|---|---|---|
| [Exegy + AMD UL3524 FPGA](#stac-t0) | **13.9 ns** min | Last bit in → first bit out, network I/O only | Audited, 2024 |
| [Algo-Logic FPGA for CME](#algo-logic-cme) | **180 ns** best case; **< 1 µs** with order book, strategy and network stack | Tick-to-trade | Vendor |
| [AMD Solarflare X4 + Onload](#stac-n1) | **536–590 ns** | Network card and stack, one way | Vendor, 2025 |
| [Orthogone FPGA + overclocked server](#overclocked) | **699 ns** min, **798 ns** P90 | TCP/IP loopback round trip | Vendor |
| [Supermicro + EPYC 9475F + X4](#stac-n1) | **1.03 µs** mean, **1.18 µs** P99 | Host to host, 66-byte UDP | Audited, 2026 |
| [Jabil + Xeon 6558Q + X4](#stac-n1) | **1.59 µs** mean, **1.70 µs** P99 | Host to host, 66-byte UDP, 100GbE with FEC | Audited, 2026 |
| [Eurex participants](#eurex) | **2.787 µs** fastest | Market data out → order in, at the exchange's capture points | Exchange, 2026 |
| [London Stock Exchange races](#races) | **5–10 µs** | Winner's typical lead over the first loser | Research, 2020 |
| [Jane Street's JX](#jane-street) | **single-digit µs** | Individual exchange components | Firm |
| [NYSE Pillar](#nyse) | **~26 µs** binary, **~32 µs** FIX | Order-entry round trip | Exchange, 2019 |
| [Aeron on AWS](#aws) | **29–39 µs** P99 | Message round trip with kernel bypass | Vendor, 2025 |
| [EDX Markets](#edx) | **73 µs** median | Exchange round trip, 3-node cluster | Vendor case study |
| [Chicago → New Jersey microwave](#microwave) | **3.982 ms** | One way, Aurora to Carteret | Vendor, 2016 |

## Bare-metal server results {#bare-metal}

### Audited network-stack tests: Supermicro/AMD and Jabil/Intel (STAC-N1) {#stac-n1}

The closest thing to an answer to "what does a well-tuned, off-the-shelf trading server achieve?" Two audits from autumn 2026 both use the new AMD Solarflare X4 network card, Onload kernel bypass and RHEL 9.7, with **two servers cabled directly together and no switch**.

| | Supermicro AS-2015HS-TNR | Jabil J322-S |
|---|---|---|
| CPU | AMD EPYC 9475F (48 cores, up to 4.8 GHz) | Intel Xeon Gold 6558Q |
| Network card and link | Solarflare X4522-PLUS, 10GbE | Solarflare X4542-PLUS, 100GbE, FEC **on** |
| 66 B at 100K msg/s: mean / P99 / max | **1.03 / 1.18 / 4.00 µs** | **1.59 / 1.70 / 3.79 µs** |
| 264 B at 100K msg/s: mean / P99 / max | **1.18 / 1.32 / 3.85 µs** | **1.63 / 1.75 / 4.22 µs** |
| 264 B at the highest rate tested | 2.6M msg/s: mean 1.21, P99 1.62 µs | 1.4M msg/s: mean 1.60, P99 1.81 µs |

**What to take from it**

- A tuned standard server moves a small message between two applications in **1–1.6 µs**, with P99 only about 0.1–0.15 µs above the mean. A wide gap on your own box points to a jitter problem.
- Even here the *maximum* is about 4 µs. Audited, tuned systems still have outliers.
- **This is not AMD versus Intel.** The Jabil system ran at 100GbE with forward error correction, which adds latency. Both audits were commissioned by vendors.
- There is no trading logic in these figures. Your decode, order book, strategy and risk checks come on top.

AMD's own X4 figures look lower — **590 ns** on an EPYC 9575F and **536 ns** on an EPYC 4564P — but they come from AMD's own test tool, not the STAC method, so the two sets cannot be compared directly. Note the second figure: the small desktop-class chip beat the big server chip.

**Sources:** [STAC N1-20260926](https://docs.stacresearch.com/N1-20260926) · [full report (PDF)](https://www.supermicro.com/thought-leadership/STAC-N1-Audited-Report-N1-20260926-66b.pdf) · [STAC N1-20260801](https://docs.stacresearch.com/N1-20260801) · [AMD Solarflare X4](https://www.amd.com/en/products/ethernet-adapters/solarflare-x4.html)

### Overclocked servers: Blackcore, and Orthogone's FPGA framework {#overclocked}

Blackcore sells overclocked servers to trading firms and publishes a stock-versus-tuned comparison for its ICON 3100-SM+ (Intel Xeon w7-2595X):

| Measurement | Stock | Blackcore | Change |
|---|---|---|---|
| All-core clock | 3.5 GHz | 4.8 GHz | +37% |
| Memory latency (Intel MLC) | 102.3 ns | 73.5 ns | −28% |
| Core-to-core (L2 → L2 hit) | 62.3 ns | 46.1 ns | −26% |
| PCIe latency, slot 1 | 432 ns | 404 ns | −6% |

Orthogone ran its FPGA networking framework on another Blackcore model, the ICON 3100-RL+, and on ordinary servers:

| Server | FPGA ↔ host round trip over PCIe (min) |
|---|---|
| Dell PowerEdge R750 (standard) | 635 ns |
| Blackcore G3 SPR-M | 608 ns |
| Blackcore ICON 3100-RL+ | 585 ns |

On the ICON 3100-RL+, a full TCP/IP loopback took **699 ns minimum and 798 ns at the 90th percentile** (64-byte frame).

**What to take from it:** overclocking speeds up memory and core-to-core traffic by about a quarter, but PCIe by only 6–8%. It pays most when your time goes into *code*, less when it goes into *crossing the bus*. All figures are the vendors' own.

**Sources:** [Blackcore ICON 3100-SM+](https://www.blackcoretech.com/product/icon-3100-sm-plus-overclocked-server) · [Orthogone × Blackcore](https://orthogone.com/partners/blackcore-ultra-low-latency-hft-partnership/) · [Orthogone technical specifications](https://orthogone.com/ull-fpga-framework/technical-specifications/)

### FPGA record: 13.9 ns (STAC-T0) {#stac-t0}

Exegy and AMD measured a minimum of **13.9 ns** on an Alveo UL3524 card in 2024. Progress in the same audited benchmark:

| Year | System | Actionable latency |
|---|---|---|
| 2017 | Solarflare-based FPGA solution | 98 ns **max** (68-byte frames) |
| 2019 | Exablaze | 44 ns **max** |
| 2020 | LDA / Xilinx | 24.2 ns **min** (68-byte frames) |
| 2024 | Exegy / AMD | 13.9 ns **min** (507-byte frames) |

We found no newer STAC-T0 result as of December 2026. The early rows are maximums and the later ones minimums, so read the trend, not the exact ratios.

**What to take from it:** STAC-T0 measures network input and output only. It is the *floor* a strategy is built on, not what a complete system achieves.

**Sources:** [Exegy announcement](https://www.exegy.com/exegy-amd-new-record/) · STAC reports for [2017](https://docs.stacresearch.com/news/2017/10/13/SFC170831), [2019](https://docs.stacresearch.com/news/2019/10/08/EXA181106), [2020](https://docs.stacresearch.com/news/XLX200514), [2024](https://docs.stacresearch.com/news/AMD240422)

### A complete tick-to-trade system: Algo-Logic for CME {#algo-logic-cme}

Supermicro, AMD and Algo-Logic sell a packaged system in which FPGA logic does the trading and software on the host supervises it through a Solarflare X4 card. Their brief claims:

- **as low as 180 ns** tick-to-trade for certain trades;
- **under 1 µs**, externally measured, for an order sent to CME over iLink, including order book, strategy block and network stack.

**What to take from it:** compare 180 ns or 1 µs with the 13.9 ns record above. That gap is the cost of doing real work. Vendor figures, not audited.

**Source:** [Supermicro/AMD/Algo-Logic brief (PDF)](https://www.supermicro.com/products/brief/product-brief-AMD-Algo-Logic-ULL.pdf)

## What exchanges measure {#exchanges}

### Eurex: how fast the fastest participants are {#eurex}

Deutsche Börse captures and timestamps traffic at the edge of its network and publishes the results. It is the best public evidence of how fast real trading firms are.

- **Fastest reaction: 2,787 ns** from a market-data packet leaving Eurex to the resulting order arriving (sample of 19 August 2026). This includes the co-location network in both directions, so the firm's own share is smaller.
- **The field is packed together.** The March 2025 edition reports about 10 participants below 2,830 ns in the most active products — within roughly **43 ns** of the 2,787 ns minimum.
- **From network card to matching engine: about 6 µs** at the lowest median, against about 12 µs in the March 2025 edition.
- **Public data beats your private confirmation.** The public order-book feed is a median 2 µs ahead of the order response for book updates, and 7.5 µs ahead for executions.
- **Fairness is engineered.** Cable lengths from the customer rack to the first switch are equalized to within 1.75 ns.

**What to take from it:** at the top, a few tens of nanoseconds separate competitors. And listen to the public feed for your own fills — it usually arrives first.

**Sources:** [Insights into Trading System Dynamics, September 2026 (PDF)](https://www.eurex.com/resource/blob/48918/29de469336f30d21ea1b8e0225899b4c/data/presentation-insights-into-trading-system-dynamics.pdf) · [March 2025 edition (PDF)](https://www.eurexchange.com/resource/blob/48918/1975b3b92d15741d4e72d359dffaa7e5/data/presentation_insights-into-trading-system-dynamics_en.pdf)

### London: how long a race lasts, and what it is worth {#races}

Researchers working with the UK regulator used the London Stock Exchange's full message data to study "races", where several firms react to the same event.

- About **one race per minute per symbol** in FTSE 100 stocks.
- In the most common case the winner beats the first loser by just **5–10 µs**.
- Races account for about **22% of FTSE 100 volume**, yet each is worth only about half a tick — around **£2**.
- The **top six firms** take over 80% of race wins and losses.

**What to take from it:** speed pays through *volume*, not through any single trade. If your strategy does not take part in races, you may not need this class of latency at all.

**Source:** [Aquilina, Budish & O'Neill (NBER)](https://www.nber.org/papers/w29011) · [FCA Occasional Paper 50 (PDF)](https://www.fca.org.uk/publication/occasional-papers/occasional-paper-50.pdf)

### NYSE Pillar: replacing an old platform {#nyse}

Moving NYSE equities to the Pillar platform cut the order-entry round trip from about **592 to 32 µs** over FIX and from about **96 to 26 µs** over the binary protocol, with 99th-percentile latency improving by 92% (published around 2019).

**What to take from it:** re-architecting gained far more than tuning could. And the protocol matters: on both platforms, binary beat FIX.

**Source:** [NYSE Data Insights](https://www.nyse.com/data-insights/nyse-pillar-migration-adding-efficiency-to-the-marketplace)

### Chicago to New Jersey: the microwave route {#microwave}

McKay Brothers and Quincy Data reported **3.982 ms one way** from CME's data center in Aurora to Nasdaq's in Carteret, over microwave (2016). The well-known fiber route takes about 13 ms for the *round trip*, or roughly 6.5 ms each way.

**What to take from it:** between cities, the route decides everything. The ~2.5 ms saved over fiber is more than a thousand times the entire 1–2 µs budget of a software trading server.

**Sources:** [Quincy Data, 2016](https://www.prnewswire.com/news-releases/quincy-data-lowers-latency-with-mckay-brothers-upgrades-300268148.html) · [Spread Networks (fiber)](https://en.wikipedia.org/wiki/Spread_Networks)

## What trading firms say about their own solutions {#firms}

### Jane Street: an exchange on ordinary hardware {#jane-street}

Jane Street built its own crossing engine, JX. In its talk the firm says individual components handle about **500,000 messages per second** with **single-digit-microsecond** latency, on commodity hardware. The design is a replicated state machine: one ordered message stream that every component replays.

A second talk, on a packet processor written in OCaml, gives a budget: below **750 ns** per packet needs no attention; above **1 µs** is unacceptable. For work that CPUs cannot do in time, the firm uses FPGAs programmed with Hardcaml, its own open-source toolkit.

**What to take from it:** a simple, deterministic design in a garbage-collected language can reach microseconds. Choose hardware only for the part that needs it.

**Sources:** [How to Build an Exchange](https://www.janestreet.com/tech-talks/building-an-exchange/) · [Safe at Any Speed](https://www.janestreet.com/tech-talks/safe-at-any-speed/) · [Performance Engineering](https://www.janestreet.com/performance-engineering/)

### Hudson River Trading: huge pages {#hrt}

HRT benchmarked random memory access with and without huge pages: huge pages made it about **4.5× faster**. The reason is address translation. A recent server core caches only about 1,500–2,000 translations, and the firm estimates that a miss can add roughly **210 ns** before any data is fetched.

**What to take from it:** this is one of the cheapest large wins available, and needs no special hardware. The gain applies to random access over large memory; a small, cache-resident hot path will see less.

**Source:** [Low Latency Optimization: Understanding Huge Pages](https://www.hudsonrivertrading.com/hrtbeat/low-latency-optimization-part-1/)

### Optiver: speed of change, not only speed {#optiver}

Optiver's hardware lead writes that the FPGA team does not accept a six-month hardware release cycle: it aims to go from idea to code, verification and release in **hours or days**. In one intern project, reworking how software hands data to the FPGA cut the software's worst-case waiting time by **88%**. The firm gives no absolute latencies.

An outside profile of the firm adds that Optiver now invests substantially more in better models than in lower latency.

**What to take from it:** the CPU–FPGA boundary is often the bottleneck. And once you are fast enough, the ability to change quickly is worth more than the next few nanoseconds.

**Sources:** [FPGA Hardware at Optiver (May 2025)](https://www.optiver.com/insights/technology-blog/fpga-hardware-at-optiver-making-impact-at-speed-and-scale/) · [intern projects](https://optiver.com/working-at-optiver/career-hub/turning-ideas-into-reality-chicago-summer-tech-interns/) · [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/optiver)

### LMAX: Java, tuned from disk to garbage collector {#lmax}

LMAX runs an FX exchange in Java and has documented its tuning in unusual detail. Two results:

- **Disk journal:** write latency started at 200–400 µs with 1 ms spikes. A newer kernel with ext4 brought it to 50–100 µs; new hardware then brought it to **10–20 µs**, with spikes up to 300 µs traced to the journal rolling over to a new file.
- **Garbage collection:** moving to Azul's Zing virtual machine improved latency by **up to 50%**.

**What to take from it:** find the largest source of jitter, fix it, measure again. These posts are about ten years old: copy the method, not the settings.

**Sources:** [Improving journalling latency](https://technology.lmax.com/posts/improving-journalling-latency/) · [LMAX on Zing](https://www.lmax.com/press-centre/lmax-exchange-getting-50-improvement-latency-azuls-zing-jvm/)

## Cloud and crypto venues {#cloud}

### EDX Markets: a new exchange in seven months {#edx}

The institutional crypto venue EDX Markets reports a **73 µs median round trip** and no unplanned outages in more than a year of production. It was built in about seven months on Aeron Cluster, with three nodes for failover, and it runs **on its own premises**, not in a public cloud.

**Source:** [Aeron case study](https://aeron.io/case-studies/edxm-low-latency-exchange/)

### AWS: bare metal versus virtual machines {#aws}

AWS tested both for crypto trading. **Bare metal improved the median by 1.2–3.3 µs (6–14%) and P99.9 by 3.3–10.9 µs (15–29%)**: removing the hypervisor helps the tail most.

Message round trips between servers (P99, c6in.16xlarge in one cluster placement group):

| Aeron version | 100K msg/s | 1M msg/s |
|---|---|---|
| Open source (Java driver) | 32 µs | 57 µs |
| Open source (C driver) | 43 µs | 84 µs |
| Premium, with kernel bypass | **29 µs** | **39 µs** |

Placement matters too. In tests with the crypto exchange One Trading, putting client and exchange in a *shared* cluster placement group cut high-rate P99 latency by **41%** compared with network peering alone.

**What to take from it:** cloud networking costs tens of microseconds, against 1–2 µs between co-located servers. That is fine where the exchange itself lives in the cloud, as many crypto venues do. Bypass matters most under load.

**Sources:** [AWS tick-to-trade, part 2](https://aws.amazon.com/blogs/web3/optimize-tick-to-trade-latency-for-digital-assets-exchanges-and-trading-platforms-on-aws-part-2/) · [Aeron on AWS, 2025](https://aws.amazon.com/blogs/industries/aeron-on-aws-2025-performance-benchmark-results/) · [One Trading](https://aws.amazon.com/blogs/industries/one-trading-exchange-and-aws-cloud-native-colocation-for-crypto-trading/)

### CME: futures markets move to Google Cloud {#cme}

CME is moving its markets to a dedicated Google Cloud platform. In October 2026 it said the new Aurora facility should open for client testing in **mid-2027**, with co-location there in **late 2027**; the migrations run into 2028. It has not published a latency figure for the new platform that we could find.

**What to take from it:** if you trade CME, plan to re-measure and re-tune your whole network path. Check CME's own notices, because dates have already changed.

**Source:** [CME Group, October 2026](https://www.cmegroup.com/media-room/press-releases/2026/10/12/cme-group-announcescloudmigrationmilestones)

## Which solution fits which target {#choosing}

Our reading of the examples above, not a published standard:

| Your target | What the examples point to |
|---|---|
| **Tens to hundreds of ns** | FPGA for the whole hot path, co-located. Races against the fastest firms. |
| **1–5 µs** | Tuned bare metal in co-location, a high-clock CPU, kernel bypass, C++ or Rust. |
| **10–100 µs** | Good bare metal, or well-placed cloud instances with kernel bypass. Java is practical. |
| **Over 100 µs** | Ordinary servers or cloud. Spend the effort on the strategy. |

**To compare your own server:** measure network latency with [sockperf](/summaries/tools/#sockperf) against the STAC-N1 rows, core-to-core latency with [c2clat](/summaries/tools/#c2clat) against the Blackcore table, and operating-system jitter with [sysjitter](/summaries/tools/#sysjitter). Different tools give different numbers, so treat this as a sanity check. [The Guide](/guide/) explains how to close the gap.

## How this page was compiled {#method}

Figures were collected in December 2026. Most source sites could not be opened directly from our research environment, so figures were taken from search extracts of the source pages rather than from a full read of each document. **Check the linked original before quoting a number or making a purchase.** Corrections are welcome: [open an issue](https://github.com/datar/low-latency-system/issues).
