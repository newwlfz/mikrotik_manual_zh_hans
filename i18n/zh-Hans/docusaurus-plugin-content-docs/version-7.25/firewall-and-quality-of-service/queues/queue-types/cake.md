---
title: "CAKE"
description: 'CAKE (Common Applications Kept Enhanced) is an advanced queue management algorithm for RouterOS that optimizes network traffic handling through bandwidth shaping, flow isolation, and RTT-based congestion control. It supports Diffserv prioritization, ACK filtering, NAT handling, and various overhead compensation schemes for different link technologies.'
tags:
  - 'cake'
  - 'diffserv'
  - 'flow-isolation'
source: https://manual.mikrotik.com/docs/7.25/firewall-and-quality-of-service/queues/queue-types/cake
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T05:03:03.322Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

CAKE（Common Applications Kept Enhanced）是一种具有整形能力的队列规则，结合了 COBALT 主动队列管理、缺额模式整形器、DRR++ 流隔离、简化的 DiffServ 处理和链路层开销补偿。

CAKE 旨在保持公平性，并通过实用的默认设置和极少调优来减小缓冲膨胀。

## 何时使用 CAKE {#when-to-use-cake}

在共享瓶颈链路中使用 CAKE，当批量传输导致延迟增加，或单个主机占用大部分可用带宽时。典型应用包括多个客户端共享 Internet 连接、低速上行链路或非对称连接。

CAKE 可以：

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
| `convervative` | Deliberately overestimates unknown overhead. It is equivalent to 48 bytes of overhead with ATM compensation. RouterOS uses the spelling `convervative` for this value. |
| `ethernet` | Accounts for the Ethernet preamble, inter-frame gap, and frame check sequence. It is equivalent to 38 bytes of overhead, an MPU of 84 bytes, and no ATM or PTM compensation. |
| `via-ethernet` | Adjusts another scheme when CAKE receives a complete Ethernet frame instead of a raw IP packet. Use it only as a modifier with the applicable base scheme. |
| `ether-vlan` | Adds 4 bytes for an IEEE 802.1Q VLAN header. Combine it with the applicable base scheme. |
| `docsis` | Matches the Ethernet frame size used by DOCSIS head-end shaping and metering. It is equivalent to 18 bytes of overhead, an MPU of 64 bytes, and no ATM or PTM compensation. |
| ADSL schemes | Select `ipoa-vcmux`, `ipoa-llcsnap`, `bridged-vcmux`, `bridged-llcsnap`, `pppoa-vcmux`, `pppoa-llc`, `pppoe-vcmux`, or `pppoe-llcsnap` to match the encapsulation. These schemes include ATM cell compensation. |
| `pppoe-ptm` or `bridged-ptm` | Select the matching VDSL2 encapsulation. These schemes include PTM compensation. |

For manual configuration, `cake-overhead` accepts values from -64 to 256 bytes. `cake-mpu` accepts values from 0 to 256 bytes and cannot be negative. Set `cake-atm=atm` for ATM cell framing or `cake-atm=ptm` for PTM encoding.

## RTT Schemes

The CAKE queue discipline uses the round-trip time (RTT) to tune its active queue management parameters. Keep the default `internet` scheme unless the typical traffic RTT is known. A shorter scheme reacts more quickly, but a value below the actual path RTT can reduce the throughput of long-lived flows, especially on low-rate links. The setting does not need to match every flow exactly; actual RTTs within approximately one order of magnitude generally work well.

Use `metro` rather than `lan` for most local networks. The aggressive time constants of `lan` can signal congestion prematurely, reduce throughput, and leave too little queued traffic for the fairness logic. Reserve it for controlled, pure Ethernet networks; do not use it when shaping an Internet access link.

Here are the RTT settings you can use, what they mean, and when you might use them:

1. `cake-rtt`: Manually specifies the RTT, for example, `cake-rtt=100ms`.
2. `cake-rtt-scheme=datacentre`: Assumes an RTT of 100 microseconds. Use it only for extremely high-performance data-center networks.
3. `cake-rtt-scheme=lan`: Assumes an RTT of 1 millisecond. Use it only for controlled, pure Ethernet networks, not for an Internet access link.
4. `cake-rtt-scheme=metro`: Assumes an RTT of 10 milliseconds. Use it for most local networks or traffic within a single city.
5. `cake-rtt-scheme=regional`: Assumes an RTT of 30 milliseconds. Use it for traffic within a region or country.
6. `cake-rtt-scheme=internet`: Assumes an RTT of 100 milliseconds. This is suitable for typical Internet traffic.
7. `cake-rtt-scheme=oceanic`: Assumes an RTT of 300 milliseconds. Use it for Internet traffic with consistently above-average latency.
8. `cake-rtt-scheme=satellite`: Assumes an RTT of 1000 milliseconds. Use it for geostationary satellite paths.
9. `cake-rtt-scheme=interplanetary`: Assumes an RTT of 3600 seconds and almost completely disables Active Queue Management (AQM) actions. It is not intended for ordinary network configurations.

For satellite and other high-delay links, set the measured RTT when the preset does not match the path. The presets are starting points rather than measurements.

## Flow isolation

