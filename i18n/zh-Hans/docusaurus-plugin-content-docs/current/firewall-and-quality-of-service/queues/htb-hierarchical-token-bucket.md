---
sidebar_key: "firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket"
sidebar_position: 3
title: "HTB (Hierarchical Token Bucket)"
description: "HTB (Hierarchical Token Bucket) 是 RouterOS 中的一种排队规则，用于限速和突发处理，通过令牌桶算法管理数据速率，并支持可配置的容量和上限。"
tags:
  - 'htb'
  - 'queues'
  - 'bandwidth-control'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

HTB (Hierarchical Token Bucket) 是一种用于速率限制和突发处理的有类队列规则。RouterOS 在[简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)和[队列树](/docs/firewall-and-quality-of-service/queues/queue-tree)中使用修改版的 HTB。本页介绍 RouterOS 所实现的 HTB：队列的令牌桶、两个速率限制、优先级，以及队列结构如何共享速率。

## 队列如何传递数据包 {#how-a-queue-passes-packets}

![HTB diagram with the token bucket, the packet queue and the token rate selection](/img/9a50fc5a9449fae0.webp)

### 令牌桶（图中红色部分） {#token-bucket-red-part-of-the-diagram}

令牌桶算法基于一个类比：桶中的令牌以字节表示，并以特定速率添加。桶本身具有指定容量。如果桶填满至容量，新到达的令牌将被丢弃。

**桶容量 = bucket-size \* max-limit**

`bucket-size` 的取值为 0 到 10 之间的数字，默认值为 `0.1`。

数据包通过队列之前，会检查队列 bucket 在该时刻是否包含足够的令牌。

如果是，则移除（“兑换”）相应数量的令牌，数据包随后通过队列。

如果否，数据包会停留在数据包队列的起始位置，直到有足够数量的令牌可用。

在多级队列结构中，子队列使用的令牌也会计入其父队列。换言之，子队列从父队列借用令牌。

### 数据包队列（图中的蓝色部分） {#packet-queue-blue-part-of-the-diagram}

数据包队列的大小、数据包加入队列的顺序以及数据包何时被丢弃，由以下因素决定：

- 队列所使用的队列类型（`queue`）——参见 [队列类型](/docs/firewall-and-quality-of-service/queues/queue-types)
- 该队列类型的队列大小——参见 [队列大小](/docs/firewall-and-quality-of-service/queues/queue-size)

### 令牌速率选择（图中黑色部分） {#token-rate-selection-black-part-of-the-diagram}

任意给定时间的最大令牌速率等于以下各项中的最高有效值：

- `limit-at`：队列的保证数据速率。
- `max-limit`：队列的最大数据速率。
- `burst-limit`：突发激活时队列的最大数据速率。

`burst-limit` 仅在突发处于允许状态时生效，详情请参阅 [Queue Burst](/docs/firewall-and-quality-of-service/queues/queue-burst)。

当 `limit-at` 为最高值时，会发放额外令牌，以补偿所有未从父队列借用的令牌。

## 桶大小实际应用 {#bucket-size-in-action}

本节中的示例限制往返地址 192.168.88.101 的所有流量。Mangle 规则会标记其数据包。`bridge` 是 LAN 接口，`ether1` 是 WAN 接口，与默认配置中相同：

```ros
/ip/firewall/mangle
add chain=forward action=mark-connection \
    new-connection-mark=pc1_conn connection-mark=no-mark \
    src-address=192.168.88.101
add chain=forward action=mark-connection \
    new-connection-mark=pc1_conn connection-mark=no-mark \
    dst-address=192.168.88.101
add chain=forward action=mark-packet new-packet-mark=pc1_traffic \
    connection-mark=pc1_conn
```

