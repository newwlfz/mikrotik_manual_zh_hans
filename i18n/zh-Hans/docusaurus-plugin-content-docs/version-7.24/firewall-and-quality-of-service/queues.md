---
title: "队列"
description: "本页介绍 MikroTik RouterOS 的队列与带宽管理，涵盖 HTB、PCQ、突发行为以及用于流量整形的队列类型。说明如何使用 `/queue/simple` 和 `/queue/tree` 配置简单队列和高级队列，并详细介绍限速原理、CIR/MIR 的定义，以及有关队列顺序和目标匹配的注意事项。"
tags:
  - 'queues'
  - 'htb'
  - 'qos'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/queues
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:43:16.703Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "队列"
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

*global-total* HTB 队列对应的选项如下：

- **total-queue** (*SOMETHING/SOMETHING*): corresponds to **queue**.
- **total-limit-at** (*NUMBER/NUMBER*): corresponds to **limit-at**.
- **total-max-limit** (*NUMBER/NUMBER*): corresponds to **max-limit**.
- **total-burst-limit** (*NUMBER/NUMBER*): corresponds to **burst-limit**.
- **total-burst-time** (*TIME/TIME*): corresponds to **burst-time**.
- **total-burst-threshold** (*NUMBER/NUMBER*): corresponds to **burst-threshold**.

建议遵循以下做法：

各子队列的 limit-at 之和必须小于或等于父队列的 max-limit。每个子队列的 max-limit 必须小于父队列的 max-limit。这样可为其他子队列保留一部分流量，使其无需与其他子队列争抢即可获得流量。

#### 统计信息 {#statistics}

- **rate** (read-only/read-only)：队列的平均通过速率，单位为字节每秒。
- **packet-rate** (read-only/read-only)：队列的平均通过速率，单位为数据包每秒。
- **bytes** (read-only/read-only)：该队列已处理的字节数。
- **packets** (read-only/read-only)：该队列已处理的数据包数。
- **queued-bytes** (read-only/read-only)：队列中等待的字节数。
- **queued-packets** (read-only/read-only)：队列中等待的数据包数。
- **dropped** (read-only/read-only)：已丢弃的数据包数。
- **borrows** (read-only/read-only)：以超过 “limit-at” 值通过队列的数据包（这些数据包未被使用，并从其他队列中取走）。
- **lends** (read-only/read-only)：以低于 “limit-at” 值通过队列的数据包；若该队列为父队列，则为所有子队列借用数据包之和。
- **pcq-queues** (read-only/read-only)：PCQ 子流数量（当队列类型为 PCQ 时）。

以及 *global-total* HTB 队列的对应选项：

- **total-rate** (read-only)：对应 *rate*。
- **total-packet-rate** (read-only)：对应 *packet-rate*。
- **total-bytes** (read-only)：对应 *bytes*。
- **total-packets** (read-only)：对应 *packets*。
- **total-queued-bytes** (read-only)：对应 *queued-bytes*。
- **total-queued-packets** (read-only)：对应 *queued-packets*。
- **total-dropped** (read-only)：对应 *dropped*。
- **total-lends** (read-only)：对应 *lends*。
- **total-borrows** (read-only)：对应 *borrows*。
- **total-pcq-queues** (read-only)：对应 *pcq-queues*。

### 配置示例 {#configuration-example}

在以下示例中，有一台 SOHO 设备，连接了 PC 和服务器两台设备。

![](/img/df7f01e5e41c5241.jpg)

此场景中，ISP 提供了 15 Mbps 的可用连接。为确保服务器获得足够的流量，需配置一个带 *limit-at* 参数的简单队列，以保证服务器获得 5 Mbps：

```ros
/queue/simple
add limit-at=5M/5M max-limit=15M/15M name=queue1 target=192.168.88.251/32
```

以上即为全部配置。无论其他流量如何，服务器的流量速率都将保持在 5 Mbps。如果使用默认配置，请确保针对此特定流量禁用 FastTrack 规则，否则流量会绕过 Simple Queues，导致队列无法生效。

## 队列树 {#queue-tree}

**子菜单：** `/queue/tree`

队列树只会在其中一个 HTB 中创建单向队列。它也是在独立接口上添加队列的唯一方式。这样可以简化 Mangle 配置：无需为下载和上传分别设置标记，只有上传流量会进入公网接口，只有下载流量会进入私网接口。与简单队列的主要区别在于，队列树不进行排序，所有流量会一并通过它。

