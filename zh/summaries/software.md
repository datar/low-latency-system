---
title: "参考摘要 — 软件工程与编程语言"
description: "以通俗语言介绍本站收录的编程语言、无锁编程与社区参考资料。"
permalink: /zh/summaries/software/
translation: /summaries/software/
lang: zh
nav: home
---

# 参考资料摘要：软件工程与编程语言

[← 返回资源列表](/zh/#programming-languages--code) · 以下每一条摘要对应本站收录的一篇参考资料，帮助你判断它是否值得花时间阅读。

---

## When Nanoseconds Matter — David Gross（CppCon 2024 主题演讲，"当纳秒决定成败"） {#gross-2024}

**来源：** [YouTube](https://www.youtube.com/watch?v=sX2nF1fW7kI) · <span class="lvl lvl-a">高级</span> · 2024 年

Optiver 期权技术负责人在 CppCon 2024 的主题演讲，是近年讲高频交易 C++ 最好的一场。Gross 从头到尾讲了怎样构建一个交易系统：订单簿数据结构（为什么基于节点的容器会输、为什么配合 `lower_bound` 的有序 vector 会赢）、并发队列设计，以及如何用硬件计数器做测量。内容都来自生产环境，比 2017 年前后的演讲更新，适合看完 Carl Cook 那场之后接着看。

## Trading at Light Speed — David Gross（Meeting C++ 2022，"以光速交易"） {#gross-2022}

**来源：** [YouTube](https://www.youtube.com/watch?v=8uAW5FQtcvE) · <span class="lvl lvl-a">高级</span> · 2022 年

Gross 较早的一场演讲，讲如何从零设计低延迟交易系统：怎样根据 CPU 特性写 C++、怎样设计数据结构、怎样用好多核、C-state/P-state 调优，以及共享末级缓存（LLC）的影响。和 2024 年那场相比，这场更侧重系统调优和测量方法。

## When a Microsecond Is an Eternity — Carl Cook（CppCon 2017，"当一微秒漫长如永恒"） {#carl-cook}

**来源：** [YouTube](https://www.youtube.com/watch?v=NH1Tta7purM) · <span class="lvl lvl-i">进阶</span> · 2017 年

CppCon 观看量最高的演讲之一，主讲人是 Optiver 的工程师。Cook 演示了怎样缩短热路径的耗时，包括消除分支、缓存预热、避免系统调用和内存分配，目标是约 2.5 µs 的线到线延迟。个别细节已经过时，但思路和大部分技巧仍然适用。看完可以接着看 David Gross 2024 年的演讲，了解现在的做法。

## What is Low Latency C++? — Timur Doumler（C++Now 2023，共 2 部分，"什么是低延迟 C++"） {#doumler}

**来源：** [第 1 部分](https://www.youtube.com/watch?v=EzmNeAhWqVs) · [第 2 部分](https://www.youtube.com/watch?v=5uIsadq-nyk) · <span class="lvl lvl-i">进阶</span> · 2023 年

演讲分两部分，介绍"低延迟"在交易、音频和游戏领域分别指什么，以及这些领域为什么多用 C++。第 1 部分讲基础，即热路径上要避免内存分配、异常和系统调用；第 2 部分讲硬件的影响：缓存、分支预测、低延迟多线程与无等待（wait-free）技术。主讲人是 ISO C++ 委员会成员，内容系统，用的是 C++20。建议先看这个，再看各家交易公司的演讲。

## SPSC Lock-free FIFO From the Ground Up — Charles Frasch（CppCon 2023，"从零构建 SPSC 无锁队列"） {#frasch-spsc}

**来源：** [YouTube](https://www.youtube.com/watch?v=K3P_Lmq6pw0) · <span class="lvl lvl-i">进阶</span> · 2023 年

一步步实现交易系统里最常用的数据结构：单生产者单消费者（SPSC）无锁（lock-free）队列。Frasch 从最简单的互斥锁版本开始，逐步加入内存序（memory ordering）、对抗伪共享（false sharing）的缓存行对齐、索引缓存，每一步都测性能，能清楚看到时间省在哪里。可以和 rigtorp 的 `SPSCQueue` 源码对照着看，很适合用来学 C++ 原子操作（atomics）。

## C++ Design Patterns for Low-latency Applications（arXiv 论文） {#hft-paper}

**来源：** [arxiv.org](https://arxiv.org/abs/2309.04259) · <span class="lvl lvl-a">高级</span> · 2023 年

帝国理工学院的论文（Bilokon 与 Gunduz），逐个测试了低延迟 C++ 的常见技巧：缓存预热、`constexpr`、减少分支、循环展开、预取、C++ 版 Disruptor。实测中缓存预热和 `constexpr` 带来的延迟收益最大。论文附带配套代码仓库（[github.com/0burak/imperial_hft](https://github.com/0burak/imperial_hft)），包含全部基准测试代码。会议演讲里的很多建议，在这里都能找到可复现的数据。高频交易软件方面的学术论文不多，这是其中一篇。

## Google Benchmark {#google-benchmark}

**来源：** [GitHub](https://github.com/google/benchmark) · <span class="lvl lvl-b">入门</span> · 积极维护中（v1.9.5，2026 年 1 月）

最常用的 C++ 微基准测试库，低延迟开发者普遍用它验证优化效果。它提供可靠的计时统计、自动选择迭代次数、用于对抗编译器优化的 `DoNotOptimize`/`ClobberMemory` 屏障，以及性能计数器集成。你在演讲或博客里读到的任何延迟数据，都应该能用它加上 Linux `perf` 复现出来。

## What Every Programmer Should Know about How CPUs Work — Matt Godbolt（GOTO 2024，"每个程序员都该了解的 CPU 工作原理"） {#godbolt-cpu}

**来源：** [YouTube](https://www.youtube.com/watch?v=-HNpim5x-IE) · <span class="lvl lvl-b">入门</span> · 2024 年

Godbolt 是 Compiler Explorer 的作者，做过高频交易工程师。他用 43 分钟讲了现代 CPU 流水线、分支预测、乱序执行和缓存，以及编译器如何利用它们。内容和 Martin Thompson 的 Mechanical Sympathy 博客一脉相承，但用的是 2024 年的硬件，还有现场演示。建议在看高频交易演讲之前先看。

## C++ Atomics, From Basic to Advanced — Fedor Pikus（CppCon 2017，"C++ 原子操作：从入门到精通"） {#pikus-atomics}

**来源：** [YouTube](https://www.youtube.com/watch?v=ZQFzMfHIxng) · <span class="lvl lvl-a">高级</span> · 2017 年（仍然适用）

Pikus 讲解 `std::atomic`：原子性和内存序保证了什么、硬件上怎么实现、顺序一致性比 acquire/release 慢多少。有些测试结果出人意料，比如有时互斥锁比原子操作还快，"无锁"也不等于"更快"。要写队列或 seqlock，建议先看这场。Pikus 仍在他的 CppCon 课程和著作 *The Art of Writing Efficient Programs* 中讲授这些内容。

## Lock-Free Programming, Parts I & II — Herb Sutter（CppCon 2014，"无锁编程（上、下）"） {#sutter-lockfree}

**来源：** [第 I 部分](https://www.youtube.com/watch?v=c1gO9aB9nbs) · [第 II 部分](https://www.youtube.com/watch?v=CmxkPChOcvw) · <span class="lvl lvl-a">高级</span> · 2014 年（仍然适用）

Sutter 分两场讲无锁（lock-free）编程的基础：基于 exchange 的模式、ABA 问题，以及如何正确构建无锁单链表。第 I 部分讲基本概念，以及什么时候*不该*用无锁；第 II 部分讲难点，包括风险指针（hazard pointer）式的内存回收。虽然是十多年前的演讲，基础概念没有变，后来的演讲大多默认你已经懂这些。（旧页面上流传的第 II 部分链接，包括本站之前的版本，视频 ID 被截断了；上面的链接是正确的。）

## Erik Rigtorp — 低延迟 C++ 文章与库 {#rigtorp}

**来源：** [rigtorp.se](https://rigtorp.se/) · <span class="lvl lvl-a">高级</span> · 2020–2021 年，仍然适用

低延迟工程方面引用最多的一组文章："Low latency tuning guide"、"Correctly implementing a spinlock in C++"、"Latency implications of virtual memory"、"Optimizing a ring buffer for throughput"。配套的 MIT 许可库（[github.com/rigtorp](https://github.com/rigtorp) 上的 `SPSCQueue`、`MPMCQueue`、`Seqlock`）可以直接用于生产，处理了伪共享和索引缓存。作者还维护着一份无锁资料清单 [awesome-lockfree](https://github.com/rigtorp/awesome-lockfree)。

## 1024cores — Dmitry Vyukov 谈无锁算法 {#vyukov-1024cores}

**来源：** [sites.google.com/site/1024cores](https://sites.google.com/site/1024cores/) · <span class="lvl lvl-a">高级</span> · 约 2010–2013 年（已迁址）

Vyukov 关于无锁/无等待算法、内存模型、生产者-消费者队列分类的资料，还有他设计的 MPSC 队列，Go 调度器和许多交易系统都在用。**警告：**旧的自定义域名 `1024cores.net` 已失效且被劫持（现在是垃圾站），请用上面的 Google Sites 地址。内容写于 2010 年代，算法部分仍然适用。

## Aeron — 低延迟消息传输与集群 {#aeron}

**来源：** [GitHub（aeron-io）](https://github.com/aeron-io/aeron) · [文档](https://aeron.io/docs/) · <span class="lvl lvl-a">高级</span> · 持续开发至 2026 年

Martin Thompson 打造的高吞吐、低延迟消息传输层（UDP 单播/组播及共享内存 IPC），外加 Aeron Archive 和 Aeron Cluster，用来构建交易所那样的容错复制状态机。Real Logic 于 2022 年 2 月被 Adaptive Financial Consulting 收购，代码仓库也从 `real-logic` 迁移到了 `aeron-io` 这个 GitHub 组织。想用 Java 写撮合引擎，可以参考它的架构。它也有 C/C++ 和 .NET 客户端。

## Evolution of Financial Exchange Architectures — Martin Thompson（QCon 2020，"金融交易所架构的演进"） {#thompson-exchange}

**来源：** [YouTube](https://www.youtube.com/watch?v=qDhTjE0XmkE) · <span class="lvl lvl-i">进阶</span> · 2020 年

Disruptor/Aeron 的作者回顾 25 年的交易所架构演进：从大型机，到 LMAX 式内存事件溯源，再到基于 Raft 共识的复制状态机（Aeron Cluster）。演讲解释了为什么"确定性的单线程业务逻辑加顺序化日志"在延迟和正确性上都胜过分布式锁。想了解交易所怎样实现容错和回放，推荐看这场。

## LMAX Disruptor 与 Chronicle Queue — 不产生 GC 的 Java 队列 {#disruptor-chronicle}

**来源：** [Disruptor](https://github.com/LMAX-Exchange/disruptor) · [Chronicle Queue](https://github.com/OpenHFT/Chronicle-Queue) · <span class="lvl lvl-i">进阶</span> · 持续维护至 2026 年

Disruptor 用环形缓冲区在线程间传递消息，"mechanical sympathy"的理念就是随它流行起来的。项目仍在维护（v4.x），建议从[用户指南](https://lmax-exchange.github.io/disruptor/)读起。Chronicle Queue（Peter Lawrey 的 OpenHFT 出品）通过内存映射文件提供微秒级持久化消息，不需要 broker，所有数据都落盘，被多家大型投资银行采用；Chronicle 25 系列支持 Java 21。两者的思路相同：预分配、享元（flyweight）、堆外内存，尽量不产生垃圾。

## Azul Platform Prime（Zing）与 C4 无停顿垃圾收集器 {#azul-zing}

**来源：** [docs.azul.com](https://docs.azul.com/prime/c4-garbage-collection.html) · <span class="lvl lvl-i">进阶</span> · 现行文档

Azul 的 Zing JVM 是无停顿 Java 的商业方案，主要靠 C4（Continuously Concurrent Compacting Collector）垃圾收集器和 Falcon JIT。它现在叫"Azul Zing Builds of OpenJDK"，包含在 Azul Platform Prime 里。这份文档讲解 C4 如何在没有 stop-the-world 停顿的情况下实现分代、完全并发的内存整理。选用之前可以和 OpenJDK 免费的**分代 ZGC**（JDK 21 起提供，到 JDK 25 已较成熟）比较一下，两者的差距已经小了很多。

## Rust vs C++ for Trading Systems — Databento（交易系统中的 Rust 与 C++ 之争） {#rust-vs-cpp}

**来源：** [databento.com](https://databento.com/blog/rust-vs-cpp) · <span class="lvl lvl-i">进阶</span> · 2025 年 8 月

作者是一家行情数据供应商，两种语言都在生产环境中使用，所以比较得很具体。C++ 在生态成熟度、交易所连接库和极致调优的热路径上仍占上风；Rust 能提供几乎相同的延迟，同时在编译期消除内存缺陷，并可通过 C FFI 顺利地渐进式引入。文章没有偏向哪种语言，结论和目前业内的普遍看法一致。

## hftbacktest — Rust 高频交易回测框架 {#hftbacktest}

**来源：** [GitHub](https://github.com/nkaz001/hftbacktest) · <span class="lvl lvl-a">高级</span> · 活跃开发中（2025 年 12 月发布版本）

用 Rust 写的开源高频交易项目，既能做 tick 级回测，也能实盘交易。它会模拟限价单的排队位置、订单簿重建以及行情和报单延迟，简单的回测工具通常不考虑这些。主体用 Rust 编写并提供 Python 绑定（4k+ star）。想学低延迟 Rust 的写法（零拷贝、预分配）或市场微观结构模拟，可以读它的源码。

## Mechanical Sympathy Google 讨论组 {#mech-sympathy}

**来源：** [groups.google.com](https://groups.google.com/g/mechanical-sympathy) · <span class="lvl lvl-i">进阶</span> · 2012 年至今

Martin Thompson 于 2012 年创立的讨论组，讨论怎样顺着硬件特性写代码。现在远不如 2012–2018 年活跃，但 2025 年 5 月还有新帖。老帖很值得翻，Thompson、Gil Tene 和 Peter Lawrey 都在里面回答过问题。Thompson 的配套博客（[mechanical-sympathy.blogspot.com](https://mechanical-sympathy.blogspot.com/)）已停更，但几篇重要文章都在上面。

## Databento 市场微观结构指南（ITCH、OUCH、MoldUDP64） {#databento-micro}

**来源：** [databento.com](https://databento.com/microstructure/itch) · <span class="lvl lvl-b">入门</span> · 2023–2026 年，积极维护中

一组免费文章，讲解高频交易工程师要熟悉的协议：基于 MoldUDP64 的 Nasdaq TotalView-ITCH 逐笔委托行情、基于 SoupBinTCP 的 OUCH 报单，以及 tick-to-trade 延迟等概念。比交易所的 PDF 好读得多，也附了原文链接。Databento 的工程博客更新也很勤。

## Ultra Low-Latency Trading Systems 博客（SubMicroTrading） {#submicro}

**来源：** [submicro.blogspot.com](https://submicro.blogspot.com) · [GitHub 上的代码](https://github.com/gsitgithub/SubMicroTrading) · <span class="lvl lvl-a">高级</span> · 2015 年（历史资料）

Richard Rose 的博客，记录了亚微秒级 Java 交易框架 SubMicroTrading 用到的技术。博客 2015 年后没有更新，但框架已经开源，可以对照代码看。想了解 Java 怎样做到完全不产生 GC，可以参考。

## Mark Price — epickrram（LMAX）博客 {#epickrram}

**来源：** [epickrram.blogspot.com](https://epickrram.blogspot.com/) · 抖动系列：[第 1 部分](https://epickrram.blogspot.com/2015/09/reducing-system-jitter.html)、[第 2 部分](https://epickrram.blogspot.com/2015/11/reducing-system-jitter-part-2.html) · <span class="lvl lvl-a">高级</span> · 2015–2020 年（已停更）

LMAX Exchange 一位工程师的博客，最著名的是两篇"Reducing system jitter"（降低系统抖动）系列文章：在真实交易负载上，一步步隔离、追踪和测量，找出操作系统造成的延迟尖峰。博客 2020 年后没有更新，但这两篇把先诊断、再调优的过程写得很清楚，仍然值得读。
