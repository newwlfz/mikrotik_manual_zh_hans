---
title: "HTB (Hierarchical Token Bucket)"
description: "HTB (Hierarchical Token Bucket) 是 RouterOS 中的一种排队规则，用于限速和突发处理，通过令牌桶算法管理数据速率，并支持可配置的容量和上限。"
tags:
  - 'htb'
  - 'queues'
  - 'bandwidth-control'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:12:36.587Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 简介 {#introduction}

HTB (Hierarchical Token Bucket) 是一种有类队列规则，适用于限速和突发流量处理。本文仅聚焦 RouterOS 中的这些 HTB 特性，因为我们使用了修改版本，以实现 Simple Queue 和 Queue Tree 等功能。

## Token Bucket 算法（图中红色部分） {#token-bucket-algorithm-red-part-of-the-diagram}

Token Bucket 算法基于一个类比：令牌桶中的令牌以字节表示，并按特定速率添加。桶本身具有指定的容量。

如果桶被填满至容量，新到达的令牌将被丢弃。

**Bucket capacity = bucket-size \* max-limit**

- **bucket size**（0..10，默认：0.1）

在允许任何数据包通过队列之前，先检查该时刻队列桶中是否已包含足够的令牌。

如果足够，则扣除相应数量的令牌（“兑现”），并允许该数据包通过队列。

否则，数据包会停留在数据包等待队列的起始位置，直到有足够数量的令牌可用。

在多级队列结构中，子队列使用的令牌同样会“计入”其父队列。换言之，子队列从父队列“借用”令牌。

### 数据包队列（图中蓝色部分） {#packet-queue-blue-part-of-the-diagram}

该数据包队列的大小、顺序、数据包加入此队列的方式以及数据包何时被丢弃，均由以下因素决定：

- **queue-type** - [队列](/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket)
- **queue-size** - [队列大小](/docs/firewall-and-quality-of-service/queues/queue-size)

### 令牌速率选择（示意图中的黑色部分） {#token-rate-selection-black-part-of-the-diagram}

任意时刻的最大令牌速率等于以下各值中的最高活跃值：

- **limit-at** (*NUMBER/NUMBER*): guaranteed upload/download data rate to a target.
- **max-limit** (*NUMBER/NUMBER*): maximal upload/download data rate that is allowed for a target.
- **burst-limit** (*NUMBER/NUMBER*): maximal upload/download data rate that is allowed for a target while the 'burst' is active.

**burst-limit** 仅在 'burst' 处于允许状态时生效 - 更多信息见：[队列突发](/docs/firewall-and-quality-of-service/queues/queue-burst)

当 **limit-at** 为最高值时，需要发放额外令牌，以补偿所有未从其父队列借用的缺失令牌。

### 示意图 {#the-diagram}

![](/img/9a50fc5a9449fae0.webp)

### 桶大小的实际作用 {#bucket-size-in-action}

先做一个简单的配置：将一个 IP 地址的所有进出流量都用同一个 packet-mark 标记：

```ros
/ip/firewall/mangle
add chain=forward action=mark-connection connection-mark=no-mark src-address=192.168.88.101 new-connection-mark=pc1_conn
add chain=forward action=mark-connection connection-mark=no-mark dst-address=192.168.88.101 new-connection-mark=pc1_conn
add chain=forward action=mark-packet connection-mark=pc1_conn new-packet-mark=pc1_traffic
```

#### 默认队列桶 {#default-queue-bucket}

```ros
/queue/tree
add name=download parent=Local packet-mark=pc1_traffic max-limit=10M
add name=upload parent=Public packet-mark=pc1_traffic max-limit=10M
```

In this case, bucket-size=0.1, so bucket-capacity= 0.1 x 10M = 1M.

如果桶已满（也就是说，客户端在一段时间内没有用满队列的容量），那么接下来的 1Mb 流量就可以不受限速地通过队列。

#### 大型队列桶 {#large-queue-bucket}

```ros
/queue/tree
add name=download parent=Local packet-mark=pc1_traffic max-limit=10M bucket-size=10
add name=upload parent=Public packet-mark=pc1_traffic max-limit=10M bucket-size=10
```

下面将同样的逻辑应用于桶大小取最大值的情况：

此时 bucket-size=10，因此 bucket-capacity= 10 x 10M = 100M。

如果桶已满（即客户端有一段时间未使用队列的全部容量），则接下来的 100Mb 流量可以不受限制地通过队列。

因此，可以得到：

- 10s 内 20Mbps 的传输速度。
- 2s 内 60Mbps 的传输突发。
- 约 100ms 内 1Gbps 的传输突发。

由此可以看出，桶允许通过队列的流量具有一定的“突发性”。该行为与普通的 burst 功能类似，但没有突发上限。如果在队列结构中使用 bucket size，就可以避免这一缺陷：

#### 子队列桶较大，父队列桶较小 {#large-child-queue-bucket-small-parent-queue-bucket}

```ros
/queue/tree
add name=download_parent parent=Local max-limit=20M
add name=download parent=download_parent packet-mark=pc1_traffic max-limit=10M bucket-size=10
add name=upload_parent parent=Public max-limit=20M
add name=upload parent=upload_parent packet-mark=pc1_traffic max-limit=10M bucket-size=10
```

在这种情况下：

- 父队列 bucket-size=0.1，bucket-capacity= 0.1 x 20M = 2M
- 子队列 bucket-size=10，bucket-capacity= 10 x 10M = 100M

父队列会比子队列更快耗尽令牌，并且由于子队列总是从父队列借用令牌，整个系统受限于父队列的 token-rate——在本例中为 max-limit=20M。该速率将一直维持到子队列耗尽令牌，然后受限于其 10Mbps 的令牌速率。

通过这种方式，可在 20Mbps 下获得最长 10 秒的突发。

## 配置 {#configuration}

创建 HTB 需遵循三个基本步骤：

- **匹配并标记流量** – 对流量进行分类以供后续使用。它包含一个或多个匹配参数，用于为特定类选择数据包。
- **创建用于标记流量的规则（策略）** – 将特定流量类放入特定队列，并定义针对每个类执行的操作。
- **为特定接口附加策略** – 为所有接口（global-in、global-out 或 global-total）、特定接口或特定父队列追加策略。

HTB 允许创建分层队列结构，并确定队列之间的关系，例如“父-子”或“子-子”。

一旦队列至少有一个子队列，它就成为 **内部**队列。所有没有子队列的队列都是 **叶子**队列。**叶子**队列承担实际流量消耗，**内部**队列仅负责流量分发。所有 **叶子**队列均被同等对待。

在 RouterOS 中，要将某个队列作为子队列分配给另一个队列，必须指定 **parent** 选项。

### 双重限制 {#dual-limitation}

HTB 中的每个队列都有两个速率限制：

- **CIR**（Committed Information Rate，承诺信息速率）–（RouterOS 中的 **limit-at**）最坏情况，无论怎样该流都会获得这么多流量（前提是确实能发送这么多数据）。
- **MIR**（Maximal Information Rate，最大信息速率）–（RouterOS 中的 **max-limit**）最好情况，即在其队列的父队列有空闲带宽时，该流可达到的速率。

换句话说，首先会满足所有队列的 **limit-at**（**CIR**），之后子队列才会尝试从父队列借用所需的数据速率，以达到其 **max-limit**（**MIR**）。

:::warning
无论何种情况，**CIR** 都会分配给相应的队列（即使已超出父队列的 max-limit）。
:::

因此，为确保按设计最优地使用双重限制功能，建议遵循以下规则：

- 所有子队列的承诺速率之和必须小于或等于父队列可用的流量总量；

CIR(parent)\* ≥ CIR(child1) +...+ CIR(childN)\* 若父级为主父级 CIR(parent)=MIR(parent)

- 任何子级的最大速率必须小于或等于父级的最大速率。

MIR (parent) ≥ MIR(child1) & MIR (parent) ≥ MIR(child2) & ... & MIR (parent) ≥ MIR(childN)

# WinBox 中的队列颜色 {#queue-colors-in-winbox}

- 已使用可用流量的 0% - 50% - 绿色
- 已使用可用流量的 50% - 75% - 黄色
- 已使用可用流量的 75% - 100% - 红色

#### Priority

如前所述，所有队列的 **limit-at**（**CIR**）无论如何都会被分配。

优先级负责将父队列的剩余流量分配给子队列，使子队列能够达到 **max-limit**。

优先级较高的队列会先于优先级较低的队列达到其 **max-limit**。8 是最低优先级，1 是最高优先级。

请注意，优先级仅在以下情况下生效：

- 对于 **leaf** 队列——**inner** 队列中的优先级没有意义。
- 指定了 **max-limit**（不为 0）时。

### 示例 {#examples}

本节将分析实际运行中的 HTB。为此，将采用一个 HTB 结构，并通过改变 HTB 需要回收的入站流量以及调整部分选项，尽量覆盖所有可能的情况和功能。

#### 结构 {#structure}

我们的 HTB 结构将由 5 个队列组成：

- **Queue01** 内部队列，包含两个子队列：**Queue02** 和 **Queue03**
- **Queue02** 内部队列，包含两个子队列：**Queue04** 和 **Queue05**
- **Queue03** 叶子队列
- **Queue04** 叶子队列
- **Queue05** 叶子队列

**Queue03**、**Queue04** 和 **Queue05** 是始终需要 10Mbps 的客户端。出接口能够处理 10Mbps 的流量。

#### 示例 1：常见情况 {#example-1-usual-case}

![](/img/6471583db1f39245.webp)

- **Queue01** limit-at=0Mbps max-limit=10Mbps
- **Queue02** limit-at=4Mbps max-limit=10Mbps
- **Queue03** limit-at=6Mbps max-limit=10Mbps priority=1
- **Queue04** limit-at=2Mbps max-limit=10Mbps priority=3
- **Queue05** limit-at=2Mbps max-limit=10Mbps priority=5

#### 示例 1 的结果 {#result-of-example-1}

- **Queue03** 将获得 6Mbps。
- **Queue04** 将获得 2Mbps。
- **Queue05** 将获得 2Mbps。
- **说明：** HTB 的构建方式使得：在满足所有 **limit-at** 值后，主队列已没有可分配的吞吐量。

#### 示例 2：带 max-limit 的常见情况 {#example-2-usual-case-with-max-limit}

![](/img/bf53f5b2e1d05693.webp)

- **Queue01** limit-at=0Mbps max-limit=10Mbps
- **Queue02** limit-at=4Mbps max-limit=10Mbps
- **Queue03** limit-at=2Mbps max-limit=10Mbps priority=3
- **Queue04** limit-at=2Mbps max-limit=10Mbps priority=1
- **Queue05** limit-at=2Mbps max-limit=10Mbps priority=5

#### 示例 2 的结果 {#result-of-example-2}

- **Queue03** 将获得 2Mbps。
- **Queue04** 将获得 6Mbps。
- **Queue05** 将获得 2Mbps。
- **说明：** 在满足所有 **limit-at** 后，HTB 会将吞吐量分配给优先级最高的队列。

#### 示例 3：内部队列 limit-at {#example-3-inner-queue-limit-at}

![](/img/676b7895208fbed6.webp)

- **Queue01** limit-at=0Mbps max-limit=10Mbps。
- **Queue02** limit-at=8Mbps max-limit=10Mbps。
- **Queue03** limit-at=2Mbps max-limit=10Mbps priority=1。
- **Queue04** limit-at=2Mbps max-limit=10Mbps priority=3。
- **Queue05** limit-at=2Mbps max-limit=10Mbps priority=5。

#### 示例 3 的结果 {#result-of-example-3}

- **Queue03** 将获得 2Mbps。
- **Queue04** 将获得 6Mbps。
- **Queue05** 将获得 2Mbps。
- **说明：** 在满足所有 **limit-at** 后，HTB 会将吞吐量分配给优先级最高的队列。但在此例中，**内部**队列 **Queue02** 指定了 **limit-at**，这样便为队列 **Queue04** 和 **Queue05** 预留了 8Mbps 吞吐量。在这两个队列中，**Queue04** 的优先级最高，因此获得了额外的吞吐量。

#### 示例 4：叶子队列 limit-at {#example-4-leaf-queue-limit-at}

![](/img/8897e6539e058049.webp)

- **Queue01** limit-at=0Mbps max-limit=10Mbps。
- **Queue02** limit-at=4Mbps max-limit=10Mbps。
- **Queue03** limit-at=6Mbps max-limit=10Mbps priority=1。
- **Queue04** limit-at=2Mbps max-limit=10Mbps priority=3。
- **Queue05** limit-at=12Mbps max-limit=15Mbps priority=5。

#### 示例 4 的结果 {#result-of-example-4}

- **Queue03** 将获得约 3Mbps。
- **Queue04** 将获得约 1Mbps。
- **Queue05** 将获得约 6Mbps。
- **说明：** 只有满足所有 **limit-at** 值，HTB 才被迫将 20Mbps 分配为 6Mbps 给 **Queue03**、2Mbps 给 **Queue04**、12Mbps 给 **Queue05**，但输出接口只能处理 10Mbps。由于输出接口队列通常为 FIFO，吞吐量分配将保持 6:2:12 或 3:1:6 的比例。
