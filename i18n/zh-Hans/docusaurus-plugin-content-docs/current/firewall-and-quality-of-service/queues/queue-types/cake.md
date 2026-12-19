---
sidebar_key: "firewall-and-quality-of-service/queues/queue-types/cake"
sidebar_position: 1
title: "CAKE"
description: "CAKE（Common Applications Kept Enhanced）是 RouterOS 的一种高级队列管理算法，通过带宽整形、流隔离和基于 RTT 的拥塞控制来优化网络流量处理。它支持 Diffserv 优先级、ACK 过滤、NAT 处理，以及适用于不同链路技术的多种开销补偿方案。"
tags:
  - 'cake'
  - 'diffserv'
  - 'flow-isolation'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-types/cake
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

CAKE（Common Applications Kept Enhanced）是一种具有整形能力的队列规则，结合了 COBALT 主动队列管理、缺额模式整形器、DRR++ 流隔离、简化的 DiffServ 处理和链路层开销补偿。

CAKE 旨在保持公平性，并通过实用的默认设置和极少调优来减小缓冲膨胀。

## 何时使用 CAKE {#when-to-use-cake}

在共享瓶颈链路中使用 CAKE，当批量传输导致延迟增加，或单个主机占用大部分可用带宽时。典型应用包括多个客户端共享 Internet 连接、低速上行链路或非对称连接。

CAKE can:

- 在链路繁忙时保持低延迟。
- 在主机之间以及各主机的独立连接之间共享容量。
- 对链路层开销进行整形。
- 应用简单的 DiffServ 策略。
- 在高度不对称链路上过滤冗余的 TCP 确认包。

CAKE 只能控制通过其队列的流量。CAKE 无法纠正 Wi-Fi 干扰、路由器 CPU 资源不足或网络中其他位置的队列造成的问题，除非将整形速率设置为低于该瓶颈的速率。

需要较低 CPU 占用并要求按流公平性和主动队列管理时，使用 FQ-CoDel。还需要按主机公平性、带链路层补偿的集成整形器、DiffServ 处理或 ACK 过滤时，使用 CAKE。

## 基本配置 {#basic-configuration}

CAKE 是队列类型，而不是完整的流量匹配规则。在 `/queue/type` 下创建 CAKE 条目会定义一个可重用的队列配置文件，但该配置文件本身不会处理任何流量。将该配置文件分配给 Simple Queue、Queue Tree 或 Interface Queue。自动生成的 [`/queue/type` CLI 参考](/docs/cli-reference/queue/type) 中列出了完整属性和可接受值。

下面的示例将同一 CAKE 配置文件应用于 Simple Queue 的两个方向。HTB 提供上传和下载限制，因此 CAKE 内部整形器保持不限速：

```ros
/queue/type
add name=cake-default kind=cake cake-bandwidth=0 cake-nat=yes

/queue/simple
add name=internet-cake target=192.168.88.0/24 max-limit=20M/100M queue=cake-default/cake-default
```

在 `max-limit=20M/100M` 和 `queue=cake-default/cake-default` 中，第一个值是上传速率，第二个值是下载速率。将目标和速率替换为适用于当前网络的值。经过 FastTrack 的流量会绕过该 Simple Queue，因此对该队列必须处理的流量禁用 FastTrack。

:::note
仅在 `kind=cake` 的队列类型上设置 `cake-bandwidth`。该参数控制 CAKE qdisc 内置的整形器。

Simple Queue 和 Queue Tree 条目使用 HTB。其 `limit-at`（CIR）和 `max-limit`（MIR）参数在 HTB 层级控制速率。将 CAKE 队列类型分配给这些条目之一时，CAKE 作为 HTB 下的叶子 qdisc 运行。

当应由 HTB 控制流量速率时，保留 `cake-bandwidth=0`。该值不限制 CAKE 整形器，但 CAKE 继续提供主动队列管理、流隔离和 DiffServ 处理。当需要 CAKE 同时整形流量时，设置 `cake-bandwidth`。若同时配置 `cake-bandwidth` 和 HTB 限速，流量将通过两个整形器。
:::

## 在 WAN 接口上整形上传流量 {#shape-upload-on-the-wan-interface}

设置 `cake-bandwidth` 后，CAKE 会自行对流量进行整形，此时使用接口队列即可。接口队列仅处理接口发出的数据包，因此本示例仅对上传流量进行整形。在默认配置中，WAN 接口为 `ether1`：

```ros
/queue/type
add name=cake-up kind=cake cake-bandwidth=19M cake-nat=yes \
    cake-overhead-scheme=ethernet
/queue/interface
set ether1 queue=cake-up
```