:::note
Mangle 规则不处理 [经 FastTrack 处理](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fasttrack) 的数据包，且默认配置会对已建立的连接进行 FastTrack。不要让队列需要限制的连接进入 FastTrack，详情请参阅 [数据包标记和 FastTrack](/docs/firewall-and-quality-of-service/queues/queue-tree#packet-marks-and-fasttrack)。这适用于本页所有示例。
:::

### 默认队列桶 {#default-queue-bucket}

```ros
/queue/tree
add name=download parent=bridge packet-mark=pc1_traffic max-limit=10M
add name=upload parent=ether1 packet-mark=pc1_traffic max-limit=10M
```

此处 `bucket-size=0.1`，因此桶容量为 0.1 x 10M = 1M。

如果桶已满（即客户端在一段时间内未用满队列容量），则接下来的 1 Mb 流量会以不受限制的速度通过队列。此后，队列以 10 Mbit/s 的速率通过流量。

### 大型队列桶 {#large-queue-bucket}

将两个队列的桶大小都设置为最大值：

```ros
/queue/tree
set download,upload bucket-size=10
```

在这种情况下，`bucket-size=10`，因此桶容量为 10 x 10M = 100M。

如果桶已满，则接下来的 100 Mb 流量将以不受限制的速度通过队列，此外还有 10 Mbit/s 的新令牌。因此可能出现：

- 以 20 Mbit/s 的传输速度持续 10 s。
- 以 30 Mbit/s 的传输速度持续 5 s。
- 以 60 Mbit/s 的传输突发持续 2 s。
- 以 1 Gbit/s 的传输突发持续约 100 ms。

当桶为空时，队列的速率会恢复到 10 Mbit/s。

桶允许通过该队列的流量具有一定的突发性。其行为类似于 [burst](/docs/firewall-and-quality-of-service/queues/queue-burst) 功能，但突发速率没有上限。队列结构会施加此上限。

### 子队列桶较大、父队列桶较小 {#large-child-queue-bucket-small-parent-queue-bucket}

```ros
/queue/tree
remove download,upload
add name=download_parent parent=bridge max-limit=20M
add name=download parent=download_parent packet-mark=pc1_traffic \
    max-limit=10M bucket-size=10
add name=upload_parent parent=ether1 max-limit=20M
add name=upload parent=upload_parent packet-mark=pc1_traffic \
    max-limit=10M bucket-size=10
```

在这种情况下：

- 父队列 `bucket-size=0.1`，桶容量为 0.1 x 20M = 2M
- 子队列 `bucket-size=10`，桶容量为 10 x 10M = 100M

父队列的令牌耗尽速度远快于子队列。子队列向父队列借用令牌，因此整个系统受限于父队列的令牌速率，在本例中为 `max-limit=20M`。该速率会一直维持到子队列的令牌耗尽，随后子队列受限于其自身 10 Mbit/s 的令牌速率。

这样，该队列允许以 20 Mbit/s 的速率突发，最长可持续 10 秒。

## 队列结构 {#queue-structure}

创建 HTB 结构有三个基本步骤：

- **匹配并标记流量** — 对流量进行分类以备后续使用。它由一个或多个匹配参数组成，用于为特定类别选择数据包。
- **创建规则（策略）以标记流量** — 将特定流量类别放入特定队列，并定义对每个类别执行的操作。
- **为特定接口附加策略** — 将策略附加到所有流量（`parent=global`）、特定接口或特定父队列。

HTB 允许创建分层队列结构，并确定队列之间的关系，例如“父-子”或“子-子”。

一个队列只要至少有一个子队列，就会成为**内部**队列。所有没有子队列的队列都是**叶子**队列。叶子队列负责实际的流量消耗，内部队列只负责流量分配。所有叶子队列都按同等方式处理。

在 RouterOS 中，`parent` 属性用于将某个队列指定为另一个队列的子队列。

### 双重限制 {#dual-limitation}

HTB 中的每个队列都有两个速率限制：

- **CIR**（Committed Information Rate，承诺信息速率）– RouterOS 中的 `limit-at`。最坏情况：无论何种情况，该流都能获得这么多流量（假定接口确实能发送这么多数据）。
- **MIR**（Maximal Information Rate，最大信息速率）– RouterOS 中的 `max-limit`。最好情况：如果该队列的父队列有空闲带宽，该流可达到的速率。

换句话说，首先满足所有队列的 `limit-at`（CIR）。只有在这之后，子队列才会尝试从父队列借用所需的数据速率，以达到其 `max-limit`（MIR）。

:::warning
无论何种情况，CIR 都会分配给对应的队列，即使超出了父队列的 `max-limit` 也是如此。本页的示例 4 演示了这一点。
:::

因此，为确保双限制特性的设计用途，请遵循以下规则：

- 所有子队列的承诺速率之和小于或等于父队列可用的流量。

  CIR(parent) ≥ CIR(child1) + ... + CIR(childN)

  如果父队列是主父队列，则 CIR(parent) = MIR(parent)。

- 任一子队列的最大速率小于或等于父队列的最大速率。

  MIR(parent) ≥ MIR(child1) & MIR(parent) ≥ MIR(child2) & ... & MIR(parent) ≥ MIR(childN)

### Priority

无论何种情况，所有队列的 `limit-at`（CIR）都会分配。

Priority 负责将父队列的剩余流量分配给子队列，使子队列能够达到 `max-limit`。

优先级较高的队列先于优先级较低的队列达到其 `max-limit`。8 为最低优先级，1 为最高优先级。

Priority 仅在以下情况下生效：

- 对于叶子队列。内部队列中的 Priority 没有意义。
- 已指定 `max-limit`（不为 0）。

## 示例 {#examples}

本节中的示例使用一个 HTB 结构，并通过更改其队列的选项来展示 HTB 在各种情况下如何分配速率。

### 结构 {#structure}

该 HTB 结构由五个队列组成：

- **Queue01** 内部队列，包含两个子队列：**Queue02** 和 **Queue03**
- **Queue02** 内部队列，包含两个子队列：**Queue04** 和 **Queue05**
- **Queue03** 叶子队列
- **Queue04** 叶子队列
- **Queue05** 叶子队列

**Queue03**、**Queue04** 和 **Queue05** 是需要始终获得 10 Mbit/s 的客户端。出接口后面的链路能够处理 10 Mbit/s 的流量。

添加此结构前，请删除 mangle 规则以及桶大小示例中的队列。Mangle 规则标记这三个客户端的数据包，队列则附加到出接口 `ether1`：

```ros
/ip/firewall/mangle
add chain=forward action=mark-packet new-packet-mark=client3 \
    src-address=192.168.88.101 passthrough=no
add chain=forward action=mark-packet new-packet-mark=client4 \
    src-address=192.168.88.102 passthrough=no
add chain=forward action=mark-packet new-packet-mark=client5 \
    src-address=192.168.88.103 passthrough=no
/queue/tree
add name=Queue01 parent=ether1 max-limit=10M
add name=Queue02 parent=Queue01 limit-at=4M max-limit=10M
add name=Queue03 parent=Queue01 packet-mark=client3 \
    limit-at=6M max-limit=10M priority=1
add name=Queue04 parent=Queue02 packet-mark=client4 \
    limit-at=2M max-limit=10M priority=3
add name=Queue05 parent=Queue02 packet-mark=client5 \
    limit-at=2M max-limit=10M priority=5
```

这些命令创建示例 1 的队列。后续每个示例都会修改前一个示例的队列。

### 示例 1：常规情况 {#example-1-usual-case}

```mermaid
graph TD
    q1["<b>Queue01</b><br />parent=ether1<br />max-limit=10M"] --> q2["<b>Queue02</b><br />parent=Queue01<br />limit-at=4M max-limit=10M"]
    q1 --> Queue03["<b>Queue03</b><br />parent=Queue01<br />limit-at=6M max-limit=10M<br />priority=1<br />receives 6 Mbit/s"]
    q2 --> Queue04["<b>Queue04</b><br />parent=Queue02<br />limit-at=2M max-limit=10M<br />priority=3<br />receives 2 Mbit/s"]
    q2 --> Queue05["<b>Queue05</b><br />parent=Queue02<br />limit-at=2M max-limit=10M<br />priority=5<br />receives 2 Mbit/s"]
```

- **Queue01** limit-at=0Mbps max-limit=10Mbps
- **Queue02** limit-at=4Mbps max-limit=10Mbps
- **Queue03** limit-at=6Mbps max-limit=10Mbps priority=1
- **Queue04** limit-at=2Mbps max-limit=10Mbps priority=3
- **Queue05** limit-at=2Mbps max-limit=10Mbps priority=5

Result:

- **Queue03** 获得 6 Mbit/s。
- **Queue04** 获得 2 Mbit/s。
- **Queue05** 获得 2 Mbit/s。

满足所有 `limit-at` 值后，主队列没有剩余吞吐量可供分配。

每个队列的 `rate`（单位为比特每秒）显示了三个客户端发送时的分配情况：

```ros
[admin@MikroTik] > /queue/tree/print stats proplist=name,rate
0  name="Queue01" rate=10004120

1  name="Queue02" rate=4001472

2  name="Queue03" rate=6002648

3  name="Queue04" rate=2001952

4  name="Queue05" rate=1999520
```

### 示例 2：带 max-limit 的常见情况 {#example-2-usual-case-with-max-limit}

```mermaid
graph TD
    q1["<b>Queue01</b><br />parent=ether1<br />max-limit=10M"] --> q2["<b>Queue02</b><br />parent=Queue01<br />limit-at=4M max-limit=10M"]
    q1 --> Queue03["<b>Queue03</b><br />parent=Queue01<br />limit-at=2M max-limit=10M<br />priority=3<br />receives 2 Mbit/s"]
    q2 --> Queue04["<b>Queue04</b><br />parent=Queue02<br />limit-at=2M max-limit=10M<br />priority=1<br />receives 6 Mbit/s"]
    q2 --> Queue05["<b>Queue05</b><br />parent=Queue02<br />limit-at=2M max-limit=10M<br />priority=5<br />receives 2 Mbit/s"]
```

- **Queue01** limit-at=0Mbps max-limit=10Mbps
- **Queue02** limit-at=4Mbps max-limit=10Mbps
- **Queue03** limit-at=2Mbps max-limit=10Mbps priority=3
- **Queue04** limit-at=2Mbps max-limit=10Mbps priority=1
- **Queue05** limit-at=2Mbps max-limit=10Mbps priority=5

```ros
/queue/tree
set Queue03 limit-at=2M priority=3
set Queue04 priority=1
```

Result:

- **Queue03** 获得 2 Mbit/s。
- **Queue04** 获得 6 Mbit/s。
- **Queue05** 获得 2 Mbit/s。

满足所有 `limit-at` 值后，HTB 将剩余吞吐量分配给优先级最高的队列。

### 示例 3：内部队列 limit-at {#example-3-inner-queue-limit-at}

```mermaid
graph TD
    q1["<b>Queue01</b><br />parent=ether1<br />max-limit=10M"] --> q2["<b>Queue02</b><br />parent=Queue01<br />limit-at=8M max-limit=10M"]
    q1 --> Queue03["<b>Queue03</b><br />parent=Queue01<br />limit-at=2M max-limit=10M<br />priority=1<br />receives 2 Mbit/s"]
    q2 --> Queue04["<b>Queue04</b><br />parent=Queue02<br />limit-at=2M max-limit=10M<br />priority=3<br />receives 6 Mbit/s"]
    q2 --> Queue05["<b>Queue05</b><br />parent=Queue02<br />limit-at=2M max-limit=10M<br />priority=5<br />receives 2 Mbit/s"]
```

- **Queue01** limit-at=0Mbps max-limit=10Mbps
- **Queue02** limit-at=8Mbps max-limit=10Mbps
- **Queue03** limit-at=2Mbps max-limit=10Mbps priority=1
- **Queue04** limit-at=2Mbps max-limit=10Mbps priority=3
- **Queue05** limit-at=2Mbps max-limit=10Mbps priority=5

```ros
/queue/tree
set Queue02 limit-at=8M
set Queue03 priority=1
set Queue04 priority=3
```

Result:

- **Queue03** 获得 2 Mbit/s。
- **Queue04** 获得 6 Mbit/s。
- **Queue05** 获得 2 Mbit/s。

在满足所有 `limit-at` 值之后，HTB 会将吞吐量分配给优先级最高的队列。但在这种情况下，内部队列 **Queue02** 指定了 `limit-at`。这样一来，它为队列 **Queue04** 和 **Queue05** 预留了 8 Mbit/s 的吞吐量。在这两个队列中，**Queue04** 的优先级最高，因此它获得了额外的吞吐量。

### 示例 4：叶子队列 limit-at {#example-4-leaf-queue-limit-at}

```mermaid
graph TD
    q1["<b>Queue01</b><br />parent=ether1<br />max-limit=10M"] --> q2["<b>Queue02</b><br />parent=Queue01<br />limit-at=4M max-limit=10M"]
    q1 --> Queue03["<b>Queue03</b><br />parent=Queue01<br />limit-at=6M max-limit=10M<br />priority=1<br />receives ~3 Mbit/s"]
    q2 --> Queue04["<b>Queue04</b><br />parent=Queue02<br />limit-at=2M max-limit=10M<br />priority=3<br />receives ~1 Mbit/s"]
    q2 --> Queue05["<b>Queue05</b><br />parent=Queue02<br />limit-at=12M max-limit=15M<br />priority=5<br />receives ~6 Mbit/s"]
```

- **Queue01** limit-at=0Mbps max-limit=10Mbps
- **Queue02** limit-at=4Mbps max-limit=10Mbps
- **Queue03** limit-at=6Mbps max-limit=10Mbps priority=1
- **Queue04** limit-at=2Mbps max-limit=10Mbps priority=3
- **Queue05** limit-at=12Mbps max-limit=15Mbps priority=5

```ros
/queue/tree
set Queue02 limit-at=4M
set Queue03 limit-at=6M
set Queue05 limit-at=12M max-limit=15M
```

结果，客户端通过 10 Mbit/s 链路获得如下吞吐量：

- **Queue03** 获得约 3 Mbit/s。
- **Queue04** 获得约 1 Mbit/s。
- **Queue05** 获得约 6 Mbit/s。

为满足所有 `limit-at` 值，HTB 被迫分配 20 Mbit/s：6 Mbit/s 给 **Queue03**，2 Mbit/s 给 **Queue04**，12 Mbit/s 给 **Queue05**。队列统计信息显示了这些速率，以及 **Queue01** 的 20 Mbit/s 速率，尽管其 `max-limit` 为 10 Mbit/s。输出接口后面的链路只能处理 10 Mbit/s，因此其中一半流量在经过队列后丢失。由于输出接口队列通常为 FIFO，吞吐量分配保持 6:2:12 或 3:1:6 的比例。
