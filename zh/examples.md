---
title: "真实案例与基准数据"
description: "来自经审计的裸机基准测试、交易所、交易公司与云上交易场所的公开延迟数据——说明每个数字测的是什么、可信度如何。"
lang: zh
permalink: /zh/examples/
translation: /examples/
nav: examples
---

# 真实案例与基准数据

*真实系统的延迟到底是多少？本页于 2026 年 12 月整理，资料来自经审计的报告、交易所披露、厂商测试以及交易公司自己的技术分享。*

**交易公司几乎从不公布自己的 tick-to-trade 延迟**——那正是它们竞争的核心。公开的信息大致分四类：它们所采购的服务器与网卡的审计基准、它们所在交易所的测量数据、厂商测试，以及工程师的技术分享。本页收录每一类中最有价值的内容。

## 目录
{:.no_toc}

* TOC
{:toc}

## 如何解读这些数字 {#how-to-read}

只有测的是同一件事，两个延迟数字才能比较。先核对三点：

- **计时的起点和终点。** 网络协议栈测试（应用到应用）、FPGA 测试（最后一位进到第一位出）和交易所往返，覆盖的路径完全不同。
- **用的是哪个统计量。** *最小值*说明硬件的极限；*中位数*说明通常情况；*P99* 和*最大值*说明真正让你亏钱的那些时刻。
- **谁测的。** 一览表使用以下标签：

| 标签 | 含义 |
|---|---|
| **审计** | 按公开标准测试并由第三方（STAC）核查，但通常仍由厂商付费。 |
| **交易所** | 交易场所公布的自家平台数据。 |
| **研究** | 学术或监管机构的研究。 |
| **公司** | 交易公司对自家系统的说明。 |
| **厂商** | 卖方自己的测试或客户案例。有参考价值，但属于最佳情况。 |

## 数字一览 {#at-a-glance}

由快到慢排列。各行测量的**路径不同**，只宜用来建立数量级概念，不是排名。