检查该接口使用的队列类型：

```ros
/queue/interface/print where interface=ether1
Columns: INTERFACE, QUEUE, ACTIVE-QUEUE
#  INTERFACE  QUEUE    ACTIVE-QUEUE
0  ether1     cake-up  cake-up
```

## 使用队列树对双向流量进行整形 {#shape-both-directions-with-a-queue-tree}

以接口为父级的队列树会限制从路由器经该接口发出的流量。上传流量经 WAN 接口发出，下载流量经 LAN 接口发出。`packet-mark=no-mark` 匹配没有数据包标记的数据包，因此本示例不需要 Mangle 规则。限速由 HTB 提供，`cake-bandwidth` 保持为 0。`download` 队列不限制网桥在其自身端口之间转发的流量。

在默认配置中，WAN 接口为 `ether1`，LAN 接口为 `bridge`：

```ros
/queue/type
add name=cake-wan kind=cake cake-nat=yes
/queue/tree
add name=upload parent=ether1 packet-mark=no-mark max-limit=19M \
    queue=cake-wan
add name=download parent=bridge packet-mark=no-mark max-limit=95M \
    queue=cake-wan
```

确认两个队列都在统计流量：

```ros
/queue/tree/print stats
0  name="upload" parent=ether1 packet-mark=no-mark rate=931312 packet-rate=111
   queued-bytes=0 queued-packets=0 bytes=740968 packets=644 dropped=0
1  name="download" parent=bridge packet-mark=no-mark rate=990664
   packet-rate=103 queued-bytes=0 queued-packets=0 bytes=749418 packets=599
   dropped=0
```

## 内存限制 {#memory-limit}

速率限制和内存限制是不同的设置。[Queues](/docs/firewall-and-quality-of-service/queues) 中介绍的队列速率限制使用 `max-limit` 配合 HTB 来控制数据包离开队列的速度。`cake-memlimit` 控制 CAKE 实例在开始丢弃数据包之前可以在内存中保留多少排队流量。

CAKE 可以丢弃多余的数据包，也可以将其保留在内存中排队。达到内存限制时，CAKE 会丢弃数据包。`cake-memlimit` 属性用于选择内存上限。它属于 `/queue/type` 中的队列类型，而不属于 `/queue/simple`。

使用 CAKE 的简单队列采用内部路径，其可缓冲的流量远多于使用相同 CAKE 队列类型和相同速率的队列树。在 RAM 有限的设备上，该缓冲区可能耗尽内存。当简单队列使用 CAKE 时，请设置明确的限制。当队列树或接口队列使用 CAKE 时，该属性同样适用。

双向简单队列每个方向各有一个 CAKE 实例，因此 8 MiB 的限制总共最多可允许约 16 MiB。在 RAM 为 256 MiB 的设备上，请从每个 CAKE 实例约 8 MiB 开始。根据可用 RAM 和可接受的排队延迟调整该值。

以下示例定义了一个带内存限制的 CAKE 队列类型，并将其分配到简单队列的两个方向：

```ros
/queue/type
add name=cake-limited kind=cake cake-memlimit=8M

/queue/simple
add name=limited target=ether1 max-limit=45M/9M \
    queue=cake-limited/cake-limited
```

队列树使用相同的队列类型：

```ros
/queue/tree
add name=limited parent=ether1 max-limit=9M queue=cake-limited \
    packet-mark=no-mark
```

限制值过低会导致数据包被更早丢弃。这是正常的主动队列管理（AQM）行为。未设置 `cake-memlimit` 时，有效缓冲区可能大得多。[队列大小](/docs/firewall-and-quality-of-service/queues/queue-size) 中所述的数据包计数的队列大小并不控制 CAKE 的内存使用。

:::warning
在 RAM 有限的设备上，未加约束的 CAKE 队列可能耗尽内存。在简单队列上使用 CAKE 时，请设置 `cake-memlimit`。
:::

## 推荐起始配置 {#recommended-starting-points}

| 使用场景 | 推荐起始配置 |
| :-- | :-- |
| Simple Queue 或 Queue Tree 提供限速 | 保留 `cake-bandwidth=0`，并设置 HTB 的 `max-limit`。CAKE 提供主动队列管理和公平性，不会增加第二个整形器。 |
| CAKE 提供限速 | 将 `cake-bandwidth` 设置为低于实际瓶颈速率，并配置正确的链路层开销。除非有意使用双层整形，否则避免第二个 HTB 限速。 |
| 路由器执行 NAT | 设置 `cake-nat=yes`，并保留默认的 `triple-isolate` 流模式。单个 CAKE 实例即可在内部主机之间以及其各流之间均衡流量。 |
| 下载/上传比大于约 10:1 | 仅在较慢方向的发送队列上设置 `cake-ack-filter=filter`。 |
| 不信任入口 DSCP 标记 | 设置 `cake-diffserv=besteffort` 以忽略这些标记，或设置 `cake-wash=yes`，在 CAKE 应用优先级决策后清除这些标记。 |

