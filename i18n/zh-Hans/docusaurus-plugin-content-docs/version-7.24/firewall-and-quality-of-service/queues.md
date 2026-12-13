---
title: "Queues"
description: 'This page introduces MikroTik RouterOS queueing and bandwidth management, covering HTB, PCQ, burst behavior, and queue types for traffic shaping. It explains how to configure simple and advanced queues using `/queue/simple` and `/queue/tree`, with details on rate limiting principles, CIR/MIR definitions, and warnings about queue order and target matching.'
tags:
  - 'queues'
  - 'htb'
  - 'qos'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/queues
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:12:36.587Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 RouterOS 的队列和带宽管理。可使用本节配置 HTB、PCQ、突发行为、队列大小以及用于流量整形的队列类型。

<DocCardList />

## 概述 {#overview}

队列是数据包的集合，这些数据包按照预定义的结构方法共同等待由网络设备传输。排队的工作方式几乎与银行或超市采用的方法相同，即客户按其到达顺序接受服务。

队列用于：

- 限制特定 IP 地址、子网、协议、端口等的数据速率。
- 限制点对点流量。
- 数据包优先级排序。
- 配置流量突发以实现流量加速。
- 应用不同的基于时间的限制。
- 在用户之间平均共享可用流量，或根据信道负载共享。

MikroTik RouterOS 中的队列实现基于 Hierarchical Token Bucket（HTB）。HTB 允许创建分层队列结构，并确定队列之间的关系。这些分层结构可以挂接到两个不同的位置。[数据包流图](/docs/firewall-and-quality-of-service/packet-flow-in-routeros) 同时展示了 *input* 和 *postrouting* 两条链。

在 RouterOS 中配置队列有两种不同的方式：

- `/queue/simple` 菜单：用于简化简单的日常队列配置任务（例如单个客户端的上传/下载限制、p2p 流量限制等）。
- `/queue/tree` 菜单：用于实现高级队列任务（例如全局优先级策略以及 `/user/group` 限制）。需要来自 [`/ip/firewall/mangle`](/docs/firewall-and-quality-of-service/firewall/mangle) 功能的已标记数据包流。

RouterOS 支持按 8 个级别配置队列：第一级是来自 `/queue/interface` 菜单的接口队列，其余 7 级是可在 Queue Simple 和/或 Queue Tree 中创建的较低级别队列。

### 速率限制原则 {#rate-limitation-principles}

速率限制用于控制网络接口上发送或接收的流量速率。速率小于或等于指定速率的流量会被发送，而超过该速率的流量会被丢弃或延迟。

速率限制有两种实现方式：

1. 丢弃所有超过速率限制的数据包 – ***rate-limiting（丢弃器或整形器）*** *（当 queue-size=0 时为 100% 速率限制器）*。
2. 将超过特定速率限制的数据包在队列中延迟，并在可能时发送 – ***速率均衡（调度器）***（当 *queue-size=unlimited* 时为 100% 速率均衡）。

请把需要翻译的文档块发给我（包含其中的 MDX/HTML 标签、代码片段和链接），我会按简体中文（中国大陆）的技术文档风格翻译，并逐字保留所有标签、代码、路径、URL 和产品名。

![](/img/d27732f6214ea1c4.webp)

如第一种情况所示，所有流量都超过了特定速率并被丢弃。在另一种情况下，流量超过特定速率后会在队列中延迟，并在可能时稍后发送，但请注意，只有在队列未满时数据包才能被延迟。如果队列缓冲区中没有更多空间，数据包将被丢弃。

对于每个队列，可以定义两个速率限制：

- **CIR**（Committed Information Rate）-（RouterOS 中的 **limit-at**）在最坏情况下，无论其他流量流如何，该流量流都将获得此流量速率。在任何时刻，带宽都不应低于该承诺速率。
- **MIR**（Maximum Information Rate）-（RouterOS 中的 **max-limit**）在最佳情况下，如果带宽有任何空闲部分，该流量流可获得的最大数据速率。

## 简单队列（Simple Queue） {#simple-queue}

**子菜单：** `/queue/simple`

