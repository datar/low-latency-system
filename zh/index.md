---
title: "低延迟系统"
description: "为构建低延迟金融交易系统精心整理、持续更新的资源合集。"
lang: zh
nav: home
permalink: /zh/
translation: /
---

# 低延迟系统

这里收集了构建**低延迟系统**的参考资料，以金融交易为主。每条资料都附有<a class="sum" href="/zh/guide/">摘要</a>和难度标签（<span class="lvl lvl-b">入门</span> <span class="lvl lvl-i">进阶</span> <span class="lvl lvl-a">高级</span>），方便你先判断要不要读。

> **第一次接触这个领域？** 建议先读[完整指南](/zh/guide/)，一页讲清楚延迟是什么、时间花在哪里、各项技术能带来多少提升。

*2026 年 12 月更新：新增[真实案例](#examples)，补充了 EPYC 9006、Solarflare X4 和 Linux 7.3 的内容。所有链接上一次全面检查是在 2026 年 7 月，过程见[研究笔记](/research/)（英文）。*

## 从这里开始 {#start-here}

- [Tick-to-Trade Latency](https://databento.com/microstructure/tick-to-trade) [摘要](/zh/summaries/networking/#tick-to-trade){:.sum} <span class="lvl lvl-b">入门</span>：这个指标怎么定义，以及 2024 年软件、FPGA、ASIC 各能做到多少。
- [Kernel Bypass](https://blog.cloudflare.com/kernel-bypass/) [摘要](/zh/summaries/networking/#cf-kernel-bypass){:.sum} <span class="lvl lvl-b">入门</span>：交易系统为什么要绕过内核、有哪些做法，讲得很清楚。
- [What Every Programmer Should Know about How CPUs Work — Matt Godbolt](https://www.youtube.com/watch?v=-HNpim5x-IE) [摘要](/zh/summaries/software/#godbolt-cpu){:.sum} <span class="lvl lvl-b">入门</span>：43 分钟讲明白 CPU 怎么执行你的代码。
- [What is Low Latency C++? — Timur Doumler（共 2 部分）](https://www.youtube.com/watch?v=EzmNeAhWqVs) [摘要](/zh/summaries/software/#doumler){:.sum} <span class="lvl lvl-i">进阶</span>：讲得最系统的低延迟 C++ 课程。

## 真实案例与基准数据 {#examples}

以下数字来自审计测试、交易所、交易公司和云上交易平台的公开资料。各行测的内容不同，看数量级就好，不要直接比较。**[查看全部案例 →](/zh/examples/)**

| 案例 | 公开的延迟 | 证据 |
|---|---|---|
| [FPGA 纪录：Exegy + AMD](/zh/examples/#stac-t0) | 最小 13.9 ns，仅网络收发 | 审计，2024 |
| [超频服务器 + FPGA：Orthogone、Blackcore](/zh/examples/#overclocked) | TCP/IP 往返 699 ns | 厂商 |
| [裸机服务器：Supermicro、EPYC 9475F、Solarflare X4](/zh/examples/#stac-n1) | 主机到主机平均 1.03 µs，P99 1.18 µs | 审计，2026 |
| [裸机服务器：Jabil、Xeon 6558Q、100GbE](/zh/examples/#stac-n1) | 主机到主机平均 1.59 µs，P99 1.70 µs | 审计，2026 |
| [Eurex 上最快的交易公司](/zh/examples/#eurex) | 从行情到订单 2.787 µs | 交易所，2026 |
| [Jane Street 自建交易所 JX](/zh/examples/#jane-street) | 单个组件个位数 µs | 公司 |
| [NYSE Pillar](/zh/examples/#nyse) | 下单往返约 26 µs（二进制协议） | 交易所，2019 |
| [加密货币交易所 EDX Markets](/zh/examples/#edx) | 往返中位数 73 µs | 厂商案例 |

另有：[Hudson River Trading 谈大页内存](/zh/examples/#hrt)、[Optiver 的 FPGA 实践](/zh/examples/#optiver)、[LMAX 的 Java 调优](/zh/examples/#lmax)、[AWS 裸机与虚拟机对比](/zh/examples/#aws)，以及[不同延迟目标适合什么方案](/zh/examples/#choosing)。

## Linux 操作系统调优 {#linux-os-tuning}

*内核现状（2026 年 12 月）：**Linux 7.3** 是今年的[长期支持版本](https://www.phoronix.com/news/Linux-7.3-LTS-Confirmed)，至少维护到 2028 年 10 月；[7.4](https://lwn.net/Articles/1115143/) 已于 12 月 20 日发布。*

- [Monitoring and Managing System Status and Performance (RHEL 9)](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/monitoring_and_managing_system_status_and_performance/index) [摘要](/zh/summaries/linux-tuning/#rhel-perf){:.sum} <span class="lvl lvl-b">入门</span>：取代了 RHEL 7 的性能调优指南。
- [Optimizing RHEL for Real Time for Low Latency Operation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux_for_real_time/9/html-single/optimizing_rhel_9_for_real_time_for_low_latency_operation/index) [摘要](/zh/summaries/linux-tuning/#rhel-rt){:.sum} <span class="lvl lvl-i">进阶</span>：Red Hat 官方的低延迟指南。从 RHEL 9 起，标准版自带实时内核。
- [Erik Rigtorp — Low Latency Tuning Guide（低延迟调优指南）](https://rigtorp.se/low-latency-guide/) [摘要](/zh/summaries/linux-tuning/#rigtorp-guide){:.sum} <span class="lvl lvl-i">进阶</span>：x86_64 低延迟调优清单，被引用得最多。
- [TuneD — Linux 调优守护进程](https://tuned-project.org/) [摘要](/zh/summaries/linux-tuning/#tuned){:.sum} <span class="lvl lvl-b">入门</span>：`latency-performance`、`network-latency` 和 `cpu-partitioning` 等配置都出自这里。
- [Getting Started with PREEMPT_RT](https://realtime-linux.org/getting-started-with-preempt_rt-guide/) [摘要](/zh/summaries/linux-tuning/#preempt-rt-guide){:.sum} <span class="lvl lvl-b">入门</span>：实时抢占自 Linux 6.12（2024 年）起已进入主线内核，这里讲怎么用。
- [The Realtime Preemption End Game (LWN)](https://lwn.net/Articles/989212/) [摘要](/zh/summaries/linux-tuning/#lwn-preempt-rt){:.sum} <span class="lvl lvl-i">进阶</span>：PREEMPT_RT 花了 20 年才合入主线，这篇讲了经过。
- [SUSE Labs — CPU Isolation 系列](https://www.suse.com/c/cpu-isolation-practical-example-part-5/) [摘要](/zh/summaries/linux-tuning/#suse-cpu-isolation){:.sum} <span class="lvl lvl-a">高级</span>：`nohz_full` 的维护者讲解 CPU 隔离在内核里的实现。
- [CPU Isolation for HFT: what `isolcpus` doesn't do](https://nikhilpadala.com/blog/cpu-optimization-linux-latency/) [摘要](/zh/summaries/linux-tuning/#isolcpus-hft){:.sum} <span class="lvl lvl-i">进阶</span>：用一个交易系统的案例说明为什么 `isolcpus`、`nohz_full`、`rcu_nocbs` 要一起用。
- [RHEL Performance Guide (Myllynen)](https://github.com/myllynen/rhel-performance-guide) [摘要](/zh/summaries/linux-tuning/#myllynen){:.sum} <span class="lvl lvl-i">进阶</span>：把分散的官方文档整理成一页，可以照着做。
- [Brendan Gregg — Linux Performance](https://www.brendangregg.com/linuxperf.html) [摘要](/zh/summaries/linux-tuning/#gregg){:.sum} <span class="lvl lvl-b">入门</span>：perf、ftrace、eBPF、火焰图的资料汇总，还有他写的两本教材。
- [TLB Shootdowns (JabPerf)](https://www.jabperf.com/how-to-deter-or-disarm-tlb-shootdowns/) [摘要](/zh/summaries/linux-tuning/#tlb-shootdowns){:.sum} <span class="lvl lvl-a">高级</span>：很多调优清单没提到的一个延迟来源。
- 历史资料：[Low Latency Tuning for RHEL 7 (PDF)](https://access.redhat.com/sites/default/files/attachments/201501-perf-brief-low-latency-tuning-rhel7-v2.1.pdf) [摘要](/zh/summaries/linux-tuning/#rhel7-legacy){:.sum} · [Red Hat Summit 2018 幻灯片 (PDF)](https://www.redhat.com/files/summit/session-assets/2018/Performance-analysis-and-tuning-of-Red-Hat-Enterprise-Linux-Part-1.pdf) [摘要](/zh/summaries/linux-tuning/#rh-summit){:.sum}：RHEL 7 已停止支持；保留仅作背景参考。

## 服务器硬件与 CPU {#server-hardware--cpus}

AMD 的 **EPYC 9006 "Venice"**（Zen 6）2026 年 11 月起供货，其中 96 核的 9686F 最高 5.3 GHz，不过还没找到它的交易延迟测试。2026 年的两份审计成绩用的是 [EPYC 9005 和第五代 Xeon](/zh/examples/#stac-n1)。Intel 2026 年推出的 Xeon 6+ "Clearwater Forest" 采用能效核，不适合这类场景。

和 2018 年相比，变化不小。HPE 停产了超频服务器"Trade and Match"，现在做超频服务器的主要是 Blackcore、Hypertec CIARA 这类专业厂商。标准服务器常用的选择有 AMD EPYC 9005 F 系列（如 9575F）、带 3D V-Cache 的 EPYC 4004/4005 X3D，以及支持 Latency Optimized Mode 的 Intel Xeon 6。延迟路径上一般用单路服务器，选 CPU 时也越来越看重核间延迟。

- [AMD EPYC 9686F 评测 (Phoronix)](https://www.phoronix.com/review/amd-epyc-9686f) [摘要](/zh/summaries/hardware/#epyc-9686f){:.sum} <span class="lvl lvl-i">进阶</span>：新一代 EPYC 9006 中的高频型号（2026 年 11 月）。
- [AMD EPYC 9005 BIOS & Workload Tuning Guide](https://docs.amd.com/v/u/en-US/58467_amd-epyc-9005-tg-bios-and-workload) [摘要](/zh/summaries/hardware/#amd-9005-tuning){:.sum} <span class="lvl lvl-a">高级</span>：AMD 官方的服务器调优文档（rev 2.2，2026 年 6 月）。
- [Dell PowerEdge 16G BIOS Tuning — Low Latency](https://infohub.delltechnologies.com/en-us/l/poweredge-bios-performance-and-workload-tuning-guide-for-16g/low-latency-17/) [摘要](/zh/summaries/hardware/#dell-16g){:.sum} <span class="lvl lvl-i">进阶</span>：Dell 2010 年低延迟白皮书的替代文档。
- [Configuring HPE ProLiant Servers for Low-Latency Applications](https://www.hpe.com/psnow/doc/c01804533) [摘要](/zh/summaries/hardware/#hpe-low-latency){:.sum} <span class="lvl lvl-i">进阶</span>：HPE 的低延迟白皮书，已更新到 Gen11。
- [Intel Xeon 6 Performance & Power Profiles (PDF)](https://builders.intel.com/docs/networkbuilders/intel-xeon-6-processors-performance-and-power-profiles-1746785299.pdf) [摘要](/zh/summaries/hardware/#intel-xeon6-profiles){:.sum} <span class="lvl lvl-a">高级</span>：Latency Optimized Mode 和 Efficiency Latency Control 的官方说明。
- [Phoronix — Xeon 6 Latency Optimized Mode 基准测试](https://www.phoronix.com/review/intel-latency-optimized-mode) [摘要](/zh/summaries/hardware/#phoronix-lom){:.sum} <span class="lvl lvl-i">进阶</span>：第三方实测，几何平均提升约 17%。
- [Xeon 6 High-Priority Cores (SST-BF) Explained](https://www.servethehome.com/intel-xeon-6-high-priority-and-low-priority-cores-explained/) [摘要](/zh/summaries/hardware/#sth-sst){:.sum} <span class="lvl lvl-b">入门</span>：怎样让一部分核心保持高频，留给热点线程。
- [Chips and Cheese — Xeon 6 内存子系统](https://chipsandcheese.com/p/a-look-into-intel-xeon-6s-memory) [摘要](/zh/summaries/hardware/#chips-cheese-xeon6){:.sum} <span class="lvl lvl-a">高级</span>：实测的 L3/DRAM/核间延迟，Intel mesh 对比 AMD chiplet。
- [core-to-core-latency](https://github.com/nviennot/core-to-core-latency) [摘要](/zh/summaries/hardware/#c2c-latency){:.sum} <span class="lvl lvl-i">进阶</span>：测量核间延迟的工具，附有网友提交的各型号结果。
- [Blackcore — 为什么要用超频交易服务器](https://www.blackcoretech.com/knowledge/maximize-your-trading-potential-embrace-overclocking-to-stay-ahead-of-the-curve) [摘要](/zh/summaries/hardware/#blackcore){:.sum} <span class="lvl lvl-b">入门</span>：超频服务器厂商自己的说法（厂商内容）。
- [hft-server-settings](https://github.com/twanas/hft-server-settings) [摘要](/zh/summaries/hardware/#hft-server-settings){:.sum} <span class="lvl lvl-i">进阶</span>：网友整理的常用服务器设置。
- 历史资料：[Intel "Optimizing Applications for Latency" 第 1、2 部分](https://www.intel.com/content/www/us/en/developer/articles/technical/optimizing-computer-applications-for-latency-part-1-configuring-the-hardware.html) [摘要](/zh/summaries/hardware/#intel-latency-articles){:.sum} · [IBM/Lenovo Linux 调优 Redpaper（2008）](https://lenovopress.lenovo.com/redp4285) [摘要](/zh/summaries/hardware/#lenovo-redp){:.sum}

## 网络、网卡与内核旁路 {#networking-nics--kernel-bypass}

这几年厂商变动很大：Solarflare 先后归入 Xilinx 和 **AMD**，2025 年 10 月推出 X4 系列网卡；Mellanox 被 **NVIDIA** 收购，VMA 由 XLIO 取代；Exablaze 被 **Cisco** 收购，但 Cisco 在 2023 年退出了超低延迟交换机业务，layer-1 交换机现在主要看 **Arista 7130**。

### 先理解内核路径

- [Understanding TCP/IP Network Stack (CUBRID)](https://www.cubrid.org/blog/3826497) [摘要](/zh/summaries/networking/#cubrid){:.sum} <span class="lvl lvl-b">入门</span>：一个数据包在 Linux 里怎么走。
- [Monitoring and Tuning the Linux Networking Stack (packagecloud)](https://blog.packagecloud.io/monitoring-tuning-linux-networking-stack-receiving-data/) [摘要](/zh/summaries/networking/#packagecloud){:.sum} <span class="lvl lvl-a">高级</span>：对照内核源码讲接收路径，非常详细。
- [Linux Network Performance Ultimate Guide (ntk148v)](https://ntk148v.github.io/posts/linux-network-performance-ultimate-guide/) [摘要](/zh/summaries/networking/#ntk148v){:.sum} <span class="lvl lvl-i">进阶</span>：把常见的网络调优资料整理到了一页。
- [How to Receive a Million Packets Per Second (Cloudflare)](https://blog.cloudflare.com/how-to-receive-a-million-packets/) [摘要](/zh/summaries/networking/#cf-million-packets){:.sum} <span class="lvl lvl-i">进阶</span>：RSS、`SO_REUSEPORT` 与 NUMA 绑定，全程实操。
- [Why We Use the Linux Kernel's TCP Stack (Cloudflare)](https://blog.cloudflare.com/why-we-use-the-linux-kernels-tcp-stack/) [摘要](/zh/summaries/networking/#cf-kernel-tcp){:.sum} <span class="lvl lvl-b">入门</span>：什么情况下不该绕过内核。
- [Extreme HTTP Performance Tuning (talawah.io)](https://talawah.io/blog/extreme-http-performance-tuning-one-point-two-million/) [摘要](/zh/summaries/networking/#talawah){:.sum} <span class="lvl lvl-a">高级</span>：不绕过内核，吞吐提高到 5 倍，每一步都有火焰图。
- [Zero Copy I: User-Mode Perspective](https://www.linuxjournal.com/article/6345) [摘要](/zh/summaries/networking/#zero-copy){:.sum} <span class="lvl lvl-i">进阶</span>：2003 年的老文章，讲零拷贝的基本原理。

### 内核旁路协议栈

- [Onload User Guide (AMD UG1586)](https://docs.amd.com/r/en-US/ug1586-onload-user) [摘要](/zh/summaries/networking/#onload-guide){:.sum} <span class="lvl lvl-a">高级</span>：Onload、ef_vi 和 TCPDirect的官方手册，仍在更新。
- [OpenOnload on GitHub](https://github.com/Xilinx-CNS/onload) [摘要](/zh/summaries/networking/#openonload){:.sum} <span class="lvl lvl-i">进阶</span>：2021 年起开源；现在可通过 AF_XDP 运行在非 Solarflare 网卡上。
- [NVIDIA XLIO 文档](https://networking-docs.nvidia.com/xlioswum) [摘要](/zh/summaries/networking/#xlio){:.sum} <span class="lvl lvl-a">高级</span>：ConnectX 网卡的 socket 加速库，取代了 VMA。
- [Rivermax + NEIO FastSockets for financial services](https://developer.nvidia.com/blog/maximizing-low-latency-networking-performance-for-financial-services-with-nvidia-rivermax-and-neio-fastsocket/) [摘要](/zh/summaries/networking/#rivermax){:.sum} <span class="lvl lvl-i">进阶</span>：NVIDIA 2025 年推出的行情数据方案。

### 网卡

- [AMD Solarflare X4 发布](https://www.amd.com/en/blogs/2025/new-amd-solarflare-x4-low-latency-ethernet-adapter-set.html) [摘要](/zh/summaries/networking/#solarflare-x4){:.sum} <span class="lvl lvl-b">入门</span>：目前最新的交易网卡系列（2025 年 10 月）。
- [Solarflare X4 的 STAC-N1 审计](https://docs.stacresearch.com/N1-20260926) [摘要](/zh/summaries/networking/#stac-n1-x4){:.sum} <span class="lvl lvl-i">进阶</span>：X4 最早的审计成绩（2026 年秋），主机到主机平均 1.03 µs。
- [X4 的 Smart Data Cache Injection (AMD, PDF)](https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/white-papers/x4-sdci-whitepaper.pdf) [摘要](/zh/summaries/networking/#x4-sdci){:.sum} <span class="lvl lvl-a">高级</span>：网卡把数据包直接写入 CPU 缓存。
- [Performance Tuning for Mellanox Adapters (NVIDIA)](https://enterprise-support.nvidia.com/s/article/performance-tuning-for-mellanox-adapters) [摘要](/zh/summaries/networking/#mellanox-tuning){:.sum} <span class="lvl lvl-a">高级</span>：取代了原来的 Mellanox 调优 PDF。
- [Cisco Nexus SmartNIC（前 ExaNIC）](https://www.cisco.com/c/en/us/products/collateral/interfaces-modules/nexus-smartnic/datasheet-c78-743827.html) [摘要](/zh/summaries/networking/#exanic){:.sum} <span class="lvl lvl-i">进阶</span>：触发到响应 568 ns，已进入维护模式。

### 交换机

- [Arista 7130 系列](https://www.arista.com/en/products/7130-series) [摘要](/zh/summaries/networking/#arista-7130){:.sum} <span class="lvl lvl-i">进阶</span>：layer-1（约 4 ns）、MetaMux（约 39 ns）、MetaWatch，超低延迟交换机的主流选择。
- [Measuring the Latency of a 4 ns Switch (PDF)](https://www.arista.com/assets/data/pdf/Latency-4ns-Switch-Solution-Brief.pdf) [摘要](/zh/summaries/networking/#arista-4ns){:.sum} <span class="lvl lvl-a">高级</span>：如何测量低于测试仪器分辨率的延迟。

### RDMA 与 InfiniBand

- [RDMA Aware Networks Programming User Manual](https://networking-docs.nvidia.com/rdmaawareprogramming) [摘要](/zh/summaries/networking/#rdma-manual){:.sum} <span class="lvl lvl-a">高级</span>：verbs、队列对（queue pair）与 `rdma_cm`，文档已搬到 NVIDIA 网站。交易公司现在主要在*内网*用 RDMA（RoCEv2），对接交易所走以太网 UDP 组播。

## FPGA 与硬件加速 {#fpga--hardware-acceleration}

- [AMD Alveo UL3524 产品简介 (PDF)](https://www.xilinx.com/content/dam/xilinx/publications/product-briefs/2233051_Product_Brief_UL3524_Alveo_Accelerator_Card.pdf) [摘要](/zh/summaries/fpga/#ul3524){:.sum} <span class="lvl lvl-i">进阶</span>：第一款专为交易设计的 FPGA 卡，收发器延迟低于 3 ns。
- [Exegy + AMD：13.9 ns 的 STAC-T0 纪录](https://www.exegy.com/exegy-amd-new-record/) [摘要](/zh/summaries/fpga/#stac-t0-record){:.sum} <span class="lvl lvl-i">进阶</span>：2024 年创下，截至 2026 年 12 月没找到更快的成绩。
- [Where next for ultra-low latency trading? (A-Team)](https://a-teaminsight.com/blog/as-the-latest-fpga-technology-from-amd-sets-the-gold-standard-where-next-for-ultra-low-latency-trading/) [摘要](/zh/summaries/fpga/#ateam-fpga){:.sum} <span class="lvl lvl-b">入门</span>：比较软件、FPGA 和 ASIC 该怎么选。
- [Orthogone — HFT FPGA 工程](https://orthogone.com/industries/high-frequency-trading-finance/) [摘要](/zh/summaries/fpga/#orthogone){:.sum} <span class="lvl lvl-i">进阶</span>：一家厂商的 FPGA 交易方案，给出了延迟数字。
- [FPGA trading with Nasdaq ITCH & OUCH (Design Gateway)](https://dgway.com/blog_E/2025/12/18/ultra-low-latency-fpga-trading-with-nasdaq-developed-itch-ouch/) [摘要](/zh/summaries/fpga/#dgway-itch-ouch){:.sum} <span class="lvl lvl-i">进阶</span>：全部用硬件实现 tick-to-trade，按协议逐个讲解。
- [Algo-Logic](https://www.algo-logic.com/) [摘要](/zh/summaries/fpga/#algo-logic){:.sum} <span class="lvl lvl-b">入门</span>：做了很多年金融 FPGA 的厂商；Lockwood 的经典幻灯片见 [Wayback Machine](https://web.archive.org/web/20181221085356/http://www.hoti.org/hoti20/slides/Lockwood_AlgoLogic.pdf)。

## 时钟同步与时间戳 {#time-synchronization--timestamping}

- [How PTP is deployed at Meta](https://engineering.fb.com/2022/11/21/production-engineering/precision-time-protocol-at-meta/) [摘要](/zh/summaries/timing/#meta-ptp){:.sum} <span class="lvl lvl-i">进阶</span>：大规模数据中心里做到几十纳秒的同步，软件全部开源。
- [OCP Time Appliances Project — Time Card](https://github.com/Time-Appliances-Project/Time-Card) [摘要](/zh/summaries/timing/#time-card){:.sum} <span class="lvl lvl-a">高级</span>：开源 PCIe 卡，能把普通服务器变成 stratum-1 时间源。
- [White Rabbit (CERN)](https://white-rabbit.web.cern.ch/) [摘要](/zh/summaries/timing/#white-rabbit){:.sum} <span class="lvl lvl-i">进阶</span>：亚纳秒级授时，已写入 IEEE 1588-2019 标准。
- [Deutsche Börse / Eurex White Rabbit 服务](https://www.eurex.com/ex-en/support/initiatives/archive/high-precision-time-white-rabbit-pilot) [摘要](/zh/summaries/timing/#eurex-wr){:.sum} <span class="lvl lvl-b">入门</span>：交易所如何把自己的时钟分发给托管（co-location）客户。
- [linuxptp 文档](https://linuxptp.nwtime.org/documentation/) [摘要](/zh/summaries/timing/#linuxptp){:.sum} <span class="lvl lvl-i">进阶</span>：ptp4l、phc2sys、ts2phc：Linux 上最常用的 PTP 软件。
- [MiFID II RTS 25 and time sync on Linux (Red Hat)](https://www.redhat.com/en/blog/mifid-ii-rts-25-and-time-synchronisation-red-hat-enterprise-linux-and-red-hat-virtualization) [摘要](/zh/summaries/timing/#mifid-rts25){:.sum} <span class="lvl lvl-b">入门</span>：监管有什么要求，Linux 上怎么满足。
- [Real-world PTP accuracy across NICs (scottstuff.net)](https://scottstuff.net/posts/2025/05/07/connectx-4-and-linuxptp/) [摘要](/zh/summaries/timing/#nic-ptp-accuracy){:.sum} <span class="lvl lvl-a">高级</span>：2025 年实测数据：网卡选择能让 PTP 精度相差 45 倍。
- [Intel rdtsc 基准测试白皮书（镜像）](https://cis.temple.edu/~qzeng/cis3207-spring18/files/ia-32-ia-64-benchmark-code-execution-paper.pdf) [摘要](/zh/summaries/timing/#rdtsc-paper){:.sum} <span class="lvl lvl-a">高级</span>：怎样精确到时钟周期给代码计时（Intel 已删除原文）。

## 测量、基准测试与抖动检测 {#measurement-benchmarks--jitter-detection}

- [STAC 基准测试](https://docs.stacresearch.com/) [摘要](/zh/summaries/tools/#stac){:.sum} <span class="lvl lvl-i">进阶</span>：STAC-T0/N1/TS：第三方审计的行业基准，报告里有完整配置。
- [cns-sysjitter](https://github.com/Xilinx-CNS/cns-sysjitter) [摘要](/zh/summaries/tools/#sysjitter){:.sum} <span class="lvl lvl-a">高级</span>：Solarflare 的操作系统抖动测量工具，已搬到 GitHub。
- [cyclictest & rt-tests](https://man.archlinux.org/man/cyclictest.8.en) [摘要](/zh/summaries/tools/#cyclictest){:.sum} <span class="lvl lvl-i">进阶</span>：标准的实时延迟测试套件；在 5.17+ 内核上可搭配内核自带的 `rtla` 追踪器使用。
- [hiccups](https://github.com/erez-strauss/hiccups) [摘要](/zh/summaries/tools/#hiccups){:.sum} <span class="lvl lvl-a">高级</span>：测量操作系统卡顿的小工具，已停止维护，但代码很短，值得一读。
- [sockperf](https://github.com/Mellanox/sockperf) [摘要](/zh/summaries/tools/#sockperf){:.sum} <span class="lvl lvl-b">入门</span>：socket 层的延迟基准测试，带百分位直方图。
- [Corvil Analytics (Pico)](https://www.pico.net/products/corvil-analytics/) [摘要](/zh/summaries/tools/#corvil){:.sum} <span class="lvl lvl-b">入门</span>：生产环境用的纳秒级延迟监控产品。
- [c2clat](https://github.com/rigtorp/c2clat) & [core-to-core-latency](https://github.com/nviennot/core-to-core-latency) [摘要](/zh/summaries/tools/#c2clat){:.sum} <span class="lvl lvl-i">进阶</span>：绑核之前先测一下核间延迟。
- [Google Benchmark](https://github.com/google/benchmark) [摘要](/zh/summaries/tools/#google-benchmark-tools){:.sum} <span class="lvl lvl-b">入门</span>：标准的 C++ 微基准测试框架。

## 编程语言与代码 {#programming-languages--code}

### C++

- [When Nanoseconds Matter — David Gross（CppCon 2024 主题演讲）](https://www.youtube.com/watch?v=sX2nF1fW7kI) [摘要](/zh/summaries/software/#gross-2024){:.sum} <span class="lvl lvl-a">高级</span>：近年讲高频交易 C++ 最好的一场。
- [Trading at Light Speed — David Gross（Meeting C++ 2022）](https://www.youtube.com/watch?v=8uAW5FQtcvE) [摘要](/zh/summaries/software/#gross-2022){:.sum} <span class="lvl lvl-a">高级</span>：讲整个系统的设计，可以和上一场一起看。
- [When a Microsecond Is an Eternity — Carl Cook（CppCon 2017）](https://www.youtube.com/watch?v=NH1Tta7purM) [摘要](/zh/summaries/software/#carl-cook){:.sum} <span class="lvl lvl-i">进阶</span>：高频交易 C++ 的入门演讲。
- [What is Low Latency C++? — Timur Doumler（C++Now 2023）](https://www.youtube.com/watch?v=EzmNeAhWqVs) [摘要](/zh/summaries/software/#doumler){:.sum} <span class="lvl lvl-i">进阶</span>：共两部分，内容系统，适合打基础。
- [SPSC Lock-free FIFO From the Ground Up — Charles Frasch（CppCon 2023）](https://www.youtube.com/watch?v=K3P_Lmq6pw0) [摘要](/zh/summaries/software/#frasch-spsc){:.sum} <span class="lvl lvl-i">进阶</span>：从零写一个 SPSC 队列，每一步都测性能。
- [C++ Design Patterns for Low-latency Applications (arXiv)](https://arxiv.org/abs/2309.04259) [摘要](/zh/summaries/software/#hft-paper){:.sum} <span class="lvl lvl-a">高级</span>：把业内流传的优化技巧逐个实测。
- [Google Benchmark](https://github.com/google/benchmark) [摘要](/zh/summaries/software/#google-benchmark){:.sum} <span class="lvl lvl-b">入门</span>：用来验证优化有没有效果。

### 并发与无锁（lock-free）

- [C++ Atomics, From Basic to Advanced — Fedor Pikus（CppCon 2017）](https://www.youtube.com/watch?v=ZQFzMfHIxng) [摘要](/zh/summaries/software/#pikus-atomics){:.sum} <span class="lvl lvl-a">高级</span>：讲清楚原子操作在硬件上做了什么。
- [Lock-Free Programming — Herb Sutter（CppCon 2014，第 I、II 部分）](https://www.youtube.com/watch?v=c1gO9aB9nbs) [摘要](/zh/summaries/software/#sutter-lockfree){:.sum} <span class="lvl lvl-a">高级</span>：无锁编程的基本概念（第 II 部分的链接已修正）。
- [Erik Rigtorp — 文章与代码库](https://rigtorp.se/) [摘要](/zh/summaries/software/#rigtorp){:.sum} <span class="lvl lvl-a">高级</span>：SPSCQueue、MPMCQueue、Seqlock，以及 awesome-lockfree 清单。
- [1024cores — Dmitry Vyukov](https://sites.google.com/site/1024cores/) [摘要](/zh/summaries/software/#vyukov-1024cores){:.sum} <span class="lvl lvl-a">高级</span>：**旧的 1024cores.net 域名已被劫持；请使用这个 Google Sites 地址。**

### Java

- [LMAX Disruptor](https://github.com/LMAX-Exchange/disruptor) & [Chronicle Queue](https://github.com/OpenHFT/Chronicle-Queue) [摘要](/zh/summaries/software/#disruptor-chronicle){:.sum} <span class="lvl lvl-i">进阶</span>：不产生 GC 的 Java 队列。
- [Aeron](https://github.com/aeron-io/aeron) [摘要](/zh/summaries/software/#aeron){:.sum} <span class="lvl lvl-a">高级</span>：低延迟消息和集群，仓库已搬到 `aeron-io`。
- [Evolution of Financial Exchange Architectures — Martin Thompson](https://www.youtube.com/watch?v=qDhTjE0XmkE) [摘要](/zh/summaries/software/#thompson-exchange){:.sum} <span class="lvl lvl-i">进阶</span>：回顾 25 年来交易所架构的变化。
- [Azul Platform Prime (Zing) 与 C4 收集器](https://docs.azul.com/prime/c4-garbage-collection.html) [摘要](/zh/summaries/software/#azul-zing){:.sum} <span class="lvl lvl-i">进阶</span>：无停顿的 Java；可与 OpenJDK 免费的分代 ZGC（JDK 21+）对比。
- 历史资料：[SubMicroTrading 博客](https://submicro.blogspot.com) + [开源代码](https://github.com/gsitgithub/SubMicroTrading) [摘要](/zh/summaries/software/#submicro){:.sum} · [epickrram（LMAX）关于抖动的文章](https://epickrram.blogspot.com/2015/09/reducing-system-jitter.html) [摘要](/zh/summaries/software/#epickrram){:.sum}

### Rust

- [Rust vs C++ for trading systems (Databento)](https://databento.com/blog/rust-vs-cpp) [摘要](/zh/summaries/software/#rust-vs-cpp){:.sum} <span class="lvl lvl-i">进阶</span>：一家两种语言都在用的行情公司写的对比。
- [hftbacktest](https://github.com/nkaz001/hftbacktest) [摘要](/zh/summaries/software/#hftbacktest){:.sum} <span class="lvl lvl-a">高级</span>：用 Rust 写的开源高频回测框架。

### 社区与协议

- [Mechanical Sympathy Google Group](https://groups.google.com/g/mechanical-sympathy) [摘要](/zh/summaries/software/#mech-sympathy){:.sum} <span class="lvl lvl-i">进阶</span>：现在帖子不多了，老帖很值得翻。
- [Databento Microstructure Guides](https://databento.com/microstructure/itch) [摘要](/zh/summaries/software/#databento-micro){:.sum} <span class="lvl lvl-b">入门</span>：讲解 ITCH、OUCH、MoldUDP64 和 tick-to-trade。

## 参与贡献 {#contribute}

发现失效链接，或有值得收录的资源？欢迎[提交 GitHub issue](https://github.com/datar/low-latency-system/issues)。

## 关于我 {#about-me}

- [我的 LinkedIn 主页](https://www.linkedin.com/in/masterchen/)
- [chenxing@live.com](mailto:chenxing@live.com)
- 微信：trador