### 方向与队列位置 {#direction-and-queue-placement}

CAKE 实例仅处理通过其所附加队列的数据包。它不会自动处理反方向的流量。

- **接口队列：** 接口队列处理通过该接口发送的数据包。对于转发的客户端流量，WAN 侧发送接口上的 CAKE 处理上行流量，LAN 侧发送接口上的 CAKE 处理下行流量。两者是两个独立的 CAKE 实例。接口队列不处理该接口接收的数据包。
- **简单队列：** RouterOS 根据所配置的目标确定上行和下行。`queue` 属性按此顺序选择上行和下行队列类型。要处理两个方向的流量，将 CAKE 队列类型同时分配给两个位置。
- **队列树：** 每个队列树是单向的。其父队列和数据包选择条件决定哪些流量通过其 CAKE 叶队列。

当上行和下行速率或选项不同时，为每个方向分别配置 CAKE 队列类型。如果 LAN 使用多个出站接口，仅附加到其中一个接口的接口队列不会处理其他接口发送的流量。单个 CAKE 实例可以平衡通过它的众多主机和流。仅当需要明确的每客户端速率限制或 HTB 保障时，才创建单独的每客户端队列。

`cake-autorate-ingress` 名称指 CAKE 的容量估算模式。它不会使接口队列处理该接口接收的数据包，也不会创建反方向队列。将 WAN 入向流量重定向到 Intermediate Functional Block (IFB) 的 Linux 示例会创建单独的发送队列点；它们不是 RouterOS 接口队列配置说明。

### 选择整形速率 {#select-the-shaping-rate}

整形器必须成为瓶颈，以控制队列延迟。从低于稳定实测吞吐量的速率开始设置，而非采用标称服务速率。入向整形通常需要更大的余量，因为上游发送方和 ISP 队列不受路由器控制。正确补偿开销后，出向整形可更接近实测链路速率运行。

在同时进行上传和下载负载时验证该速率，并测量延迟。仅测量吞吐量的测速无法显示交互流量、语音或其他主机是否仍保持响应。当 CAKE 在主机和流之间共享容量时，单个流的吞吐量降低可能是预期结果。

:::warning
启用整形的 CAKE 实例不会将数据包处理分配到多个 CPU 核心。即使其他核心空闲，CPU 耗尽也会降低吞吐量并增加延迟。在目标设备上测试所需的整形速率。Unlimited CAKE 所需的处理能力显著低于启用整形的 CAKE。
:::