简单队列是一种为特定目标限制流量的简便方式。此外，还可以使用简单队列构建高级 QoS 应用。它们具有以下实用的集成功能：

- 点对点流量排队。
- 按选定的时间间隔应用队列规则。
- 优先级排序。
- 使用来自 *`/ip/firewall/mangle`* 的多个数据包标记。
- 对双向流量进行流量整形（调度）（对上传 + 下载的总量使用一个限制）。

:::warning
简单队列有严格的顺序：每个数据包都必须依次经过每个队列，直到到达某个条件与数据包参数匹配的队列，或者直到到达队列列表末尾。例如，在有 1000 个队列的情况下，发往最后一个队列的数据包需要先经过 999 个队列才能到达目的地。
:::

:::warning
Simple queue 的 target 根据 src 和 dst 地址匹配数据包。如果 src 地址与 target 匹配，则为上传；如果 dst 与 target 匹配，则为下载。但是，如果某个连接中 src 和 dst 都与 target 匹配，那么这些数据包将始终被计为下载，因为两者都与 dst 匹配（对双向的每个单独数据包而言都是如此），而在 RouterOS 中，与 target 比较时最先比较的正是 dst。配置 Simple queue 时应确保流量只能匹配 src 或 dst 地址，而不能同时匹配两者。
:::

#### 流标识符 {#flow-identifiers}

- **target**（多选：IP 地址/掩码或 interface）：**target** 需要从目标的角度来看待。如果要限制用户的上传能力，请设置“target upload”。

这两个属性中的任何一个都可用来确定哪个方向是 target upload、哪个是 download。请注意为同一个队列同时配置这两个选项：如果它们指向相反的方向，队列将无法正常工作。如果 **target** 和 **interface** 都未指定值，队列将无法区分上传和下载，并会对全部流量限速两次。

#### 其他属性 {#other-properties}

- **name**（Text）：唯一的队列标识符，可用作其他队列的 **parent** 选项值。
- **direction**（*both* | *upload* | *download*）：指定要限制的方向：
  - *both* - 同时限制下载和上传流量。
  - *upload* - 仅限制发往目标的流量。
  - *download* - 仅限制来自目标的流量。
- **time**（*TIME-TIME,sun,mon,tue,wed,thu,fri,sat* - *TIME* 为本地时间，所有日期名称均可选；默认值：未设置）：允许指定特定队列生效的时间。路由器必须具有正确的时间设置。
- **dst-address**（IP 地址/子网掩码）：允许仅对特定流（从目标地址到该目的地址）进行限速，并说明什么是 target、什么是 dst、什么是 upload，以及什么不是。
- **packet-marks**（以逗号分隔的数据包标记名称列表）：允许使用来自 `/ip/firewall/mangle` 的已标记数据包。请参阅 RouterOS 的[数据包流向图](/docs/firewall-and-quality-of-service/packet-flow-in-routeros)。必须在简单队列之前（在 *global-in* HTB 队列之前）标记数据包，否则目标的下载限速将无法生效。*global-in* 之前唯一的 mangle 链是 *prerouting*。

#### HTB 属性 {#htb-properties}

