---
title: "真实案例与基准数据"
description: "来自经审计的裸机基准测试、交易所、交易公司与云上交易场所的公开延迟数据，并说明每个数字测的是什么、是谁测的。"
lang: zh
permalink: /zh/examples/
translation: /examples/
nav: examples
---

# 真实案例与基准数据

*2026 年 12 月整理，数据来自审计报告、交易所、厂商测试和交易公司的技术分享。*

交易公司很少公布自己的 tick-to-trade 延迟，因为这是它们竞争的核心。能查到的公开数据大致有四类：服务器和网卡的审计测试、交易所的测量、厂商自己的测试，以及工程师的技术分享。

## 目录
{:.no_toc}

* TOC
{:toc}

## 如何解读这些数字 {#how-to-read}

两个延迟数字测的是同一件事，才能放在一起比较。看之前先确认三点：

- **从哪里算到哪里。** 网络协议栈测试是从应用到应用，FPGA 测试是从最后一位进到第一位出，交易所测的是往返，三者经过的路径完全不同。
- **用的什么统计量。** *最小值*反映硬件极限，*中位数*反映平时的情况，*P99* 和*最大值*反映最差的情况，亏钱往往就在这种时候。
- **谁测的。** 下表用这几个标签区分：

| 标签 | 含义 |
|---|---|
| **审计** | 按公开标准测试，由第三方（STAC）核查，费用通常由厂商出。 |
| **交易所** | 交易场所公布的自家平台数据。 |
| **研究** | 学术或监管机构的研究。 |
| **公司** | 交易公司对自家系统的说明。 |
| **厂商** | 卖方自己的测试或客户案例，一般是最理想条件下的结果。 |

## 数字一览 {#at-a-glance}

由快到慢排列。各行测的**路径不同**，看数量级就好，不要当成排名。

