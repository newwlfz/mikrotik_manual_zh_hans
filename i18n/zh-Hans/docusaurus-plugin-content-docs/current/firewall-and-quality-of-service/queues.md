---
sidebar_key: "firewall-and-quality-of-service/queues"
title: "队列"
description: "RouterOS 队列概览：速率限制原理、承诺速率和最大速率、接口队列，以及 Simple queue、Queue tree、queue type、HTB、burst 和 queue size 页面的链接。"
tags:
  - 'queues'
  - 'htb'
  - 'qos'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "队列"
---

本节介绍 RouterOS 中的队列和带宽管理。可通过本节配置 HTB、PCQ、突发行为、[队列大小](/docs/firewall-and-quality-of-service/queues/queue-size)以及用于流量整形的队列类型。

<DocCardList />

## 概述 {#overview}

队列是等待网络设备按预先定义的顺序传输的数据包集合。排队的工作方式与银行或超市的队列几乎相同，客户按其到达顺序接受服务。

队列用于：

- 限制特定 IP 地址、子网、协议、端口等的数据速率。
- 数据包优先级排序。
- 为流量加速配置流量突发。
- 应用不同的基于时间的限制。
- 在用户之间平均分配可用流量，或根据信道负载分配。

RouterOS 中的队列实现基于 [分层令牌桶 (HTB)](/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket)。HTB 允许创建分层队列结构，并确定队列之间的关系。这些分层结构可以附加在两个不同位置：在 [数据包流](/docs/firewall-and-quality-of-service/packet-flow-in-routeros) 的*输入*和*后路由*阶段。

在 RouterOS 中配置队列有两种不同的方式：

- [简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)（`/queue/simple`）：通过一条条目限制一个地址、一个网络或一个接口的上传和下载。
- [队列树](/docs/firewall-and-quality-of-service/queues/queue-tree)（`/queue/tree`）：按数据包标记在接口上或全局范围内限制单一方向的流量。数据包标记来自 [`/ip/firewall/mangle`](/docs/firewall-and-quality-of-service/firewall/mangle)。

队列可配置为 8 个级别。第一级是来自 `/queue/interface` 菜单的接口队列，其余 7 级是可在简单队列和队列树中创建的低级队列。

### 速率限制原则 {#rate-limitation-principles}

速率限制用于控制网络接口上发送或接收的流量速率。速率小于或等于指定速率的流量会被发送，而超过该速率的流量会被丢弃或延迟。

速率限制有两种实现方式：

1. 丢弃超出速率限制的所有数据包——***速率限制（丢弃器或整形器）***。
2. 将超出特定速率限制的数据包在队列中延迟，并在可行时传输——***速率均衡（调度器）***。

请把需要翻译的文档块发给我（包含其中的 MDX/HTML 标签、代码片段和链接），我会按简体中文（中国大陆）的技术文档风格翻译，并逐字保留所有标签、代码、路径、URL 和产品名。

![Two pairs of traffic graphs. Rate limiting (shaper) cuts the traffic peaks at the rate limit. Rate equalizing (scheduler) also cuts the peaks at the rate limit and sends the delayed traffic afterwards.](/img/24b0d52e02c260ae.webp)

在第一种情况下，超过特定速率的所有流量都会被丢弃。在另一种情况下，超过特定速率的流量会在队列中延迟，并在可能时稍后传输。数据包只有在队列未满时才能被延迟。如果队列缓冲区中没有更多空间，数据包会被丢弃。[队列大小](/docs/firewall-and-quality-of-service/queues/queue-size) 展示了缓冲区大小的效果。

对于每个队列，可以定义两个速率限制：

- **CIR**（Committed Information Rate）-（RouterOS 中的 **limit-at**）在最坏情况下，无论其他流量流如何，该流量流都将获得此流量速率。在任何时刻，带宽都不应低于该承诺速率。
- **MIR**（Maximum Information Rate）-（RouterOS 中的 **max-limit**）在最佳情况下，如果带宽有任何空闲部分，该流量流可获得的最大数据速率。

## 简单队列（Simple Queue） {#simple-queue}

简单队列限制目标的上传和下载速率：目标可以是地址、网络或接口。它不需要数据包标记。

示例请参阅[简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)：为设备或网络设置限制、队列的顺序、保证速率、按时间和按目标的限制。

:::note
CAKE 队列类型在简单队列中能缓冲的流量比在等效的队列树中更多。在 CAKE 队列类型上设置 [`cake-memlimit`](/docs/firewall-and-quality-of-service/queues/queue-types/cake#memory-limit) 以限制其内存使用。
:::

## 队列树 {#queue-tree}

队列树按数据包标记选择流量，在接口上或全局范围内限制单一方向的流量。以接口为父级的队列树同样可以限制 FastTracked 流量。

有关示例（无 Mangle 规则的 Internet 连接限速、语音流量的优先级，以及标记流量的限速），请参阅 [Queue tree](/docs/firewall-and-quality-of-service/queues/queue-tree)。

## 队列类型 {#queue-types}

队列类型是排队算法的一组命名设置，例如 FIFO、PCQ、FQ-CoDel 或 CAKE。队列类型位于 `/queue/type` 中，简单队列、队列树和接口队列都会使用它们。

关于各类队列类型、默认队列类型以及每种类型的示例，请参阅 [Queue types](/docs/firewall-and-quality-of-service/queues/queue-types)。

## 接口队列 {#interface-queue}

在通过接口发送数据之前，数据会先经过队列处理。Interface Queue 是一种发送（egress）队列，不处理该接口接收的数据包。

对于转发的客户端流量，面向 WAN 的 Interface Queue 处理上行流量，面向 LAN 的 Interface Queue 处理下行流量。每个方向使用单独的队列实例。如果流量可通过多个 LAN 接口发出，请配置每条所需的发送路径，或使用在共同节点匹配流量的 Simple Queue 或 Queue Tree。

`/queue/interface` 菜单列出路由器的接口，并允许更改接口的队列类型。该列表会自动生成：

```ros
[admin@MikroTik] > /queue/interface/print
Columns: INTERFACE, QUEUE, ACTIVE-QUEUE
#  INTERFACE  QUEUE                ACTIVE-QUEUE       
0  ether1     only-hardware-queue  only-hardware-queue
1  ether2     only-hardware-queue  only-hardware-queue
2  ether3     only-hardware-queue  only-hardware-queue
3  eoip1      no-queue             no-queue           
4  lo         no-queue             no-queue           
```

在此输出中，以太网接口的类型为 `only-hardware-queue`，虚拟接口的类型为 `no-queue`。要更改接口的队列类型，请设置其 `queue` 属性。有关使用接口队列对上传进行限速的示例，请参阅 [CAKE](/docs/firewall-and-quality-of-service/queues/queue-types/cake)。

## GUI 中的队列负载可视化 {#queue-load-visualization-in-gui}

在 WinBox 和 WebFig 中，绿色、黄色或红色图标表示每个 simple queue 和 queue tree 条目的使用情况，依据为 `max-limit`：

- ![绿色队列图标](/img/1f52670cd4d93071.png) `max-limit` 的使用率低于 50%。
- ![黄色队列图标](/img/f8e7c3da41d98ac0.png) `max-limit` 的使用率为 50% 或更高，但低于 75%。
- ![红色队列图标](/img/30756a75a5193bf3.png) `max-limit` 的使用率为 75% 或更高。