### 配置示例 {#configuration-example-1}

在以下示例中，将标记所有来自预配置 *in-interface-list=LAN* 的数据包，并使用基于这些数据包标记的队列树限制流量。

创建防火墙 address-list：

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

使用防火墙 mangle 功能标记数据包：

```ros
[admin@MikroTik] > /ip/firewall/mangle
add action=mark-packet chain=forward dst-address-list=Youtube in-interface-list=LAN new-packet-mark=pmark-Youtube passthrough=yes
```

基于先前标记的数据包配置队列树：

```ros
[admin@MikroTik] /queue/tree
add max-limit=5M name=Limiting-Youtube packet-mark=pmark-Youtube parent=global
```

检查 Queue tree 统计信息，确保流量已匹配：

```ros
[admin@MikroTik] > queue tree print stats
Flags: X - disabled, I - invalid 
 0   name="Limiting-Youtube" parent=global packet-mark=pmark-Youtube rate=0 packet-rate=0 queued-bytes=0 queued-packets=0 bytes=67887 packets=355 dropped=0 
```

## 队列类型 {#queue-types}

**子菜单：** `/queue/type`

该子菜单列出默认创建的队列类型，并允许添加新的用户自定义队列类型。

默认情况下，RouterOS 会创建以下预定义队列类型：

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

所有 MikroTik 产品均具有默认队列类型 "**only-hardware-queue"**，并带有 "kind=none"。"only-hardware-queue" 使接口仅保留一个硬件发送描述符环形缓冲区，该缓冲区本身即充当队列。通常，发送描述符环形缓冲区中至少可将 100 个数据包排队等待发送。发送描述符环形缓冲区的大小以及可在其中排队的数据包数量因以太网 MAC 类型而异。在 SMP 系统上，没有软件队列尤其有利，因为这样就无需同步不同 CPU/核心对它的访问，而这是资源消耗很大的操作。要设置 "only-hardware-queue"，需要以太网驱动提供支持，因此该队列类型仅适用于某些以太网接口，这些接口大多位于 RouterBOARD 上。

在 SMP 系统上，如果以太网接口支持多个发送队列，并且 Linux 驱动也支持多个发送队列，那么 **"multi-queue-ethernet-default"** 可能是有益的。通过为每个硬件队列设置一个软件队列，用于同步访问它们的时间可能会减少。

:::warning
仅当不存在以特定接口为父级的 `/queue/tree` 条目时，only-hardware-queue 和 multi-queue-ethernet-default 带来的改进才会生效。
:::

### Kinds

队列类型是数据包处理算法。类型决定队列中下一个传输哪个数据包。RouterOS 支持以下队列类型：

- FIFO（BFIFO、PFIFO、MQ PFIFO）
- RED
- SFQ
- PCQ

#### FIFO

这些类型基于 FIFO 算法（先进先出）。**PFIFO** 与 **BFIFO** 的区别在于，前者以数据包为单位计量，后者以字节为单位计量。这些队列使用 **pfifo-limit** 和 **bfifo-limit** 参数。

每个无法入队的数据包（队列已满时）都会被丢弃。较大的队列会增加延迟，但能更好地利用信道。

**MQ-PFIFO** 是支持多个发送队列的 *pfifo*。在具有支持多个发送队列的以太网接口、并且 Linux 驱动程序支持多个发送队列的 SMP 系统上，这种队列很有优势（主要在 x86 平台上）。该类型使用 **mq-pfifo-limit** 参数。

#### RED

随机早期丢弃（Random Early Drop，RED）是一种队列机制，它试图通过控制平均队列长度来避免网络拥塞。平均队列长度与两个阈值进行比较：最小阈值（min<sub>th</sub>）和最大阈值（max<sub>th</sub>）。如果平均队列长度（avg<sub>q</sub>）小于最小阈值，则不丢弃任何数据包。当平均队列长度大于最大阈值时，所有进入的数据包都会被丢弃。但如果平均队列长度介于最小阈值和最大阈值之间，则按概率 P<sub>d</sub> 随机丢弃数据包，其中该概率恰好是平均队列长度的函数：P<sub>d</sub> = P<sub>max</sub>(avg<sub>q</sub> – min<sub>th</sub>)/ (max<sub>th</sub> - min<sub>th</sub>)。如果平均队列增长，丢弃进入数据包的概率也随之增长。P<sub>max</sub> 是一个比例，可以调节丢弃数据包概率的陡峭程度（最简单的情况下 P<sub>max</sub> 可以等于 1）。图 8.2 展示了 RED 算法中的数据包丢弃概率。