- **parent**（父简单队列的名称，或 *none*）：将此队列指定为所选目标的子队列。目标队列可以是 HTB 队列或任何其他先前创建的简单队列。为了让流量到达子队列，父队列必须捕获所有必要的流量。
- **priority**（1..8）：将一个子队列的优先级置于另一个子队列之上。对父队列不起作用（如果该队列至少有一个子队列）。1 为最高优先级，8 为最低优先级。优先级较高的子队列将有机会先于优先级较低的子队列达到其 **max-limit**。优先级与突发无关。
- **queue**（*SOMETHING/SOMETHING*）：选择上传/下载队列的类型。队列类型可在 [`/queue/type`](#queue-types) 中创建。
- **limit-at**（*NUMBER/NUMBER*）：为目标保证的正常上传/下载数据速率。
- **max-limit**（*NUMBER/NUMBER*）：允许目标达到的最大上传/下载数据速率。
- **burst-limit**（*NUMBER/NUMBER*）：突发处于活动状态时可达到的最大上传/下载数据速率。
- **burst-time**（*TIME/TIME*）：用于计算平均上传/下载数据速率的时间段，以秒为单位。（这不是实际突发的时间。）
- **burst-threshold**（*NUMBER/NUMBER*）：当平均数据速率低于此值时，允许突发；一旦平均数据速率达到此值，即禁止突发。（基本上这是突发的开/关切换。）为获得最佳突发行为，此值应高于 **limit-at** 值并低于 **max-limit** 值。

And corresponding options for *global-total* HTB queue:

- **total-queue** (*SOMETHING/SOMETHING*): corresponds to **queue**.
- **total-limit-at** (*NUMBER/NUMBER*): corresponds to **limit-at**.
- **total-max-limit** (*NUMBER/NUMBER*): corresponds to **max-limit**.
- **total-burst-limit** (*NUMBER/NUMBER*): corresponds to **burst-limit**.
- **total-burst-time** (*TIME/TIME*): corresponds to **burst-time**.
- **total-burst-threshold** (*NUMBER/NUMBER*): corresponds to **burst-threshold**.

Good practice suggests that:

Sum of children's limit-at values must be less than or equal to max-limit of the parent. Every child's max-limit must be less than max-limit of the parent. This way you will leave some traffic for the other child queues, and they will be able to get traffic without fighting for it with other child queues.

#### Statistics

- **rate** (read-only/read-only) : Average queue passing data rate in bytes per second.
- **packet-rate** (read-only/read-only) : Average queue passing data rate in packets per second.
- **bytes** (read-only/read-only) : Number of bytes processed by this queue.
- **packets** (read-only/read-only) : Number of packets processed by this queue.
- **queued-bytes** (read-only/read-only) : Number of bytes waiting in the queue.
- **queued-packets** (read-only/read-only) : Number of packets waiting in the queue.
- **dropped** (read-only/read-only) : Number of dropped packets.
- **borrows** (read-only/read-only) : Packets that passed queue over its "limit-at" value (and were unused and taken away from other queues).
- **lends** (read-only/read-only) : Packets that passed queue below its "limit-at" value OR if queue is a parent - sum of all child borrowed packets.
- **pcq-queues** (read-only/read-only) : Number of PCQ substreams, if queue type is PCQ.

And corresponding options for *global-total* HTB queue:

- **total-rate** (read-only): corresponds to *rate*.
- **total-packet-rate** (read-only): corresponds to *packet-rate*.
- **total-bytes** (read-only): corresponds to *bytes*.
- **total-packets** (read-only): corresponds to *packets*.
- **total-queued-bytes** (read-only): corresponds to *queued-bytes*.
- **total-queued-packets** (read-only): corresponds to *queued-packets*.
- **total-dropped** (read-only): corresponds to *dropped*.
- **total-lends** (read-only): corresponds to *lends*.
- **total-borrows** (read-only): corresponds to *borrows*.
- **total-pcq-queues** (read-only): corresponds to *pcq-queues*.

### Configuration example

In the following example, we have one SOHO device with two connected units PC and Server.

![](/img/df7f01e5e41c5241.jpg)

We have a 15 Mbps connection available from an ISP in this case. We want to be sure the server receives enough traffic, so we will configure a simple queue with a *limit-at* parameter to guarantee the server receives 5Mbps:

```ros
/queue/simple
add limit-at=5M/5M max-limit=15M/15M name=queue1 target=192.168.88.251/32
```

That is all. The server will get 5 Mbps of traffic rate regardless of other traffic flows. If you are using the default configuration, be sure the FastTrack rule is disabled for this particular traffic, otherwise, it will bypass Simple Queues and they will not work.

## Queue Tree

**Sub-menu:** `/queue/tree`

The queue tree creates only a one-directional queue in one of the HTBs. It is also the only way to add a queue on a separate interface. This way it is possible to ease mangle configuration - you don't need separate marks for download and upload - only the upload will get to the Public interface and only the download will get to a Private interface. The main difference from Simple Queues is that the Queue tree is not ordered - all traffic passes it together.

### Configuration example

In the following example, we will mark all the packets coming from preconfigured *in-interface-list=LAN* and will limit the traffic with a queue tree based on these packet marks.

Let's create a firewall address-list:

```ros
[admin@MikroTik] > /ip/firewall/address-list
add address=www.youtube.com list=Youtube
[admin@MikroTik] > ip firewall address-list print
Flags: X - disabled, D - dynamic 
 #   LIST                                                       ADDRESS                                                                        CREATION-TIME        TIMEOUT             
 0   Youtube                                                    www.youtube.com                                                                2019-10-17 14:47:11
 1 D ;;; www.youtube.com
     Youtube                                                    216.58.211.14                                                                  2019-10-17 14:47:11
 2 D ;;; www.youtube.com
     Youtube                                                    216.58.207.238                                                                 2019-10-17 14:47:11
 3 D ;;; www.youtube.com
     Youtube                                                    216.58.207.206                                                                 2019-10-17 14:47:11
 4 D ;;; www.youtube.com
     Youtube                                                    172.217.21.174                                                                 2019-10-17 14:47:11
 5 D ;;; www.youtube.com
     Youtube                                                    216.58.211.142                                                                 2019-10-17 14:47:11
 6 D ;;; www.youtube.com
     Youtube                                                    172.217.22.174                                                                 2019-10-17 14:47:21
 7 D ;;; www.youtube.com
     Youtube                                                    172.217.21.142                                                                 2019-10-17 14:52:21

```

Mark packets with firewall mangle facility:

```ros
[admin@MikroTik] > /ip/firewall/mangle
add action=mark-packet chain=forward dst-address-list=Youtube in-interface-list=LAN new-packet-mark=pmark-Youtube passthrough=yes
```

Configure the queue tree based on previously marked packets:

```ros
[admin@MikroTik] /queue/tree
add max-limit=5M name=Limiting-Youtube packet-mark=pmark-Youtube parent=global
```

Check Queue tree stats to be sure traffic is matched:

```ros
[admin@MikroTik] > queue tree print stats
Flags: X - disabled, I - invalid 
 0   name="Limiting-Youtube" parent=global packet-mark=pmark-Youtube rate=0 packet-rate=0 queued-bytes=0 queued-packets=0 bytes=67887 packets=355 dropped=0 
```

## Queue Types

**Sub-menu:** `/queue/type`

This sub-menu lists by default created queue types and allows the addition of new user-specific ones.

By default, RouterOS creates the following pre-defined queue types:

```ros
[admin@MikroTik] > /queue/type/print
Flags: * - default 
 0 * name="default" kind=pfifo pfifo-limit=50 

 1 * name="ethernet-default" kind=pfifo pfifo-limit=50 

 2 * name="wireless-default" kind=sfq sfq-perturb=5 sfq-allot=1514 

 3 * name="synchronous-default" kind=red red-limit=60 red-min-threshold=10 red-max-threshold=50 red-burst=20 red-avg-packet=1000 

 4 * name="hotspot-default" kind=sfq sfq-perturb=5 sfq-allot=1514 

 5 * name="pcq-upload-default" kind=pcq pcq-rate=0 pcq-limit=50KiB pcq-classifier=src-address pcq-total-limit=2000KiB pcq-burst-rate=0 pcq-burst-threshold=0 pcq-burst-time=10s pcq-src-address-mask=32 
     pcq-dst-address-mask=32 pcq-src-address6-mask=128 pcq-dst-address6-mask=128 

 6 * name="pcq-download-default" kind=pcq pcq-rate=0 pcq-limit=50KiB pcq-classifier=dst-address pcq-total-limit=2000KiB pcq-burst-rate=0 pcq-burst-threshold=0 pcq-burst-time=10s pcq-src-address-mask=32 
     pcq-dst-address-mask=32 pcq-src-address6-mask=128 pcq-dst-address6-mask=128 

 7 * name="only-hardware-queue" kind=none 

 8 * name="multi-queue-ethernet-default" kind=mq-pfifo mq-pfifo-limit=50 

 9 * name="default-small" kind=pfifo pfifo-limit=10
```

All MikroTik products have the default queue type "**only-hardware-queue"** with "kind=none". "only-hardware-queue" leaves the interface with only a hardware transmit descriptor ring buffer which acts as a queue in itself. Usually, at least 100 packets can be queued for transmit in the transmit descriptor ring buffer. Transmit descriptor ring buffer size and the number of packets that can be queued in it vary for different types of ethernet MACs. Having no software queue is especially beneficial on SMP systems because it removes the requirement to synchronize access to it from different CPUs/cores which is resource-intensive. Having the possibility to set "only-hardware-queue" requires support in an ethernet driver so it is available only for some ethernet interfaces mostly found on RouterBOARDs.

A **"multi-queue-ethernet-default"** can be beneficial on SMP systems with ethernet interfaces that have support for multiple transmit queues and have Linux driver support for multiple transmit queues. By having one software queue for each hardware queue there might be less time spent on synchronizing access to them.

:::warning
The improvement from only-hardware-queue and multi-queue-ethernet-default is present only when there is no `/queue/tree` entry with a particular interface as a parent.

:::

### Kinds

Queue kinds are packet processing algorithms. Kind describes which packet will be transmitted next in the line. RouterOS supports the following Queueing kinds:

- FIFO (BFIFO, PFIFO, MQ PFIFO)
- RED
- SFQ
- PCQ

#### FIFO

These kinds are based on the FIFO algorithm (First-In-First-Out). The difference between **PFIFO** and **BFIFO** is that one is measured in packets and the other one in bytes. These queues use **pfifo-limit** and **bfifo-limit** parameters.

Every packet that cannot be enqueued (if the queue is full) is dropped. Large queue sizes can increase latency but utilize the channel better.

**MQ-PFIFO** is *pfifo* with support for multiple transmit queues. This queue is beneficial on SMP systems with ethernet interfaces that have support for multiple transmit queues and have Linux driver support for multiple transmit queues (mostly on x86 platforms). This kind uses the **mq-pfifo-limit** parameter.

#### RED

Random Early Drop is a queuing mechanism that tries to avoid network congestion by controlling the average queue size. The average queue size is compared to two thresholds: a minimum (min<sub>th</sub>) and a maximum (max<sub>th</sub>) threshold. If the average queue size (avg<sub>q</sub>) is less than the minimum threshold, no packets are dropped. When the average queue size is greater than the maximum threshold, all incoming packets are dropped. But if the average queue size is between the minimum and maximum thresholds, packets are randomly dropped with probability P<sub>d</sub>, where probability is exactly a function of the average queue size: P<sub>d</sub> = P<sub>max</sub>(avg<sub>q</sub> – min<sub>th</sub>)/ (max<sub>th</sub> - min<sub>th</sub>). If the average queue grows, the probability of dropping incoming packets grows too. P<sub>max</sub> is a ratio, which can adjust the packet discarding probability abruptness, (the simplest case P<sub>max</sub> can be equal to one). The 8.2 diagram shows the packet drop probability in the RED algorithm.

![](/img/70b89eafe9395bb5.webp)

#### SFQ

Stochastic Fairness Queuing (SFQ) is ensured by hashing and round-robin algorithms. SFQ is called "Stochastic" because it does not really allocate a queue for each flow; it has an algorithm that divides traffic over a limited number of queues (1024) using a hashing algorithm.

Traffic flow may be uniquely identified by 4 options (*src-address, dst-address, src-port,* and *dst-port*), so these parameters are used by the SFQ hashing algorithm to classify packets into one of 1024 possible sub-streams. Then the round-robin algorithm will start to distribute available bandwidth to all sub-streams, on each round giving **sfq-allot** bytes of traffic. The whole SFQ queue can contain 128 packets and there are 1024 sub-streams available. The 8.3 diagram shows the SFQ operation:

![](/img/d7a57b8def263041.webp)

#### PCQ

The PCQ algorithm is very simple - at first, it uses selected classifiers to distinguish one sub-stream from another, then applies individual FIFO queue size and limitation on every sub-stream, then groups all sub-streams together and applies global queue size and limitation.

PCQ parameters:

- **pcq-classifier** (dst-address | dst-port | src-address | src-port; default: "") : Selection of sub-stream identifiers.
- **pcq-rate** (number): Maximal available data rate of each sub-stream.
- **pcq-limit** (number): Queue size of a single sub-stream (in KiB).
- **pcq-total-limit** (number): Maximum amount of queued data in all sub-streams (in KiB).

 It is possible to assign a speed limitation to sub-streams with the **pcq-rate** option. If "pcq-rate=0", sub-streams will divide available traffic equally.

![](/img/9063cae055390196.webp)

For example, instead of having 100 queues with 1000kbps limitation for download, we can have one PCQ queue with 100 sub-streams.

PCQ has a burst implementation identical to Simple Queues and Queue Tree:

- **pcq-burst-rate** (number): Maximal upload/download data rate which can be reached while the burst for substream is allowed.
- **pcq-burst-threshold** (number): This is the value of the burst on/off switch.
- **pcq-burst-time** (time): A period of time (in seconds) over which the average data rate is calculated. (This is NOT the time of the actual burst).

PCQ also allows using different-sized IPv4 and IPv6 networks as sub-stream identifiers. Before it was locked to a single IP address. This is done mainly for IPv6 as customers from an ISP point of view will be represented by a /64 network, but devices in the customer's network will be /128. PCQ can be used for both of these scenarios and more. PCQ parameters:

- **pcq-dst-address-mask** (number): the size of the IPv4 network that will be used as a dst-address sub-stream identifier.
- **pcq-src-address-mask** (number): the size of the IPv4 network that will be used as an src-address sub-stream identifier.
- **pcq-dst-address6-mask** (number): the size of the IPv6 network that will be used as a dst-address sub-stream identifier.
- **pcq-src-address6-mask** (number): the size of the IPv6 network that will be used as an src-address sub-stream identifier.

:::info
The following queue kinds CoDel, FQ-Codel, and CAKE available since RouterOS version 7.1beta3.

:::

#### CoDel

CoDel (Controlled-Delay Active Queue Management) algorithm uses the local minimum queue as a measure of the persistent queue; similarly, it uses a minimum delay parameter as a measure of the standing queue delay. Queue size is calculated using packet residence time in the queue.

**Properties**

| **Property** | **Description** |
| :-- | :-- |
| **codel-ce-threshold** (*default*: ) | Marks packets above a configured threshold with ECN. |
| **codel-ecn** (*default*: **no**) | An option is used to mark packets instead of dropping them. |
| **codel-interval** (*default*: **100ms**) | Interval should be set on the order of the worst-case RTT through the bottleneck, giving endpoints sufficient time to react. |
| **codel-limit** (*default*: **1000**) | Queue limit. When the limit is reached, incoming packets are dropped. |
| **codel-target** (*default*: **5ms**) | Represents an acceptable minimum persistent queue delay. |

#### FQ-Codel

CoDel - Fair Queuing (FQ) with Controlled Delay (CoDel) uses a randomly determined model to classify incoming packets into different flows and is used to provide a fair share of the bandwidth to all the flows using the queue. Each flow is managed using the CoDel queuing discipline which internally uses a FIFO algorithm.

**Properties**

| **Property** | **Description** |
| :-- | :-- |
| **fq-codel-ce-threshold** (*default*: ) | Marks packets above a configured threshold with ECN. |
| **fq-codel-ecn** (*default*: **yes**) | An option is used to mark packets instead of dropping them. |
| **fq-codel-flows** (default: **1024**) | The number of flows into which the incoming packets are classified. |
| **fq-codel-interval** (*default*: **100ms**) | Interval should be set on the order of the worst-case RTT through the bottleneck giving endpoints sufficient time to react. |
| **fq-codel-limit** (*default*: **10240**) | Queue limit. When the limit is reached, incoming packets are dropped. |
| **fq-codel-memlimit** (default: **32.0MiB**) | The total number of bytes that can be queued in this FQ-CoDel instance. Will be enforced from the *fq-codel-limit* parameter. |
| **fq-codel-quantum** (*default*: **1514**) | The number of bytes used as 'deficit' in the fair queuing algorithm. Default (1514 bytes) corresponds to the Ethernet MTU plus the hardware header length of 14 bytes. |
| **fq-codel-target** (*default*: **5ms**) | Represents an acceptable minimum persistent queue delay. |

#### CAKE

CAKE - Common Applications Kept Enhanced (CAKE), implemented as a *queue discipline* (qdisc) for the Linux kernel, uses COBALT (AQM algorithm combining Codel and BLUE) and a variant of DRR++ for flow isolation. In other words, Cake’s fundamental design goal is user-friendliness. All settings are optional; the default settings are chosen to be practical in most common deployments. In most cases, the configuration requires only a bandwidth parameter to get useful results.

**Properties**

| **Property** | **Description** |
| :-- | :-- |
| **cake-ack-filter** *(default:* **none** ) |  |
| **cake-atm** *(default:* ) | Compensates for ATM cell framing, which is normally found on ADSL links. |
| **cake-autorate-ingress** *(yes/no, default:* ) | Automatic capacity estimation based on traffic arriving at this qdisc. This is most likely to be useful with cellular links, which tend to change quality randomly.  The Bandwidth Limit parameter can be used in conjunction with it to specify an initial estimate. The shaper will periodically be set to a bandwidth slightly below the estimated rate.  This estimator cannot estimate the bandwidth of links downstream of itself. |
| **cake-bandwidth** *(default:* ) | Sets the shaper bandwidth. |
| **cake-diffserv** *(default:* **diffserv3**) | CAKE can divide traffic into "tins" based on the Diffserv field: <br/><ul><li><strong>diffserv4</strong> Provides a general-purpose Diffserv implementation with four tins: Bulk (CS1), 6.25% threshold, generally low priority. Best Effort (general), 100% threshold. Video (AF4x, AF3x, CS3, AF2x, CS2, TOS4, TOS1), 50% threshold. Voice (CS7, CS6, EF, VA, CS5, CS4), 25% threshold.</li><li><strong>diffserv3 </strong>(default) Provides a simple, general-purpose Diffserv implementation with three tins: Bulk (CS1), 6.25% threshold, generally low priority. Best Effort (general), 100% threshold. Voice (CS7, CS6, EF, VA, TOS4), 25% threshold, reduced Codel interval.</li></ul> |
| **cake-flowmode** *(dsthost/dual-dsthost/dual-srchost/flowblind/flows/hosts/srchost/triple-isolate, default:* **triple-isolate**) | <ul><li><strong>flowblind</strong> - Disables flow isolation; all traffic passes through a single queue for each tin.</li><li><strong>srchost</strong> - Flows are defined only by source address. </li><li><strong>dsthost</strong> Flows are defined only by destination address. </li><li><strong>hosts</strong> - Flows are defined by source-destination host pairs. This is host isolation, rather than flow isolation.</li><li><strong>flows</strong> - Flows are defined by the entire 5-tuple of source address, a destination address, transport protocol, source port, and destination port. This is the type of flow isolation performed by SFQ and fq_codel.</li><li><strong>dual-srchost</strong> Flows are defined by the 5-tuple, and fairness is applied first over source addresses, then over individual flows. Good for use on egress traffic from a LAN to the internet, where it'll prevent any LAN host from monopolizing the uplink, regardless of the number of flows they use.</li><li><strong>dual-dsthost</strong> Flows are defined by the 5-tuple, and fairness is applied first over destination addresses, then over individual flows. Good for use on ingress traffic to a LAN from the internet, where it'll prevent any LAN host from monopolizing the downlink, regardless of the number of flows they use.</li><li><strong>triple-isolate </strong>- Flows are defined by the 5-tuple, and fairness is applied over source <em>and</em> destination addresses intelligently (ie. not merely by host-pairs), and also over individual flows.</li><li><strong>nat</strong> Instructs Cake to perform a NAT lookup before applying flow-isolation rules, to determine the true addresses and port numbers of the packet, to improve fairness between hosts "inside" the NAT. This has no practical effect in "flowblind" or "flows" modes, or if NAT is performed on a different host.</li><li><strong>nonat </strong>(default) Cake will not perform a NAT lookup. Flow isolation will be performed using the addresses and port numbers directly visible to the interface Cake is attached to.</li></ul> |
| **cake-memlimit** *(default:* ) | Limit the memory consumed by Cake to LIMIT bytes. By default, the limit is calculated based on the bandwidth and RTT settings. |
| **cake-mpu** *( -64 ... 256, default:* ) | Rounds each packet (including overhead) up to a minimum length BYTES. |
| **cake-nat** *(default:* **no)** | Instructs Cake to perform a NAT lookup before applying a flow-isolation rule. |
| **cake-overhead** *( -64 ... 256, default:* ) | Adds BYTES to the size of each packet. BYTES may be negative. |
| **cake-overhead-scheme** *(default:* ) |  |
| **cake-rtt** *(default:* **100ms** ) | Manually specify an RTT. The default 100ms is suitable for most Internet traffic. |
| **cake-rtt-scheme** *(datacentre/internet/interplanetary/lan/metro/none/oceanic/regional/satellite, default:* ) | <ul><li><strong>datacentre</strong> - For extremely high-performance 10GigE+ networks only. Equivalent to <strong>RTT 100us.</strong></li><li><strong>lan</strong> - For pure Ethernet (not Wi-Fi) networks, at home or in the office. Don't use this when shaping for an Internet access link. Equivalent to <strong>RTT 1ms.</strong></li><li><strong>metro</strong> - For traffic mostly within a single city. Equivalent to <strong>RTT</strong><strong>10ms.</strong><strong>regional</strong> For traffic mostly within a European-sized country. Equivalent to <strong>RTT 30ms.</strong></li><li><strong>internet </strong>(default) This is suitable for most Internet traffic. Equivalent to <strong>RTT 100ms.</strong></li><li><strong>oceanic</strong> - For Internet traffic with generally above-average latency, such as that suffered by Australasian residents. Equivalent to <strong>RTT 300ms.</strong></li><li><strong>satellite</strong> - For traffic via geostationary satellites. Equivalent to <strong>RTT</strong><strong>1000ms.</strong></li><li><strong>interplanetary</strong> - So named because Jupiter is about 1 light-hour from Earth. Use this to (almost) completely disable AQM actions. Equivalent to <strong>RTT 3600s.</strong></li></ul> |
| **cake-wash** *(default:* **no** ) | Apply the wash option to clear all extra DiffServ (but not ECN bits), after priority queuing has taken place. |

## Interface Queue

**Sub-menu:** `/queue/interface`

Before sending data over an interface, it is processed by the queue. This sub-menu lists all available interfaces in RouterOS and allows changing queue type for a particular interface. The list is generated automatically.

```ros
[admin@MikroTik] > /queue/interface/print
Columns: INTERFACE, QUEUE, ACTIVE-QUEUE
# INTERFACE QUEUE ACTIVE-QUEUE
0 ether1 only-hardware-queue only-hardware-queue
1 ether2 only-hardware-queue only-hardware-queue
2 ether3 only-hardware-queue only-hardware-queue
3 ether4 only-hardware-queue only-hardware-queue
4 ether5 only-hardware-queue only-hardware-queue
5 ether6 only-hardware-queue only-hardware-queue
6 ether7 only-hardware-queue only-hardware-queue
7 ether8 only-hardware-queue only-hardware-queue
8 ether9 only-hardware-queue only-hardware-queue
9 ether10 only-hardware-queue only-hardware-queue
10 sfp-sfpplus1 only-hardware-queue only-hardware-queue
11 wlan1 wireless-default wireless-default
12 wlan2 wireless-default wireless-default 
```

## Queue load visualization in GUI

In Winbox and Webfig, a green, yellow, or red icon visualizes each Simple and Tree queue usage based on max-limit.

|  |  |
| :-- | :-- |
| ![](/img/1f52670cd4d93071.png)  | 0% - 50% of max-limit used |
| ![](/img/f8e7c3da41d98ac0.png)  | >50% - 75% of max-limit used |
| ![](/img/30756a75a5193bf3.png)  | >75% - 100% of max-limit used |