| 系统 | 延迟 | 测量内容 | 证据 |
|---|---|---|---|
| [Exegy + AMD UL3524 FPGA](#stac-t0) | 最小 **13.9 ns** | 最后一位进 → 第一位出，仅网络收发 | 审计，2024 |
| [Algo-Logic 的 CME FPGA 系统](#algo-logic-cme) | 最佳 **180 ns**；含订单簿、策略与网络栈 **< 1 µs** | tick-to-trade | 厂商 |
| [AMD Solarflare X4 + Onload](#stac-n1) | **536–590 ns** | 网卡与协议栈，单程 | 厂商，2025 |
| [Orthogone FPGA + 超频服务器](#overclocked) | 最小 **699 ns**，P90 **798 ns** | TCP/IP 环回往返 | 厂商 |
| [Supermicro + EPYC 9475F + X4](#stac-n1) | 平均 **1.03 µs**，P99 **1.18 µs** | 主机到主机，66 字节 UDP | 审计，2026 |
| [Jabil + Xeon 6558Q + X4](#stac-n1) | 平均 **1.59 µs**，P99 **1.70 µs** | 主机到主机，66 字节 UDP，100GbE 且开启 FEC | 审计，2026 |
| [Eurex 参与者](#eurex) | 最快 **2.787 µs** | 行情发出 → 订单到达，在交易所抓包点测量 | 交易所，2026 |
| [伦敦证券交易所的竞速](#races) | **5–10 µs** | 赢家对第一名输家的典型领先时间 | 研究，2020 |
| [Jane Street 的 JX](#jane-street) | **个位数 µs** | 交易所的单个组件 | 公司 |
| [NYSE Pillar](#nyse) | 二进制 **约 26 µs**，FIX **约 32 µs** | 下单往返 | 交易所，2019 |
| [AWS 上的 Aeron](#aws) | P99 **29–39 µs** | 消息往返，内核旁路 | 厂商，2025 |
| [EDX Markets](#edx) | 中位数 **73 µs** | 交易所往返，三节点集群 | 厂商案例 |
| [芝加哥 → 新泽西微波](#microwave) | **3.982 ms** | 单程，Aurora 到 Carteret | 厂商，2016 |

## 裸机服务器测试结果 {#bare-metal}

### 经审计的网络栈测试：Supermicro/AMD 与 Jabil/Intel（STAC-N1） {#stac-n1}

"一台调优良好的现成交易服务器能做到多快？"——这是最接近答案的数据。2026 年秋季的两份审计都使用新的 AMD Solarflare X4 网卡、Onload 内核旁路和 RHEL 9.7，**两台服务器用线缆直连，中间没有交换机**。

| | Supermicro AS-2015HS-TNR | Jabil J322-S |
|---|---|---|
| CPU | AMD EPYC 9475F（48 核，最高 4.8 GHz） | Intel Xeon Gold 6558Q |
| 网卡与链路 | Solarflare X4522-PLUS，10GbE | Solarflare X4542-PLUS，100GbE，FEC **开启** |
| 66 B，10 万条/秒：平均 / P99 / 最大 | **1.03 / 1.18 / 4.00 µs** | **1.59 / 1.70 / 3.79 µs** |
| 264 B，10 万条/秒：平均 / P99 / 最大 | **1.18 / 1.32 / 3.85 µs** | **1.63 / 1.75 / 4.22 µs** |
| 264 B，最高测试速率 | 260 万条/秒：平均 1.21，P99 1.62 µs | 140 万条/秒：平均 1.60，P99 1.81 µs |

**要点**

- 一台调优过的标准服务器，在两个应用之间传递一条小消息需要 **1–1.6 µs**，P99 只比平均值高约 0.1–0.15 µs。如果你的机器上差距很大，说明存在抖动问题。
- 即便如此，*最大值*仍约为 4 µs。经过审计和调优的系统照样有离群值。
- **这不是 AMD 与 Intel 的对决。** Jabil 系统跑在 100GbE 上并开启了会增加延迟的前向纠错。两份审计都由厂商委托。
- 这些数字不含任何交易逻辑。解码、订单簿、策略和风控的耗时都要另外叠加。

AMD 自己公布的 X4 数字看起来更低——EPYC 9575F 上 **590 ns**，EPYC 4564P 上 **536 ns**——但那是用 AMD 自己的测试工具测得，而非 STAC 方法，两组数字不能直接比较。值得注意的是后一个数字：桌面级小芯片胜过了大型服务器芯片。

**来源：** [STAC N1-20260926](https://docs.stacresearch.com/N1-20260926) · [完整报告（PDF）](https://www.supermicro.com/thought-leadership/STAC-N1-Audited-Report-N1-20260926-66b.pdf) · [STAC N1-20260801](https://docs.stacresearch.com/N1-20260801) · [AMD Solarflare X4](https://www.amd.com/en/products/ethernet-adapters/solarflare-x4.html)

### 超频服务器：Blackcore 与 Orthogone 的 FPGA 框架 {#overclocked}

Blackcore 向交易公司出售超频服务器，并公布了 ICON 3100-SM+（Intel Xeon w7-2595X）的出厂与调优对比：

| 测量项 | 出厂 | Blackcore | 变化 |
|---|---|---|---|
| 全核频率 | 3.5 GHz | 4.8 GHz | +37% |
| 内存延迟（Intel MLC） | 102.3 ns | 73.5 ns | −28% |
| 核间延迟（L2 → L2 命中） | 62.3 ns | 46.1 ns | −26% |
| PCIe 延迟，插槽 1 | 432 ns | 404 ns | −6% |

Orthogone 在另一款 Blackcore 机型 ICON 3100-RL+ 以及普通服务器上测试了自己的 FPGA 网络框架：

| 服务器 | FPGA ↔ 主机 PCIe 往返（最小值） |
|---|---|
| Dell PowerEdge R750（标准） | 635 ns |
| Blackcore G3 SPR-M | 608 ns |
| Blackcore ICON 3100-RL+ | 585 ns |

在 ICON 3100-RL+ 上，完整的 TCP/IP 环回**最小 699 ns，第 90 百分位 798 ns**（64 字节帧）。

**要点：** 超频让内存和核间通信快了约四分之一，但 PCIe 只快了 6–8%。时间花在*代码*上时收益最大，花在*穿越总线*上时收益较小。所有数字均为厂商自测。

**来源：** [Blackcore ICON 3100-SM+](https://www.blackcoretech.com/product/icon-3100-sm-plus-overclocked-server) · [Orthogone × Blackcore](https://orthogone.com/partners/blackcore-ultra-low-latency-hft-partnership/) · [Orthogone 技术规格](https://orthogone.com/ull-fpga-framework/technical-specifications/)

### FPGA 纪录：13.9 ns（STAC-T0） {#stac-t0}

2024 年，Exegy 与 AMD 在 Alveo UL3524 卡上测得最小 **13.9 ns**。同一审计基准的历年进展：

| 年份 | 系统 | 可操作延迟（actionable latency） |
|---|---|---|
| 2017 | 基于 Solarflare 的 FPGA 方案 | **最大** 98 ns（68 字节帧） |
| 2019 | Exablaze | **最大** 44 ns |
| 2020 | LDA / Xilinx | **最小** 24.2 ns（68 字节帧） |
| 2024 | Exegy / AMD | **最小** 13.9 ns（507 字节帧） |

截至 2026 年 12 月，我们没有找到更新的 STAC-T0 结果。早期两行是最大值，后两行是最小值，请看趋势，不要计算精确倍数。

**要点：** STAC-T0 只测网络收发。它是策略赖以构建的*下限*，不是完整系统能达到的水平。

**来源：** [Exegy 公告](https://www.exegy.com/exegy-amd-new-record/) · STAC 报告：[2017](https://docs.stacresearch.com/news/2017/10/13/SFC170831)、[2019](https://docs.stacresearch.com/news/2019/10/08/EXA181106)、[2020](https://docs.stacresearch.com/news/XLX200514)、[2024](https://docs.stacresearch.com/news/AMD240422)

### 完整的 tick-to-trade 系统：Algo-Logic 的 CME 方案 {#algo-logic-cme}

Supermicro、AMD 与 Algo-Logic 出售一套整机方案：由 FPGA 逻辑执行交易，主机上的软件通过 Solarflare X4 网卡进行监督。方案简介中的说法是：

- 某些交易的 tick-to-trade **低至 180 ns**；
- 通过 iLink 向 CME 发送订单，外部实测**低于 1 µs**，包含订单簿、策略模块和网络栈。

**要点：** 把 180 ns 或 1 µs 与上面的 13.9 ns 纪录对比，差距就是"真正干活"的代价。这是厂商数字，未经审计。

**来源：** [Supermicro/AMD/Algo-Logic 简介（PDF）](https://www.supermicro.com/products/brief/product-brief-AMD-Algo-Logic-ULL.pdf)

## 交易所测到了什么 {#exchanges}

### Eurex：最快的参与者有多快 {#eurex}

德意志交易所在其网络边缘抓取流量、打上时间戳，并公布结果。要了解真实交易公司有多快，这是最好的公开证据。

- **最快反应：2,787 ns**，从行情包离开 Eurex 到对应订单到达（2026 年 8 月 19 日样本）。其中包含托管网络的双向传输，因此交易公司自身的耗时更短。
- **竞争者挤在一起。** 2025 年 3 月版报告称，在最活跃的产品中约有 10 家参与者低于 2,830 ns——与 2,787 ns 的最小值相差仅约 **43 ns**。
- **从网卡到撮合引擎：最低中位数约 6 µs**，而 2025 年 3 月版为约 12 µs。
- **公开行情快过你的私有回报。** 对订单簿更新，公开行情的中位数比订单响应早 2 µs；对成交则早 7.5 µs。
- **公平是工程设计出来的。** 从客户机柜到第一台交换机的线缆长度差异被控制在 1.75 ns 以内。

**要点：** 在最顶层，竞争者之间只差几十纳秒。另外，请从公开行情中监听自己的成交——它通常先到。

**来源：** [Insights into Trading System Dynamics，2026 年 9 月（PDF）](https://www.eurex.com/resource/blob/48918/29de469336f30d21ea1b8e0225899b4c/data/presentation-insights-into-trading-system-dynamics.pdf) · [2025 年 3 月版（PDF）](https://www.eurexchange.com/resource/blob/48918/1975b3b92d15741d4e72d359dffaa7e5/data/presentation_insights-into-trading-system-dynamics_en.pdf)

### 伦敦：一场竞速持续多久、值多少钱 {#races}

研究者与英国监管机构合作，利用伦敦证券交易所的完整消息数据，研究多家公司对同一事件作出反应的"竞速"（race）。

- FTSE 100 股票中，**每只股票约每分钟一场**竞速。
- 最常见的情形下，赢家只比第一名输家快 **5–10 µs**。
- 竞速约占 **FTSE 100 成交量的 22%**，但每场只值约半个最小报价单位——约 **2 英镑**。
- **前六家公司**占竞速输赢次数的 80% 以上。

**要点：** 速度靠*数量*赚钱，而不是靠某一笔交易。如果你的策略不参与竞速，可能根本不需要这个级别的延迟。

**来源：** [Aquilina、Budish 与 O'Neill（NBER）](https://www.nber.org/papers/w29011) · [FCA Occasional Paper 50（PDF）](https://www.fca.org.uk/publication/occasional-papers/occasional-paper-50.pdf)

### NYSE Pillar：替换旧平台 {#nyse}

NYSE 股票市场迁移到 Pillar 平台后，下单往返延迟在 FIX 上从约 **592 降到 32 µs**，在二进制协议上从约 **96 降到 26 µs**，第 99 百分位延迟改善 92%（约 2019 年公布）。

**要点：** 重新设计架构的收益远超调优。协议也很重要：在新旧两个平台上，二进制都快于 FIX。

**来源：** [NYSE Data Insights](https://www.nyse.com/data-insights/nyse-pillar-migration-adding-efficiency-to-the-marketplace)

### 芝加哥到新泽西：微波线路 {#microwave}

McKay Brothers 与 Quincy Data 公布，从 CME 的 Aurora 数据中心到 Nasdaq 的 Carteret 数据中心，微波**单程 3.982 ms**（2016 年）。著名的光纤线路*往返*约 13 ms，即单程约 6.5 ms。

**要点：** 城市之间，线路决定一切。相比光纤节省的约 2.5 ms，是一台软件交易服务器全部 1–2 µs 预算的一千多倍。

**来源：** [Quincy Data，2016](https://www.prnewswire.com/news-releases/quincy-data-lowers-latency-with-mckay-brothers-upgrades-300268148.html) · [Spread Networks（光纤）](https://en.wikipedia.org/wiki/Spread_Networks)

## 交易公司如何介绍自己的方案 {#firms}

### Jane Street：用普通硬件搭建交易所 {#jane-street}

Jane Street 自建了撮合引擎 JX。该公司在演讲中表示，单个组件在通用硬件上每秒处理约 **50 万条消息**，延迟为**个位数微秒**。其设计是复制状态机：所有组件重放同一条有序消息流。

另一场关于 OCaml 数据包处理器的演讲给出了预算：每包低于 **750 ns** 无需操心，超过 **1 µs** 则不可接受。对于 CPU 来不及完成的工作，该公司使用以自研开源工具 Hardcaml 编写的 FPGA。

**要点：** 简单、确定性的设计，即使用带垃圾回收的语言也能达到微秒级。只在确有需要的部分使用硬件。

**来源：** [How to Build an Exchange](https://www.janestreet.com/tech-talks/building-an-exchange/) · [Safe at Any Speed](https://www.janestreet.com/tech-talks/safe-at-any-speed/) · [Performance Engineering](https://www.janestreet.com/performance-engineering/)

### Hudson River Trading：大页内存 {#hrt}

HRT 对比了使用与不使用大页（huge pages）时的随机内存访问：大页使其快了约 **4.5 倍**。原因在于地址转换：较新的服务器核心只能缓存约 1,500–2,000 条转换记录，该公司估计一次未命中可能在取到数据之前就增加约 **210 ns**。

**要点：** 这是成本最低的大幅优化之一，不需要特殊硬件。该收益针对大内存上的随机访问；常驻缓存的小型热路径获益较少。

**来源：** [Low Latency Optimization: Understanding Huge Pages](https://www.hudsonrivertrading.com/hrtbeat/low-latency-optimization-part-1/)

### Optiver：不只要快，还要改得快 {#optiver}

Optiver 的硬件负责人撰文表示，FPGA 团队不接受六个月一次的硬件发布周期，目标是在**数小时或数天**内完成从想法到编码、验证和发布的全过程。在一个实习生项目中，重做软件向 FPGA 传递数据的方式后，软件最坏情况下的等待时间减少了 **88%**。该公司没有给出绝对延迟。

一篇外部报道补充说，Optiver 如今在改进模型上的投入远多于降低延迟。

**要点：** CPU 与 FPGA 的边界往往就是瓶颈。而一旦足够快，快速变更的能力比再省几纳秒更有价值。

**来源：** [FPGA Hardware at Optiver（2025 年 5 月）](https://www.optiver.com/insights/technology-blog/fpga-hardware-at-optiver-making-impact-at-speed-and-scale/) · [实习生项目](https://optiver.com/working-at-optiver/career-hub/turning-ideas-into-reality-chicago-summer-tech-interns/) · [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/optiver)

### LMAX：从磁盘到垃圾回收器全面调优的 Java {#lmax}

LMAX 用 Java 运行一家外汇交易所，并异常详细地记录了调优过程。两项结果：

- **磁盘日志：** 写入延迟起初为 200–400 µs，尖峰达 1 ms。换用较新的内核和 ext4 后降到 50–100 µs；更换硬件后降到 **10–20 µs**，剩余的最高 300 µs 尖峰源于日志切换到新文件。
- **垃圾回收：** 改用 Azul 的 Zing 虚拟机后，延迟改善**最多 50%**。

**要点：** 找到最大的抖动来源，修复，再测量。这些文章已有约十年历史：学方法，不要照抄设置。

**来源：** [Improving journalling latency](https://technology.lmax.com/posts/improving-journalling-latency/) · [LMAX 谈 Zing](https://www.lmax.com/press-centre/lmax-exchange-getting-50-improvement-latency-azuls-zing-jvm/)

## 云与加密货币交易场所 {#cloud}

### EDX Markets：七个月建成的新交易所 {#edx}

面向机构的加密货币交易场所 EDX Markets 报告**往返延迟中位数为 73 µs**，投产一年多没有计划外中断。它基于 Aeron Cluster，约七个月建成，用三个节点实现故障切换，并且运行在**自有机房**，而非公有云。

**来源：** [Aeron 案例](https://aeron.io/case-studies/edxm-low-latency-exchange/)

### AWS：裸机与虚拟机对比 {#aws}

AWS 针对加密货币交易测试了两者。**裸机的中位数改善 1.2–3.3 µs（6–14%），P99.9 改善 3.3–10.9 µs（15–29%）**：去掉虚拟化层，对尾部延迟帮助最大。

服务器之间的消息往返（P99，同一 cluster placement group 内的 c6in.16xlarge）：

| Aeron 版本 | 10 万条/秒 | 100 万条/秒 |
|---|---|---|
| 开源版（Java 驱动） | 32 µs | 57 µs |
| 开源版（C 驱动） | 43 µs | 84 µs |
| Premium，内核旁路 | **29 µs** | **39 µs** |

部署位置同样重要。在与加密货币交易所 One Trading 的测试中，把客户与交易所放进*共享的* cluster placement group，高速率下的 P99 延迟比仅用网络对等连接低 **41%**。

**要点：** 云网络的代价是几十微秒，而托管机房内服务器之间只需 1–2 µs。如果交易所本身就在云上（许多加密货币交易所如此），这完全可以接受。负载越高，内核旁路越重要。

**来源：** [AWS tick-to-trade 第 2 部分](https://aws.amazon.com/blogs/web3/optimize-tick-to-trade-latency-for-digital-assets-exchanges-and-trading-platforms-on-aws-part-2/) · [Aeron on AWS，2025](https://aws.amazon.com/blogs/industries/aeron-on-aws-2025-performance-benchmark-results/) · [One Trading](https://aws.amazon.com/blogs/industries/one-trading-exchange-and-aws-cloud-native-colocation-for-crypto-trading/)

### CME：期货市场迁往 Google Cloud {#cme}

CME 正在把市场迁移到专用的 Google Cloud 平台。2026 年 10 月它表示，新的 Aurora 设施预计 **2027 年年中**开放客户测试，**2027 年底**提供托管服务；迁移将持续到 2028 年。我们没有找到它公布的新平台延迟数据。

**要点：** 如果你交易 CME 产品，请计划重新测量并调优整条网络路径。日期已有过变动，请以 CME 官方通知为准。

**来源：** [CME Group，2026 年 10 月](https://www.cmegroup.com/media-room/press-releases/2026/10/12/cme-group-announcescloudmigrationmilestones)

## 不同目标适合什么方案 {#choosing}

以下是我们对上述案例的解读，并非公开标准：

| 你的目标 | 案例指向的方案 |
|---|---|
| **几十到几百 ns** | 整条热路径用 FPGA，并托管在交易所机房。与最快的公司竞速。 |
| **1–5 µs** | 托管机房内调优过的裸机、高频 CPU、内核旁路、C++ 或 Rust。 |
| **10–100 µs** | 良好的裸机，或位置合适并启用内核旁路的云实例。Java 可行。 |
| **100 µs 以上** | 普通服务器或云。把精力放在策略上。 |

**对比你自己的服务器：** 用 [sockperf](/zh/summaries/tools/#sockperf) 测网络延迟，对照 STAC-N1 各行；用 [c2clat](/zh/summaries/tools/#c2clat) 测核间延迟，对照 Blackcore 表格；用 [sysjitter](/zh/summaries/tools/#sysjitter) 测操作系统抖动。不同工具的结果会有差异，只宜作粗略核对。如何缩小差距，见[完整指南](/zh/guide/)。

## 本页如何整理 {#method}

数据收集于 2026 年 12 月。由于我们的调研环境无法直接打开大多数来源网站，这些数字取自来源页面的搜索摘录，而非通读每份文件。**在引用数字或作出采购决定之前，请核对链接中的原文。** 欢迎指正：[提交 issue](https://github.com/datar/low-latency-system/issues)。
