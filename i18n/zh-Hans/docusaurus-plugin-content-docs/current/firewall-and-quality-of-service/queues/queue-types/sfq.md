---
sidebar_key: "firewall-and-quality-of-service/queues/queue-types/sfq"
sidebar_position: 6
title: "SFQ"
description: "Stochastic Fairness Queuing（SFQ）是一种 RouterOS 队列类型，它为每个流分配独立的队列，并让各流轮流使用。本页介绍 SFQ 的设置，并演示如何在简单队列中使用 SFQ 队列类型。"
tags:
  - 'sfq'
  - 'queues'
  - 'queue-types'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-types/sfq
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

随机公平队列（SFQ）将数据包划分到不同的流中，并让各流轮流发送。发送大量数据的流不会占用其他流的全部速率。

![SFQ operation: a classifier with a hash algorithm sorts the incoming data flows into separate FIFO queues, and a round-robin algorithm takes packets from the queues in turn for the output.](/img/61a08bc71e0c354f.webp)

SFQ 通过源地址、目的地址和端口来识别流。它本身没有速率限制，也没有用于设置单个流速率的选项。要为每个设备分别设置速率限制，请使用 [PCQ](/docs/firewall-and-quality-of-service/queues/queue-types/pcq)。

SFQ 有两个设置：

- `sfq-allot` - 一个流在一轮中发送的字节数。默认值为 1514。
- `sfq-perturb` - SFQ 改变数据包划分流的方式所经过的时间（秒）。默认值为 5。

一个 SFQ 队列所有流合计最多可容纳 127 个数据包。

默认队列类型 `wireless-default` 和 `hotspot-default` 属于 SFQ 类型。

## 在速率限制中使用 SFQ {#use-sfq-on-a-rate-limit}

本例创建一个 SFQ 队列类型，并将其用于整个 LAN 的速率限制。

简单队列不会对 FastTrack 连接进行限速，而默认配置中包含一条针对已建立连接的 FastTrack 规则。示例的前两行会禁用该规则。其他让流量不再走 FastTrack 的方法，请参阅 [简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)。

```ros
/ip/firewall/filter
disable [find action=fasttrack-connection]
/queue/type
add name=sfq-wan kind=sfq
/queue/simple
add name=lan target=192.168.88.0/24 max-limit=20M/100M \
    queue=sfq-wan/sfq-wan
```

检查该队列是否统计了 LAN 的流量：

```ros
/queue/simple/print bytes where name=lan
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME  TARGET           BYTES          TOTAL-BYTES
0 lan   192.168.88.0/24  712596/703484            0
```

## 阅读更多 {#read-more}

- [队列类型](/docs/firewall-and-quality-of-service/queues/queue-types) - 各类队列类型和默认队列类型。
- [`/queue/type` CLI 参考](/docs/cli-reference/queue/type) - 全部属性。