![](/img/70b89eafe9395bb5.webp)

#### SFQ

随机公平队列（Stochastic Fairness Queuing，SFQ）通过哈希和轮询算法来保证。SFQ 之所以称为“随机（Stochastic）”，是因为它并非真正为每个流分配一个队列；它有一个算法，使用哈希算法将流量划分到有限数量的队列（1024 个）中。

流量可以通过 4 个选项（*src-address、dst-address、src-port* 和 *dst-port*）唯一标识，因此 SFQ 哈希算法使用这些参数将数据包归类到 1024 个可能的子流之一。然后，轮询算法开始将可用带宽分配给所有子流，每轮分配 **sfq-allot** 字节的流量。整个 SFQ 队列可容纳 128 个数据包，并且有 1024 个子流可用。图 8.3 展示了 SFQ 的工作过程：

![](/img/d7a57b8def263041.webp)

#### PCQ

PCQ 算法非常简单：首先，它使用选定的分类器区分各个子流，然后对每个子流应用各自的 FIFO 队列大小和限制，最后将所有子流合并为一组，并应用全局队列大小和限制。

PCQ 参数：

- **pcq-classifier**（dst-address | dst-port | src-address | src-port；默认：""）：用于选择子流标识符。
- **pcq-rate**（number）：每个子流的最大可用数据速率。
- **pcq-limit**（number）：单个子流的队列大小（单位：KiB）。
- **pcq-total-limit**（number）：所有子流中排队数据的最大总量（单位：KiB）。

 可通过 **pcq-rate** 选项为子流设置速度限制。如果“pcq-rate=0”，子流将平均分配可用流量。

![](/img/9063cae055390196.webp)

例如，与其使用 100 个限速 1000kbps 的下载队列，不如使用一个包含 100 个子流的 PCQ 队列。

PCQ 的突发（burst）实现与 Simple Queues 和 Queue Tree 完全相同：

- **pcq-burst-rate** (number): Maximal upload/download data rate which can be reached while the burst for substream is allowed.
- **pcq-burst-threshold** (number): This is the value of the burst on/off switch.
- **pcq-burst-time** (time): A period of time (in seconds) over which the average data rate is calculated. (This is NOT the time of the actual burst).

PCQ 还允许将不同大小的 IPv4 和 IPv6 网络用作子流标识符。在此之前，它只能锁定到单个 IP 地址。这样做主要针对 IPv6：从 ISP 的角度看，客户以 /64 网络表示，而客户网络中的设备则为 /128。PCQ 可用于这两种场景以及更多场景。PCQ 参数：

- **pcq-dst-address-mask**（数字）：将用作 dst-address 子流标识符的 IPv4 网络大小。
- **pcq-src-address-mask**（数字）：将用作 src-address 子流标识符的 IPv4 网络大小。
- **pcq-dst-address6-mask**（数字）：将用作 dst-address 子流标识符的 IPv6 网络大小。
- **pcq-src-address6-mask**（数字）：将用作 src-address 子流标识符的 IPv6 网络大小。

:::info
以下队列类型 CoDel、FQ-Codel 和 CAKE 自 RouterOS 7.1beta3 版本起可用。
:::

#### CoDel

CoDel（Controlled-Delay Active Queue Management，受控延迟主动队列管理）算法使用本地最小队列作为持续队列的度量；类似地，它使用最小延迟参数作为排队延迟的度量。队列大小根据数据包在队列中的驻留时间计算。

**Properties**

| **属性** | **说明** |
| :-- | :-- |
| **codel-ce-threshold**（*默认*：） | 使用 ECN 标记超过配置阈值的数据包。 |
| **codel-ecn**（*默认*：**no**） | 该选项用于标记数据包，而不是丢弃它们。 |
| **codel-interval**（*默认*：**100ms**） | 该间隔应设置为与通过瓶颈的最坏情况 RTT 同一量级，以便端点有足够时间响应。 |
| **codel-limit**（*默认*：**1000**） | 队列限制。达到该限制时，入站数据包会被丢弃。 |
| **codel-target**（*默认*：**5ms**） | 表示可接受的最小持续队列延迟。 |

#### FQ-Codel

