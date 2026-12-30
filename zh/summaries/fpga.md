---
title: "参考摘要 — FPGA 与硬件加速"
description: "以通俗语言介绍本站收录的 FPGA 与硬件加速参考资料。"
permalink: /zh/summaries/fpga/
translation: /summaries/fpga/
lang: zh
nav: home
---

# 参考资料摘要：FPGA 与硬件加速

[← 返回资源列表](/zh/#fpga--hardware-acceleration) · 以下每一条摘要对应本站收录的一篇参考资料，帮助你判断它是否值得花时间阅读。

---

## AMD Alveo UL3524 — 产品简介（Product Brief） {#ul3524}

**来源：** [PDF](https://www.xilinx.com/content/dam/xilinx/publications/product-briefs/2233051_Product_Brief_UL3524_Alveo_Accelerator_Card.pdf) · <span class="lvl lvl-i">进阶</span> · 2023 年 9 月

第一款专为电子交易设计的 FPGA 加速卡的官方简介：定制版 Virtex UltraScale+ VU2P，通过重新设计的收发器路径实现了**低于 3 ns** 的线到线（wire-to-wire）延迟，比上一代 FPGA 快约 7 倍。文档详细介绍了板卡外形、64 个 GTF 收发器以及参考设计。2024 年 10 月又推出了更便宜的 Alveo UL3422，板卡更薄，收发器相同。

## Exegy + AMD：13.9 ns 的 STAC-T0 纪录 {#stac-t0-record}

**来源：** [exegy.com](https://www.exegy.com/exegy-amd-new-record/) · 审计报告：[STAC AMD240422](https://docs.stacresearch.com/news/AMD240422) · <span class="lvl lvl-i">进阶</span> · 2024 年 6 月

已公开的最快 tick-to-trade 成绩：在 STAC-T0 基准测试中达到 13.9 ns 的最小可执行延迟，比此前 24.2 ns 的纪录低 49%，抖动（jitter）压缩到约 200 ps。该成绩使用市面上能买到的 Alveo UL3524 加上 Exegy 的 nxFramework 实现，关键路径采用了异步（无时钟）设计。到 2026 年底还没有看到更快的公开成绩。（STAC 页面需免费注册后访问。）

## Where Next for Ultra-Low Latency Trading?（A-Team Insight，超低延迟交易的下一步） {#ateam-fpga}

**来源：** [a-teaminsight.com](https://a-teaminsight.com/blog/as-the-latest-fpga-technology-from-amd-sets-the-gold-standard-where-next-for-ultra-low-latency-trading/) · <span class="lvl lvl-b">入门</span> · 2024 年 11 月

13.9 ns 纪录之后，延迟竞争会怎样发展。文章比较了软件、FPGA 和 ASIC：ASIC 最快，但很贵，做好就不能改，只有头部公司用得起；FPGA 延迟同样稳定，而且可以重新编程。文章还介绍了更便宜的 UL3422，以及在关键路径上做 AI/ML 推理的前景。还没决定用哪种技术的话，可以看看。

## Orthogone — 现代 FPGA 交易技术栈 {#orthogone}

**来源：** [orthogone.com](https://orthogone.com/industries/high-frequency-trading-finance/) · <span class="lvl lvl-i">进阶</span> · 2025 年

厂商 Orthogone 介绍自己的 FPGA 交易方案：超低延迟 IP 核，包括线到线延迟 17.1 ns 的以太网 MAC/PCS 和 6.2 ns 的 TX TCP/UDP 卸载引擎，外加内核旁路（kernel-bypass）PCIe DMA。文章展示了现代 CPU+FPGA 混合系统如何分工（数据路径放在 FPGA，经常要改的策略放在软件），并给出具体数字，例如在超频的 Blackcore 服务器上 FPGA 到主机的往返为 585 ns。除了 Exegy（2022 年收购了 Enyx）和 AMD 的方案，也可以看看这家。

## 用 FPGA 对接 Nasdaq ITCH 与 OUCH 协议（Design Gateway） {#dgway-itch-ouch}

**来源：** [dgway.com](https://dgway.com/blog_E/2025/12/18/ultra-low-latency-fpga-trading-with-nasdaq-developed-itch-ouch/) · <span class="lvl lvl-i">进阶</span> · 2025 年 12 月

一篇构建纯硬件 Nasdaq 协议交易流水线的实战讲解：入向是基于 MoldUDP64 的 ITCH 行情数据，中间是订单簿构建，出向是基于 SoupBinTCP 的 OUCH 报单，全部在 AMD Alveo X3522 的 FPGA 逻辑中完成。文章展示了真实 tick-to-trade 路径上存在哪些协议层，以及商业 IP 核如何组合成一条确定性流水线。了解了基本概念、想看具体怎么实现，可以读这篇。

## Algo-Logic — FPGA 交易解决方案 {#algo-logic}

**来源：** [algo-logic.com](https://www.algo-logic.com/) · <span class="lvl lvl-b">入门</span> · 持续活跃至 2026 年

做金融 FPGA 时间最长的厂商之一，提供 tick-to-trade 系统、预构建的订单簿与协议解析 gateware，以及 FPGA 即服务（FPGA-as-a-service），现在也推广 AI 加速交易。本站自 2018 年起就收录了 Algo-Logic；John Lockwood 在 HOT Interconnects 会议上介绍低延迟库的幻灯片保存在 [Wayback Machine](https://web.archive.org/web/20181221085356/http://www.hoti.org/hoti20/slides/Lockwood_AlgoLogic.pdf)（hoti.org 的原始链接已失效）。
