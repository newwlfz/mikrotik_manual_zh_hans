---
title: "CAKE"
description: "CAKE（Common Applications Kept Enhanced）是 RouterOS 的一种高级队列管理算法，通过带宽整形、流隔离和基于 RTT 的拥塞控制来优化网络流量处理。它支持 Diffserv 优先级、ACK 过滤、NAT 处理，以及适用于不同链路技术的多种开销补偿方案。"
tags:
  - 'cake'
  - 'diffserv'
  - 'flow-isolation'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/queues/queue-types/cake
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T12:09:50.128Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## CAKE（通用应用增强） {#cake-common-applications-kept-enhanced}

### 描述 {#description}

CAKE（Common Applications Kept Enhanced）是一种现代化的高级队列管理算法，旨在应对不断变化的网络状况和不同类型的流量。它的开发目标是解决旧算法的局限，并为若干常见网络问题提供一体化解决方案。

CAKE 的思路是：以最少的配置和调优维持公平性、尽量抑制缓冲区膨胀（bufferbloat），并管理不同类型的流量。这通过多种技术实现，包括流隔离、带宽整形以及小数据包的优先处理。

| Property | Description |
| :-- | :-- |
| Bandwidth Limit: | 用于手动设置 CAKE 整形器的带宽限制。例如，如果已知 ISP 提供的是 100Mbps 连接，可将速率设为 100Mbps，以免 CAKE 尝试使用超过可用带宽的容量。 |
| Autorate Ingress | 适用于连接质量波动的情况。例如，在使用会随信号强度剧烈波动的蜂窝数据连接时，该选项允许 CAKE 动态调整整形器带宽，以匹配链路的估计容量。 |
| Overhead | CAKE 队列规则中的 overhead 参数用于指定整形流量时需计入的每数据包开销（以字节为单位）。在使用 DSL 等技术时这一点尤为重要，因为协议封装会给每个数据包增加额外字节。准确计入这些开销，可以更精确地控制实际使用的带宽。 |
| MPU | 最小数据包单元（MPU）参数可将每个数据包的大小向上取整到指定的最小值。这适用于具有最小数据包大小的链路层技术。例如，如果链路层技术的最小数据包大小为 64 字节，可为 CAKE 配置 `mpu 64`。 |
| ATM | 用于异步传输模式（ATM），这是一种常用于 DSL 宽带连接的网络技术。ATM 使用固定的 53 字节信元，每个信元可承载 48 字节净荷。`atm` 关键字用于补偿该开销。 |
| Overhead Scheme | CAKE 的开销补偿功能可以计入各种链路层技术所增加的额外字节，在某些情况下这些字节相当可观。这一点很重要，因为 CAKE 依据 Linux 内核所报告的数据包大小工作，而该大小并不包含这些额外字节。如果不计入开销，CAKE 的整形器可能允许超过链路实际处理能力的数据进入链路，从而导致意外的数据包丢失。 |
| RTT | 手动指定 RTT。适用于明确知道自己要使用何种 RTT 的高级用户。 |
| RTT Scheme | CAKE 队列规则允许指定其在管理流量时应考虑的往返时间（RTT）。这很重要，因为数据包从源到目的再返回所需的时间会影响 CAKE 管理网络拥塞的方式。如果网络的实际 RTT 接近所指定的值，网络的吞吐量和时延都应能得到良好的管理。 |
| Diffserv | Diffserv（区分服务）是一种基于 IP 数据包头部的 Diffserv 字段对网络流量进行优先级划分和分类的机制。CAKE（Common Applications Kept Enhanced）提供 Diffserv 支持，可将流量划分为“tin”（流量类别），并对每个 tin 采取不同的处理方式。 |
| Flow Mode | 启用流隔离后，CAKE 会将来自不同流的数据包放入不同的队列。每个队列维护各自的主动队列管理（AQM）状态，并通过 DRR++（Deficit Round Robin++）算法在各队列之间公平地发送数据包。该算法旨在尽量降低“稀疏”流（即数据包较少的流）的时延。 |
| ACK Filter | ACK 或确认过滤器是 Cake 算法的一项功能，用于处理 TCP ACK（确认）数据包。TCP ACK 数据包对 TCP 协议的正常工作至关重要：它们确认 TCP 报文段的接收，构成一种流量控制。然而，这些数据包可能占用相当一部分上行带宽，尤其是在下载大文件时。通过实施 ACK 过滤，Cake 可以压缩这些 ACK，从而减轻它们对上上行带宽的影响。 |
| NAT | 这些选项控制在使用网络地址转换（NAT）时 CAKE 如何处理流量。`nat` 使 CAKE 在隔离流时考虑 NAT 之后的地址和端口，这在同时对所连设备执行 NAT 的路由器上整形流量时很有用。 |
| Wash | CAKE 队列规则中的 “wash” 选项用于解决进出 DiffServ（区分服务）域的流量经常被错误标记的问题。当流量经过网络或运营商时，DSCP（区分服务代码点）标记有可能被修改或错误分配。 |