CoDel - 带受控延迟（CoDel）的公平队列（FQ）使用随机确定的模型将入站数据包分类到不同的流中，并为使用该队列的所有流提供公平的带宽份额。每条流都通过 CoDel 队列规则管理，该规则内部使用 FIFO 算法。

**Properties**

| **属性** | **说明** |
| :-- | :-- |
| **fq-codel-ce-threshold** (*default*: ) | 使用 ECN 标记超过配置阈值的数据包。 |
| **fq-codel-ecn** (*default*: **yes**) | 该选项用于标记数据包而不是丢弃它们。 |
| **fq-codel-flows** (default: **1024**) | 入站数据包被分类到的流数量。 |
| **fq-codel-interval** (*default*: **100ms**) | 间隔应按通过瓶颈的最坏情况 RTT 量级设置，使端点有足够时间做出反应。 |
| **fq-codel-limit** (*default*: **10240**) | 队列上限。达到上限时，入站数据包将被丢弃。 |
| **fq-codel-memlimit** (default: **32.0MiB**) | 此 FQ-CoDel 实例中可排队的字节总数。该限制由 *fq-codel-limit* 参数强制执行。 |
| **fq-codel-quantum** (*default*: **1514**) | 公平队列算法中用作“赤字”的字节数。默认值（1514 字节）对应以太网 MTU 加上 14 字节的硬件头长度。 |
| **fq-codel-target** (*default*: **5ms**) | 表示可接受的最小持续队列延迟。 |

#### CAKE

CAKE - 常用应用增强（Common Applications Kept Enhanced，CAKE）作为 Linux 内核的*队列规则*（qdisc）实现，使用 COBALT（结合 Codel 和 BLUE 的 AQM 算法）以及 DRR++ 的变体进行流隔离。换言之，Cake 的根本设计目标是用户友好。所有设置均为可选项；默认设置经过挑选，适用于大多数常见部署。在多数情况下，只需配置带宽参数即可获得有用的结果。

**Properties**

