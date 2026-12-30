---
title: "Summaries — Server Hardware & CPUs"
description: "Plain-language summaries of the server hardware and CPU tuning references in the collection."
permalink: /summaries/hardware/
translation: /zh/summaries/hardware/
nav: home
---

# Reference Summaries: Server Hardware & CPUs

[← Back to the reference list](/#server-hardware--cpus) · Each entry below summarizes one reference from the collection, so you can decide whether it is worth your reading time.

---

## AMD EPYC 9686F — High-Frequency EPYC 9006 {#epyc-9686f}

**Source:** [phoronix.com review](https://www.phoronix.com/review/amd-epyc-9686f) · [AMD product page](https://www.amd.com/en/products/processors/server/epyc/9006-series/amd-epyc-9686f.html) · <span class="lvl lvl-i">intermediate</span> · November 2026

The high-frequency part of AMD's 6th-generation EPYC 9006 "Venice" family (Zen 6), which became available on November 10, 2026. It has 96 cores, boosts to 5.3 GHz, and carries 384 MB of L3 cache, 16 memory channels and 96 lanes of PCIe 6.0 on the new SP7 socket. Power is high, configurable from 400 to 600 W, so it makes more sense for a server that runs many tasks than for one that runs a single strategy. Phoronix tests general Linux workloads, not trading, so measure core-to-core and network latency yourself before moving from an EPYC 9005 F-series part.

## AMD EPYC 9005 BIOS & Workload Tuning Guide (Pub 58467) {#amd-9005-tuning}

**Source:** [docs.amd.com](https://docs.amd.com/v/u/en-US/58467_amd-epyc-9005-tg-bios-and-workload) · <span class="lvl lvl-a">advanced</span> · rev 2.2, June 2026

AMD's official tuning guide for 5th-gen EPYC "Turin" (9005-series) servers. It replaces the 2018 PDF this site used to link. It goes through the BIOS options that affect latency on the SP5 platform: power/performance determinism, C-state control, SMT, NUMA-per-socket (NPS) modes, Infinity Fabric and memory-clock configuration. Tables list recommended settings by workload, which you can use directly for a low-latency trading server on chips like the EPYC 9575F.

## Dell PowerEdge 16G BIOS Tuning Guide — Low Latency {#dell-16g}

**Source:** [infohub.delltechnologies.com](https://infohub.delltechnologies.com/en-us/l/poweredge-bios-performance-and-workload-tuning-guide-for-16g/low-latency-17/) · <span class="lvl lvl-i">intermediate</span> · 2023–2024, maintained

Dell's replacement for its 2010 "Configuring Low-Latency Environments on PowerEdge Servers" whitepaper (now dead). The low-latency chapter explains which System Profile to select and how it disables deep C-states, locks the CPU governor and tunes memory frequency for deterministic response; surrounding chapters give the full BIOS option reference so you understand the throughput/power/latency trade-off each setting makes. You can apply these settings directly on a Dell trading server.

## Configuring HPE ProLiant Servers for Low-Latency Applications {#hpe-low-latency}

**Source:** [hpe.com/psnow](https://www.hpe.com/psnow/doc/c01804533) · <span class="lvl lvl-i">intermediate</span> · updated through ProLiant Gen11

HPE's low-latency whitepaper. This site has linked it since 2018; the address changed when HPE closed its old support portal. It covers BIOS workload profiles, disabling power-management SMIs (a common source of multi-microsecond jitter on HPE boxes), jitter-smoothing options, and OS-level recommendations. Note that HPE's overclocked "Trade and Match" Apollo servers are discontinued; overclocked servers now come from specialist vendors, but this guide still applies to standard ProLiants.

## Intel Xeon 6 Performance & Power Profiles (incl. Latency Optimized Mode) {#intel-xeon6-profiles}

**Source:** [builders.intel.com PDF](https://builders.intel.com/docs/networkbuilders/intel-xeon-6-processors-performance-and-power-profiles-1746785299.pdf) · <span class="lvl lvl-a">advanced</span> · April 2025

Intel's own technical article documenting Xeon 6 (Granite Rapids) performance and power profiles: the out-of-box default, **Latency Optimized Mode** (holds uncore/mesh frequency high instead of downclocking) and Efficiency Latency Control (ELC). Explains what each profile does to core/uncore frequency behavior and when to choose latency-optimized settings over performance-per-watt defaults. Intel's older series, "Optimizing Computer Applications for Latency", has been retired; this is the nearest replacement.

## Phoronix — Xeon 6 Latency Optimized Mode Benchmarks {#phoronix-lom}

**Source:** [phoronix.com](https://www.phoronix.com/review/intel-latency-optimized-mode) · <span class="lvl lvl-i">intermediate</span> · early 2025

Independent benchmarks of Intel's Latency Optimized Mode. Before it existed, people got a similar effect by fixing the uncore frequency by hand. Across a broad set of tests the geometric-mean gain was about 17%, with an acceptable increase in power. Also explains how the feature interacts with ELC policies and RAPL/TDP limits. Worth reading before you buy or tune a Xeon 6 server.

## Xeon 6 High-Priority Cores (Intel SST-BF) Explained {#sth-sst}

**Source:** [servethehome.com](https://www.servethehome.com/intel-xeon-6-high-priority-and-low-priority-cores-explained/) · <span class="lvl lvl-b">beginner</span> · 2024–2025

Explains Intel Speed Select Base Frequency (SST-BF), which lets a subset of "high-priority" cores run at a guaranteed higher base frequency while the rest run lower. For latency-sensitive systems this means hot trading threads can be pinned to guaranteed-fast cores for deterministic clocks regardless of load. It also explains why CPUs with many cores need to run some of them faster than others.

## Chips and Cheese — Xeon 6 Memory Subsystem Deep Dive {#chips-cheese-xeon6}

**Source:** [chipsandcheese.com](https://chipsandcheese.com/p/a-look-into-intel-xeon-6s-memory) · <span class="lvl lvl-a">advanced</span> · September 2025

Measures the numbers that matter most when you choose a CPU for trading: Xeon 6 L3 latency (~33 ns), local DRAM latency (~131 ns), and core-to-core latency (50–80 ns, even across EMIB-stitched compute dies). Directly compares Intel's mesh against AMD EPYC's CCD/Infinity Fabric design: Intel wins on cross-die cache coherence (core-to-core messaging), AMD wins on raw local memory latency. It shows why core-to-core latency matters when choosing hardware.

## core-to-core-latency — Measure Your CPU's Topology {#c2c-latency}

**Source:** [GitHub](https://github.com/nviennot/core-to-core-latency) · <span class="lvl lvl-i">intermediate</span> · 2022, still the reference dataset

An open-source Rust tool that measures inter-core communication latency via cache-coherence operations, with a large community results database across Intel, AMD, ARM and Apple CPUs. The heatmaps show the effect of topology clearly: ~8–25 ns within a CCX, 85–180 ns across CCD boundaries, 2–3.6× penalties across sockets. Trading firms and overclocked-server vendors use this class of tool (alongside rigtorp's `c2clat`) to validate thread-pinning maps and shortlist CPUs.

## Blackcore — Why Overclocked Servers Still Win in Trading {#blackcore}

**Source:** [blackcoretech.com](https://www.blackcoretech.com/knowledge/maximize-your-trading-potential-embrace-overclocking-to-stay-ahead-of-the-curve) · <span class="lvl lvl-b">beginner</span> · 2023–2025 (vendor content)

Blackcore, which makes overclocked trading servers, explains the benefits. Besides a higher clock, a tuned system cuts RAM latency (~34% claimed), cache access time (~30%) and PCIe latency versus stock servers. The wider Knowledge Center covers binning, liquid cooling, 16-hour burn-in and validation tooling (Prime95, Intel MLC, pcie-lat, c2clat). These are a vendor's own claims, so read them with some caution, but the article is specific about how a trading server differs from an ordinary enterprise one. HPE left this market when it retired the Apollo "Trade and Match" line.

## hft-server-settings — Community Checklist {#hft-server-settings}

**Source:** [GitHub](https://github.com/twanas/hft-server-settings) · <span class="lvl lvl-i">intermediate</span> · ~2020–2024

A community-maintained checklist of concrete server settings used in real HFT deployments: BIOS items (disable hyper-threading and deep C-states, static high-performance profile, NUMA guidance), kernel boot parameters, IRQ/NIC/socket alignment and CPU-pinning conventions. It is short and lists only the settings people usually change, so it works as a quick reference next to the longer Rigtorp and Red Hat guides.

## Optimizing Computer Applications for Latency — Intel (parts 1 & 2) {#intel-latency-articles}

**Source:** [Part 1: hardware](https://www.intel.com/content/www/us/en/developer/articles/technical/optimizing-computer-applications-for-latency-part-1-configuring-the-hardware.html) · [Part 2: applications](https://www.intel.com/content/www/us/en/developer/articles/technical/optimizing-computer-applications-for-latency-part-2-tuning-applications.html) · <span class="lvl lvl-i">intermediate</span> · ~2017 (historical)

Two articles from Intel, relocated after software.intel.com was retired (the old URLs this site carried are dead). Part 1 covers hardware configuration — C-states, Turbo, memory population, BIOS settings; Part 2 covers application tuning — profiling with VTune, cache optimization and threading. The concepts still hold, but for current silicon read them alongside the Xeon 6 profile documents above.

## Lenovo/IBM Linux Performance and Tuning Guidelines {#lenovo-redp}

**Source:** [lenovopress.lenovo.com](https://lenovopress.lenovo.com/redp4285) · <span class="lvl lvl-b">beginner</span> · 2008 (historical — superseded)

The old IBM Redpaper this site linked for years, still online at Lenovo Press but frozen at April 2008 (IBM System x, kernel 2.6). Kept only for historical interest. Many later guides copied its structure (understand, measure, then tune CPU/memory/disk/network), but the specific recommendations are obsolete. Use the RHEL 9 documentation and the vendor guides above instead.
