---
sidebar_key: "firewall-and-quality-of-service/queues/queue-types/pfifo-bfifo"
sidebar_position: 4
title: "FIFO 队列类型"
description: "PFIFO、BFIFO 和 MQ-PFIFO 是 RouterOS 的先进先出队列类型。本页介绍如何以数据包或字节为单位设置队列大小，并说明默认的 FIFO 队列类型以及 only-hardware-queue。"
tags:
  - 'pfifo'
  - 'bfifo'
  - 'queues'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-types/pfifo-bfifo
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "FIFO 队列类型"
---

先进先出（FIFO）队列按数据包到达的顺序发送数据包。当队列已满时，它会丢弃每个新数据包，直到重新有可用空间。FIFO 队列不区分设备或连接。

RouterOS 有三种 FIFO 类型：

- `pfifo` - 队列大小以数据包数量表示，通过 `pfifo-limit` 设置。
- `bfifo` - 队列大小以字节数表示，通过 `bfifo-limit` 设置。
- `mq-pfifo` - 为接口的每个发送队列各提供一个 `pfifo` 队列。每个队列的大小通过 `mq-pfifo-limit` 设置。

默认队列类型 `default`、`ethernet-default` 和 `default-small` 属于 `pfifo` 类型。`multi-queue-ethernet-default` 属于 `mq-pfifo` 类型。

## 以数据包为单位设置队列大小 {#set-the-queue-size-in-packets}

简单队列和队列树使用 `default-small`，可容纳 10 个数据包。本示例为一台服务器的速率限制配置一个包含 100 个数据包的队列。

简单队列不会限制 FastTracked 连接，而默认配置中包含一条针对已建立连接的 FastTrack 规则。示例的前两行会禁用此规则。有关使流量绕过 FastTrack 的其他方法，请参阅 [Simple queue](/docs/firewall-and-quality-of-service/queues/simple-queue)。

```ros
/ip/firewall/filter
disable [find action=fasttrack-connection]
/queue/type
add name=fifo-100 kind=pfifo pfifo-limit=100
/queue/simple
add name=server target=192.168.88.10/32 max-limit=10M/10M \
    queue=fifo-100/fifo-100
```

检查队列是否统计了该服务器的流量：

```ros
/queue/simple/print bytes where name=server
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME    TARGET            BYTES          TOTAL-BYTES
0 server  192.168.88.10/32  188000/188000            0
```

## 以字节为单位设置队列大小 {#set-the-queue-size-in-bytes}

使用 `pfifo` 时，排队的数据量取决于数据包大小。使用 `bfifo` 时，小数据包和大数据包的限制相同。本示例将服务器的队列更改为 150 000 字节，即 100 个 1500 字节数据包的大小：

```ros
/queue/type
add name=fifo-150k kind=bfifo bfifo-limit=150000
/queue/simple
set server queue=fifo-150k/fifo-150k
```

检查简单队列的队列类型：

```ros
/queue/simple/print where name=server
0  name="server" target=192.168.88.10/32 parent=none packet-marks=""
   priority=8/8 queue=fifo-150k/fifo-150k limit-at=0/0 max-limit=10M/10M
   burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s bucket-size=0.1/0.1
```

## 选择队列大小 {#choose-the-queue-size}

满队列会为通过的每个数据包增加延迟。延迟等于队列大小除以队列速率。由 100 个 1500 字节数据包组成的队列可容纳 1.2 Mbit 数据：

- 在 10 Mbps 速率下，队列中的最后一个数据包等待 120 ms。
- 在 100 Mbps 速率下，队列中的最后一个数据包等待 12 ms。

默认类型 `default-small` 容纳 10 个数据包，在 20 Mbps 速率下为 6 ms。类型 `default` 容纳 50 个数据包，在 20 Mbps 速率下为 30 ms。

当流量突发到达时，短队列会丢弃更多数据包。长队列丢弃的数据包更少，但延迟更长。队列大小如何改变流量形态，请参阅[队列大小](/docs/firewall-and-quality-of-service/queues/queue-size)。

## 接口上的 FIFO 类型 {#fifo-types-on-interfaces}

`/queue/interface` 显示每个接口的队列类型。在以太网接口上，默认为 `only-hardware-queue`。其种类为 `none`：接口没有软件队列，数据包直接进入硬件的发送队列。

```ros
/queue/interface/print where interface=ether1
Columns: INTERFACE, QUEUE, ACTIVE-QUEUE
#  INTERFACE  QUEUE                ACTIVE-QUEUE
0  ether1     only-hardware-queue  only-hardware-queue
```

要为接口启用软件 FIFO 队列，请设置其队列类型：

```ros
/queue/interface
set ether1 queue=ethernet-default
```

检查接口的当前活动队列：

```ros
/queue/interface/print where interface=ether1
Columns: INTERFACE, QUEUE, ACTIVE-QUEUE
#  INTERFACE  QUEUE             ACTIVE-QUEUE
0  ether1     ethernet-default  ethernet-default
```

`QUEUE` 是配置的类型。`ACTIVE-QUEUE` 是接口当前使用的类型。当队列树以该接口为父级时，`ACTIVE-QUEUE` 显示 `queue-tree`。

## 阅读更多 {#read-more}

- [队列类型](/docs/firewall-and-quality-of-service/queues/queue-types) - 各类队列及默认队列类型。
- [队列大小](/docs/firewall-and-quality-of-service/queues/queue-size) - 队列大小对速率限制的影响。
- [`/queue/type` CLI 参考](/docs/cli-reference/queue/type) - 所有属性。