| 系统 | 延迟 | 测量内容 | 证据 |
|---|---|---|---|
| [Exegy + AMD UL3524 FPGA](#stac-t0) | 最小 **13.9 ns** | 最后一位进 → 第一位出，仅网络收发 | 审计，2024 |
| [Algo-Logic 的 CME FPGA 系统](#algo-logic-cme) | 最佳 **180 ns**；含订单簿、策略与网络栈 **< 1 µs** | tick-to-trade | 厂商 |
| [AMD Solarflare X4 + Onload](#stac-n1) | **536–590 ns** | 网卡与协议栈，单程 | 厂商，2025 |
| [Orthogone FPGA + 超频服务器](#overclocked) | 最小 **699 ns**，P90 **798 ns** | TCP/IP 环回往返 | 厂商 |
| [Supermicro + EPYC 9475F + X4](#stac-n1) | 平均 **1.03 µs**，P99 **1.18 µs** | 主机到主机，66 字节 UDP | 审计，2026 |
| [Jabil + Xeon 6558Q + X4](#stac-n1) | 平均 **1.59 µs**，P99 **1.70 µs** | 主机到主机，66 字节 UDP，100GbE 且开启 FEC | 审计，2026 |
| [Eurex 参与者](#eurex) | 最快 **2.787 µs** | 行情发出 → 订单到达，在交易所抓包点测量 | 交易所，2026 |
| [伦敦证券交易所的抢单](#races) | **5–10 µs** | 最快者通常领先第二名的时间 | 研究，2020 |
| [Jane Street 的 JX](#jane-street) | **个位数 µs** | 交易所的单个组件 | 公司 |
| [NYSE Pillar](#nyse) | 二进制 **约 26 µs**，FIX **约 32 µs** | 下单往返 | 交易所，2019 |
| [AWS 上的 Aeron](#aws) | P99 **29–39 µs** | 消息往返，内核旁路 | 厂商，2025 |
| [EDX Markets](#edx) | 中位数 **73 µs** | 交易所往返，三节点集群 | 厂商案例 |
| [芝加哥 → 新泽西微波](#microwave) | **3.982 ms** | 单程，Aurora 到 Carteret | 厂商，2016 |

## 裸机服务器测试结果 {#bare-metal}

### 经审计的网络栈测试：Supermicro/AMD 与 Jabil/Intel（STAC-N1） {#stac-n1}

想知道一台调好的现成服务器能有多快，可以看这两份 2026 年秋季的审计。两者都用新的 AMD Solarflare X4 网卡、Onload 内核旁路和 RHEL 9.7，**两台服务器用线缆直连，中间没有交换机**。

| | Supermicro AS-2015HS-TNR | Jabil J322-S |
|---|---|---|
| CPU | AMD EPYC 9475F（48 核，最高 4.8 GHz） | Intel Xeon Gold 6558Q |
| 网卡与链路 | Solarflare X4522-PLUS，10GbE | Solarflare X4542-PLUS，100GbE，FEC **开启** |
| 66 B，10 万条/秒：平均 / P99 / 最大 | **1.03 / 1.18 / 4.00 µs** | **1.59 / 1.70 / 3.79 µs** |
| 264 B，10 万条/秒：平均 / P99 / 最大 | **1.18 / 1.32 / 3.85 µs** | **1.63 / 1.75 / 4.22 µs** |
| 264 B，最高测试速率 | 260 万条/秒：平均 1.21，P99 1.62 µs | 140 万条/秒：平均 1.60，P99 1.81 µs |

- 调优过的标准服务器，在两个应用之间传一条小消息要 **1–1.6 µs**，P99 只比平均值高 0.1–0.15 µs。如果你的机器上两者差很多，多半是抖动没处理好。
- *最大值*仍有约 4 µs，说明调得再好也会有个别慢的。
- 不能拿这两份结果比较 AMD 和 Intel：Jabil 用的是 100GbE，还开了会增加延迟的前向纠错。两份审计都是厂商委托做的。
- 数字里不含交易逻辑，解码、订单簿、策略和风控的耗时要另外加。

AMD 自己公布的 X4 延迟更低：EPYC 9575F 上 **590 ns**，EPYC 4564P 上 **536 ns**。这是用 AMD 自己的工具测的，方法和 STAC 不同，不能直接比较。另外，这里桌面级的 4564P 比服务器芯片还快。

**来源：** [STAC N1-20260926](https://docs.stacresearch.com/N1-20260926) · [完整报告（PDF）](https://www.supermicro.com/thought-leadership/STAC-N1-Audited-Report-N1-20260926-66b.pdf) · [STAC N1-20260801](https://docs.stacresearch.com/N1-20260801) · [AMD Solarflare X4](https://www.amd.com/en/products/ethernet-adapters/solarflare-x4.html)

### 超频服务器：Blackcore 与 Orthogone 的 FPGA 框架 {#overclocked}

Blackcore 专门给交易公司做超频服务器，它公布了 ICON 3100-SM+（Intel Xeon w7-2595X）超频前后的数据：

| 测量项 | 原厂设置 | Blackcore | 变化 |
|---|---|---|---|
| 全核频率 | 3.5 GHz | 4.8 GHz | +37% |
| 内存延迟（Intel MLC） | 102.3 ns | 73.5 ns | −28% |
| 核间延迟（L2 → L2 命中） | 62.3 ns | 46.1 ns | −26% |
| PCIe 延迟，插槽 1 | 432 ns | 404 ns | −6% |

Orthogone 则在另一款 Blackcore 机型 ICON 3100-RL+ 以及普通服务器上测试了自己的 FPGA 网络框架：

| 服务器 | FPGA ↔ 主机 PCIe 往返（最小值） |
|---|---|
| Dell PowerEdge R750（标准） | 635 ns |
| Blackcore G3 SPR-M | 608 ns |
| Blackcore ICON 3100-RL+ | 585 ns |

在 ICON 3100-RL+ 上，完整的 TCP/IP 环回**最小 699 ns，第 90 百分位 798 ns**（64 字节帧）。

超频后内存延迟和核间延迟降了约四分之一，PCIe 只降了 6–8%。所以，如果时间主要花在 CPU 计算上，超频很划算；如果主要花在 PCIe 传输上，效果有限。以上都是厂商自测数据。

**来源：** [Blackcore ICON 3100-SM+](https://www.blackcoretech.com/product/icon-3100-sm-plus-overclocked-server) · [Orthogone × Blackcore](https://orthogone.com/partners/blackcore-ultra-low-latency-hft-partnership/) · [Orthogone 技术规格](https://orthogone.com/ull-fpga-framework/technical-specifications/)

### FPGA 纪录：13.9 ns（STAC-T0） {#stac-t0}

2024 年，Exegy 与 AMD 在 Alveo UL3524 卡上测得最小 **13.9 ns**。同一项审计测试的历年成绩：

| 年份 | 系统 | 延迟（actionable latency） |
|---|---|---|
| 2017 | 基于 Solarflare 的 FPGA 方案 | **最大** 98 ns（68 字节帧） |
| 2019 | Exablaze | **最大** 44 ns |
| 2020 | LDA / Xilinx | **最小** 24.2 ns（68 字节帧） |
| 2024 | Exegy / AMD | **最小** 13.9 ns（507 字节帧） |

截至 2026 年 12 月，没有找到更新的 STAC-T0 结果。前两行是最大值，后两行是最小值，只能看趋势，不能直接算快了几倍。

STAC-T0 只测网络收发，不含策略，完整的交易系统达不到这个速度。

**来源：** [Exegy 公告](https://www.exegy.com/exegy-amd-new-record/) · STAC 报告：[2017](https://docs.stacresearch.com/news/2017/10/13/SFC170831)、[2019](https://docs.stacresearch.com/news/2019/10/08/EXA181106)、[2020](https://docs.stacresearch.com/news/XLX200514)、[2024](https://docs.stacresearch.com/news/AMD240422)

### 完整的 tick-to-trade 系统：Algo-Logic 的 CME 方案 {#algo-logic-cme}

Supermicro、AMD 与 Algo-Logic 合作出售一套整机方案，交易由 FPGA 执行，主机软件通过 Solarflare X4 网卡监控。产品资料给出的数字是：

- 某些交易的 tick-to-trade **低至 180 ns**；
- 通过 iLink 向 CME 发送订单，外部实测**低于 1 µs**，包含订单簿、策略模块和网络栈。

和上面 13.9 ns 的纪录相比，多出来的时间就花在订单簿、策略和协议处理上。这是厂商数字，没有经过审计。

**来源：** [Supermicro/AMD/Algo-Logic 简介（PDF）](https://www.supermicro.com/products/brief/product-brief-AMD-Algo-Logic-ULL.pdf)

## 交易所的测量数据 {#exchanges}

### Eurex：最快的交易公司有多快 {#eurex}

德意志交易所会在自己的网络边缘抓包、打时间戳，并公布统计结果。想知道交易公司到底有多快，这是目前最好的公开数据。

- **最快反应：2,787 ns**，从行情包离开 Eurex 到对应订单到达（2026 年 8 月 19 日样本）。这段时间包含机房网络的来回，交易公司自己用的时间更短。
- **头部差距很小。** 2025 年 3 月版显示，在最活跃的产品上约有 10 家低于 2,830 ns，与 2,787 ns 的最小值只差约 **43 ns**。
- **从网卡到撮合引擎：中位数最低约 6 µs**，2025 年 3 月版是约 12 µs。
- **公开行情比私有回报先到。** 订单簿更新时，公开行情比订单响应早 2 µs（中位数）；成交时早 7.5 µs。所以想尽早知道自己成交了，应该盯着公开行情。
- **布线尽量公平。** 从客户机柜到第一台交换机，各家线缆的长度差异控制在 1.75 ns 以内。

**来源：** [Insights into Trading System Dynamics，2026 年 9 月（PDF）](https://www.eurex.com/resource/blob/48918/29de469336f30d21ea1b8e0225899b4c/data/presentation-insights-into-trading-system-dynamics.pdf) · [2025 年 3 月版（PDF）](https://www.eurexchange.com/resource/blob/48918/1975b3b92d15741d4e72d359dffaa7e5/data/presentation_insights-into-trading-system-dynamics_en.pdf)

### 伦敦：抢单有多快，能赚多少 {#races}

研究者和英国监管机构合作，用伦敦证券交易所的完整消息数据，统计了多家公司同时抢一个机会的情况（论文里叫 race）。

- FTSE 100 的股票，**平均每只每分钟约发生一次**。
- 最快的一家通常只比第二名快 **5–10 µs**。
- 这类交易约占 **FTSE 100 成交量的 22%**，但每次只值约半个最小报价单位，大约 **2 英镑**。
- **前六家公司**占了抢单胜负次数的 80% 以上。

单次赚得很少，靠的是次数多。如果你的策略不抢这类机会，可能用不着这么低的延迟。

**来源：** [Aquilina、Budish 与 O'Neill（NBER）](https://www.nber.org/papers/w29011) · [FCA Occasional Paper 50（PDF）](https://www.fca.org.uk/publication/occasional-papers/occasional-paper-50.pdf)

### NYSE Pillar：更换交易平台 {#nyse}

NYSE 股票市场迁移到 Pillar 平台后，下单往返延迟在 FIX 上从约 **592 降到 32 µs**，在二进制协议上从约 **96 降到 26 µs**，第 99 百分位延迟改善 92%（约 2019 年公布）。

换架构带来的提升，靠调参数很难做到。协议也有影响：新旧两个平台上，二进制协议都比 FIX 快。

**来源：** [NYSE Data Insights](https://www.nyse.com/data-insights/nyse-pillar-migration-adding-efficiency-to-the-marketplace)

### 芝加哥到新泽西：微波线路 {#microwave}

McKay Brothers 与 Quincy Data 公布，从 CME 的 Aurora 数据中心到 Nasdaq 的 Carteret 数据中心，微波**单程 3.982 ms**（2016 年）。Spread Networks 的光纤线路*往返*约 13 ms，单程约 6.5 ms。

微波单程省下约 2.5 ms，而软件交易系统在服务器里总共才用 1–2 µs，相差一千多倍。跨城市交易，先要解决线路。

**来源：** [Quincy Data，2016](https://www.prnewswire.com/news-releases/quincy-data-lowers-latency-with-mckay-brothers-upgrades-300268148.html) · [Spread Networks（光纤）](https://en.wikipedia.org/wiki/Spread_Networks)

## 交易公司公开的做法 {#firms}

### Jane Street：用普通硬件搭建交易所 {#jane-street}

Jane Street 自建了撮合引擎 JX。据公司演讲介绍，它用的是普通硬件，单个组件每秒约处理 **50 万条消息**，延迟为**个位数微秒**。架构是复制状态机，所有组件都按相同的顺序处理同一份消息流。

另一场演讲讲的是用 OCaml 写的数据包处理器，给出的标准是：每个包低于 **750 ns** 就不用管，超过 **1 µs** 就不能接受。CPU 来不及做的工作交给 FPGA，用的是公司自己开源的 Hardcaml。

可见只要架构简单、行为确定，用带垃圾回收的语言也能做到微秒级。

**来源：** [How to Build an Exchange](https://www.janestreet.com/tech-talks/building-an-exchange/) · [Safe at Any Speed](https://www.janestreet.com/tech-talks/safe-at-any-speed/) · [Performance Engineering](https://www.janestreet.com/performance-engineering/)

### Hudson River Trading：大页内存 {#hrt}

HRT 对比了使用与不使用大页（huge pages）时的随机内存访问：大页使其快了约 **4.5 倍**。原因在 TLB：较新的服务器核心只能缓存约 1,500–2,000 条地址转换记录，HRT 估计一次未命中可能要多花约 **210 ns**。

开大页不需要特殊硬件，成本很低。不过这个提升针对的是大范围随机访问，如果热路径的数据本来就在缓存里，效果不会这么明显。

**来源：** [Low Latency Optimization: Understanding Huge Pages](https://www.hudsonrivertrading.com/hrtbeat/low-latency-optimization-part-1/)

### Optiver：几天内上线 FPGA 改动 {#optiver}

Optiver 的硬件负责人写道，FPGA 团队不接受半年发布一次的节奏，目标是**几小时到几天**内走完编码、验证和发布。有个实习生项目改进了软件向 FPGA 传数据的方式，软件最长等待时间减少了 **88%**。文章没有给出具体延迟。

另据外部报道，Optiver 现在花在改进模型上的投入远多于降低延迟。

**来源：** [FPGA Hardware at Optiver（2025 年 5 月）](https://www.optiver.com/insights/technology-blog/fpga-hardware-at-optiver-making-impact-at-speed-and-scale/) · [实习生项目](https://optiver.com/working-at-optiver/career-hub/turning-ideas-into-reality-chicago-summer-tech-interns/) · [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/optiver)

### LMAX：Java 交易所的磁盘和 GC 调优 {#lmax}

LMAX 的外汇交易所是用 Java 写的，公司详细公开了调优过程。其中两项：

- **磁盘日志：** 写入延迟起初为 200–400 µs，尖峰达 1 ms。换用较新的内核和 ext4 后降到 50–100 µs；更换硬件后降到 **10–20 µs**，剩余的最高 300 µs 尖峰源于日志切换到新文件。
- **垃圾回收：** 改用 Azul 的 Zing 虚拟机后，延迟改善**最多 50%**。

这些文章是大约十年前写的，排查思路仍可参考，具体参数已经过时。

**来源：** [Improving journalling latency](https://technology.lmax.com/posts/improving-journalling-latency/) · [LMAX 谈 Zing](https://www.lmax.com/press-centre/lmax-exchange-getting-50-improvement-latency-azuls-zing-jvm/)

## 云和加密货币交易所 {#cloud}

### EDX Markets：七个月建成的交易所 {#edx}

EDX Markets 是面向机构的加密货币交易所。据介绍，它的**往返延迟中位数为 73 µs**，上线一年多没有计划外停机。系统基于 Aeron Cluster，开发用了约七个月，三个节点互为备份，部署在**自有机房**，没有用公有云。

**来源：** [Aeron 案例](https://aeron.io/case-studies/edxm-low-latency-exchange/)

### AWS：裸机和虚拟机对比 {#aws}

AWS 用加密货币交易场景测了两者。和虚拟机相比，**裸机的中位数低 1.2–3.3 µs（6–14%），P99.9 低 3.3–10.9 µs（15–29%）**，尾部延迟的改善更明显。

服务器之间的消息往返（P99，同一 cluster placement group 内的 c6in.16xlarge）：

| Aeron 版本 | 10 万条/秒 | 100 万条/秒 |
|---|---|---|
| 开源版（Java 驱动） | 32 µs | 57 µs |
| 开源版（C 驱动） | 43 µs | 84 µs |
| Premium，内核旁路 | **29 µs** | **39 µs** |

机器放在哪里也有影响。在和加密货币交易所 One Trading 的测试中，客户和交易所放进*同一个* cluster placement group 后，高负载下的 P99 比只用网络对等连接低 **41%**。

云上服务器之间要几十微秒，机房里直连只要 1–2 µs。不过很多加密货币交易所本身就在云上，这时用云没有问题。从表里还能看出，负载越高，内核旁路的优势越大。

**来源：** [AWS tick-to-trade 第 2 部分](https://aws.amazon.com/blogs/web3/optimize-tick-to-trade-latency-for-digital-assets-exchanges-and-trading-platforms-on-aws-part-2/) · [Aeron on AWS，2025](https://aws.amazon.com/blogs/industries/aeron-on-aws-2025-performance-benchmark-results/) · [One Trading](https://aws.amazon.com/blogs/industries/one-trading-exchange-and-aws-cloud-native-colocation-for-crypto-trading/)

### CME：迁往 Google Cloud {#cme}

CME 正在把市场迁移到专用的 Google Cloud 平台。2026 年 10 月它表示，新的 Aurora 设施预计 **2027 年年中**开放客户测试，**2027 年底**提供托管服务；迁移将持续到 2028 年。新平台的延迟数据还没有找到。

做 CME 产品的公司，到时需要重新测量和调整整条网络路径。时间表已经改过，请以 CME 通知为准。

**来源：** [CME Group，2026 年 10 月](https://www.cmegroup.com/media-room/press-releases/2026/10/12/cme-group-announcescloudmigrationmilestones)

## 按延迟目标选方案 {#choosing}

这是根据上面的案例总结的，不是行业标准：

| 目标 | 方案 |
|---|---|
| **几十到几百 ns** | 热路径全部用 FPGA，服务器放在交易所机房，和最快的公司抢单。 |
| **1–5 µs** | 交易所机房里的裸机，高频 CPU，内核旁路，用 C++ 或 Rust。 |
| **10–100 µs** | 普通裸机，或位置合适、开了内核旁路的云实例。用 Java 也可以。 |
| **100 µs 以上** | 普通服务器或云就够了，精力放在策略上。 |

想和自己的服务器对比，可以用 [sockperf](/zh/summaries/tools/#sockperf) 测网络延迟，对照 STAC-N1 各行；用 [c2clat](/zh/summaries/tools/#c2clat) 测核间延迟，对照 Blackcore 表格；用 [sysjitter](/zh/summaries/tools/#sysjitter) 测操作系统抖动。工具不同，结果会有出入，只能粗略参考。调优方法见[完整指南](/zh/guide/)。

## 数据来源说明 {#method}

数据收集于 2026 年 12 月。我们的环境打不开大部分来源网站，这些数字取自搜索结果里的原文摘录，没有通读每份文件。**引用数字或采购之前，请先核对原文。** 发现错误欢迎[提交 issue](https://github.com/datar/low-latency-system/issues)。
