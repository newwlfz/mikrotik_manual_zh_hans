---
title: "队列大小"
description: "本页说明如何在 MikroTik RouterOS 中配置队列大小限制，并详细介绍设置最大数据包数量对流量整形和调度的影响。文中还给出示例，对比 100% 整形器、调度器和默认队列类型，以说明丢包率和延迟。"
tags:
  - 'queues'
  - 'packet-scheduling'
  - 'traffic-shaping'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/queues/queue-size
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "队列大小"
translated_at: "2026-12-13T07:42:56.286Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

队列的最大允许大小可以指定为最大内存限制，但许多算法将其简化为最大数据包数量，因此实际占用的内存会随数据包大小而变化。

本页其余部分以 PFIFO、BFIFO、PCQ 和 RED 等按数据包数量处理的队列类型为例，演示其工作方式。

## 示例 {#example}

本示例旨在说明队列大小对由特定队列排队流量的影响。

For a simplified visualization, let's assume we are processing data in steps and we know exactly how many packets will be received/transited in every step and there will be no dropped packet retransmission taking place.

![](/img/9846215d6f509cc9.webp)

如上图所示，共有 **25 步**，在此时间段内共有 **1610 个入站数据包**。

### 100% Shaper

当每个超出允许限制的数据包都被立即丢弃时，队列即为 100% 整形器。这样，所有未被丢弃的数据包都将无延迟地发送出去。

对示例施加 **max-limit=100（每步 100 个数据包）** 限制：

![](/img/e7180e5e00f19dc5.webp)

使用这种限制方式时，1610 个数据包中只有 1250 个能够通过队列（**22.4% 丢包**），但所有数据包均无延迟到达。

### 100% Scheduler

当完全没有任何丢包时，队列即为 100% Scheduler：所有数据包都会进入队列，并在最早可能的时刻发送出去。

在每一步中，队列必须先发送之前各步已排队的数据包，然后才能发送当前步骤的数据包；这样才能保持正确的数据包顺序。

We will again use the same limit (**100 packets per step**).

![](/img/602cb27b0fe527ac.webp)

没有数据包丢失，但 630 个**（39,1%）数据包出现 1 步延迟**，另外 170 个**（10,6%）数据包出现 2 步延迟**。（延迟 = 时延）

### Default-small 队列类型 {#default-small-queue-type}

当队列同时使用这两种排队特性（整形和调度）时，也可以选择折中方式。默认情况下，RouterOS 中大多数队列的队列大小为 10。

![](/img/c34b3e99ab24c759.webp)

有 320 个数据包被丢弃 **（19,9%）**，80 个数据包出现 1 步延迟 **（5,0%）**。

### 默认队列类型 {#default-queue-type}

RouterOS 中另一个常用的队列大小为 50。

![](/img/d032181d3683de9a.webp)

有 190 个数据包被丢弃 **（11.8%）**，400 个数据包出现 1 步延迟 **（24.8%）**。