CAKE identifies flows by the source and destination addresses, transport protocol, and source and destination ports. It places flows into separate queues and schedules them fairly. Sparse, low-rate flows can then remain responsive when bulk flows use the same link.

- `cake-flowmode=triple-isolate`: Applies fairness between source hosts, destination hosts, and individual flows. This is the default and the recommended starting point for a typical gateway.
- `cake-flowmode=dual-srchost`: Applies fairness between source hosts, then between each host's flows. Use it when the source addresses identify the subscribers or devices to balance.
- `cake-flowmode=dual-dsthost`: Applies fairness between destination hosts, then between each host's flows. Use it when the destination addresses identify the subscribers or devices to balance.
- `cake-flowmode=srchost`: Applies fairness only between source addresses.
- `cake-flowmode=dsthost`: Applies fairness only between destination addresses.
- `cake-flowmode=hosts`: Applies fairness between source and destination host pairs.
- `cake-flowmode=flows`: Applies fairness only between complete five-tuple flows.
- `cake-flowmode=flowblind`: Disables flow isolation and places all traffic for each tin in one queue.

When the router performs NAT, set `cake-nat=yes` so CAKE can isolate the internal addresses and ports. Keep `triple-isolate` unless the topology requires a specific directional mode. The commonly copied combination of `dual-srchost` for upload and `dual-dsthost` for download is mainly useful when CAKE can already see the required host addresses without a NAT lookup. The NAT lookup has no effect when another device performs NAT or when hardware-offloaded traffic bypasses CAKE.

## ACK filter

ACK filtering removes redundant TCP acknowledgment packets before they consume capacity on a narrow transmit link. Start with `cake-ack-filter=filter`; use `cake-ack-filter=aggressive` only after testing shows that the additional filtering does not reduce TCP performance. Set `cake-ack-filter=none` to disable it.

Enable ACK filtering only on the transmit queue for the slower side of a highly asymmetric connection. It becomes relevant when the download/upload ratio exceeds approximately 10:1. Do not enable it on the receive queue: ACK packets normally do not accumulate there, and the filter consumes additional CPU.

ACK filtering cannot inspect ACK packets inside encrypted traffic, such as a WireGuard or IPsec tunnel. Apply it where the plain TCP ACK packets are visible.

## DiffServ

Differentiated Services (DiffServ) classifies packets by their Differentiated Services Code Point (DSCP) and places them into CAKE traffic classes called tins. CAKE applies soft priority between tins: every tin receives service and can borrow unused capacity. The percentage thresholds are not fixed bandwidth limits. For example, Best Effort can use 100% of the link when the other tins are idle.

- `cake-diffserv=diffserv3` (default): Provides Bulk (CS1 and LE), Best Effort (general traffic), and Voice (CS7, CS6, EF, VA, and TOS4) tins. Their thresholds are 6.25%, 100%, and 25%. Voice uses a shorter CoDel interval.
- `cake-diffserv=diffserv4`: Provides Bulk (CS1 and LE), Best Effort (general traffic), Video (AF4x, AF3x, CS3, AF2x, CS2, TOS4, and TOS1), and Voice (CS7, CS6, EF, VA, CS5, and CS4) tins. Their thresholds are 6.25%, 100%, 50%, and 25%.
- `cake-diffserv=diffserv8`: Provides eight tins for networks with a deliberate, detailed DSCP policy.
- `cake-diffserv=besteffort`: Disables priority queuing and places all traffic in one tin. Use this when DSCP markings are absent or must not affect scheduling.
- `cake-diffserv=precedence`: Uses the legacy IP precedence interpretation. Avoid this mode on new configurations.

CAKE does not create trustworthy classifications by itself. Use the DiffServ modes only when you trust the received DSCP markings or set them with a consistent local policy. Incorrect high-priority markings can give traffic unintended service.

## Wash

The `cake-wash=yes` option clears DSCP markings after CAKE uses them for its priority decision. It does not clear Explicit Congestion Notification (ECN) bits.

Enable `cake-wash=yes` at a DiffServ domain boundary when the next network must not inherit the existing DSCP policy. If inbound markings are not trusted and should not affect scheduling, use `cake-diffserv=besteffort`; adding `cake-wash=yes` also clears those markings before forwarding the packets.

## Autorate ingress

The `cake-autorate-ingress` option estimates capacity from the arrival times of ingress packets and adjusts CAKE's internal shaper. An optional `cake-bandwidth` value supplies its initial estimate.

The estimator observes only traffic arriving at this CAKE instance. It cannot measure a bottleneck farther downstream, and it must receive enough traffic before it can increase its estimate. Links with large or rapid capacity changes, such as LTE and 5G, can therefore produce unstable or unexpectedly low rates.

:::warning
Test `cake-autorate-ingress` on the actual link before production use. It is CAKE's built-in estimator and is not the same as external adaptive-rate implementations that continuously measure delay and update the shaper. Use a fixed rate below the reliable link capacity when predictable latency and throughput are more important than following every capacity change.
:::

Do not enable `cake-autorate-ingress` when HTB is intended to control the rate. The option changes CAKE's shaper, not the HTB `max-limit`.
