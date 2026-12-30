---
title: "Summaries — Networking, NICs & Kernel Bypass"
description: "Plain-language summaries of the networking, NIC, kernel-bypass and switch references in the collection."
permalink: /summaries/networking/
translation: /zh/summaries/networking/
nav: home
---

# Reference Summaries: Networking, NICs & Kernel Bypass

[← Back to the reference list](/#networking-nics--kernel-bypass) · Each entry below summarizes one reference from the collection, so you can decide whether it is worth your reading time.

---

## Onload User Guide (AMD UG1586) {#onload-guide}

**Source:** [docs.amd.com](https://docs.amd.com/r/en-US/ug1586-onload-user) · <span class="lvl lvl-a">advanced</span> · living document, v1.5 (2026)

The official, regularly updated manual for AMD's Solarflare acceleration software: Onload (transparent sockets acceleration), **ef_vi** (the lowest-latency raw layer-2 API) and **TCPDirect**. Covers installation, tuning knobs (spinning, interrupt handling, NUMA/IRQ affinity), hardware timestamping, and per-adapter latency test results for the X2/X3/X4 series. This replaces the old support.solarflare.com portal and openonload.org, both of which have closed.

## OpenOnload on GitHub {#openonload}

**Source:** [github.com/Xilinx-CNS/onload](https://github.com/Xilinx-CNS/onload) · <span class="lvl lvl-i">intermediate</span> · open-sourced 2021, active (v9.x)

OpenOnload is a user-level network stack that speeds up BSD-sockets programs without code changes. It has been fully open source since 2021. The repository shows how Onload preserves full sockets semantics (fork/exec, epoll, fd passing) while bypassing the kernel, and now includes an AF_XDP backend so it can even run on non-Solarflare NICs. The "OpenOnload Google Talk" PDF from openonload.org is now only available on the [Wayback Machine](https://web.archive.org/web/2020/http://www.openonload.org/openonload-google-talk.pdf).

## AMD Solarflare X4 Launch {#solarflare-x4}

**Source:** [amd.com blog](https://www.amd.com/en/blogs/2025/new-amd-solarflare-x4-low-latency-ethernet-adapter-set.html) · [ServeTheHome coverage](https://www.servethehome.com/amd-solarflare-x4-nics-launched-for-low-latency-trading/) · <span class="lvl lvl-b">beginner</span> · October 2025

AMD's launch post for its latest trading NIC family: the X4522 (2× 10/25/50GbE) and X4542 (up to 100GbE), built on a custom low-latency ASIC with PCIe Gen5 and CTPIO cut-through transmit, claiming up to 40% lower latency than prior Solarflare generations. AMD says 9 of the top 10 global exchanges use Solarflare.

## STAC-N1 Audits of the Solarflare X4 {#stac-n1-x4}

**Source:** [Supermicro/AMD, N1-20260926](https://docs.stacresearch.com/N1-20260926) · [Jabil/Intel, N1-20260801](https://docs.stacresearch.com/N1-20260801) · <span class="lvl lvl-i">intermediate</span> · autumn 2026

Two audited host-to-host latency tests using the X4 with Onload on RHEL 9.7. The Supermicro system (EPYC 9475F, 10GbE) averaged 1.03 µs with a P99 of 1.18 µs for 66-byte messages; the Jabil system (Xeon Gold 6558Q) averaged 1.59 µs with a P99 of 1.70 µs, and was the first STAC-N1 test at 100GbE and the first with forward error correction on. The link speeds differ, so do not read them as AMD versus Intel. Our [examples page](/examples/#stac-n1) has the full comparison and explains what the figures leave out.

## Smart Data Cache Injection with the X4 (AMD) {#x4-sdci}

**Source:** [AMD whitepaper (PDF)](https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/white-papers/x4-sdci-whitepaper.pdf) · <span class="lvl lvl-a">advanced</span> · vendor content

Normally a network card writes an arriving packet to main memory and the CPU then fetches it. Smart Data Cache Injection (SDCI) lets the card place the packet directly in the CPU's cache, saving that trip. In AMD's half-round-trip tests with 256-byte payloads, turning it on saved 46 ns with ef_vi, 32 ns with TCPDirect and 73 ns with Onload TCP. That is a useful gain when the whole path takes about 600 ns, but both the CPU and the network card must support it.

## Performance Tuning for Mellanox Adapters (NVIDIA) {#mellanox-tuning}

**Source:** [enterprise-support.nvidia.com](https://enterprise-support.nvidia.com/s/article/performance-tuning-for-mellanox-adapters) · <span class="lvl lvl-a">advanced</span> · maintained, current through 2025

Replaces the old "Performance Tuning Guidelines for Mellanox Network Adapters" PDF (the old mellanox.com link is dead). Walks through BIOS settings, PCIe configuration, NUMA and CPU affinity, IRQ moderation, and the `mlnx_tune` utility that automates the checks for ConnectX-class adapters. The advice on C-states, core isolation and interrupt steering applies to any low-latency network card.

## NVIDIA XLIO Documentation (successor to VMA) {#xlio}

**Source:** [networking-docs.nvidia.com/xlioswum](https://networking-docs.nvidia.com/xlioswum) · <span class="lvl lvl-a">advanced</span> · Rev 3.6x–3.70, 2025–2026

XLIO is NVIDIA's kernel-bypass sockets library and replaces Mellanox VMA (forked from VMA 9.2.2). The docs cover the `LD_PRELOAD` usage model, TCP/UDP offload paths, polling/spinning tuning and socket-scaling limits on ConnectX NICs. If you still use VMA, plan to move to XLIO. The old VMA docs are still at [networking-docs.nvidia.com/vmaswum](https://networking-docs.nvidia.com/vmaswum).

## Rivermax + NEIO FastSockets for Financial Services {#rivermax}

**Source:** [developer.nvidia.com blog](https://developer.nvidia.com/blog/maximizing-low-latency-networking-performance-for-financial-services-with-nvidia-rivermax-and-neio-fastsocket/) · <span class="lvl lvl-i">intermediate</span> · September 2025

NVIDIA's offering for trading on ConnectX cards: Rivermax kernel-bypass zero-copy streaming plus the NEIO FastSockets library on top. Benchmarks show ~0.25 µs serialization delay (claimed 8× faster than standard sockets) and 3.35M pps dropless UDP receive, with GPUDirect for NIC-to-GPU paths. Read it if you want to compare NVIDIA's stack with Onload for market data.

## RDMA Aware Networks Programming User Manual {#rdma-manual}

**Source:** [networking-docs.nvidia.com](https://networking-docs.nvidia.com/rdmaawareprogramming) · <span class="lvl lvl-a">advanced</span> · v1.7, maintained

NVIDIA's official RDMA programming manual, which replaces the dead mellanox.com PDF. Explains RDMA architecture, verbs, memory registration, queue pairs, completion handling and the `rdma_cm` connection API, with application skeletons. InfiniBand has almost disappeared from connections to exchanges since 2018. Trading firms now use RDMA mainly as **RoCEv2** on internal networks (distribution, storage, risk, capture; ~2–5 µs). Market data still arrives over Ethernet UDP multicast on kernel-bypass NICs.

## Arista 7130 Series — Layer-1 & FPGA Switching {#arista-7130}

**Source:** [arista.com](https://www.arista.com/en/products/7130-series) · <span class="lvl lvl-i">intermediate</span> · current; 25G generation Oct 2023

After Cisco stopped selling the Nexus 3550 (ex-Exablaze) switches in April 2023 without a replacement, Arista's 7130 family (from the Metamako acquisition) became the main choice for ultra-low-latency switching. The page covers Layer-1 crosspoint switches (~4 ns port-to-port), MetaMux (~39 ns FPGA multiplexing for exchange-facing links), MetaWatch (tap/aggregation with sub-ns timestamping), and the 25G generation (7132LB: 150 ns L3 at 25GbE). Firms now run 25GbE with FEC off over short links, because FEC alone adds 100 ns or more.

## Measuring the Latency of a 4 ns Switch (Arista) {#arista-4ns}

**Source:** [PDF](https://www.arista.com/assets/data/pdf/Latency-4ns-Switch-Solution-Brief.pdf) · <span class="lvl lvl-a">advanced</span> · ~2016, method still valid

A short engineering paper on how you even measure a device whose port-to-port latency (~4 ns) is below the resolution of ordinary test gear. Explains layer-1 switching, measurement methodology and error sources, and why sub-10 ns claims need careful qualification. After reading it you will be better able to judge vendor latency claims.

## Cisco Nexus SmartNIC (ex-ExaNIC) {#exanic}

**Source:** [datasheet](https://www.cisco.com/c/en/us/products/collateral/interfaces-modules/nexus-smartnic/datasheet-c78-743827.html) · [exanic-software on GitHub](https://github.com/cisco/exanic-software) · <span class="lvl lvl-i">intermediate</span> · maintenance mode

Cisco acquired Exablaze in December 2019 and rebranded the ExaNIC line as Nexus SmartNIC (K3P-S = ExaNIC X25, K3P-Q = X100), with published software trigger-to-response as low as 568 ns and 4 ns RX timestamps. The `libexanic` driver stack remains open on GitHub. The product line is effectively in maintenance mode and Cisco has left the ultra-low-latency switch business, so new projects tend to choose AMD Solarflare or an FPGA vendor. (The old exablaze.com blog has closed.)

## Kernel Bypass (Cloudflare) {#cf-kernel-bypass}

**Source:** [blog.cloudflare.com](https://blog.cloudflare.com/kernel-bypass/) · <span class="lvl lvl-b">beginner</span> · 2015 (still current)

Explains why the Linux kernel handles only about 1M packets/second per core, and the ways around it: PACKET_MMAP, PF_RING, DPDK, Netmap and Solarflare's ef_vi. Marek Majkowski shows that they all try to remove the same costs: syscalls, copies and interrupts. Easy to follow for beginners. It predates AF_XDP, so read up on that separately.

## How to Receive a Million Packets Per Second (Cloudflare) {#cf-million-packets}

**Source:** [blog.cloudflare.com](https://blog.cloudflare.com/how-to-receive-a-million-packets/) · <span class="lvl lvl-i">intermediate</span> · 2015 (techniques still current)

Takes a simple UDP receiver (~370k pps) to 1.1M+ pps using multi-queue NICs, RSS, `SO_REUSEPORT` and NUMA pinning, without leaving the kernel. It shows the per-core limits of the Linux stack and how much you gain by matching queues to cores. Trading systems need the same settings even when they *do* use bypass.

## Why We Use the Linux Kernel's TCP Stack (Cloudflare) {#cf-kernel-tcp}

**Source:** [blog.cloudflare.com](https://blog.cloudflare.com/why-we-use-the-linux-kernels-tcp-stack/) · <span class="lvl lvl-b">beginner</span> · 2016 (reasoning still valid)

When not to bypass the kernel. Leaving it means giving up its routing, firewall, reliable TCP and tools, so a full userspace stack only makes sense for a few latency-critical programs. The article compares a tuned kernel, partial bypass and full bypass, and you can make the same choice for each component of a trading system.

## Extreme HTTP Performance Tuning (talawah.io) {#talawah}

**Source:** [talawah.io](https://talawah.io/blog/extreme-http-performance-tuning-one-point-two-million/) · <span class="lvl lvl-a">advanced</span> · May 2021

Marc Richards tests Linux network tuning options one at a time: speculative-execution mitigations, syscall auditing, iptables removal, keeping each packet on one core (RSS/XPS/busy-poll), interrupt strategy and qdisc choice. Every step has flame graphs and bpftrace data, and the result is 5× the throughput without kernel bypass. Follow it for servers that can't run Onload or DPDK.

## Monitoring and Tuning the Linux Networking Stack (packagecloud) {#packagecloud}

**Source:** [blog.packagecloud.io](https://blog.packagecloud.io/monitoring-tuning-linux-networking-stack-receiving-data/) · <span class="lvl lvl-a">advanced</span> · 2016, still current

A detailed walkthrough of the Linux receive path from the source code: driver initialization, DMA rings, NAPI, softIRQs, RSS/RPS, GRO, and every relevant `ethtool`/`proc` knob, with kernel source references throughout. It explains what each tuning option *does*, and so which steps a bypass stack skips. A companion transmit-side post exists on the same blog.

## Linux Network Performance Ultimate Guide (ntk148v) {#ntk148v}

**Source:** [ntk148v.github.io](https://ntk148v.github.io/posts/linux-network-performance-ultimate-guide/) · <span class="lvl lvl-i">intermediate</span> · 2023

Brings together the packagecloud series, Red Hat's docs and the Cloudflare posts in one document: the kernel RX/TX path, ring buffers, interrupt coalescing, IRQ affinity, RSS/RPS/RFS/aRFS, TCP buffer and qdisc tuning, closing with kernel bypass (DPDK, PF_RING) and XDP/AF_XDP. It replaces the 2013-era multiqueue and TCP-tuning links this site used to have.

## Understanding TCP/IP Network Stack (CUBRID) {#cubrid}

**Source:** [cubrid.org](https://www.cubrid.org/blog/3826497) · <span class="lvl lvl-b">beginner</span> · 2013 original (URL updated)

A long, detailed explanation of how data moves through the Linux TCP/IP stack: layered architecture, `sk_buff`, transmit/receive paths, driver-NIC interaction and flow control, illustrated with actual kernel code. It is about concepts and does not depend on a kernel version, so it is still valid. Read it before you decide what to tune or bypass. (The old cubrid.org URL died; this is the current location.)

## Zero Copy I: User-Mode Perspective (Linux Journal) {#zero-copy}

**Source:** [linuxjournal.com](https://www.linuxjournal.com/article/6345) · <span class="lvl lvl-i">intermediate</span> · 2003 (classic)

Explains why copying between kernel and user space costs so much and the zero-copy techniques that avoid it: `sendfile`, memory mapping, and the design trade-offs of each. `MSG_ZEROCOPY`, kernel-bypass DMA and io_uring's registered buffers all use the same ideas. Short and still worth reading.

## Tick-to-Trade Latency (Databento) {#tick-to-trade}

**Source:** [databento.com](https://databento.com/microstructure/tick-to-trade) · <span class="lvl lvl-b">beginner</span> · 2024

A definition of tick-to-trade written by practitioners, with reference numbers from 2024: under 2 µs for software with Solarflare-class NICs and kernel bypass, usually under 1 µs for FPGA systems, and low double-digit nanoseconds for the fastest. It also explains how firms measure it with taps and nanosecond-timestamping capture devices. Read this first to get a feel for how fast each technology is.