:::note
经 FastTrack 处理的流量会绕过使用 `parent=global` 的简单队列和队列树。父级直接设置为接口的队列树可以处理经 FastTrack 处理的流量。参阅 [FastTrack](/docs/firewall-and-quality-of-service/connection-tracking#fasttrack)。
:::

## 开销补偿 {#overhead-compensation}

CAKE 需要了解每个数据包在瓶颈链路上占用的时间。CAKE 可见的数据包大小可能不包括成帧、封装或数据包间开销。若不进行补偿，已配置的整形器发送速率可能略高于实际链路速率，导致队列在其他位置积聚。

优先使用与瓶颈技术匹配的 `cake-overhead-scheme`。该方案会设置相关开销、最小数据包单位（MPU）以及 ATM 或 PTM 补偿。仅在封装已知且没有匹配的预设方案时使用手动值。

| Scheme | Behavior |
| :-- | :-- |
| `raw` | Disables overhead compensation. Use it when the packet size visible to CAKE already represents the unit used by the bottleneck. |
| `conservative` | Deliberately overestimates unknown overhead. It is equivalent to 48 bytes of overhead with ATM compensation. |
| `ethernet` | Accounts for the Ethernet preamble, inter-frame gap, and frame check sequence. It is equivalent to 38 bytes of overhead, an MPU of 84 bytes, and no ATM or PTM compensation. |
| `via-ethernet` | Accepted alone or together with another scheme. It does not change `cake-overhead`, `cake-mpu` or `cake-atm`. |
| `ether-vlan` | Adds 4 bytes for an IEEE 802.1Q VLAN header. Combine it with the applicable base scheme. |
| `docsis` | Matches the Ethernet frame size used by DOCSIS head-end shaping and metering. It is equivalent to 18 bytes of overhead, an MPU of 64 bytes, and no ATM or PTM compensation. |
| ADSL schemes | Select `ipoa-vcmux`, `ipoa-llcsnap`, `bridged-vcmux`, `bridged-llcsnap`, `pppoa-vcmux`, `pppoa-llc`, `pppoe-vcmux`, or `pppoe-llcsnap` to match the encapsulation. These schemes include ATM cell compensation. |
| `pppoe-ptm` or `bridged-ptm` | Select the matching VDSL2 encapsulation. These schemes include PTM compensation. |

手动配置时，`cake-overhead` 的取值范围为 -64 到 256 字节。`cake-mpu` 的取值范围为 0 到 256 字节，不能为负数。使用 ATM 信元成帧时设置 `cake-atm=atm`，使用 PTM 编码时设置 `cake-atm=ptm`。

## RTT Schemes

CAKE 队列规则使用往返时间（RTT）来调整其主动队列管理参数。新建的 CAKE 队列类型没有方案，且 `cake-rtt=100ms`，与 `internet` 方案的值相同。除非已知典型流量的 RTT，否则请保留该值。方案越短，反应越快，但如果该值低于实际路径 RTT，则可能降低长连接流的吞吐量，在低速率链路上尤其如此。该设置无需与每个流完全匹配；实际 RTT 在大约一个数量级范围内通常都能良好工作。

大多数局域网应使用 `metro`，而不是 `lan`。`lan` 的激进时间常数可能过早发出拥塞信号、降低吞吐率，并使留给公平逻辑的排队流量过少。将该方案仅保留用于受控的纯以太网网络；对 Internet 接入链路进行整形时，不要使用该方案。

以下是可用的 RTT 设置、它们的含义以及适用场景：

1. `cake-rtt`：手动指定 RTT，例如 `cake-rtt=100ms`。
2. `cake-rtt-scheme=datacentre`：假定 RTT 为 100 微秒。仅用于性能极高的数据中心网络。
3. `cake-rtt-scheme=lan`：假定 RTT 为 1 毫秒。仅用于受控的纯以太网网络，不适用于 Internet 接入链路。
4. `cake-rtt-scheme=metro`：假定 RTT 为 10 毫秒。适用于大多数本地网络或单个城市内的流量。
5. `cake-rtt-scheme=regional`：假定 RTT 为 30 毫秒。适用于区域或国家内的流量。
6. `cake-rtt-scheme=internet`：假定 RTT 为 100 毫秒。适用于典型的 Internet 流量。
7. `cake-rtt-scheme=oceanic`：假定 RTT 为 300 毫秒。适用于延迟持续高于平均水平的 Internet 流量。
8. `cake-rtt-scheme=satellite`：假定 RTT 为 1000 毫秒。适用于地球同步卫星链路。
9. `cake-rtt-scheme=interplanetary`：假定 RTT 为 1000 秒，并且几乎完全禁用主动队列管理（AQM）操作。不适用于普通网络配置。

对于卫星和其他高延迟链路，如果预设值与实际路径不匹配，请设置实测 RTT。预设值只是起点，不是实测结果。

## 流隔离 {#flow-isolation}

CAKE 根据源地址、目标地址、传输协议、源端口和目标端口识别流。它将流分别放入独立队列并公平调度。这样，稀疏的低速率流在与批量流共用同一链路时仍可保持快速响应。

- `cake-flowmode=triple-isolate`：在源主机、目的主机和各个流之间应用公平队列机制。该模式为默认模式，也是典型网关的推荐起始配置。
- `cake-flowmode=dual-srchost`：先在源主机之间应用公平队列机制，再在每台主机的各个流之间应用。当源地址用于标识需要均衡的用户或设备时，使用此模式。
- `cake-flowmode=dual-dsthost`：先在目的主机之间应用公平队列机制，再在每台主机的各个流之间应用。当目的地址用于标识需要均衡的用户或设备时，使用此模式。
- `cake-flowmode=srchost`：仅在源地址之间应用公平队列机制。
- `cake-flowmode=dsthost`：仅在目的地址之间应用公平队列机制。
- `cake-flowmode=hosts`：在源主机和目的主机组成的每对主机之间应用公平队列机制。
- `cake-flowmode=flows`：仅在完整的五元组流之间应用公平队列机制。
- `cake-flowmode=flowblind`：禁用流隔离，并将每个 tin 的全部流量放入单个队列。

使用 `flows` 时，打开大量连接的主机相比只有一条连接的主机，能获得更大的速率份额。使用 `dual-srchost` 和 `triple-isolate` 时，主机的份额受其连接数量的影响要小得多。

当路由器执行 NAT 时，设置 `cake-nat=yes`，以便 CAKE 隔离内部地址和端口。保持使用 `triple-isolate`，除非拓扑需要特定的单向模式。常见的 `dual-srchost` 用于上行、`dual-dsthost` 用于下行的组合，主要适用于 CAKE 无需执行 NAT 查找即可看到所需主机地址的情况。当其他设备执行 NAT，或经硬件卸载的流量绕过 CAKE 时，NAT 查找无效。

## ACK filter

ACK 过滤可移除冗余的 TCP 确认数据包，避免其消耗窄发送链路的容量。从 `cake-ack-filter=filter` 开始使用；仅当测试表明额外过滤不会降低 TCP 性能时，才使用 `cake-ack-filter=aggressive`。设置 `cake-ack-filter=none` 以禁用该功能。

仅在高度不对称连接较慢侧的发送队列上启用 ACK 过滤。当下载/上传比超过约 10:1 时，该功能才有意义。不要在接收队列上启用：ACK 数据包通常不会在接收队列中堆积，且过滤器会消耗额外的 CPU。

ACK 过滤无法检查加密流量中的 ACK 数据包，例如 WireGuard 或 IPsec 隧道。应在明文 TCP ACK 数据包可见的位置应用。

## DiffServ

差分服务（Differentiated Services，DiffServ）根据差分服务代码点（Differentiated Services Code Point，DSCP）对数据包进行分类，并将数据包放入称为 tin 的 CAKE 流量类别中。CAKE 在 tin 之间应用软优先级：每个 tin 都能得到服务，并且可以借用未使用容量。百分比阈值并非固定的带宽上限。例如，其他 tin 空闲时，Best Effort 可使用链路带宽的 100%。

- `cake-diffserv=diffserv3`（默认）：提供 Bulk（CS1 和 LE）、Best Effort（一般流量）和 Voice（CS7、CS6、EF、VA 和 TOS4）tin。阈值分别为 6.25%、100% 和 25%。Voice 使用较短的 CoDel 间隔。
- `cake-diffserv=diffserv4`：提供 Bulk（CS1 和 LE）、Best Effort（一般流量）、Video（AF4x、AF3x、CS3、AF2x、CS2、TOS4 和 TOS1）和 Voice（CS7、CS6、EF、VA、CS5 和 CS4）tin。阈值分别为 6.25%、100%、50% 和 25%。
- `cake-diffserv=diffserv8`：为具有详细 DSCP 策略的网络提供八个 tin。
- `cake-diffserv=besteffort`：禁用优先级队列，并将所有流量放入单个 tin。在没有 DSCP 标记或不应让 DSCP 标记影响调度时使用该模式。
- `cake-diffserv=precedence`：使用旧版 IP precedence 解释方式。新建配置时应避免该模式。

CAKE 本身不生成可信的分类。仅在信任收到的 DSCP 标记，或按一致的本地策略设置标记时使用 DiffServ 模式。不正确的高优先级标记可能使流量获得非预期的服务。

## Wash

`cake-wash=yes` 选项在 CAKE 根据 DSCP 标记作出优先级决策后清除这些标记。该选项不清除显式拥塞通知（ECN）位。

在 DiffServ 域边界处启用 `cake-wash=yes`，即下一个网络不应沿用现有的 DSCP 策略。如果入站标记不可信且不应影响调度，则使用 `cake-diffserv=besteffort`；同时指定 `cake-wash=yes` 后，还会在转发数据包前清除这些标记。

## Autorate ingress

`cake-autorate-ingress` 选项根据入站数据包的到达时间估算容量，并调整 CAKE 的内部整形器。可选的 `cake-bandwidth` 值用于提供其初始估算值。

该估算器仅观察到达此 CAKE 实例的流量。它无法测量下游更远位置的瓶颈，并且必须接收足够流量后才能提高估算值。因此，容量变化幅度大或变化迅速的链路（例如 LTE 和 5G）可能导致速率不稳定或意外偏低。

:::warning
在投入生产使用前，请在实际链路上测试 `cake-autorate-ingress`。它是 CAKE 的内置估算器，与持续测量延迟并更新整形器的外部自适应速率实现不同。当可预测的延迟和吞吐量比跟随每一次容量变化更重要时，请使用低于可靠链路容量的固定速率。
:::

当意图由 HTB 控制速率时，请勿启用 `cake-autorate-ingress`。该选项更改的是 CAKE 的整形器，而不是 HTB 的 `max-limit`。
