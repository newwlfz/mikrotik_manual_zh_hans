---
sidebar_key: "firewall-and-quality-of-service/queues/queue-types/red"
sidebar_position: 5
title: "RED"
description: "随机早期丢弃（RED）是一种 RouterOS 队列类型，它在队列填满之前随机丢弃数据包。本页介绍 RED 的设置，并演示如何在简单队列中使用 RED 队列类型。"
tags:
  - 'red'
  - 'queues'
  - 'queue-types'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-types/red
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Random Early Drop（RED）是一个用于所有流量的队列，类似于 FIFO 队列。区别在于其丢弃数据包的方式。RED 根据平均队列大小进行处理：

- 当平均值小于 `red-min-threshold` 时，RED 不丢弃任何数据包。
- 在 `red-min-threshold` 和 `red-max-threshold` 之间，RED 随机丢弃数据包。队列越满，丢弃的数据包越多。
- 超过 `red-max-threshold` 时，RED 丢弃每个新数据包。

![Graph of the RED drop probability against the average queue size: zero up to the minimum threshold, a rising line between the minimum and the maximum threshold, and one from the maximum threshold.](/img/26ad8b9e5e1fb08e.webp)

`red-limit` 是该队列的硬限制。阈值、`red-limit` 和 `red-burst` 均为数据包数量。`red-avg-packet` 是 RED 在计算中使用的平均数据包大小，单位为字节。

默认队列类型 `synchronous-default` 属于 RED 类型。

## 在速率限制中使用 RED {#use-red-on-a-rate-limit}

此示例创建一个 RED 队列类型，队列长度为 120 个数据包，并将其用于整个 LAN 的速率限制。

简单队列不会限制 FastTracked 连接，而默认配置中包含一条针对已建立连接的 FastTrack 规则。示例的前两行会禁用该规则。有关让流量脱离 FastTrack 的其他方法，请参阅[简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)。

```ros
/ip/firewall/filter
disable [find action=fasttrack-connection]
/queue/type
add name=red-wan kind=red red-limit=120 red-min-threshold=20 \
    red-max-threshold=100 red-burst=40
/queue/simple
add name=lan target=192.168.88.0/24 max-limit=20M/100M \
    queue=red-wan/red-wan
```

检查队列是否统计 LAN 的流量：

```ros
/queue/simple/print bytes where name=lan
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME  TARGET           BYTES          TOTAL-BYTES
0 lan   192.168.88.0/24  719852/717012            0
```

## 阅读更多 {#read-more}

- [队列类型](/docs/firewall-and-quality-of-service/queues/queue-types) - 所有种类和默认队列类型。
- [`/queue/type` CLI 参考](/docs/cli-reference/queue/type) - 所有属性。
