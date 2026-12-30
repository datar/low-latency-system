---
title: "低延迟交易系统完全指南"
description: "用一个页面梳理低延迟交易系统的全部主题，从入门概念到专家级技术，并附 2026 年最前沿的数据。"
lang: zh
permalink: /zh/guide/
translation: /guide/
nav: guide
---

# 低延迟交易系统完全指南

*一页讲完低延迟交易系统，从入门到进阶。更新于 2026 年 12 月。文中的技术点都链接到[资源合集](/zh/)里的参考资料。*

## 目录
{:.no_toc}

* TOC
{:toc}

---

## 1. 什么是"低延迟" {#what-low-latency-means}

交易所的价格变了（*tick*），你的系统据此发出一笔订单（*trade*），两者之间的时间就是 **tick-to-trade 延迟**。这是本领域最常用的指标，详细定义可以看 [Databento 的说明](https://databento.com/microstructure/tick-to-trade)。

电子化市场按先来后到成交。两家公司同时发现一个错误定价，快的那家成交，慢的那家落空，甚至按过时的价格成交。所以交易系统只看平均速度是不够的，**最慢的那部分响应也要快、要稳定**。假设一个系统平均 1 µs 响应，偶尔要 1 ms，它基本没法用，因为慢响应往往出现在行情剧烈波动的时候。因此业内除了速度，也很看重**抖动（jitter）**，测量结果一般报百分位数（p99、p99.9、最大值），不报平均值。

先熟悉一下各种操作的数量级：

| 时间 | 这段时间里会发生什么 |
|---|---|
| 1 ns | 光传播约 30 cm；约 4-5 个 CPU 时钟周期 |
| ~1–4 ns | L1 缓存命中；一台 layer-1 交换机转发一个数据包（Arista 7130：约 4 ns） |
| ~14 ns | 已公布的最快 FPGA tick-to-trade（STAC-T0 纪录，2024 年） |
| ~30–40 ns | L3 缓存命中；FPGA 行情复用器（MetaMux：约 39 ns） |
| ~100 ns | 一次 DRAM 访问；跨 CPU chiplet 的核间消息 |
| ~500 ns–2 µs | 一条完整的内核旁路软件 tick-to-trade 路径 |
| ~10–50 µs | 一次调优良好的内核网络往返；一次糟糕的 TLB shootdown |
| ~1 ms | 一次垃圾回收停顿；光在光纤中走约 200 km |

从表里能看出两件事。一是**距离很贵**：到了纳秒级，线缆长度也要计较。所以交易公司会花钱租交易所机房里的机架（co-location），芝加哥和纽约之间也会架设微波链路，因为微波在空气中比光在光纤里快。二是**每一层都会拖后腿**：程序写得再好，操作系统打断一下、网卡缓冲一下、交换机排一下队，前面省下的时间就没了。

> **入门可以按这个顺序读：** [Tick-to-trade 延迟](/zh/summaries/networking/#tick-to-trade) → [内核旁路（Cloudflare）](/zh/summaries/networking/#cf-kernel-bypass) → [Matt Godbolt 讲 CPU 工作原理](/zh/summaries/software/#godbolt-cpu) → [Timur Doumler：What is Low Latency C++?](/zh/summaries/software/#doumler)

## 2. 交易系统的组成和各段耗时 {#anatomy}

最简单的电子交易系统如下：

```
Exchange ──market data (UDP multicast)──▶ [switch] ─▶ [NIC] ─▶ feed handler
                                                                    │
                                                              order book / strategy
                                                                    │
Exchange ◀──order entry (TCP)─────────── [switch] ◀─ [NIC] ◀─ execution gateway
```

一次 tick-to-trade 的时间大致花在这几步：

1. **线缆 → 网卡**：信号在光纤或铜缆里传播，经过交换机和网卡的 PHY/MAC。layer-1 交换机约 4 ns。25GbE 上单是前向纠错（FEC）就要加约 100 ns，所以有些公司在短链路上会关掉 FEC。
2. **网卡 → 应用**：数据经 DMA 进内存后，走内核网络栈要几微秒，用内核旁路（kernel bypass）直接从用户态读只要几百纳秒。
3. **解码、更新订单簿**：解析交易所协议（如 MoldUDP64 上的 ITCH），更新订单簿。这一步只看 CPU 和缓存。
4. **决策**：执行策略逻辑。追求速度的系统会提前算好结果，到时只查表，几纳秒就完成，不会临时去跑模型。
5. **发单**：把订单编码（如 SoupBinTCP 上的 OUCH），经网卡和交换机发出去。网卡的直通发送功能（如 CTPIO）能省一些时间。

后面几节分别讲怎么优化这些环节。它们会互相影响：网卡接错了 NUMA 节点，第 2–5 步都会变慢；定时器 tick 没处理好，第 3–4 步就会抖动，代码写得再好也没用。

**三类技术方案**（2026 年数据）：

| 方案 | Tick-to-trade | 成本与灵活性 |
|---|---|---|
| 调优后的软件（内核旁路，C++/Rust） | ~1–2 µs | 最便宜，最灵活，一般从这里起步 |
| FPGA（CPU+FPGA 混合） | ~50–500 ns；纪录 13.9 ns | 需要硬件团队，拼速度的公司大多用它 |
| ASIC / eFPGA | ~10–50 ns，延迟稳定 | 投入大，难修改，只有头部公司在用 |

服务器、交易所和交易公司的实测数据见[真实案例](/zh/examples/)。

## 3. 先测量 {#measure-first}

改任何 BIOS 选项之前，先把测量做起来，否则无从判断改动有没有用。

- **代码**：用 [Google Benchmark](/zh/summaries/software/#google-benchmark) 和 [rdtsc 计时方法](/zh/summaries/timing/#rdtsc-paper)做基准测试，用 `perf` 和 [Brendan Gregg 的工具](/zh/summaries/linux-tuning/#gregg)做性能剖析。火焰图能看出时间花在哪里，eBPF/bpftrace 用来查原因。
- **操作系统抖动**：[cns-sysjitter](/zh/summaries/tools/#sysjitter) 或 [cyclictest/rtla](/zh/summaries/tools/#cyclictest)。原理是在每个核上跑一个自旋线程，记录它每次被打断的情况。核心隔离有没有生效，看这个结果就知道。
- **CPU 拓扑**：[core-to-core-latency 或 c2clat](/zh/summaries/tools/#c2clat) 会画出任意两个核心之间的通信延迟，绑核时照着它安排线程。
- **线路**：生产系统一般用被动分光加纳秒时间戳来测（[Corvil/Pico](/zh/summaries/tools/#corvil)）。想横向比较产品，可以看经过审计的 [STAC 基准测试](/zh/summaries/tools/#stac)。
- **统计口径**：报百分位数，不报平均值，重点看 p99.9 和最大值。

每次只改一项，改的时候让抖动测量一直开着。不少所谓的优化降低了平均值，却让尾部变差。

## 4. 硬件选型与 BIOS {#hardware}

*本节完整参考资料：[服务器硬件与 CPU](/zh/#server-hardware--cpus)。*

**CPU 选型（2026 年）。** 延迟路径上，核心不用多，但主频要高、缓存要大：

- **超频服务器**（Blackcore、Hypertec CIARA）：纯软件方案里最快的一档。处理器是挑过体质的 Xeon/Core，液冷，全核约 5 GHz 以上，出厂前调好 BIOS 并做过烤机。除了主频，超频还能降低内存延迟（约 34%）、缓存延迟（约 30%）和 PCIe 延迟。HPE 以前也有超频产品线"Trade and Match"，现已停产。
- **AMD EPYC 9006 "Venice"**（Zen 6，2026 年 11 月起供货）：最新一代。[9686F](/zh/summaries/hardware/#epyc-9686f) 有 96 核，最高 5.3 GHz，384 MB L3，支持 PCIe 6.0。目前还没找到公开的交易延迟测试，实际表现有待验证。
- **AMD EPYC 9005 F 系列**：如果只能用标准服务器，这是常见的高频选择，例如 9575F（64 核，最高 5.0 GHz，256 MB L3）。预算有限可以考虑单路的 **EPYC 4004/4005 X3D**，它带 128 MB 的 3D V-Cache，订单簿基本能一直留在 L3 里（L3 约 49 周期，DRAM 约 350 周期）。
- **Intel Xeon 6**：有三项相关功能。Latency Optimized Mode 让 mesh/uncore 保持高频（[实测提升约 17%](/zh/summaries/hardware/#phoronix-lom)），Efficiency Latency Control 可以调整能效与延迟的取舍，SST-BF 能让一部分核心保证较高的基础频率，适合跑热点线程。2026 年 6 月发布的 Xeon 6+ "Clearwater Forest" 用的是约 3.2 GHz 的能效核，主打高密度，不适合低延迟场景。
- **看拓扑，不只看品牌**：Intel 的 mesh 跨 die 也能做到 50–80 ns；AMD 在 CCX 内约 8–25 ns，跨 CCD 则要 150–180 ns。先用 c2clat 实测，再把需要互相通信的线程放在相近的核心上。

**业内的通行做法：**

- 延迟路径用**单路服务器**。跨插槽的核间延迟是同插槽的 2–3.6 倍，所以网卡、网卡使用的内存和绑定的核心要在同一个 NUMA 节点上。双路服务器留给风控、回测这类看重吞吐的任务。
- **BIOS 设置**（参考 [AMD 指南](/zh/summaries/hardware/#amd-9005-tuning)、[Dell](/zh/summaries/hardware/#dell-16g)、[HPE](/zh/summaries/hardware/#hpe-low-latency)、[社区清单](/zh/summaries/hardware/#hft-server-settings)）：SMT/超线程**关**；C1 以深的 C-state **关**（或全关）；最大性能/确定性电源配置；turbo 开；uncore 频率固定在高位；功耗/占用率监控类 SMI **关**（SMI 会造成几微秒的停顿，而且操作系统看不到）；内存按最高标称频率运行，所有通道插满；用不到的设备禁用。

## 5. Linux 调优 {#linux}

*本节完整参考资料：[Linux 操作系统调优](/zh/#linux-os-tuning)。*

目标是让热点线程独占核心，不被打扰。配置得当的话，Linux 的抖动可以压得很低。下面的步骤综合自 [Red Hat](/zh/summaries/linux-tuning/#rhel-rt)、[Rigtorp](/zh/summaries/linux-tuning/#rigtorp-guide) 和 [SUSE](/zh/summaries/linux-tuning/#suse-cpu-isolation) 的资料：

1. **划分核心。** 内核线程、中断和守护进程集中到少数几个核上，其余核心隔离出来给应用用。`tuned` 的 **cpu-partitioning** 配置可以自动完成这一步，Red Hat 也建议从它开始。
2. **隔离要做完整，只加 `isolcpus` 不够。** 它只把核心移出调度器，定时器 tick 和 RCU 回调照样会来（[有人在"已隔离"的核上每 4 ms 就遇到一次 200 µs 的尖峰](/zh/summaries/linux-tuning/#isolcpus-hft)）。完整的组合是 `isolcpus=`（或 cgroup-v2 isolated partition）、`nohz_full=`（把 tick 降到每秒一次）、`rcu_nocbs=`（把 RCU 回调移走）和 `irqaffinity=`（把中断引到其他核上）。
3. **避免变频和休眠。** 使用 performance governor，并通过 `cpu_dma_latency` 限制 C-state（tuned 的延迟类配置会自动设置）。从深度 C-state 唤醒要几十微秒。
4. **内存。** 使用静态 hugepages（减少 TLB miss）和 `mlockall()`（避免缺页），关闭 swap、透明大页和自动 NUMA 均衡。还要留意 [TLB shootdown](/zh/summaries/linux-tuning/#tlb-shootdowns)：任何一个线程调用 `munmap` 或 `madvise`，都可能打断同一进程占用的所有核心。内存要提前分配好，热路径上不要释放。
5. **安全缓解措施。** 交易主机如果有物理防护、又只有自己在用，通常会加 `mitigations=off`。早期开启缓解措施会损失 15–25% 的性能，新 CPU 在硬件上修复了更多漏洞，损失小一些。关之前要逐台评估风险。
6. **PREEMPT_RT。** 实时抢占**从 Linux 6.12（2024 年 11 月）起进入主线**，不用再打补丁，RHEL 9/10 标准版也自带 `kernel-rt`。自己编译内核的话，可以用 [2026 年的长期支持版本 7.3](https://www.phoronix.com/news/Linux-7.3-LTS-Confirmed)，它至少维护到 2028 年 10 月。RT 改善的是*最坏情况*下的调度延迟，吞吐可能略降，所以很多交易系统还是用调优过的标准内核加忙轮询。按 Red Hat 的经验，调好标准内核就能拿到约 90% 的收益。
7. **验证。** 每次改动后都跑一遍 `rtla timerlat`/`osnoise`（内核 5.17+）、sysjitter 或 cyclictest。

## 6. 网络 {#network}

*本节完整参考资料：[网络、网卡与内核旁路](/zh/#networking-nics--kernel-bypass)。*

**先弄懂内核网络栈**（[CUBRID 的入门讲解](/zh/summaries/networking/#cubrid)、[packagecloud 的源码级分析](/zh/summaries/networking/#packagecloud)、[ntk148v 的综合指南](/zh/summaries/networking/#ntk148v)）。系统调用、拷贝、中断和 softIRQ 加起来，每个包要花几微秒，单核大约处理 100 万 pps。用好多队列网卡、RSS/RFS、中断亲和性、NUMA 本地化和忙轮询，提升很可观：有人[不绕过内核就做到了 100 万+ pps](/zh/summaries/networking/#cf-million-packets)，也有人[把一台真实服务器的吞吐提高到 5 倍，并逐项记录了效果](/zh/summaries/networking/#talawah)。如果不需要抠最后一微秒，[留在内核里更省事](/zh/summaries/networking/#cf-kernel-tcp)，路由、防火墙和现有工具都能照常使用。

**内核旁路**在交易热路径上很普遍。做法是把网卡直接映射到用户态，应用不断轮询，不再等中断：

- **AMD Solarflare**：[Onload](/zh/summaries/networking/#openonload) 可以直接加速现有的 socket 程序，不用改代码（2021 年开源，通过 AF_XDP 也能用在其他网卡上）。**ef_vi** 是延迟最低的二层 API，**TCPDirect** 介于两者之间。用法都在 [UG1586](/zh/summaries/networking/#onload-guide) 里。
- **NVIDIA（原 Mellanox）**：socket 加速用 **XLIO**，它取代了 VMA。行情数据可以看 2025 年推出的 [Rivermax + NEIO FastSockets](/zh/summaries/networking/#rivermax)（序列化约 0.25 µs）。完全自研数据通路则用 DPDK 的 mlx5 驱动。
- **DPDK** 适合整条收发路径都自己写的程序，例如行情处理器和网关。**AF_XDP** 稍慢，但运维简单。**io_uring** 对一般的异步 I/O 有帮助，不适合用在 tick-to-trade 路径上。

**网卡（2026 年）**：软件交易的首选是 AMD Solarflare **X4**（2025 年 10 月发布，定制 ASIC，PCIe Gen5，CTPIO 直通发送）。[经审计的主机到主机延迟](/zh/examples/#stac-n1)为平均 1.03 µs、P99 1.18 µs，配合支持的 CPU 还能[把数据包直接写进 CPU 缓存](/zh/summaries/networking/#x4-sdci)。老型号 **X3522**/X2522 仍在大量使用。[Cisco Nexus SmartNIC（原 ExaNIC）](/zh/summaries/networking/#exanic)的触发到响应是 568 ns，但产品已进入维护模式。NVIDIA ConnectX-7/8 多用于行情分发、抓包和 RoCE。

**交换机**：Cisco 在 2023 年停售原 Exablaze 的 Nexus 3550 之后，超低延迟交换机基本就剩 [Arista 7130](/zh/summaries/networking/#arista-7130)。它的 layer-1 转发约 4 ns，MetaMux 复用约 39 ns，MetaWatch 可以做亚纳秒时间戳的镜像。普通低延迟交换机（约 150–250 ns）用在汇聚层。

**RDMA/InfiniBand**：对接交易所的线路现在都是以太网 UDP 组播。RDMA 主要以 RoCEv2 的形式用在公司内网，做数据分发、存储和抓包，延迟约 2–5 µs。要做这类系统，可以参考 [RDMA 编程手册](/zh/summaries/networking/#rdma-manual)。

## 7. 代码 {#code}

*本节完整参考资料：[编程语言与代码](/zh/#programming-languages--code)。*

选什么语言影响不大，关键是了解硬件怎么执行你的代码。英文圈把这叫 mechanical sympathy。

- **用好缓存。** 数据布局影响最大：能用连续数组就不用链式容器，能用有序 vector 就不用 map。每个写线程独占一个缓存行，用 `std::hardware_destructive_interference_size` 填充，避免伪共享。订单簿怎么存，比用什么算法更要紧（[Gross 2024](/zh/summaries/software/#gross-2024)）。
- **热路径上避开慢操作。** 不分配内存，不做系统调用，不抛异常，不加锁，不触发缺页。内存提前分配，线程绑核，用忙轮询代替睡眠。很少执行的代码，分支预测器和指令缓存会变冷，所以要定期用模拟数据跑一遍来**预热缓存**。[帝国理工的研究](/zh/summaries/software/#hft-paper)里，收益最大的两项就是缓存预热和 `constexpr`（把计算提前到编译期）。
- **并发：传消息，少共享。** 常见设计是业务逻辑单线程，用无锁 SPSC 队列喂数据（[从零写一个](/zh/summaries/software/#frasch-spsc)，[rigtorp 的实现](/zh/summaries/software/#rigtorp)）。内存模型要学扎实（[Pikus 讲原子操作](/zh/summaries/software/#pikus-atomics)、[Sutter 的上下两讲](/zh/summaries/software/#sutter-lockfree)、[Vyukov 的 1024cores](/zh/summaries/software/#vyukov-1024cores)）。注意，"无锁"只保证程序整体能向前推进，不代表一定更快。
- **语言。** 用得最多的还是 **C++**，生态也最全。**Rust** 的延迟已经和它差不多，用的人越来越多，可以看 [Databento 的对比](/zh/summaries/software/#rust-vs-cpp)。**Java** 只要不产生垃圾，也能做到几微秒：队列用 [LMAX Disruptor、Chronicle Queue](/zh/summaries/software/#disruptor-chronicle)，消息和集群用 [Aeron](/zh/summaries/software/#aeron)，低停顿 GC 用 [Azul C4](/zh/summaries/software/#azul-zing) 或 OpenJDK 的分代 ZGC（JDK 21+）。
- **熟悉协议。** 实际系统要对接 ITCH/OUCH（跑在 MoldUDP64/SoupBinTCP 上）或各交易所自己的协议。[Databento 的指南](/zh/summaries/software/#databento-micro)比较好读。
- **参考交易所的架构。** 单线程处理业务，事件按顺序写日志，再用复制状态机做容错。这种做法比分布式锁更快，也更不容易出错（[Thompson：Evolution of Financial Exchange Architectures](/zh/summaries/software/#thompson-exchange)）。

## 8. FPGA 与 ASIC {#fpga}

*本节完整参考资料：[FPGA 与硬件加速](/zh/#fpga--hardware-acceleration)。*

软件大约做到 1 µs 就很难再快，继续压延迟要靠硬件：

- **FPGA 的好处**是延迟稳定。解析行情、更新订单簿、决策、发单都在硬件逻辑里完成，不受缓存、调度和中断影响。tick-to-trade 一般在几十到几百纳秒（[一个 ITCH/OUCH 实现示例](/zh/summaries/fpga/#dgway-itch-ouch)）。
- **目前的纪录**是 Exegy 和 AMD 在 2024 年创下的 [13.9 ns（STAC-T0）](/zh/summaries/fpga/#stac-t0-record)，关键路径用了异步（无时钟）设计，抖动约 200 ps。所用的 [Alveo UL3524](/zh/summaries/fpga/#ul3524)（2023 年）是第一款专为交易设计的 FPGA 卡，收发器延迟低于 3 ns。2024 年又出了便宜一些的 UL3422。
- **多数公司用混合架构**：FPGA 跑热路径，策略、风控和经常要改的部分留给软件。现成的 IP 可以买，例如 [Orthogone](/zh/summaries/fpga/#orthogone)（17.1 ns MAC/PCS、6.2 ns 发送侧 TCP offload）、Exegy/Enyx、[Algo-Logic](/zh/summaries/fpga/#algo-logic) 和 Xelera（FPGA 上的 ML 推理）。
- **再往上**，头部公司会把固定不变的功能做成 **ASIC**（10–50 ns，贵，做好就不能改），或者在 ASIC 里嵌入 eFPGA。也有公司开始在关键路径上跑 ML 推理（[行业综述](/zh/summaries/fpga/#ateam-fpga)）。

## 9. 时钟同步与时间戳 {#time}

*本节完整参考资料：[时钟同步与时间戳](/zh/#time-synchronization--timestamping)。*

时钟不准，延迟就测不准，合规也过不了关：

- **监管要求**：欧盟 MiFID II RTS 25 规定，高频交易公司的时钟与 UTC 偏差不超过 **100 µs，时间戳粒度 1 µs**，并且要有文档、可溯源（[Linux 上怎么满足](/zh/summaries/timing/#mifid-rts25)）。MiFID 正在修订，RTS 25 会有新版本。
- **PTP（IEEE 1588-2019）加硬件时间戳**是主流方案。在支持硬件时间戳的网卡上跑 [linuxptp](/zh/summaries/timing/#linuxptp)（`ptp4l` + `phc2sys`），保守估计约 3 µs，硬件好的话约 10 ns。不同网卡的[精度能差 45 倍](/zh/summaries/timing/#nic-ptp-accuracy)，一定要实测。大规模部署可以参考 [Meta 的做法](/zh/summaries/timing/#meta-ptp)，最差约 436 ns，软件全部开源。
- **时间服务器**：[OCP Time Card](/zh/summaries/timing/#time-card) 是一块开源 PCIe 卡，带 GNSS 接收器和原子钟，插上就能把普通服务器变成 stratum-1 时间源，不必再买专用设备。
- **亚纳秒级**：[White Rabbit](/zh/summaries/timing/#white-rabbit) 出自 CERN，现已写入 PTP 标准的 High Accuracy profile。[德意志交易所在机房里提供这项服务](/zh/summaries/timing/#eurex-wr)，客户可以直接和交易所的时钟同步。
- **单机计时**：用 invariant TSC 和 [rdtsc 方法](/zh/summaries/timing/#rdtsc-paper)，可以精确到时钟周期。

## 10. 真实系统能做到多快 {#real-world}

定目标时可以参考这几个公开数字：

- **一台调优过的现成服务器**，在两台主机之间传递一条小消息[平均 1.03 µs，P99 1.18 µs](/zh/examples/#stac-n1)，不含任何交易逻辑。
- **Eurex 上最快的公司**反应时间为 [2.787 µs](/zh/examples/#eurex)，这是在交易所一侧测的，包含机房网络的时间。大约有十家公司与最快者的差距在 43 ns 以内。
- **交易所**做到 10–100 µs 就算不错：[NYSE Pillar 约 26 µs](/zh/examples/#nyse)，[EDX Markets 73 µs](/zh/examples/#edx)。
- **公有云**里，就算用了内核旁路，服务器之间也要[几十微秒](/zh/examples/#aws)。

更多数据和测量方见[案例页](/zh/examples/)，那里还有一张[延迟目标与方案对照表](/zh/examples/#choosing)。

## 11. 学习路线 {#roadmap}

**阶段 0：打基础（几周）。** 读 [tick-to-trade](/zh/summaries/networking/#tick-to-trade)，看 [Godbolt 讲 CPU](/zh/summaries/software/#godbolt-cpu) 和 [Doumler 的两场演讲](/zh/summaries/software/#doumler)，了解[内核网络路径](/zh/summaries/networking/#cubrid)。学完应该能说清楚一微秒花在了哪里。

**阶段 1：学会测量（几周）。** 在一台 Linux 机器上装好 Google Benchmark、`perf` 和火焰图、sysjitter、c2clat，测出未调优时的延迟和抖动，写成一份报告。

**阶段 2：调机器（一个月）。** 按 [BIOS 清单](/zh/summaries/hardware/#hft-server-settings)和 [Linux 步骤](/zh/summaries/linux-tuning/#rigtorp-guide)逐项设置：cpu-partitioning、`nohz_full`、中断绑定、hugepages、governor。每改一项重测一次，直到 sysjitter 显示隔离核心上几乎没有中断。

**阶段 3：调网络（一个月）。** 先在内核里调多队列、RSS、中断亲和性和忙轮询（[Cloudflare](/zh/summaries/networking/#cf-million-packets)、[talawah](/zh/summaries/networking/#talawah)），再用 [Onload](/zh/summaries/networking/#openonload) 或 XLIO 做内核旁路，用 [sockperf](/zh/summaries/tools/#sockperf) 测量。目标是回显延迟低于 2 µs，并画出延迟分布。

**阶段 4：写热路径代码（几个月）。** [从零写](/zh/summaries/software/#frasch-spsc)一个 SPSC 队列，把[原子操作](/zh/summaries/software/#pikus-atomics)学扎实，再写一个缓存友好的 ITCH 解析器和订单簿，和[帝国理工的结果](/zh/summaries/software/#hft-paper)对照。[Optiver 的演讲](/zh/summaries/software/#gross-2024)建议边看边写。写完后，热路径上不应该有内存分配和系统调用。

**阶段 5：上生产（长期）。** 部署带硬件时间戳的 PTP，做被动抓包和百分位监控，架构支持确定性重放（[Thompson](/zh/summaries/software/#thompson-exchange)），下单路径里加上风控检查。大多数从业者的日常工作都在这一阶段。

**阶段 6：硬件（专门方向）。** 用 FPGA 对接真实协议（[Design Gateway 的讲解](/zh/summaries/fpga/#dgway-itch-ouch)），使用厂商 IP，按 STAC-T0 的方法测量。这需要另一套技能，多数公司会先买现成方案，再考虑自研。

---

*发现错误或遗漏，欢迎[提交 issue](https://github.com/datar/low-latency-system/issues)。全部参考资料和摘要在[首页](/zh/)，2026 年更新的调研过程见[研究笔记](/research/)（英文）。*
