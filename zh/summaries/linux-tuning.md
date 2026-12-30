---
title: "参考摘要 — Linux 操作系统调优"
description: "本站收录的所有 Linux 操作系统调优参考资料的通俗摘要。"
permalink: /zh/summaries/linux-tuning/
translation: /summaries/linux-tuning/
lang: zh
nav: home
---

# 参考资料摘要：Linux 操作系统调优

[← 返回资源列表](/zh/#linux-os-tuning) · 下面每一条摘要对应收录中的一份参考资料，帮助你判断它是否值得花时间阅读。

---

## 针对低延迟运行优化 RHEL 实时系统（Optimizing RHEL for Real Time for Low Latency Operation，RHEL 9/10） {#rhel-rt}

**来源：** [docs.redhat.com](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux_for_real_time/9/html-single/optimizing_rhel_9_for_real_time_for_low_latency_operation/index) · <span class="lvl lvl-i">进阶</span> · 持续更新（2022–2026）

Red Hat 官方的低延迟调优指南，取代了本站以前收录的 RHEL 7 版本。内容包括 TuneD 实时配置文件、调度策略与优先级、CPU 隔离与中断（IRQ）绑定、内存锁定与大页（hugepages）、规避 TCP 协议栈和日志写入引入的延迟，以及使用 `hwlatdetect` 和 `rteval` 进行硬件/固件延迟测试。自 RHEL 9 起，实时内核（`kernel-rt`）已随标准 RHEL 一同提供，不用另外购买。在 RHEL 9/10 上部署交易系统，建议先读这份。

## 监控与管理系统状态和性能（Monitoring and Managing System Status and Performance，RHEL 9） {#rhel-perf}

**来源：** [docs.redhat.com](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/monitoring_and_managing_system_status_and_performance/index) · <span class="lvl lvl-b">入门</span> · 持续更新

取代了 RHEL 7 的《Performance Tuning Guide》，介绍在新版 RHEL 上做性能调优的概念和工具：TuneD 配置文件、PCP/perf 监控，以及网络、内存、磁盘和 CPU 调优各章节。这些概念同样适用于 CentOS Stream、Rocky、Alma，以及（工具略有不同的）其他发行版。如果你是 Linux 性能调优新手，请先读这一篇；之后再深入上面的实时系统指南。

## Erik Rigtorp — 低延迟调优指南（Low Latency Tuning Guide） {#rigtorp-guide}

**来源：** [rigtorp.se](https://rigtorp.se/low-latency-guide/) · <span class="lvl lvl-i">进阶</span> · 2020 年

x86_64 Linux 低延迟调优方面引用最多的一份清单，作者是交易系统工程师。它逐项讲解 BIOS 与电源设置、SMT、睿频、performance 调频策略、使用 `isolcpus`/`nohz_full` 进行核心隔离、中断（IRQ）亲和性、关闭 swap/THP/NUMA 自动均衡/安全缓解措施、缓存分区（Intel CAT）、`mlockall`、大页（hugepages），以及规避 TLB shootdown。每条建议都说明了能消除哪种抖动（jitter），配套的 `hiccups` 工具还能让你实测调优后的操作系统抖动。虽然写于 2020 年，但绝大部分内容至今依然适用。

## 实时抢占的终局（The Realtime Preemption End Game，LWN） {#lwn-preempt-rt}

**来源：** [lwn.net](https://lwn.net/Articles/989212/) · <span class="lvl lvl-i">进阶</span> · 2024 年 9 月

LWN 报道了 PREEMPT_RT 合入主线 Linux 6.12 的经过，此前它以补丁形式存在了约二十年。文章解释了实时抢占的机制（可睡眠自旋锁、线程化中断）、为何 `printk` 重写是最后一个障碍，以及合入主线的实际意义：任何原生 6.12+ 内核在 x86/ARM64/RISC-V 上都可以启用完整 RT 抢占编译，不用再打补丁。给交易系统选内核之前，值得了解一下。

## SUSE Labs — CPU 隔离系列（Frederic Weisbecker） {#suse-cpu-isolation}

**来源：** [suse.com](https://www.suse.com/c/cpu-isolation-practical-example-part-5/) · <span class="lvl lvl-a">高级</span> · 2021–2022 年

由 `nohz_full` 的内核维护者写的六篇文章，讲 CPU 隔离在内核里是怎么实现的：full-dynticks 的内部机制、残留的 1 Hz 时钟滴答、housekeeping CPU、`rcu_nocbs` 卸载，以及配置并验证一个完全隔离 CPU 的完整实操示例（含 TSC/时钟源问题排查）。很多调优清单只列内核参数，想知道这些参数起什么作用，可以看这里。作者写的 CPU 隔离文档在 2026 年合入了主线内核的管理员指南。

## HFT 中的 CPU 隔离：`isolcpus` 没有做到的事 {#isolcpus-hft}

**来源：** [nikhilpadala.com](https://nikhilpadala.com/blog/cpu-optimization-linux-latency/) · <span class="lvl lvl-i">进阶</span> · 2024 年 12 月

文章指出，只用 `isolcpus` 并不能真正隔离核心：它只是把核心从调度器负载均衡中移除，却挡不住定时器滴答和 RCU 回调，它们仍会注入抖动（jitter）。作者举了一个交易系统的真实案例："已隔离"的核心上每 4 ms 出现一次 200 µs 尖峰。由此说明为什么要用完整的 `isolcpus` + `nohz_full` + `rcu_nocbs` 配方，附有逐步配置与验证命令，也讲了代价（可用核心变少、调试更难）。

## TuneD — Linux 调优守护进程 {#tuned}

**来源：** [tuned-project.org](https://tuned-project.org/) · [GitHub](https://github.com/redhat-performance/tuned) · <span class="lvl lvl-b">入门</span> · 持续维护

RHEL、Fedora 及其衍生发行版使用的基于配置文件的调优服务，也是 `latency-performance`、`network-latency`、`realtime` 和 `cpu-partitioning` 等配置文件背后的机制。`cpu-partitioning` 配置文件如今是 Red Hat 为延迟敏感型工作负载推荐的起点，因为它自动完成核心隔离、`nohz_full`、中断（IRQ）亲和性和 housekeeping CPU 分配。与其到处抄 sysctl 参数，不如直接看 GitHub 上的配置文件，Red Hat 的低延迟设置都在里面。

## RHEL Performance Guide（Marko Myllynen） {#myllynen}

**来源：** [GitHub](https://github.com/myllynen/rhel-performance-guide) · <span class="lvl lvl-i">进阶</span> · 维护于 2021–2025 年

社区维护的 RHEL 9 性能调优指南，篇幅不长，包括 CPU（调频策略、C-state、隔离、启动参数）、内存（大页（hugepages）、NUMA、swap）、I/O 和网络调优，并为每个领域给出监控命令。它把分散的官方文档整理到一页，还标明了哪些参数*不*该随便改。适合读完入门清单、还没读 Red Hat 完整文档时看。

## Brendan Gregg — Linux Performance {#gregg}

**来源：** [brendangregg.com](https://www.brendangregg.com/linuxperf.html) · <span class="lvl lvl-b">入门</span> → <span class="lvl lvl-a">高级</span> · 更新至 2026 年

Linux 性能分析资料的汇总页：`perf`、ftrace 与 eBPF/bpftrace 的工具图谱、火焰图、USE 方法、off-CPU 分析，以及"60 秒 Linux 性能分析"。它还链接了 Gregg 的两本教材：《Systems Performance》（第 2 版，2020）和《BPF Performance Tools》（2019）。交易公司现在普遍用 eBPF 追踪来排查调度抖动和网络栈延迟。

## TLB Shootdowns：如何规避或化解（JabPerf） {#tlb-shootdowns}

**来源：** [jabperf.com](https://www.jabperf.com/how-to-deter-or-disarm-tlb-shootdowns/) · <span class="lvl lvl-a">高级</span> · 2021 年 10 月

讲了一个很多调优清单没提到的延迟来源：多线程进程中 `munmap`/`madvise`/`mprotect` 触发的 TLB shootdown 处理器间中断，它甚至能冻结"已隔离"的核心。基准测试显示，随着线程数增长，一个工作负载从 342 ms 恶化到 16.4 s；文中还有一个交易系统的案例：内核升级后，NUMA 自动均衡在生产环境里造成了原因不明的抖动。对策包括：内存预分配、选择合适的分配器（jemalloc），以及 Intel 的硬件 Remote Action Request 特性。

## PREEMPT_RT 入门（Getting Started with PREEMPT_RT，Realtime Linux 项目） {#preempt-rt-guide}

**来源：** [realtime-linux.org](https://realtime-linux.org/getting-started-with-preempt_rt-guide/) · <span class="lvl lvl-b">入门</span> · 2024–2025 年

上游社区为已进入主线的 PREEMPT_RT 内核编写的入门指南：如何启用 `CONFIG_PREEMPT_RT`、RT 之下有哪些变化（线程化 IRQ、可睡眠锁、优先级继承）、如何编写并调度实时应用线程（`SCHED_FIFO`、优先级、`mlockall`），以及用 `cyclictest` 和 `rtla` 测量延迟。如果在考虑用 RHEL-RT 或自己编译实时内核，可以先读这篇。

## Red Hat Summit 2018 — 性能分析与调优（幻灯片） {#rh-summit}

**来源：** [PDF](https://www.redhat.com/files/summit/session-assets/2018/Performance-analysis-and-tuning-of-Red-Hat-Enterprise-Linux-Part-1.pdf) · <span class="lvl lvl-i">进阶</span> · 2018 年（历史资料）

Red Hat 长期在 Summit 上开讲的性能分析与调优系列演讲的幻灯片。视频已经下线，幻灯片还能看，从中能了解 Red Hat 工程师的调优顺序：先测量，用 tuned 配置文件打底，再处理 NUMA 布局、大页（hugepages）和中断（IRQ）安置。作为历史参考保留；现行资料请使用上面的 RHEL 9 文档。

## RHEL 7 低延迟性能调优（Low Latency Performance Tuning for RHEL 7，历史 PDF） {#rhel7-legacy}

**来源：** [PDF](https://access.redhat.com/sites/default/files/attachments/201501-perf-brief-low-latency-tuning-rhel7-v2.1.pdf) · <span class="lvl lvl-i">进阶</span> · 2015–2017 年（历史资料 — RHEL 7 已 EOL）

本站最初收录的是一篇知识库文章，现在要付费才能看，这是它的免费 PDF 版。内容包括 RHEL 7 上的 tuned 配置文件、C-state 与 P-state 控制、使用 `numactl` 进行 NUMA 绑定、中断（IRQ）亲和性、内核定时器滴答选项和网络可调参数。仅作历史参考：现在的很多做法由此而来，但 RHEL 7 已于 2024 年 6 月结束维护，新系统请看 RHEL 9/10 的指南。
