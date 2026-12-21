---
sidebar_key: "firewall-and-quality-of-service/queues/queue-size"
sidebar_position: 6
title: "队列大小"
description: "本页说明如何在 MikroTik RouterOS 中配置队列大小限制，并详细介绍设置最大数据包数量对流量整形和调度的影响。文中还给出示例，对比 100% 整形器、调度器和默认队列类型，以说明丢包率和延迟。"
tags:
  - 'queues'
  - 'packet-scheduling'
  - 'traffic-shaping'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-size
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "队列大小"
---

队列的最大允许大小可以指定为最大内存限制，但许多算法将其简化为最大数据包数量，因此实际占用的内存会随数据包大小而变化。

队列长度是[队列类型](/docs/firewall-and-quality-of-service/queues/queue-types)的一个属性。`pfifo`、`mq-pfifo` 和 `red` 类型按数据包计数（`pfifo-limit`、`mq-pfifo-limit`、`red-limit`）。`bfifo` 和 `pcq` 类型按字节计数（`bfifo-limit`、`pcq-limit`）。`pfifo-limit` 和 `pcq-limit` 的最小值为 1，`bfifo-limit` 的最小值为 1000。

本页其余部分以按数据包计数的队列为例，说明队列长度的效果。

CAKE 有所不同：它通过 CAKE 队列类型上的 [`cake-memlimit`](/docs/firewall-and-quality-of-service/queues/queue-types/cake#memory-limit) 控制内存占用，而不是通过本页介绍的数据包计数形式的队列长度设置。

## 示例 {#example}

以下示例说明队列大小对队列所处理流量的影响。

为简化可视化，数据按步骤处理。每个步骤接收的数据包数量已知，被丢弃的数据包不会重传。

![Timeline of 25 steps with 1610 incoming packets](/img/9846215d6f509cc9.webp)

共有 **25 个步骤**，在此时间范围内共有 **1610 个传入数据包**。

### 100% 流量整形器 {#100-shaper}

当每个超出允许限制的数据包都被立即丢弃时，队列即为 100% 整形器。这样，所有未被丢弃的数据包都将无延迟地发送出去。

对示例应用 **max-limit=100 packets per step** 限制：

![100% shaper drops packets above 100 packets per step](/img/a8d315e971332614.webp)

使用这种限制方式时，1610 个数据包中只有 1250 个能够通过队列（**22.4% 丢包**），但所有数据包均无延迟到达。

### 100% 调度器 {#100-scheduler}

当完全没有任何丢包时，队列即为 100% Scheduler：所有数据包都会进入队列，并在最早可能的时刻发送出去。

在每一步中，队列必须先发送之前各步已排队的数据包，然后才能发送当前步骤的数据包；这样才能保持正确的数据包顺序。

限制相同（**每步 100 个数据包**）。

![100% scheduler delays packets above 100 packets per step](/img/602cb27b0fe527ac.webp)

没有数据包丢失，但 630 个**（39,1%）数据包出现 1 步延迟**，另外 170 个**（10,6%）数据包出现 2 步延迟**。（延迟 = 时延）

### Default-small 队列类型 {#default-small-queue-type}

也可以选择折中方式，即队列同时使用这两种排队特性（整形和调度）。`default-small` 队列类型是队列大小为 10 个数据包的 `pfifo`，simple queues 和 queue trees 默认使用该类型。

![Bar chart of the packets that the default-small queue sends in each of the 25 steps: at most 100, with 10 delayed packets in steps 5, 6, 7, 14, 15, 17, 19 and 20](/img/e4c61df3bf584a55.svg)

有 320 个数据包被丢弃 **（19,9%）**，80 个数据包出现 1 步延迟 **（5,0%）**。

### 默认队列类型 {#default-queue-type}

`default` 队列类型为 `pfifo`，队列大小为 50 个数据包。

![Default queue type drops fewer packets and delays more of them](/img/d032181d3683de9a.webp)

有 190 个数据包被丢弃 **（11.8%）**，400 个数据包出现 1 步延迟 **（24.8%）**。