## 开销方案 {#overhead-schemes}

CAKE 的开销补偿功能可以计入各种链路层技术所增加的额外字节，在某些情况下这些字节相当可观。这一点很重要，因为 CAKE 依据 Linux 内核所报告的数据包大小工作，而该大小并不包含这些额外字节。如果不计入开销，CAKE 的整形器可能允许超过链路实际处理能力的数据进入链路，从而导致意外的数据包丢失。

1. **手动指定开销**：可以手动指定以字节为单位的开销。例如，如果知道链路层会给每个数据包增加 18 字节开销，可为 CAKE 配置 `overhead 18`。也接受负值，范围为 -64 到 256 字节。
2. **MPU**：最小数据包单元（MPU）参数可将每个数据包的大小向上取整到指定的最小值。这适用于具有最小数据包大小的链路层技术。例如，如果链路层技术的最小数据包大小为 64 字节，可为 CAKE 配置 `mpu 64`。
3. **ATM**：用于异步传输模式（ATM），这是一种常用于 DSL 宽带连接的网络技术。ATM 使用固定的 53 字节信元，每个信元可承载 48 字节净荷。`atm` 关键字用于补偿该开销。
4. **PTM**：用于分组传输模式（PTM），这是另一种常用于 VDSL2 连接的网络技术。PTM 使用 64b/65b 编码方案，会小幅降低可用带宽。`ptm` 关键字用于补偿该开销。
5. **故障安全开销关键字**：提供 `raw` 和 `conservative` 关键字用于快速粗略的配置。`raw` 会关闭 CAKE 中的所有开销补偿，而 `conservative` 补偿的开销比任何广泛部署的链路技术可能产生的开销都多。
6. **ADSL 开销关键字**：大多数 ADSL 调制解调器使用 ATM 信元成帧，并因所使用的 PPPoA 或 PPPoE 协议而产生额外开销。提供 `pppoa-vcmux`、`pppoe-llc` 等关键字来计入这些开销。
7. **VDSL2 开销关键字**：VDSL2 使用 PTM 而非 ATM，也可能使用 PPPoE。提供 `pppoe-ptm` 和 `bridged-ptm` 等关键字来计入这些开销。
8. **DOCSIS 电缆开销关键字**：DOCSIS 是通过有线电视基础设施提供互联网服务的标准。提供 `docsis` 关键字来计入 DOCSIS 的开销。
9. **以太网开销关键字**：这些关键字计入以太网帧的开销，包括前导码、帧间隔和帧校验序列。`ethernet` 和 `ether-vlan` 分别用于以太网和带 VLAN 的以太网[[^1]:](https://www.man7.org/linux/man-pages/man8/tc-cake.8.html).

## RTT 方案 {#rtt-schemes}

CAKE 队列规则允许指定在管理流量时应考虑的往返时间（RTT）。这一点很重要，因为数据包从源到目的地再返回所需的时间会影响 CAKE 管理网络拥塞的方式。如果网络的实际 RTT 接近指定值，网络的吞吐量和延迟都应能得到良好管理。

以下是可用的 RTT 设置、它们的含义以及适用场景：

1. `rtt TIME`：手动指定 RTT。适用于明确知道要使用哪个 RTT 的高级用户。
2. `datacentre`：适用于性能极高的网络，例如数据中心中的 10 Gigabit Ethernet（10GigE）网络。假定 RTT 为 100 微秒。示例：用于在高容量数据中心管理网络流量。
3. `lan`：适用于纯以太网网络，例如家庭或办公环境中的网络。假定 RTT 为 1 毫秒。示例：用于在有线家庭或办公网络中管理流量；为互联网接入链路做流量整形时不适用。
4. `metro`：适用于主要在同一城市内的流量。假定 RTT 为 10 毫秒。示例：用于为同一城市内的网络（例如全市企业网络）管理流量。
5. `regional`：适用于主要在一个欧洲国家范围内的流量。假定 RTT 为 30 毫秒。示例：用于为覆盖一个国家的网络管理流量。
6. `internet`：适用于大多数互联网流量。假定 RTT 为 100 毫秒。示例：用于在典型宽带连接上管理一般互联网流量。
7. `oceanic`：适用于延迟通常高于平均水平的互联网流量，例如澳大利亚和新西兰用户常遇到的延迟。假定 RTT 为 300 毫秒。示例：用于在延迟较高的地点（如澳大利亚或新西兰）管理流量。
8. `satellite`：适用于通过地球同步卫星传输的流量。假定 RTT 为 1000 毫秒（1 秒）。示例：用于为使用卫星互联网连接的网络管理流量。
9. `interplanetary`：禁用主动队列管理（AQM）操作，因为 RTT 太长（3600 秒）。之所以命名为“interplanetary”，是因为从地球到木星的单向信号传播时间约为 33 至 53 分钟（平均约 43 分钟），往返时间因此约为 66 至 106 分钟。示例：通常不用于标准网络场景，但在延迟极高的场景（例如实验性长距离通信场景）中可能有用。

请记住，这些是指导原则，最佳设置取决于网络的具体特征和需求。如果不确定，`internet` 设置对大多数场景而言是良好的起点[[^1]:](https://www.man7.org/linux/man-pages/man8/tc-cake.8.html)。

## 流隔离参数 {#flow-isolation-parameter}

启用流隔离后，CAKE 会将来自不同流的数据包放入不同队列。每个队列维护自身的主动队列管理（AQM）状态，并通过 DRR++（Deficit Round Robin++）算法公平地从各队列交付数据包。该算法旨在最小化“稀疏”流（即包含较少数据包的流）的延迟。

这里的关键在于 CAKE 判定不同流的方法，即“流隔离”。CAKE 使用组相联哈希算法来减少流冲突。

1. **flowblind** - 该参数禁用流隔离，所有流量都经过每个“tin”或流量类对应的单一队列。*适用于不需要或不希望进行特定流隔离的场景，例如无论源或目的如何，都希望以相同方式处理所有流量时。*
2. **srchost -** 此处，流仅由源地址确定。这在互联网服务提供商（ISP）回传链路的出方向路径上可能是有益的。*电信公司可能使用它来确保不同地区或客户公平使用其骨干网。*
3. **dsthost -** 使用该参数时，流仅以目的地址为特征。这在 ISP 回传链路的入方向路径上可能是有益的。*企业可能使用它来将入向流量均衡到不同的服务器。*
4. **hosts -** 在这种情况下，流由源-目的主机对定义。这是主机隔离，而不是流隔离。*这在数据中心网络中可能很有用，因为你希望确保特定服务器对之间的通信是公平的。*
5. **flows -** 流由整个五元组来标识：源地址、目的地址、传输协议、源端口和目的端口。这就是 SFQ 和 fq\_codel 所执行的流隔离类型。*云提供商可能使用它来确保在不同协议和端口上通信的不同虚拟机之间的公平性。*
6. **dual-srchost -** 此处，流由五元组定义，并且首先在源地址之间、然后在各个流之间应用公平性。对于从局域网（LAN）到互联网的出向流量来说，这是一个不错的选择。*大学可能使用它来防止任何单个用户或设备霸占互联网连接，无论他们使用了多少个不同的连接。*
7. **dual-dsthost -** 在这种情况下，流由五元组定义，并且首先在目的地址之间、然后在各个流之间应用公平性。这适用于从互联网到局域网的入向流量。*大型公司可能使用它来防止任何单个服务器或系统占满网络的入向带宽。*
8. **triple-isolate -** 这是默认设置，其中流由五元组定义。公平性会智能地同时应用于源地址和目的地址，以及各个流。这可以防止链路任意一端的任何单个主机通过大量流来独占链路。*互联网服务提供商（ISP）可能使用它来确保为其所有客户提供公平的服务，无论他们有多少连接，以及他们是否。*

## ACK 过滤器 {#ack-filter}

ACK 或确认过滤器是 Cake 算法的一项功能，允许处理 TCP ACK（确认）数据包。TCP ACK 数据包对 TCP 协议的功能至关重要；它们确认 TCP 段的接收，提供一种流量控制形式。然而，这些数据包可能会消耗你上行带宽的很大一部分，尤其是在下载大文件时。通过实施 ACK 过滤，Cake 可以压缩这些 ACK，从而减少它们对上行带宽的影响。

1. **ack-filter**：启用 ACK 过滤功能。启用此选项后，Cake 会尝试识别并过滤掉那些不携带重要新信息或无需立即发送的 ACK 数据包，从而有助于提高上行带宽的利用率。
2. **ack-filter-aggressive**：这是 ack-filter 选项的更激进版本。它会压缩或过滤掉更多 ACK 数据包，这可能进一步提高上行带宽利用率，但可能影响 TCP 性能。是否使用 ack-filter 或 ack-filter-aggressive 选项取决于具体的网络状况和需求。例如，如果发现 ACK 数据包占用了大量可用上行带宽，启用 ACK 过滤器可能有帮助。另一方面，如果遇到 TCP 性能问题并怀疑是 ACK 过滤导致的，可以尝试禁用它或使用较不激进的选项。

## Wash

CAKE 队列规则中的“wash”选项用于解决频繁被错误标记的流量进入或离开 DiffServ（区分服务）域的问题。当流量经过网络或服务提供商时，DSCP（区分服务代码点）标记有可能被修改或错误分配。

下面用现实生活中的例子和类比来说明：

设想你正在经营一座繁忙的机场。不同航空公司根据乘客的舱位等级（经济舱、商务舱、头等舱）为其分配了不同的优先级。这些优先级类似于网络中的 DSCP 标记。

然而，当乘客经过各个中转机场时，由于不同航空公司的政策或中转机场的不一致，已分配的优先级可能会被更改或错误标记。这类似于传输网络中流量的错误标记。

现在，在机场场景中，假设乘客抵达你的机场后，会根据其优先级被分到不同的队列中。这种划分可确保高优先级等级的乘客更快得到处理，并获得更好的服务。

然而，由于在之前机场分配的优先级可能不可靠，因此有必要在乘客进入你的机场队列之前，对已分配的优先级进行“wash”或清除。这类似于 CAKE 中的“wash”选项，该选项在完成优先级排队后清除额外的 DSCP 标记。

在入站流量的 DSCP 标记不可信的情况下（类似于 Comcast Cable 等情况），建议使用带有“wash”选项的单一队列“besteffort”模式。这意味着所有入站流量都被视为默认的“best effort”类，并且在进一步处理之前，任何可能不可靠或错误标记的 DSCP 值都会被清除。

在机场类比中，使用单一队列的“besteffort”模式并配合“wash”，意味着无论在前序机场分配了何种优先级，所有乘客最初都会被视为标准乘客（best effort 类），直到其优先级能在你的机场被准确判定并分配。

此方法确保：即使入站流量的 DSCP 标记在传输途中被错误标记或修改，流量在你的网络内也会得到公平且一致的处理，而无需依赖来自外部来源且可能不可靠的标记。

通过在 CAKE 中应用“wash”选项，网络管理员可以减轻错误标记或修改过的 DSCP 标记带来的影响，在其网络域内提供更一致、更可靠的 QoS（服务质量）处理。

## Diffserv RFC2474 和 RFC2475 {#diffserv-rfc2474-and-rfc2475}

Diffserv（Differentiated Services，区分服务）是一种机制，用于根据 IP 数据包头部中的 Diffserv 字段对网络流量进行优先级划分和分类。CAKE（Common Applications Kept Enhanced）提供 Diffserv 支持，可将流量划分为多个“tin”（流量类别），并对每个 tin 应用不同的处理方式。下面介绍 CAKE 中的 Diffserv 预设，并给出实际示例：

**besteffort** - CAKE 中的“besteffort”预设会禁用优先级队列，并将所有流量放入同一个 tin。这意味着所有流量都受到同等对待，不进行任何特定的优先级划分。*该预设适用于非关键或低优先级的流量，例如普通网页浏览或后台文件下载，在这些场景中同等对待已经足够。*

**precedence** - “precedence”预设启用对 TOS（Type of Service，服务类型）中“Precedence”字段的传统解释。不过，该机制已经过时，不建议在现代互联网上使用。*过去，该字段用于表示不同的优先级，例如高、中、低，但如今已不再广泛使用或推荐。*

**diffserv4** - “diffserv4”预设提供一种通用的 Diffserv 实现，包含四个 tin：

1. **Bulk**：该优先级队列对应 CS1（Class Selector 1）或 LE（Lower Effort），阈值为 6.25%。此队列中的流量通常优先级较低。
2. **Best Effort**：该优先级队列用于不属于任何特定 Diffserv 类别的普通流量。其阈值为 100%，即获得全部剩余带宽。
3. **Video**：该优先级队列涵盖 AF4x、AF3x、CS3、AF2x、CS2、TOS4 和 TOS1。其阈值为 50%，为视频流量提供中等优先级。
4. **Voice**：该优先级队列涵盖 CS7、CS6、EF（Expedited Forwarding）、VA（Voice Admit）、CS5 和 CS4。其阈值为 25%，为语音流量提供高优先级。

*在视频流、IP 语音（VoIP）和普通互联网流量并存的网络中，该预设可确保视频和语音流量获得适当的优先级，同时相应处理 Bulk 和 Best Effort 流量。*

**diffserv3**（默认） - “diffserv3” 预设是 CAKE 中默认的 Diffserv 实现，提供三个优先级队列：

1. **Bulk**：与 “diffserv4” 预设类似，该优先级队列表示 CS1 或 LE，阈值为 6.25%，作为低优先级流量类别。
2. **Best Effort：** 该优先级队列用于普通流量，阈值为 100%，平等对待所有剩余流量。
3. **Voice**：该优先级队列涵盖 CS7、CS6、EF、VA 和 TOS4。其阈值为 25%，并采用缩短的 CoDel（Controlled Delay）间隔，为语音流量提供高优先级。

*In a network where voice traffic requires high priority, such as a VoIP system, while other traffic falls into a general category, the "diffserv3" preset can ensure appropriate priority for voice packets while maintaining fairness for other traffic.*

**diffserv8**- 是更高级的专用 diffserv，包含 8 个流量等级：

DiffServ8 中的 8 个类别根据其重要性映射到不同类型的网络流量，并使用十进制值表示区分服务代码点（DSCP）：

1. **Network Control** (48-63): Highest priority, often used for critical network traffic like routing information.
2. **Telephony** (46): Traffic sensitive to latency, such as VoIP.
3. **Signaling** (32-39): Control signals for real-time applications.
4. **Multimedia Conferencing** (24-31): Video conferencing traffic.
5. **Real-time Interactive** (40-45): Interactive applications, such as gaming.
6. **Multimedia Streaming** (16-23): Streaming video and audio.
7. **Low Latency Data** (8-15): Traffic requiring low latency, like financial transactions.
8. **Best Effort** (0-7): Default traffic class with no special priority.

## Autorate Ingress

在 CAKE 队列规则中使用 `cake-autorate-ingress` 选项时，CAKE 会根据观测到的数据包到达时间自动确定下载速度。其工作原理如下：

1. **监测数据包到达时间**：CAKE 持续监测进入数据包的到达时间。它记录相邻数据包之间的时间间隔，以估算数据包的接收速率。
2. **计算平均数据包到达速率**：CAKE 根据观测到的到达时间计算平均数据包到达速率。用接收到的数据包数量除以经过的总时间，即可得出数据包到达的平均速率。
3. **推算下载速度**：由平均数据包到达速率，CAKE 推断出网络连接的下载速度或吞吐量。由于每个数据包都代表一定数量的数据，它假定数据包到达速率与下载速度相对应。
4. **动态调整**：随着 CAKE 持续监测数据包到达时间，它会动态调整下载速度的估算值。如果到达速率上升，CAKE 会更新下载速度估算值以反映更高的吞吐量；反之，如果到达速率下降，CAKE 也会相应地调整估算值。

通过自动确定下载速度，CAKE 能够适应网络状况的变化，并确保流量整形与队列算法得到调整，从而优化可用带宽的利用率。

需要注意的是，尽管 CAKE 可以根据数据包到达时间估算下载速度，但它并不直接了解链路容量，也不了解网络设备或服务提供商所报告的真实下载速度。它依靠观测到的数据包到达速率来近似得到用于流量整形的下载速度。
