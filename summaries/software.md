---
title: "Summaries — Software Engineering & Languages"
description: "Plain-language summaries of the programming-language, lock-free and community references in the collection."
permalink: /summaries/software/
translation: /zh/summaries/software/
nav: home
---

# Reference Summaries: Software Engineering & Languages

[← Back to the reference list](/#programming-languages--code) · Each entry below summarizes one reference from the collection, so you can decide whether it is worth your reading time.

---

## When Nanoseconds Matter — David Gross (CppCon 2024 keynote) {#gross-2024}

**Source:** [YouTube](https://www.youtube.com/watch?v=sX2nF1fW7kI) · <span class="lvl lvl-a">advanced</span> · 2024

A CppCon 2024 keynote by Optiver's options tech lead, and the best recent talk on HFT C++. Gross walks through building an ultrafast trading system end to end: order-book data structures (why node-based containers lose, why sorted vectors with `lower_bound` win), concurrent queue design, and measurement with hardware counters. The techniques come from production and are newer than those in the 2017-era talks. Watch it after Carl Cook's.

## Trading at Light Speed — David Gross (Meeting C++ 2022) {#gross-2022}

**Source:** [YouTube](https://www.youtube.com/watch?v=8uAW5FQtcvE) · <span class="lvl lvl-a">advanced</span> · 2022

Gross's earlier full-system talk on designing a low-latency trading system from scratch: translating CPU/hardware knowledge into C++, data modeling for performance, exploiting multiple cores while managing concurrency, C-state/P-state tuning, and shared last-level-cache effects. Compared with the 2024 keynote, it spends more time on system tuning and measurement.

## When a Microsecond Is an Eternity — Carl Cook (CppCon 2017) {#carl-cook}

**Source:** [YouTube](https://www.youtube.com/watch?v=NH1Tta7purM) · <span class="lvl lvl-i">intermediate</span> · 2017

One of CppCon's most-watched talks, by an Optiver engineer. Cook shows how to cut time from the hot path by removing branches, warming the cache and avoiding system calls and allocations, with a target of ~2.5 µs wire to wire. Some details are out of date, but most of the techniques still work. For current practice, continue with David Gross's 2024 keynote.

## What is Low Latency C++? — Timur Doumler (C++Now 2023, 2 parts) {#doumler}

**Source:** [Part 1](https://www.youtube.com/watch?v=EzmNeAhWqVs) · [Part 2](https://www.youtube.com/watch?v=5uIsadq-nyk) · <span class="lvl lvl-i">intermediate</span> · 2023

A two-part survey of what "low latency" means across trading, audio and games, and why C++ is so common in them. Part 1 covers the basics: avoiding allocations, exceptions and system calls on the hot path. Part 2 covers hardware effects: caches, branch prediction, low-latency multithreading and wait-free techniques. The speaker sits on the ISO C++ committee, and the material is well organized and uses C++20. Watch it before the talks from trading firms.

## SPSC Lock-free FIFO From the Ground Up — Charles Frasch (CppCon 2023) {#frasch-spsc}

**Source:** [YouTube](https://www.youtube.com/watch?v=K3P_Lmq6pw0) · <span class="lvl lvl-i">intermediate</span> · 2023

Builds the most common data structure in trading systems, the single-producer single-consumer lock-free queue, one step at a time. Frasch starts from a simple mutex version and adds memory ordering, cache-line alignment against false sharing, and index caching, with a benchmark at each step. It works well alongside the source of rigtorp's `SPSCQueue`, and is a good way to learn C++ atomics.

## C++ Design Patterns for Low-latency Applications (arXiv) {#hft-paper}

**Source:** [arxiv.org](https://arxiv.org/abs/2309.04259) · <span class="lvl lvl-a">advanced</span> · 2023

An Imperial College paper (Bilokon & Gunduz) that benchmarks common low-latency C++ techniques: cache warming, `constexpr`, branch reduction, loop unrolling, prefetching and a C++ Disruptor. Cache warming and `constexpr` delivered the largest measured latency wins. Ships a companion repository ([github.com/0burak/imperial_hft](https://github.com/0burak/imperial_hft)) with all benchmark code. It gives reproducible numbers for advice you often hear in conference talks, and is one of the few academic papers on HFT software.

## Google Benchmark {#google-benchmark}

**Source:** [GitHub](https://github.com/google/benchmark) · <span class="lvl lvl-b">beginner</span> · actively maintained (v1.9.5, Jan 2026)

The most widely used C++ microbenchmark library, and the usual way to check whether an optimization works. Provides reliable timing statistics, automatic iteration-count selection, `DoNotOptimize`/`ClobberMemory` barriers to defeat the optimizer, and perf-counter integration. Any latency claim you read in a talk or blog post should be reproducible with this plus Linux `perf`.

## What Every Programmer Should Know about How CPUs Work — Matt Godbolt (GOTO 2024) {#godbolt-cpu}

**Source:** [YouTube](https://www.youtube.com/watch?v=-HNpim5x-IE) · <span class="lvl lvl-b">beginner</span> · 2024

Godbolt, who created Compiler Explorer and used to work in HFT, explains modern CPU pipelines, branch prediction, out-of-order execution and caches, and how compilers exploit them, in 43 minutes. It covers much of the same ground as Martin Thompson's Mechanical Sympathy blog, but with 2024 hardware and live demos. Watch it before the HFT talks.

## C++ Atomics, From Basic to Advanced — Fedor Pikus (CppCon 2017) {#pikus-atomics}

**Source:** [YouTube](https://www.youtube.com/watch?v=ZQFzMfHIxng) · <span class="lvl lvl-a">advanced</span> · 2017 (still current)

Pikus explains `std::atomic`: what atomicity and memory ordering guarantee, what the hardware does, and how much slower sequential consistency is than acquire/release. Some of the benchmarks are surprising, such as cases where a mutex is faster than an atomic. Watch it before writing a queue or seqlock. Pikus still teaches this material in his CppCon classes and his book *The Art of Writing Efficient Programs*.

## Lock-Free Programming, Parts I & II — Herb Sutter (CppCon 2014) {#sutter-lockfree}

**Source:** [Part I](https://www.youtube.com/watch?v=c1gO9aB9nbs) · [Part II](https://www.youtube.com/watch?v=CmxkPChOcvw) · <span class="lvl lvl-a">advanced</span> · 2014 (still current)

Sutter's two talks on the basics of lock-free programming: exchange-based patterns, the ABA problem, and building a lock-free singly linked list correctly. Part I covers the concepts and when *not* to use lock-free code. Part II covers the harder cases, including hazard-pointer-style memory reclamation. The talks are over ten years old, but the basics have not changed, and newer talks assume you know them. (The Part II link circulating on old pages, including the previous version of this site, had a truncated video ID; the link above is correct.)

## Erik Rigtorp — Low-latency C++ Essays and Libraries {#rigtorp}

**Source:** [rigtorp.se](https://rigtorp.se/) · <span class="lvl lvl-a">advanced</span> · 2020–2021, still current

The most-cited set of articles on low-latency engineering: "Low latency tuning guide", "Correctly implementing a spinlock in C++", "Latency implications of virtual memory", "Optimizing a ring buffer for throughput". His MIT-licensed libraries (`SPSCQueue`, `MPMCQueue`, `Seqlock` on [github.com/rigtorp](https://github.com/rigtorp)) are good enough for production, with false-sharing padding and index caching. He also maintains the [awesome-lockfree](https://github.com/rigtorp/awesome-lockfree) list.

## 1024cores — Dmitry Vyukov on Lock-free Algorithms {#vyukov-1024cores}

**Source:** [sites.google.com/site/1024cores](https://sites.google.com/site/1024cores/) · <span class="lvl lvl-a">advanced</span> · ~2010–2013 (relocated)

Vyukov's reference on lock-free/wait-free algorithms, memory models, producer-consumer queue taxonomies, and his MPSC queue design, which is used in Go's scheduler and many trading systems. **Warning:** the old custom domain `1024cores.net` is dead and hijacked (it now serves spam), so use the Google Sites URL above. The content dates from around 2010, but the algorithms are still valid.

## Aeron — Low-latency Messaging and Clustering {#aeron}

**Source:** [GitHub (aeron-io)](https://github.com/aeron-io/aeron) · [docs](https://aeron.io/docs/) · <span class="lvl lvl-a">advanced</span> · actively developed through 2026

Martin Thompson's high-throughput, low-latency message transport (UDP unicast/multicast and shared-memory IPC), plus Aeron Archive and Aeron Cluster for fault-tolerant, exchange-style replicated state machines. Real Logic was acquired by Adaptive Financial Consulting in February 2022 and the repository moved from `real-logic` to the `aeron-io` GitHub organization. If you plan to write a matching engine in Java, study its architecture. It also has C/C++ and .NET clients.

## Evolution of Financial Exchange Architectures — Martin Thompson (QCon 2020) {#thompson-exchange}

**Source:** [YouTube](https://www.youtube.com/watch?v=qDhTjE0XmkE) · <span class="lvl lvl-i">intermediate</span> · 2020

The Disruptor/Aeron creator surveys 25 years of exchange architecture: from mainframes through LMAX-style in-memory event sourcing to replicated state machines with Raft consensus (Aeron Cluster). Explains why deterministic single-threaded business logic plus sequenced logs beats distributed locking for both latency and correctness. A good talk for learning how exchanges handle fault tolerance and replay.

## LMAX Disruptor & Chronicle Queue — Garbage-free Java Queues {#disruptor-chronicle}

**Source:** [Disruptor](https://github.com/LMAX-Exchange/disruptor) · [Chronicle Queue](https://github.com/OpenHFT/Chronicle-Queue) · <span class="lvl lvl-i">intermediate</span> · maintained through 2026

The Disruptor passes messages between threads through a ring buffer, and it made the term "mechanical sympathy" popular. It is still maintained (v4.x); start with its [user guide](https://lmax-exchange.github.io/disruptor/). Chronicle Queue (Peter Lawrey's OpenHFT) provides microsecond persisted messaging through memory-mapped files, with no broker and everything on disk. Several large investment banks use it, and the Chronicle 25 series supports Java 21. Both follow the same approach to avoiding garbage: preallocation, flyweights and off-heap memory.

## Azul Platform Prime (Zing) and the C4 Pauseless Collector {#azul-zing}

**Source:** [docs.azul.com](https://docs.azul.com/prime/c4-garbage-collection.html) · <span class="lvl lvl-i">intermediate</span> · current docs

Azul's Zing JVM, now sold as "Azul Zing Builds of OpenJDK" within Azul Platform Prime, is the commercial option for pauseless Java, via the C4 (Continuously Concurrent Compacting Collector) and the Falcon JIT. This page documents how C4 achieves generational, fully concurrent compaction without stop-the-world pauses. Compare it with OpenJDK's free **generational ZGC** (available since JDK 21 and more mature by JDK 25), which has closed much of the gap.

## Rust vs C++ for Trading Systems — Databento {#rust-vs-cpp}

**Source:** [databento.com](https://databento.com/blog/rust-vs-cpp) · <span class="lvl lvl-i">intermediate</span> · August 2025

Written by a market-data vendor that runs both languages in production, so the comparison is concrete. C++ still wins on ecosystem maturity, exchange-connectivity libraries and ultra-tuned hot paths; Rust delivers near-identical latency with compile-time elimination of memory bugs, and incremental adoption works well via C FFI. The article does not push either language, and its conclusions match what most of the industry thinks today.

## hftbacktest — Rust HFT Backtesting Framework {#hftbacktest}

**Source:** [GitHub](https://github.com/nkaz001/hftbacktest) · <span class="lvl lvl-a">advanced</span> · active (Dec 2025 release)

An open-source HFT project in Rust, for both tick-level backtesting and live trading. It models limit-order queue position, order-book reconstruction and feed/order latencies, which simple backtesters leave out. Written mostly in Rust with Python bindings (4k+ stars). Its source is worth reading if you want to learn low-latency Rust (zero-copy event processing, preallocated structures) or market-microstructure simulation.

## Mechanical Sympathy Google Group {#mech-sympathy}

**Source:** [groups.google.com](https://groups.google.com/g/mechanical-sympathy) · <span class="lvl lvl-i">intermediate</span> · 2012–present

The discussion group founded by Martin Thompson in 2012 for "coding sympathetically for the underlying platform". It is far less active than in 2012–2018, though there were new threads in May 2025. The old threads are worth searching: Thompson, Gil Tene and Peter Lawrey all answered questions there. Thompson's companion blog ([mechanical-sympathy.blogspot.com](https://mechanical-sympathy.blogspot.com/)) is dormant, but the main essays are still there.

## Databento Microstructure Guides (ITCH, OUCH, MoldUDP64) {#databento-micro}

**Source:** [databento.com](https://databento.com/microstructure/itch) · <span class="lvl lvl-b">beginner</span> · 2023–2026, actively maintained

A free series on the protocols an HFT engineer needs to know: Nasdaq TotalView-ITCH market-by-order feeds over MoldUDP64, OUCH order entry over SoupBinTCP, and concepts like tick-to-trade latency. Much easier to read than the exchanges' own PDFs, which it links to. Databento's engineering blog is also updated often.

## Ultra Low-Latency Trading Systems blog (SubMicroTrading) {#submicro}

**Source:** [submicro.blogspot.com](https://submicro.blogspot.com) · [code on GitHub](https://github.com/gsitgithub/SubMicroTrading) · <span class="lvl lvl-a">advanced</span> · 2015 (historical)

Richard Rose's blog about the techniques used to build SubMicroTrading, a sub-microsecond Java trading framework. Dormant since 2015, but the entire framework has since been open-sourced, so you can read the code behind the posts. A useful example of Java written to create no garbage at all.

## Mark Price — epickrram (LMAX) blog {#epickrram}

**Source:** [epickrram.blogspot.com](https://epickrram.blogspot.com/) · Jitter posts: [part 1](https://epickrram.blogspot.com/2015/09/reducing-system-jitter.html), [part 2](https://epickrram.blogspot.com/2015/11/reducing-system-jitter-part-2.html) · <span class="lvl lvl-a">advanced</span> · 2015–2020 (dormant)

A blog by an LMAX Exchange engineer, best known for the two-part "Reducing system jitter" series: on a real trading workload, he isolates, traces and measures to find the latency spikes caused by the OS. Dormant since 2020, but the two posts still show clearly how to diagnose a problem before tuning.
