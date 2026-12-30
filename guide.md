---
title: "The Complete Guide to Low Latency Trading Systems"
description: "A one-page guide to low-latency trading systems, from basic concepts to advanced techniques, with 2026 numbers."
permalink: /guide/
translation: /zh/guide/
nav: guide
---

# The Complete Guide to Low-Latency Trading Systems

*From beginner to advanced on one page. Updated December 2026. Each technique links to a reference in the [collection](/).*

## Contents
{:.no_toc}

* TOC
{:toc}

---

## 1. What "low latency" means {#what-low-latency-means}

When a price changes on an exchange (a *tick*), your system reacts by sending an order (a *trade*). The time between the two is the **tick-to-trade latency**, the most common metric in this field. [Databento](https://databento.com/microstructure/tick-to-trade) has a good definition.

Electronic markets work in arrival order. If two firms see the same mispricing, the faster one gets the trade and the slower one misses it, or trades at a stale price. Being fast on average is not enough; **the slowest responses also have to be fast and predictable**. A system that usually takes 1 µs but sometimes takes 1 ms is not usable, because the slow responses tend to come when the market is moving. This is why people in the field care about **jitter** (variation in latency) as much as speed, and report percentiles (p99, p99.9, max) instead of averages.

Some orders of magnitude to get used to first:

| Time | What happens in it |
|---|---|
| 1 ns | Light travels ~30 cm; ~4-5 CPU clock cycles |
| ~1–4 ns | L1 cache hit; a layer-1 switch forwards a packet (Arista 7130: ~4 ns) |
| ~14 ns | The fastest published FPGA tick-to-trade (STAC-T0 record, 2024) |
| ~30–40 ns | L3 cache hit; FPGA market-data mux (MetaMux: ~39 ns) |
| ~100 ns | DRAM access; core-to-core message across CPU chiplets |
| ~500 ns–2 µs | A whole software tick-to-trade path with kernel bypass |
| ~10–50 µs | A well-tuned kernel network round trip; one bad TLB shootdown |
| ~1 ms | A garbage-collection pause; light travels ~200 km in fiber |

Two things follow from the table. First, **distance is expensive**. At nanosecond scale even cable length matters, so firms pay for racks in the exchange's data center (co-location), and microwave links run between Chicago and New York because radio travels faster through air than light does through glass. Second, **any layer can slow you down**. A well-tuned application still loses time if the OS interrupts it, the network card buffers its packets, or a switch queues them.

> **Suggested reading order for beginners:** [Tick-to-trade latency](/summaries/networking/#tick-to-trade) → [Kernel bypass (Cloudflare)](/summaries/networking/#cf-kernel-bypass) → [Matt Godbolt on how CPUs work](/summaries/software/#godbolt-cpu) → [Timur Doumler, What is Low Latency C++?](/summaries/software/#doumler)

## 2. Anatomy of a trading system: where the time goes {#anatomy}

A minimal electronic trading system looks like this:

```
Exchange ──market data (UDP multicast)──▶ [switch] ─▶ [NIC] ─▶ feed handler
                                                                    │
                                                              order book / strategy
                                                                    │
Exchange ◀──order entry (TCP)─────────── [switch] ◀─ [NIC] ◀─ execution gateway
```

The time goes, roughly in this order, to:

1. **Wire → NIC (network)**: propagation through fiber/copper, switch forwarding, NIC PHY/MAC. Layer-1 switches cut this to ~4 ns; at 25GbE, forward error correction (FEC) alone adds ~100 ns, so some firms turn it off on short links.
2. **NIC → application (host ingress)**: DMA, then either the kernel network stack (microseconds) or a kernel-bypass stack reading directly from user space (hundreds of nanoseconds).
3. **Decode & book build**: parsing the exchange protocol (e.g. ITCH over MoldUDP64) and updating an order book. This depends only on CPU and cache.
4. **Decision**: the strategy logic itself. Fast systems compute decisions in advance and only look them up here, which takes nanoseconds. They do not run a model at this point.
5. **Order out (host egress + network)**: serialize the order (e.g. OUCH over SoupBinTCP), through the NIC (cut-through transmit features like CTPIO help), back through the switch.

The next sections cover these steps one by one. **They affect each other.** For example, a network card attached to the wrong NUMA node slows down steps 2–5, and an active kernel timer tick adds jitter to steps 3–4 however good the code is.

**Three types of technology** (2026 numbers):

| Type | Tick-to-trade | Cost & flexibility |
|---|---|---|
| Tuned software (kernel bypass, C++/Rust) | ~1–2 µs | Cheapest and most flexible; the usual starting point |
| FPGA (hybrid CPU+FPGA) | ~50–500 ns; record 13.9 ns | Needs a hardware team; common among firms that compete on speed |
| ASIC / eFPGA | ~10–50 ns, very stable | Expensive and hard to change; only the largest firms |

For measured results from servers, exchanges and trading firms, see [Real-World Examples](/examples/).

## 3. Measure first {#measure-first}

Set up your measurements before you change any BIOS setting. Without them you cannot tell whether a change helped.

- **Benchmark code** with [Google Benchmark](/summaries/software/#google-benchmark) and cycle-accurate timing ([the rdtsc methodology](/summaries/timing/#rdtsc-paper)); profile with `perf` and [Brendan Gregg's tools](/summaries/linux-tuning/#gregg). Flame graphs show where the time goes, and eBPF/bpftrace helps you find out why.
- **Measure OS jitter** with [cns-sysjitter](/summaries/tools/#sysjitter) or [cyclictest/rtla](/summaries/tools/#cyclictest): spin a thread on each core and record every interruption. This tells you whether your core isolation works.
- **Measure the machine's topology** with [core-to-core-latency or c2clat](/summaries/tools/#c2clat): they show the communication latency between every pair of cores, which you need when placing threads.
- **Measure on the wire.** Production systems use passive taps with nanosecond timestamps ([Corvil/Pico](/summaries/tools/#corvil)). For audited product comparisons, see the [STAC benchmarks](/summaries/tools/#stac).
- **Report percentiles**, not averages. Pay most attention to p99.9 and max.

Change one thing at a time and keep a jitter measurement running while you do. Many "optimizations" lower the average but make the tail worse.

## 4. Hardware and BIOS {#hardware}

*Full section references: [Server Hardware & CPUs](/#server-hardware--cpus).*

**CPU choice (2026).** For the latency path, clock speed and cache size matter more than the number of cores:

- **Overclocked servers** (Blackcore, Hypertec CIARA) are the fastest option for software. They use selected, liquid-cooled Xeon/Core chips at ~5+ GHz on all cores, with the BIOS tuned and the machine burned in before delivery. Overclocking also cuts RAM latency (~34%), cache latency (~30%) and PCIe latency. HPE used to sell an overclocked line, "Trade and Match", but has discontinued it.
- **AMD EPYC 9006 "Venice"** (Zen 6, available since November 2026) is the newest generation. The [9686F](/summaries/hardware/#epyc-9686f) offers 96 cores at up to 5.3 GHz, 384 MB of L3 and PCIe 6.0. We have found no published trading-latency tests for it yet.
- **AMD EPYC 9005 F-series** (e.g. 9575F: 64 cores, 5.0 GHz boost, 256 MB L3) is the usual high-frequency choice if you need a standard server. On a smaller budget, the single-socket **EPYC 4004/4005 X3D** parts have 128 MB of L3 (3D V-Cache), enough to keep the order book in cache (~49 cycles for L3, ~350 for DRAM).
- **Intel Xeon 6** has three relevant features: Latency Optimized Mode, which keeps the mesh/uncore frequency high ([~17% measured gain](/summaries/hardware/#phoronix-lom)); Efficiency Latency Control; and SST-BF, which guarantees a higher base frequency on some cores for your hot threads. The newer Xeon 6+ "Clearwater Forest" (June 2026) uses efficiency cores at about 3.2 GHz and is built for density, so it does not suit this work.
- **Look at topology, not only the brand**: Intel's mesh gives 50–80 ns core-to-core even across dies; AMD is ~8–25 ns inside a CCX but 150–180 ns across CCDs. Measure with c2clat, then pin threads that talk to each other to nearby cores.

**Common practice:**

- **Single socket** for the latency path. Cross-socket hops cost 2–3.6× on core-to-core latency; put the NIC, its memory and the pinned cores on one socket/NUMA node. Dual-socket boxes are for throughput work (risk, backtesting).
- **BIOS settings** ([AMD guide](/summaries/hardware/#amd-9005-tuning), [Dell](/summaries/hardware/#dell-16g), [HPE](/summaries/hardware/#hpe-low-latency), [community checklist](/summaries/hardware/#hft-server-settings)): SMT/Hyper-Threading **off**; C-states beyond C1 **off** (or all off); maximum-performance/deterministic power profile; turbo on; uncore frequency fixed high; power/utilization-monitoring SMIs **off** (an SMI stalls the machine for several microseconds and the OS cannot see it); memory at max rated speed, all channels populated; unused devices disabled.

## 5. Linux tuning {#linux}

*Full section references: [Linux OS Tuning](/#linux-os-tuning).*

The goal is to give your hot threads cores of their own that nothing else interrupts. With the right configuration, Linux jitter can be very low. These steps are drawn from the [Red Hat](/summaries/linux-tuning/#rhel-rt), [Rigtorp](/summaries/linux-tuning/#rigtorp-guide) and [SUSE](/summaries/linux-tuning/#suse-cpu-isolation) references:

1. **Partition the machine.** Put kernel threads, interrupts and daemons on a few cores and isolate the rest for the application. The `tuned` **cpu-partitioning** profile automates this and is Red Hat's recommended starting point.
2. **Isolate fully; `isolcpus` alone is not enough.** It removes cores from the scheduler but timer ticks and RCU callbacks still fire ([a real case study: 200 µs spikes every 4 ms on "isolated" cores](/summaries/linux-tuning/#isolcpus-hft)). You also need `nohz_full=` (cuts the tick to one per second), `rcu_nocbs=` (moves RCU callbacks elsewhere) and `irqaffinity=` (sends interrupts to the other cores). Cgroup-v2 isolated partitions can replace `isolcpus=`.
3. **Avoid frequency and sleep-state changes.** Use the performance governor and limit C-states through `cpu_dma_latency` (tuned's latency profiles do this). Waking from a deep C-state costs tens of microseconds.
4. **Memory.** Use static hugepages (fewer TLB misses), `mlockall()` (no page faults), and turn off swap, transparent hugepages and automatic NUMA balancing. Watch for [TLB shootdowns](/summaries/linux-tuning/#tlb-shootdowns): when any thread calls `munmap` or `madvise`, it can interrupt every core the process runs on. Allocate memory in advance and never free it on the hot path.
5. **Security mitigations.** `mitigations=off` is common on trading hosts that are physically secured and not shared. Mitigations used to cost 15–25%; newer CPUs fix more in hardware and lose less. Assess the risk for each host.
6. **PREEMPT_RT.** Real-time preemption has been **in mainline Linux since 6.12 (Nov 2024)**, so it no longer needs patches, and `kernel-rt` ships with standard RHEL 9/10. If you build your own kernels, 7.3 is the [2026 long-term release](https://www.phoronix.com/news/Linux-7.3-LTS-Confirmed), maintained until at least October 2028. RT improves *worst-case* scheduling latency, sometimes at a small cost in throughput, so many trading systems stay with a tuned standard kernel and busy-polling. Red Hat's rule of thumb is that tuning the standard kernel gets you ~90% of the gain.
7. **Verify.** Run `rtla timerlat`/`osnoise` (kernel 5.17+), sysjitter or cyclictest after every change.

## 6. The network {#network}

*Full section references: [Networking, NICs & Kernel Bypass](/#networking-nics--kernel-bypass).*

**Learn how the kernel path works first** ([CUBRID's introduction](/summaries/networking/#cubrid), [packagecloud's source-level walkthrough](/summaries/networking/#packagecloud), [ntk148v's guide](/summaries/networking/#ntk148v)). The kernel stack costs microseconds per packet (syscalls, copies, interrupts, softIRQs) and handles roughly 1M pps per core. Multi-queue NICs, RSS/RFS, IRQ affinity, NUMA-local placement and busy-polling help a lot: Cloudflare reached [1M+ pps without bypass](/summaries/networking/#cf-million-packets), and another engineer got [5× the throughput on a real server](/summaries/networking/#talawah) and measured each step. If you don't need the last microsecond, [staying in the kernel is simpler](/summaries/networking/#cf-kernel-tcp), because routing, firewalls and your usual tools keep working.

**Kernel bypass** is standard on the trading hot path. The network card is mapped into user space, and the application polls it instead of waiting for interrupts:

- **AMD Solarflare**: [Onload](/summaries/networking/#openonload) speeds up existing sockets programs without code changes (open source since 2021; also runs on other NICs via AF_XDP). **ef_vi** is a raw layer-2 API with the lowest latency, and **TCPDirect** sits between the two. All three are covered in [UG1586](/summaries/networking/#onload-guide).
- **NVIDIA (formerly Mellanox)**: **XLIO** replaced VMA for socket acceleration. For market data there is [Rivermax + NEIO FastSockets](/summaries/networking/#rivermax) (2025, ~0.25 µs serialization). For a fully custom data path, use DPDK's mlx5 driver.
- **DPDK** suits programs that handle the whole packet path themselves, such as feed handlers and gateways. **AF_XDP** is a little slower but easier to operate. **io_uring** helps general async I/O but does not suit the tick-to-trade path.

**NICs (2026)**: AMD Solarflare **X4** (Oct 2025, custom ASIC, PCIe Gen5, CTPIO cut-through TX) is the first choice for software trading. [Audited host-to-host results](/examples/#stac-n1) are 1.03 µs mean and 1.18 µs P99, and on supporting CPUs it can [write packets straight into the CPU cache](/summaries/networking/#x4-sdci). The older **X3522**/X2522 are still widely used. The [Cisco Nexus SmartNIC (ex-ExaNIC)](/summaries/networking/#exanic) has a 568 ns trigger-to-response but is in maintenance mode. NVIDIA ConnectX-7/8 are common for market-data fan-out, capture and RoCE backends.

**Switches**: [Arista 7130](/summaries/networking/#arista-7130) has been the main ultra-low-latency choice since Cisco stopped selling the ex-Exablaze Nexus 3550 line in 2023: layer-1 forwarding ~4 ns, MetaMux FPGA multiplexing ~39 ns, MetaWatch tapping with sub-ns timestamps. Conventional low-latency switches (~150–250 ns) are used for aggregation.

**RDMA/InfiniBand**: connections to exchanges now use Ethernet UDP multicast. RDMA is mostly used on *internal* networks as RoCEv2, for data distribution, storage and capture, at ~2–5 µs. If you build one of these, start with the [RDMA programming manual](/summaries/networking/#rdma-manual).

## 7. The code {#code}

*Full section references: [Programming Languages & Code](/#programming-languages--code).*

Which language you choose matters less than knowing how the hardware runs your code. People in the field call this **mechanical sympathy**.

- **Use the cache well.** Data layout has the largest effect. Prefer contiguous arrays to node-based containers, and sorted vectors to maps. Give each writer its own cache line, padded with `std::hardware_destructive_interference_size`, to avoid false sharing. For an order book, how you store the data matters more than the algorithm ([Gross 2024](/summaries/software/#gross-2024)).
- **Nothing slow on the hot path.** No allocations, no syscalls, no exceptions thrown, no locks, no page faults. Preallocate everything, pin threads, and busy-poll instead of sleeping. Code that rarely runs drops out of the instruction cache and branch predictor, so run it regularly with dummy data. This **cache warming** and `constexpr` (computing at compile time) gave the two largest gains in the [Imperial College study](/summaries/software/#hft-paper).
- **Concurrency: pass messages, share little.** The usual design is single-threaded business logic fed by lock-free SPSC queues ([build one from scratch](/summaries/software/#frasch-spsc), [rigtorp's implementations](/summaries/software/#rigtorp)). Learn the memory model properly ([Pikus on atomics](/summaries/software/#pikus-atomics), [Sutter's two-parter](/summaries/software/#sutter-lockfree), [Vyukov's 1024cores](/summaries/software/#vyukov-1024cores)). "Lock-free" only guarantees that the program as a whole keeps making progress; it does not make code faster by itself.
- **Languages.** **C++** is still the most widely used and has the best libraries. **Rust** now has similar latency and is growing fast; see [Databento's comparison](/summaries/software/#rust-vs-cpp). **Java** can reach low microseconds if you avoid creating garbage: [LMAX Disruptor, Chronicle Queue](/summaries/software/#disruptor-chronicle), [Aeron](/summaries/software/#aeron) for messaging/clustering, and pauseless GC via [Azul C4](/summaries/software/#azul-zing) or OpenJDK's generational ZGC (JDK 21+).
- **Know the protocols.** Real systems speak ITCH/OUCH over MoldUDP64/SoupBinTCP or each exchange's own protocol. [Databento's guides](/summaries/software/#databento-micro) are easy to read.
- **Learn from exchange architecture.** Run the business logic on a single thread, write events to an ordered log, and replicate the state machine for failover. This is faster than distributed locking and easier to get right ([Thompson, Evolution of Financial Exchange Architectures](/summaries/software/#thompson-exchange)).

## 8. FPGA & ASIC {#fpga}

*Full section references: [FPGA & Hardware Acceleration](/#fpga--hardware-acceleration).*

Software is hard to push much below 1 µs. To go further, the data path moves into hardware:

- **The advantage of an FPGA** is stable latency. It parses the feed, updates the book, decides and sends the order in hardware logic, so caches, schedulers and interrupts have no effect. Tick-to-trade is typically tens to hundreds of nanoseconds ([an example ITCH/OUCH design](/summaries/fpga/#dgway-itch-ouch)).
- **The current record**: AMD's [Alveo UL3524](/summaries/fpga/#ul3524) (2023) was the first FPGA card purpose-built for trading (<3 ns transceivers); on it, Exegy + AMD set the [13.9 ns STAC-T0 record](/summaries/fpga/#stac-t0-record) (2024) using an asynchronous (clockless) critical path with ~200 ps jitter. The UL3422 (2024) is a cheaper version.
- **The usual architecture is hybrid**: FPGA handles the wire-speed hot path; software (kernel-bypass C++) handles strategy, risk and everything that changes daily. You can buy ready-made components from [Orthogone](/summaries/fpga/#orthogone) (17.1 ns MAC/PCS, 6.2 ns TX TCP offload), Exegy/Enyx, [Algo-Logic](/summaries/fpga/#algo-logic), Xelera (FPGA ML inference).
- **Beyond FPGAs**: the largest firms put functions that never change into **ASICs** (10–50 ns, expensive, impossible to change later) or ASICs with an embedded FPGA. Some are also starting to run ML inference on the critical path ([overview](/summaries/fpga/#ateam-fpga)).

## 9. Time: synchronization & timestamping {#time}

*Full section references: [Time Synchronization & Timestamping](/#time-synchronization--timestamping).*

Without accurate clocks you cannot measure latency properly or meet the regulations:

- **Regulation**: EU MiFID II RTS 25 requires HFT firms to stay within **100 µs of UTC with 1 µs timestamp granularity**, documented and traceable ([the requirement mapped to Linux](/summaries/timing/#mifid-rts25); note RTS 25's successor is being drafted in the ongoing MiFID review).
- **PTP (IEEE 1588-2019) with hardware timestamping** is the standard approach: [linuxptp](/summaries/timing/#linuxptp) (`ptp4l` + `phc2sys`) on a hardware-timestamping NIC reaches ~3 µs conservatively, ~10 ns on good hardware. [Accuracy can differ by 45× between NICs](/summaries/timing/#nic-ptp-accuracy), so measure yours. [Meta's deployment](/summaries/timing/#meta-ptp) (~436 ns worst-case, open-source stack) is a good example at large scale.
- **Time servers**: the open-source [OCP Time Card](/summaries/timing/#time-card) (GNSS + atomic clock on a PCIe card) turns an ordinary server into a stratum-1 time source, so you don't need a dedicated appliance.
- **Sub-nanosecond**: [White Rabbit](/summaries/timing/#white-rabbit) was developed at CERN and is now the PTP High Accuracy profile. [Deutsche Börse offers it to co-location customers](/summaries/timing/#eurex-wr), who can sync directly to the exchange's clock.
- **Inside the box**: cycle-accurate timing via invariant TSC and the [rdtsc methodology](/summaries/timing/#rdtsc-paper).

## 10. What real systems achieve {#real-world}

Some published numbers to compare your targets with:

- **A tuned, off-the-shelf server** passes a small message between two hosts in [1.03 µs on average and 1.18 µs at P99](/examples/#stac-n1), before any trading logic.
- **The fastest firms at Eurex** respond in [2.787 µs](/examples/#eurex), measured at the exchange and including its co-location network. About ten were within some 43 ns of that.
- **Exchanges** that reach 10–100 µs are doing well: [NYSE Pillar at ~26 µs](/examples/#nyse), [EDX Markets at 73 µs](/examples/#edx).
- **Public cloud** adds [tens of microseconds](/examples/#aws) between servers, even with kernel bypass.

The [examples page](/examples/) has more numbers, says who measured them, and includes a table of [latency targets and solutions](/examples/#choosing).

## 11. Learning path {#roadmap}

**Stage 0: Basics (a few weeks).** Read [tick-to-trade](/summaries/networking/#tick-to-trade); watch [Godbolt on CPUs](/summaries/software/#godbolt-cpu) and [Doumler's two-parter](/summaries/software/#doumler); learn the [kernel network path](/summaries/networking/#cubrid). By the end you should be able to explain where a microsecond goes.

**Stage 1: Measuring (a few weeks).** Set up Google Benchmark, `perf` with flame graphs, sysjitter and c2clat on a Linux machine. Measure latency and jitter before any tuning, and write up the results.

**Stage 2: Tuning the machine (a month).** Work through the [BIOS checklist](/summaries/hardware/#hft-server-settings) and the [Linux steps](/summaries/linux-tuning/#rigtorp-guide): cpu-partitioning, `nohz_full`, IRQ steering, hugepages, governor. Measure again after each change, until sysjitter shows almost no interruptions on the isolated cores.

**Stage 3: Tuning the network (a month).** Start inside the kernel with multi-queue, RSS, IRQ affinity and busy-polling ([Cloudflare](/summaries/networking/#cf-million-packets), [talawah](/summaries/networking/#talawah)). Then try kernel bypass with [Onload](/summaries/networking/#openonload) or XLIO, and measure with [sockperf](/summaries/tools/#sockperf). Aim for an echo latency below 2 µs, and plot the distribution.

**Stage 4: Writing hot-path code (several months).** Build an SPSC queue [from scratch](/summaries/software/#frasch-spsc); learn [atomics](/summaries/software/#pikus-atomics) properly; write an ITCH parser and order book with cache-conscious layout; benchmark against the [Imperial study's findings](/summaries/software/#hft-paper). Code along with the [Optiver talks](/summaries/software/#gross-2024). Your finished feed handler and order book should make no allocations or system calls on the hot path.

**Stage 5: Production (ongoing).** Add PTP with hardware timestamps, passive capture, percentile monitoring, an architecture that supports deterministic replay ([Thompson](/summaries/software/#thompson-exchange)), and risk checks in the order path. Most people in the field work at this stage.

**Stage 6: Hardware (specialist).** Build FPGA designs for real protocols ([Design Gateway walkthrough](/summaries/fpga/#dgway-itch-ouch)), use vendor IP, and measure the way STAC-T0 does. This needs different skills, and most firms buy a solution before building their own.

---

*Found an error or a missing resource? [Open an issue](https://github.com/datar/low-latency-system/issues). The full reference list with per-item summaries is on the [home page](/), and the research behind this 2026 update is in the [research notes](/research/).*
