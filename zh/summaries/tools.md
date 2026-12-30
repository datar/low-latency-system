---
title: "参考摘要 — 测量、基准测试与抖动检测"
description: "以通俗语言介绍本站收录的测量与基准测试参考资料。"
permalink: /zh/summaries/tools/
translation: /summaries/tools/
lang: zh
nav: home
---

# 参考资料摘要：测量、基准测试与抖动检测

[← 返回资源列表](/zh/#measurement-benchmarks--jitter-detection) · 以下每一条摘要对应本站收录的一篇参考资料，帮助你判断它是否值得花时间阅读。

---

## STAC 基准测试（STAC-T0、STAC-N1、STAC-TS） {#stac}

**来源：** [docs.stacresearch.com](https://docs.stacresearch.com/) · 当前纪录：[AMD240422](https://docs.stacresearch.com/news/AMD240422) · <span class="lvl lvl-i">进阶</span> · 持续运营（STAC 于 2020 年被 ISG 收购）

交易技术领域最常用的第三方审计基准：STAC-T0 测量 tick-to-trade 网络栈往返延迟（当前纪录 13.9 ns，Exegy/AMD，2024 年），STAC-N1 测量行情数据负载下的主机网络栈（[2026 年成绩](/zh/examples/#stac-n1)：平均 1.03 µs），STAC-TS 则覆盖面向 MiFID II 的时间戳/时钟同步合规工具。报告会披露完整的软硬件配置，就算自己不跑测试，也可以参考里面的配置。需免费注册；本站原先收录的 `stacresearch.com/SFC170206` 链接现已迁移至 `docs.stacresearch.com/SFC170206`。

## cns-sysjitter — 测量操作系统引入的抖动 {#sysjitter}

**来源：** [GitHub（Xilinx-CNS）](https://github.com/Xilinx-CNS/cns-sysjitter) · <span class="lvl lvl-a">高级</span> · 工具约诞生于 2010 年代，仓库现由 AMD/Xilinx 维护

Solarflare 的 `sysjitter`（v1.4，作者 David Riddoch）现在开源在这里。它在每个隔离核心上跑一个自旋线程，记录线程被挤下 CPU 的每一个时间段，输出每核的中断次数与直方图。做完 `isolcpus`/`nohz_full` 调优后，用它就能看出时钟滴答、IRQ 和 SMI 是不是真的没有了。它取代了本站之前链接的、已失效的 openonload.org 下载页。

## hiccups — Erez Strauss 的操作系统卡顿测量工具 {#hiccups}

**来源：** [GitHub](https://github.com/erez-strauss/hiccups) · <span class="lvl lvl-a">高级</span> · 已停止更新

测量操作系统"卡顿"（hiccup）的小工具，也就是记录自旋线程被打断的情况，思路和 sysjitter 相同。项目已经没人维护，但代码很短，容易看懂，也方便自己改。如果要用仍在维护的替代品，可用上面的 cns-sysjitter，或内核 rt-tests 生态中的 `cyclictest`/`rtla`。

## cyclictest 与 rt-tests {#cyclictest}

**来源：** [man 手册页](https://man.archlinux.org/man/cyclictest.8.en) · [kernel.org 上的 rt-tests](https://git.kernel.org/pub/scm/utils/rt-tests/rt-tests.git) · <span class="lvl lvl-i">进阶</span> · 积极维护中

标准的实时延迟测量套件：`cyclictest` 测量定时器唤醒延迟的分布（实时内核的经典基准），`hwlatdetect` 用于定位固件/SMI 引入的延迟，`rteval` 则把它们打包用于负载下的整机评估。在较新的内核（5.17+）上，推荐搭配内核自带的 `rtla` 工具及其 `timerlat`/`osnoise` 追踪器，它能指出抖动是由哪条内核路径引起的。

## sockperf — 套接字级延迟基准测试 {#sockperf}

**来源：** [GitHub（Mellanox）](https://github.com/Mellanox/sockperf) · <span class="lvl lvl-b">入门</span> · v3.10，2022 年

Mellanox/NVIDIA 出的网络延迟测试工具：支持 TCP/UDP 上的 ping-pong、带负载和吞吐量模式，并给出完整的百分位分布。它既支持内核套接字，也支持内核旁路（kernel-bypass）协议栈（VMA/XLIO、Onload），很适合用来比较网卡和协议栈调优前后的效果。可与 `iperf3`/`netperf`（测吞吐量）以及 MoonGen（硬件线速发包）配合使用。

## Corvil（Pico）— 生产环境延迟分析平台 {#corvil}

**来源：** [pico.net](https://www.pico.net/products/corvil-analytics/) · <span class="lvl lvl-b">入门</span> · 现行产品（2025 平台）

交易行业用得最多的商业延迟监控平台，采用被动抓包：纳秒级时间戳、200 Gbps 持续抓包与实时分析（Corvil 12000）、600 多种交易协议解码器，以及带可追溯时间的 MiFID II/RegNMS/CAT 合规报告。不用装 agent，也不用改应用，就能测出每笔订单从行情到达到收到回报的时间。Corvil 于 2019 年被 Pico 收购。

## c2clat 与 core-to-core-latency {#c2clat}

**来源：** [rigtorp/c2clat](https://github.com/rigtorp/c2clat) · [nviennot/core-to-core-latency](https://github.com/nviennot/core-to-core-latency) · <span class="lvl lvl-i">进阶</span> · 2020/2022 年，仍然常用

两个开源工具，测量每一对 CPU 核心之间的缓存一致性（cache-coherence）延迟，并以矩阵/热力图呈现结果。绑核时要参考这些结果：同一 CCX 内或 SMT 兄弟线程间约 8–25 ns，跨 chiplet 边界 85–180 ns，跨插槽（socket）则有数倍的代价。新的交易服务器到手后一般都会先跑一遍，厂商出厂检测也用它。（[硬件章节](/zh/summaries/hardware/#c2c-latency)中亦有介绍。）

## Google Benchmark {#google-benchmark-tools}

**来源：** [GitHub](https://github.com/google/benchmark) · <span class="lvl lvl-b">入门</span> · v1.9.5，2026 年 1 月

最常用的 C++ 微基准测试框架，有可靠的计时统计、自动确定迭代次数、`DoNotOptimize` 屏障以及性能计数器集成。上面的工具测系统，它用来测代码；完整摘要见[软件章节](/zh/summaries/software/#google-benchmark)。
