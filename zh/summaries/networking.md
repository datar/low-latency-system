---
title: "参考摘要 — 网络、网卡与内核旁路"
description: "本站收录的网络、网卡、内核旁路与交换机参考资料的通俗摘要。"
permalink: /zh/summaries/networking/
translation: /summaries/networking/
lang: zh
nav: home
---

# 参考资料摘要：网络、网卡与内核旁路

[← 返回资源列表](/zh/#networking-nics--kernel-bypass) · 下面每一条摘要对应收录中的一份参考资料，帮助你判断它是否值得花时间阅读。

---

## Onload User Guide（AMD UG1586） {#onload-guide}

**来源：** [docs.amd.com](https://docs.amd.com/r/en-US/ug1586-onload-user) · <span class="lvl lvl-a">高级</span> · 持续更新的文档，v1.5（2026）

AMD Solarflare 加速软件的官方手册，持续更新，包括Onload（透明套接字加速）、**ef_vi**（延迟最低的原生二层 API）和 **TCPDirect**。内容包括安装、调优选项（自旋、中断处理、NUMA/中断（IRQ）亲和性）、硬件时间戳（timestamp），以及 X2/X3/X4 系列各型号网卡的延迟测试数据。它取代了本站多年链接的support.solarflare.com 和 openonload.org，这两个网站都已关闭。

## OpenOnload on GitHub {#openonload}

**来源：** [github.com/Xilinx-CNS/onload](https://github.com/Xilinx-CNS/onload) · <span class="lvl lvl-i">进阶</span> · 2021 年开源，活跃开发中（v9.x）

OpenOnload 是用户态网络栈，不改代码就能加速使用 BSD 套接字的程序，2021 年起完全开源。该仓库展示了 Onload 如何在绕过内核的同时保留完整的套接字语义（fork/exec、epoll、fd 传递），如今还加入了 AF_XDP 后端，甚至可以在非 Solarflare 网卡上运行。原来放在 openonload.org 上的"OpenOnload Google Talk" PDF 现在只能在 [Wayback Machine](https://web.archive.org/web/2020/http://www.openonload.org/openonload-google-talk.pdf) 上找到。

## AMD Solarflare X4 发布 {#solarflare-x4}

**来源：** [amd.com blog](https://www.amd.com/en/blogs/2025/new-amd-solarflare-x4-low-latency-ethernet-adapter-set.html) · [ServeTheHome coverage](https://www.servethehome.com/amd-solarflare-x4-nics-launched-for-low-latency-trading/) · <span class="lvl lvl-b">入门</span> · 2025 年 10 月

AMD 发布最新交易网卡系列的博文：X4522（2× 10/25/50GbE）和 X4542（最高 100GbE），基于定制低延迟 ASIC，支持 PCIe Gen5 和 CTPIO 直通发送，宣称延迟比前代 Solarflare 产品最多降低 40%。AMD 称全球前十大交易所中有 9 家在使用 Solarflare。

## Solarflare X4 的 STAC-N1 审计 {#stac-n1-x4}

**来源：** [Supermicro/AMD，N1-20260926](https://docs.stacresearch.com/N1-20260926) · [Jabil/Intel，N1-20260801](https://docs.stacresearch.com/N1-20260801) · <span class="lvl lvl-i">进阶</span> · 2026 年秋

两份经审计的主机到主机延迟测试，均使用 X4 网卡、Onload 和 RHEL 9.7。对 66 字节消息，Supermicro 系统（EPYC 9475F，10GbE）平均 1.03 µs、P99 1.18 µs；Jabil 系统（Xeon Gold 6558Q）平均 1.59 µs、P99 1.70 µs，它也是首个 100GbE、首个开启前向纠错的 STAC-N1 测试。两者链路速率不同，不要当作 AMD 与 Intel 的对比。完整对照以及这些数字未涵盖的内容，见本站[案例页](/zh/examples/#stac-n1)。

## X4 的 Smart Data Cache Injection（AMD） {#x4-sdci}

**来源：** [AMD 白皮书（PDF）](https://www.amd.com/content/dam/amd/en/documents/processor-tech-docs/white-papers/x4-sdci-whitepaper.pdf) · <span class="lvl lvl-a">高级</span> · 厂商内容

通常网卡把到达的数据包写入主内存，再由 CPU 取回。Smart Data Cache Injection（SDCI）让网卡把数据包直接放进 CPU 缓存，省去这一趟。在 AMD 的半程往返测试中（256 字节载荷），开启后 ef_vi 节省 46 ns，TCPDirect 节省 32 ns，Onload TCP 节省 73 ns。整条路径一共只有约 600 ns，这个提升不算小，但需要 CPU 和网卡都支持。

## Performance Tuning for Mellanox Adapters（NVIDIA） {#mellanox-tuning}

**来源：** [enterprise-support.nvidia.com](https://enterprise-support.nvidia.com/s/article/performance-tuning-for-mellanox-adapters) · <span class="lvl lvl-a">高级</span> · 持续维护，更新至 2025 年

经典 PDF《Performance Tuning Guidelines for Mellanox Network Adapters》的替代文档（旧的 mellanox.com 链接已失效）。内容逐一讲解 BIOS 设置、PCIe 配置、NUMA 与 CPU 亲和性、中断合并（IRQ moderation），以及为 ConnectX 系列网卡自动化执行这些检查的 `mlnx_tune` 工具。其中关于 C-state、核心隔离和中断绑定的建议，用其他低延迟网卡时也适用。

## NVIDIA XLIO 文档（VMA 的继任者） {#xlio}

**来源：** [networking-docs.nvidia.com/xlioswum](https://networking-docs.nvidia.com/xlioswum) · <span class="lvl lvl-a">高级</span> · Rev 3.6x–3.70，2025–2026 年

XLIO 是 NVIDIA 的内核旁路（kernel bypass）套接字库，取代了 Mellanox VMA（从 VMA 9.2.2 分叉而来）。文档涵盖 `LD_PRELOAD` 使用模式、TCP/UDP 卸载路径、轮询/自旋调优，以及在 ConnectX 网卡上的套接字扩展上限。还在用 VMA 的话，建议迁移到 XLIO；VMA 的旧文档在 [networking-docs.nvidia.com/vmaswum](https://networking-docs.nvidia.com/vmaswum)。

## Rivermax + NEIO FastSockets 金融服务方案 {#rivermax}

**来源：** [developer.nvidia.com blog](https://developer.nvidia.com/blog/maximizing-low-latency-networking-performance-for-financial-services-with-nvidia-rivermax-and-neio-fastsocket/) · <span class="lvl lvl-i">进阶</span> · 2025 年 9 月

NVIDIA 为 ConnectX 网卡推出的交易方案：Rivermax 内核旁路（kernel bypass）零拷贝流式传输，加上其上的 NEIO FastSockets 库。基准测试显示约 0.25 µs 的序列化延迟（宣称比标准套接字快 8 倍）和 3.35M pps 的无丢包 UDP 接收，并支持 GPUDirect 的网卡到 GPU 直达路径。想比较 NVIDIA 方案和 Onload 处理行情数据的能力，可以看这篇。

## RDMA Aware Networks Programming User Manual {#rdma-manual}

**来源：** [networking-docs.nvidia.com](https://networking-docs.nvidia.com/rdmaawareprogramming) · <span class="lvl lvl-a">高级</span> · v1.7，持续维护

NVIDIA 官方的 RDMA 编程手册，取代了已失效的 mellanox.com PDF。内容包括 RDMA 架构、verbs、内存注册、队列对（queue pair）、完成事件处理和 `rdma_cm` 连接 API，并附应用骨架代码。和 2018 年相比，对接交易所的链路上已经基本看不到 InfiniBand。交易公司现在主要在内网用 **RoCEv2**，做数据分发、存储、风控和抓包，延迟约 2–5 µs；接收行情仍然用以太网 UDP 组播加内核旁路（kernel bypass）网卡。

## Arista 7130 系列 — 一层交换与 FPGA 交换 {#arista-7130}

**来源：** [arista.com](https://www.arista.com/en/products/7130-series) · <span class="lvl lvl-i">进阶</span> · 现行产品；25G 世代于 2023 年 10 月推出

在 Cisco 于 2023 年 4 月对整个 Nexus 3550（原 Exablaze）交换机产品线宣布停售且无后续产品之后，Arista 的 7130 家族（来自对 Metamako 的收购）成为超低延迟交换机的主要选择。该产品页涵盖一层 crosspoint 交换机（端口到端口约 4 ns）、MetaMux（约 39 ns 的 FPGA 复用，用于面向交易所的链路）、MetaWatch（带亚纳秒级时间戳（timestamp）的分光/汇聚），以及 25G 世代（7132LB：25GbE 下 150 ns 的 L3 交换）。现在的做法是在短链路上跑 25GbE 并关闭 FEC，因为单是 FEC 就会增加 100 ns 以上。

## 测量一台 4 ns 交换机的延迟（Arista） {#arista-4ns}

**来源：** [PDF](https://www.arista.com/assets/data/pdf/Latency-4ns-Switch-Solution-Brief.pdf) · <span class="lvl lvl-a">高级</span> · 约 2016 年，方法仍然适用

一篇简短的工程论文，探讨当设备的端口到端口延迟（约 4 ns）低于普通测试仪器的分辨率时，究竟该如何测量。文章讲解一层交换、测量方法与误差来源，以及为什么看到低于 10 ns 的数字要格外小心。读完再看厂商宣传的延迟数字，会更有判断力。

## Cisco Nexus SmartNIC（原 ExaNIC） {#exanic}

**来源：** [datasheet](https://www.cisco.com/c/en/us/products/collateral/interfaces-modules/nexus-smartnic/datasheet-c78-743827.html) · [exanic-software on GitHub](https://github.com/cisco/exanic-software) · <span class="lvl lvl-i">进阶</span> · 维护模式

Cisco 于 2019 年 12 月收购 Exablaze，并将 ExaNIC 产品线更名为 Nexus SmartNIC（K3P-S 即 ExaNIC X25，K3P-Q 即 X100），官方公布的软件触发到响应延迟低至 568 ns，RX 时间戳（timestamp）精度 4 ns。`libexanic` 驱动栈仍在 GitHub 上开源。要注意的是，这条产品线实际上已进入维护模式，Cisco 也退出了超低延迟交换机业务，新项目现在多选 AMD Solarflare 或 FPGA 厂商的产品。（原来的 exablaze.com 博客已经关闭。）

## Kernel Bypass（Cloudflare） {#cf-kernel-bypass}

**来源：** [blog.cloudflare.com](https://blog.cloudflare.com/kernel-bypass/) · <span class="lvl lvl-b">入门</span> · 2015 年（仍然适用）

文章解释了 Linux 内核为什么单核只能处理约 100 万包/秒，以及有哪些绕过的办法：PACKET_MMAP、PF_RING、DPDK、Netmap 和 Solarflare 的 ef_vi。作者 Marek Majkowski 指出，这些技术要省掉的都是系统调用、拷贝和中断。文章好懂，适合入门。它写得比较早，没有讲 AF_XDP，可以另找资料补上。

## 如何每秒接收一百万个数据包（Cloudflare） {#cf-million-packets}

**来源：** [blog.cloudflare.com](https://blog.cloudflare.com/how-to-receive-a-million-packets/) · <span class="lvl lvl-i">进阶</span> · 2015 年（技术至今适用）

从最简单的 UDP 接收程序（约 37 万 pps）一路优化到 110 万+ pps，用到多队列网卡、RSS、`SO_REUSEPORT` 和 NUMA 绑定，全程没有绕过内核。从中能看到 Linux 协议栈单核的极限，以及队列和核心对应好之后能提高多少。交易系统就算*用了*内核旁路，这些设置也一样要调。

## 我们为什么使用 Linux 内核的 TCP 栈（Cloudflare） {#cf-kernel-tcp}

**来源：** [blog.cloudflare.com](https://blog.cloudflare.com/why-we-use-the-linux-kernels-tcp-stack/) · <span class="lvl lvl-b">入门</span> · 2016 年（论证至今成立）

讲什么时候不该绕过内核。离开内核就没有了现成的路由、防火墙、可靠的 TCP 实现和各种工具，所以只有少数对延迟极敏感的程序才值得用完全用户态的协议栈。文章比较了调优内核、部分旁路和完全旁路三种选择，交易系统的每个组件都可以按这个思路来选。

## 极限 HTTP 性能调优（talawah.io） {#talawah}

**来源：** [talawah.io](https://talawah.io/blog/extreme-http-performance-tuning-one-point-two-million/) · <span class="lvl lvl-a">高级</span> · 2021 年 5 月

Marc Richards 逐项测试了 Linux 网络调优的各种手段：投机执行缓解措施、系统调用审计、移除 iptables、让数据包始终在同一个核上处理（RSS/XPS/busy-poll）、中断策略与 qdisc 选择。每一步都有火焰图和 bpftrace 数据，最后在不使用内核旁路（kernel bypass）的情况下取得 5 倍吞吐提升。不能用 Onload 或 DPDK 的服务器，可以照着这篇调。

## Linux 网络栈的监控与调优（packagecloud） {#packagecloud}

**来源：** [blog.packagecloud.io](https://blog.packagecloud.io/monitoring-tuning-linux-networking-stack-receiving-data/) · <span class="lvl lvl-a">高级</span> · 2016 年，仍然适用

对照源码详细讲解 Linux 的接收路径：驱动初始化、DMA 环形队列、NAPI、软中断（softIRQ）、RSS/RPS、GRO，以及每一个相关的 `ethtool`/`proc` 可调项，全程附内核源码引用。看完就知道各种调优参数*到底改了什么*，也能明白内核旁路跳过了哪些步骤。同一博客上还有配套的发送路径文章。

## Linux Network Performance Ultimate Guide（ntk148v） {#ntk148v}

**来源：** [ntk148v.github.io](https://ntk148v.github.io/posts/linux-network-performance-ultimate-guide/) · <span class="lvl lvl-i">进阶</span> · 2023 年

把 packagecloud 系列、Red Hat 文档和 Cloudflare 博文的内容整理到了一起：内核收发路径、环形缓冲区、中断合并、中断（IRQ）亲和性、RSS/RPS/RFS/aRFS、TCP 缓冲区与 qdisc 调优，最后介绍内核旁路（DPDK、PF_RING）和 XDP/AF_XDP。本站以前收录的 2013 年前后的多队列和 TCP 调优文章，看这一篇就够了。

## 理解 TCP/IP 网络栈（CUBRID） {#cubrid}

**来源：** [cubrid.org](https://www.cubrid.org/blog/3826497) · <span class="lvl lvl-b">入门</span> · 2013 年原作（URL 已更新）

详细讲解数据怎样经过 Linux TCP/IP 协议栈：分层架构、`sk_buff`、收发路径、驱动与网卡的交互以及流量控制，配以真实内核代码演示。内容以概念为主，不依赖具体内核版本，现在读也不过时。建议在动手调优或做内核旁路之前先读。（旧的 cubrid.org URL 已失效；此为现行地址。）

## Zero Copy I: User-Mode Perspective（Linux Journal） {#zero-copy}

**来源：** [linuxjournal.com](https://www.linuxjournal.com/article/6345) · <span class="lvl lvl-i">进阶</span> · 2003 年（经典）

讲内核态和用户态之间的拷贝为什么慢，以及怎样用零拷贝避免：`sendfile`、内存映射，以及各自的设计取舍。`MSG_ZEROCOPY`、内核旁路 DMA 和 io_uring 注册缓冲区用的还是同样的思路。文章很短，值得一读。

## Tick-to-Trade 延迟（Databento） {#tick-to-trade}

**来源：** [databento.com](https://databento.com/microstructure/tick-to-trade) · <span class="lvl lvl-b">入门</span> · 2024 年

从业者写的 tick-to-trade 定义，附有 2024 年的参考数字：软件系统用 Solarflare 这类网卡加内核旁路（kernel bypass）可以低于 2 µs，FPGA 系统一般低于 1 µs，最快的只有十几到几十纳秒。文章还介绍了公司怎样用分光器和纳秒级时间戳（timestamp）抓包设备来测量。建议最先读这篇，对各种技术能做到多快心里有数。