| **属性** | **说明** |
| :-- | :-- |
| **cake-ack-filter** *(default:* **none** ) |  |
| **cake-atm** *(default:* ) | 补偿 ATM 信元成帧开销，该开销通常见于 ADSL 链路。 |
| **cake-autorate-ingress** *(yes/no, default:* ) | 基于到达此 qdisc 的流量自动估算容量。这在蜂窝链路上最可能有用，因为蜂窝链路的质量往往随机变化。可结合 Bandwidth Limit 参数使用，以指定初始估算值。整形器会定期设置为略低于估算速率的带宽。此估算器无法估算其自身下游链路的带宽。 |
| **cake-bandwidth** *(default:* ) | 设置整形器带宽。 |
| **cake-diffserv** *(default:* **diffserv3**) | CAKE 可根据 Diffserv 字段将流量划分到不同的“tin”中： <br/><ul><li><strong>diffserv4</strong> 提供通用的 Diffserv 实现，包含四个 tin：Bulk（CS1），阈值 6.25%，通常为低优先级。Best Effort（通用），阈值 100%。Video（AF4x、AF3x、CS3、AF2x、CS2、TOS4、TOS1），阈值 50%。Voice（CS7、CS6、EF、VA、CS5、CS4），阈值 25%。</li><li><strong>diffserv3 </strong>（默认）提供简单的通用 Diffserv 实现，包含三个 tin：Bulk（CS1），阈值 6.25%，通常为低优先级。Best Effort（通用），阈值 100%。Voice（CS7、CS6、EF、VA、TOS4），阈值 25%，缩短的 Codel 间隔。</li></ul> |
| **cake-flowmode** *(dsthost/dual-dsthost/dual-srchost/flowblind/flows/hosts/srchost/triple-isolate, default:* **triple-isolate**) | <ul><li><strong>flowblind</strong> - 禁用流隔离；所有流量都经过每个 tin 的单一队列。</li><li><strong>srchost</strong> - 仅按源地址定义流。 </li><li><strong>dsthost</strong> 仅按目的地址定义流。 </li><li><strong>hosts</strong> - 按源-目的主机对定义流。这是主机隔离，而不是流隔离。</li><li><strong>flows</strong> - 按源地址、目的地址、传输协议、源端口和目的端口组成的完整 5 元组定义流。这是 SFQ 和 fq_codel 所执行的流隔离类型。</li><li><strong>dual-srchost</strong> 按 5 元组定义流，并首先在源地址之间、然后在各条流之间应用公平性。适用于从 LAN 到互联网的出站流量，可防止任何 LAN 主机独占上行链路，无论其使用多少条流。</li><li><strong>dual-dsthost</strong> 按 5 元组定义流，并首先在目的地址之间、然后在各条流之间应用公平性。适用于从互联网到 LAN 的入站流量，可防止任何 LAN 主机独占下行链路，无论其使用多少条流。</li><li><strong>triple-isolate </strong> - 按 5 元组定义流，并智能地在源<em>和</em>目的地址之间（即不只是主机对之间）以及各条流之间应用公平性。</li><li><strong>nat</strong> 指示 Cake 在应用流隔离规则之前执行 NAT 查找，以确定数据包的真实地址和端口号，从而改善 NAT“内部”主机之间的公平性。在“flowblind”或“flows”模式下，或在其他主机上执行 NAT 时，此项没有实际效果。</li><li><strong>nonat </strong>（默认）Cake 不执行 NAT 查找。流隔离将使用 Cake 所连接接口直接可见的地址和端口号执行。</li></ul> |
| **cake-memlimit** *(default:* ) | 将 Cake 消耗的内存限制为 LIMIT 字节。默认情况下，该限制根据带宽和 RTT 设置计算。 |
| **cake-mpu** *( -64 ... 256, default:* ) | 将每个数据包（包括开销）向上取整到最小长度 BYTES。 |
| **cake-nat** *(default:* **no)** | 指示 Cake 在应用流隔离规则之前执行 NAT 查找。 |
| **cake-overhead** *( -64 ... 256, default:* ) | 为每个数据包的大小增加 BYTES。BYTES 可以为负值。 |
| **cake-overhead-scheme** *(default:* ) |  |
| **cake-rtt** *(default:* **100ms** ) | 手动指定 RTT。默认的 100ms 适用于大多数互联网流量。 |
| **cake-rtt-scheme** *(datacentre/internet/interplanetary/lan/metro/none/oceanic/regional/satellite, default:* ) | <ul><li><strong>datacentre</strong> - 仅适用于性能极高的 10GigE+ 网络。等效于 <strong>RTT 100us.</strong></li><li><strong>lan</strong> - 适用于家庭或办公室中的纯以太网（非 Wi-Fi）网络。在为互联网接入链路整形时不要使用此项。等效于 <strong>RTT 1ms.</strong></li><li><strong>metro</strong> - 适用于主要在一个城市内的流量。等效于 <strong>RTT</strong><strong>10ms.</strong><strong>regional</strong> 适用于主要在一个欧洲国家范围内的流量。等效于 <strong>RTT 30ms.</strong></li><li><strong>internet </strong>（默认）适用于大多数互联网流量。等效于 <strong>RTT 100ms.</strong></li><li><strong>oceanic</strong> - 适用于延迟通常高于平均水平的互联网流量，例如澳大拉西亚居民所经历的延迟。等效于 <strong>RTT 300ms.</strong></li><li><strong>satellite</strong> - 适用于经地球同步卫星的流量。等效于 <strong>RTT</strong><strong>1000ms.</strong></li><li><strong>interplanetary</strong> - 之所以这样命名，是因为木星距地球约 1 光时。使用此项可（几乎）完全禁用 AQM 操作。等效于 <strong>RTT 3600s.</strong></li></ul> |
| **cake-wash** *(default:* **no** ) | 在优先级排队完成后，应用 wash 选项清除所有额外的 DiffServ（但不包括 ECN 位）。 |

## 接口队列 {#interface-queue}

**子菜单：** `/queue/interface`

数据通过接口发送之前，会先由队列处理。该子菜单列出 RouterOS 中所有可用的接口，并允许更改特定接口的队列类型。该列表会自动生成。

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

## GUI 中的队列负载可视化 {#queue-load-visualization-in-gui}

在 WinBox 和 WebFig 中，绿色、黄色或红色图标会直观显示每个 Simple 和 Tree 队列基于 max-limit 的使用率。

|  |  |
| :-- | :-- |
| ![](/img/1f52670cd4d93071.png)  | 已使用 max-limit 的 0% - 50% |
| ![](/img/f8e7c3da41d98ac0.png)  | 已使用 max-limit 的 >50% - 75% |
| ![](/img/30756a75a5193bf3.png)  | 已使用 max-limit 的 >75% - 100% |
