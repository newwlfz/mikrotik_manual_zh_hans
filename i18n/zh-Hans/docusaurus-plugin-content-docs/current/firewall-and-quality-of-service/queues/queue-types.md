---
sidebar_key: "firewall-and-quality-of-service/queues/queue-types"
title: "队列类型"
description: "RouterOS 中的队列类型是排队算法的命名设置集合：FIFO、RED、SFQ、PCQ、CoDel、FQ-CoDel 或 CAKE。在 `/queue/type` 中创建队列类型，并将其分配给简单队列、队列树或接口队列。"
tags:
  - 'queues'
  - 'queue-types'
  - 'qos'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-types
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "队列类型"
---

队列类型是用于一种排队算法的一组命名设置。算法即队列类型的 `kind`。它决定队列接下来发送哪个数据包、队列可容纳多少个数据包以及丢弃哪些数据包。

队列类型位于 `/queue/type`。只有在队列使用某个队列类型后，该队列类型才会处理流量。有三个位置使用队列类型：

- [简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)：`queue` 属性接受两个类型，分别用于上传和下载。
- [队列树](/docs/firewall-and-quality-of-service/queues/queue-tree)：`queue` 属性接受一个类型。
- [接口队列](/docs/firewall-and-quality-of-service/queues#interface-queue)：`/queue/interface` 的 `queue` 属性为接口发送的数据包接受一个类型。

## Kinds

| 类型 | 数据包排队方式 | 页面 |
| :-- | :-- | :-- |
| `pfifo`、`bfifo` | 单个队列，先进先出。大小以数据包或字节为单位。 | [FIFO 队列类型](/docs/firewall-and-quality-of-service/queues/queue-types/pfifo-bfifo) |
| `mq-pfifo` | 为接口的每个发送队列分配一个 `pfifo` 队列。 | [FIFO 队列类型](/docs/firewall-and-quality-of-service/queues/queue-types/pfifo-bfifo) |
| `none` | 无软件队列。 | [FIFO 队列类型](/docs/firewall-and-quality-of-service/queues/queue-types/pfifo-bfifo) |
| `red` | 单个队列，在队列满之前随机丢弃数据包。 | [RED](/docs/firewall-and-quality-of-service/queues/queue-types/red) |
| `sfq` | 每个流一个独立队列。各流轮流发送。 | [SFQ](/docs/firewall-and-quality-of-service/queues/queue-types/sfq) |
| `pcq` | 为每个地址或端口分配独立队列和独立限速。 | [PCQ](/docs/firewall-and-quality-of-service/queues/queue-types/pcq) |
| `codel` | 单个队列，在数据包等待过久时将其丢弃。 | [CoDel 和 FQ-CoDel](/docs/firewall-and-quality-of-service/queues/queue-types/codel-fq-codel) |
| `fq-codel` | 每个流一个独立的 CoDel 队列。 | [CoDel 和 FQ-CoDel](/docs/firewall-and-quality-of-service/queues/queue-types/codel-fq-codel) |
| `cake` | 每个流和每个主机一个独立队列，并带有各自的整形器。 | [CAKE](/docs/firewall-and-quality-of-service/queues/queue-types/cake) |

## 默认队列类型 {#default-queue-types}

RouterOS 有十种默认队列类型。可以更改其设置，但无法删除它们。

```ros
/queue/type/print
Flags: * - DEFAULT
0  * name="default" kind=pfifo pfifo-limit=50
 
1  * name="ethernet-default" kind=pfifo pfifo-limit=50
 
2  * name="wireless-default" kind=sfq sfq-perturb=5 sfq-allot=1514
 
3  * name="synchronous-default" kind=red red-limit=60 red-min-threshold=10
     red-max-threshold=50 red-burst=20 red-avg-packet=1000
 
4  * name="hotspot-default" kind=sfq sfq-perturb=5 sfq-allot=1514
 
5  * name="pcq-upload-default" kind=pcq pcq-rate=0 pcq-limit=50KiB
     pcq-classifier=src-address pcq-total-limit=2000KiB pcq-burst-rate=0
     pcq-burst-threshold=0 pcq-burst-time=10s pcq-src-address-mask=32
     pcq-dst-address-mask=32 pcq-src-address6-mask=128
     pcq-dst-address6-mask=128
 
6  * name="pcq-download-default" kind=pcq pcq-rate=0 pcq-limit=50KiB
     pcq-classifier=dst-address pcq-total-limit=2000KiB pcq-burst-rate=0
     pcq-burst-threshold=0 pcq-burst-time=10s pcq-src-address-mask=32
     pcq-dst-address-mask=32 pcq-src-address6-mask=128
     pcq-dst-address6-mask=128
 
7  * name="only-hardware-queue" kind=none
 
8  * name="multi-queue-ethernet-default" kind=mq-pfifo mq-pfifo-limit=50
 
9  * name="default-small" kind=pfifo pfifo-limit=10
```

创建简单队列或队列树时若未指定 `queue` 属性，则使用 `default-small`。

## 创建并使用队列类型 {#create-a-queue-type-and-use-it}

本示例使用默认设置创建一个 FQ-CoDel 队列类型，并将其用于简单队列的两个方向。

简单队列不会限制经 FastTrack 处理的连接，而默认配置中包含一条针对已建立连接的 FastTrack 规则。示例的前两行禁用该规则。关于使流量脱离 FastTrack 的其他方法，请参阅 [Simple queue](/docs/firewall-and-quality-of-service/queues/simple-queue)。

```ros
/ip/firewall/filter
disable [find action=fasttrack-connection]
/queue/type
add name=fq-codel-default kind=fq-codel
/queue/simple
add name=lan target=192.168.88.0/24 max-limit=20M/100M \
    queue=fq-codel-default/fq-codel-default
```

在 `queue` 和 `max-limit` 中，第一个值用于上传，第二个值用于下载。

检查该队列是否使用此类型：

```ros
/queue/simple/print where name=lan
0  name="lan" target=192.168.88.0/24 parent=none packet-marks="" priority=8/8
   queue=fq-codel-default/fq-codel-default limit-at=0/0 max-limit=20M/100M
   burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s bucket-size=0.1/0.1
```

## 负载下各类型的差异 {#how-the-kinds-differ-under-load}

当单个传输占满速率限制时，FIFO 队列会将同一线路中所有设备的数据包存放在一起。来自其他设备的数据包需要等待，直到队列将其前面的所有数据包发送完毕。队列越长，等待时间越长。

PCQ、FQ-CoDel 和 CAKE 会为各设备维护独立的队列。来自其他设备的数据包无需排在传输之后等待。

FIFO 队列的延迟由其大小决定：在 20 Mbps 下，50 个 1500 字节的数据包需要 30 ms 才能发送完毕。在限制为 20 Mbps、仅有一个 TCP 传输的测试中，来自其他设备的 Ping 经过 50 个数据包的 FIFO 队列时耗时约为该数值，而经过 PCQ、FQ-CoDel 和 CAKE 时耗时约为 1 ms，与无传输时相同。

当路由器通过 NAT 转换设备地址时，PCQ 仍按设备的地址进行分类。设置 `cake-nat=yes` 后，CAKE 也是如此。

各队列类型的属性请参阅 [`/queue/type` CLI 参考](/docs/cli-reference/queue/type)。

## 相关主题 {#related-topics}

<DocCardList />
