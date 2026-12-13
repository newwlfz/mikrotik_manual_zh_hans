---
title: "CAKE"
description: 'CAKE (Common Applications Kept Enhanced) is an advanced queue management algorithm for RouterOS that optimizes network traffic handling through bandwidth shaping, flow isolation, and RTT-based congestion control. It supports Diffserv prioritization, ACK filtering, NAT handling, and various overhead compensation schemes for different link technologies.'
tags:
  - 'cake'
  - 'diffserv'
  - 'flow-isolation'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/queues/queue-types/cake
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T07:42:56.286Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## CAKE (Common Applications Kept Enhanced)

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

Remember, these are guidelines, and the best setting depends on the specific characteristics and requirements of your network. If you are unsure, the `internet` setting is a good starting point for most scenarios[[^1]:](https://www.man7.org/linux/man-pages/man8/tc-cake.8.html).

## FLOW ISOLATION PARAMETER

When flow isolation is enabled, CAKE puts packets from different flows into different queues. Each queue maintains its own Active Queue Management (AQM) state, and packets are delivered from each queue fairly using a DRR++ (Deficit Round Robin++) algorithm. This algorithm works to minimize latency for "sparse" flows, or flows that contain fewer packets.

The key aspect here is the method by which CAKE determines different flows, known as "flow isolation." CAKE uses a set-associative hashing algorithm to reduce flow collisions.

1. **flowblind** - This parameter disables flow isolation, and all traffic goes through a single queue for each 'tin' or traffic class. *Useful in scenarios where specific flow isolation is not needed or desired, such as when you want to process all traffic the same way regardless of source or destination.*
2. **srchost -** Here, flows are determined solely by the source address. This could be beneficial on the outgoing path of an Internet Service Provider (ISP) backhaul. *A telecom company might use this to ensure fair use of its backbone network by different regions or customers.*
3. **dsthost -** With this parameter, flows are characterized only by their destination address. This might be beneficial on the incoming path of an ISP backhaul. *An enterprise could use this to balance incoming traffic to its different servers.*
4. **hosts -** In this case, flows are defined by source-destination host pairs. This is host isolation rather than flow isolation. *This might be useful in a data center network, where you want to ensure that communication between specific pairs of servers is fair.*
5. **flows** - Flows are characterized by the entire 5-tuple: source address, destination address, transport protocol, source port, and destination port. This is the kind of flow isolation performed by SFQ and fq\_codel. *This could be used by a cloud provider to ensure fairness among different virtual machines communicating over various protocols and ports.*
6. **dual-srchost** - Here, flows are defined by the 5-tuple, and fairness is applied first over source addresses, then over individual flows. This is a good choice for outgoing traffic from a Local Area Network (LAN) to the Internet. *A university might use this to prevent any single user or device from hogging the internet connection, no matter how many different connections they're using.*
7. **dual-dsthost** - In this case, flows are defined by the 5-tuple, and fairness is applied first over destination addresses, then over individual flows. This is suitable for incoming traffic to a LAN from the internet. *A large company could use this to prevent any single server or system from overwhelming the network's incoming bandwidth.*
8. **triple-isolate** - This is the default setting where flows are defined by the 5-tuple. Fairness is applied over both source and destination addresses intelligently, as well as over individual flows. This prevents any one host on either side of the link from monopolizing it with a large number of flows. *An Internet Service Provider (ISP) might use this to ensure fair service to all its customers, regardless of how many connections they have and whether they.*

## Ack Filter

ACK or acknowledgment filters are a feature of the Cake algorithm that allows for the handling of TCP ACK (acknowledgment) packets. TCP ACK packets are essential to the function of the TCP protocol; they acknowledge the receipt of TCP segments, providing a form of flow control. However, these packets can consume a significant portion of your upload bandwidth, especially when downloading large files. By implementing ACK filtering, Cake can compress these ACKs, reducing their impact on upload bandwidth.

1. **ack-filter** - This enables the ACK filter feature. With this option, Cake will attempt to identify and filter out ACK packets that do not convey significant new information or do not need to be sent immediately, helping to improve the utilization of the upload bandwidth.
2. **ack-filter-aggressive** - This is a more aggressive version of the ack-filter option. It will result in more ACK packets being compressed or filtered out, which can lead to further improvements in upload bandwidth utilization but may potentially impact TCP performance. The use of the ack-filter or ack-filter-aggressive options depends on your specific network conditions and requirements. For instance, if you find that ACK packets are using a large portion of your available upload bandwidth, then enabling the ACK filter might help. On the other hand, if you're experiencing issues with TCP performance and suspect that ACK filtering might be contributing, you could try disabling it or using the less aggressive option.

## Wash

The "wash" option in the CAKE queue discipline is used to address the issue of frequently mis-marked traffic entering or exiting a DiffServ (Differentiated Services) domain. When traffic passes through networks or providers, there is a chance that the DSCP (Differentiated Services Code Point) markings could be modified or incorrectly assigned.

To illustrate this with a real-life example and analogy:

Let's imagine you are running a busy airport. Different airlines have assigned different priority levels to their passengers based on their ticket classes (economy, business, first-class). These priority levels are analogous to the DSCP markings in a network.

However, as passengers move through various transit airports, there is a possibility that the assigned priority levels could be changed or mis-marked due to different airline policies or inconsistencies at the transit airports. This is similar to the mis-marking of traffic in transit networks.

Now, in the context of the airport, let's assume that upon arrival at your airport, passengers are divided into separate queues based on their priority levels. This division ensures that passengers in higher-priority classes are processed more quickly and receive better service.

However, because the priority levels assigned at previous airports may not be reliable, it becomes necessary to "wash" or clear the assigned priority levels before the passengers enter the queues at your airport. This is similar to the "wash" option in CAKE, which clears extra DSCP markings after priority queuing has taken place.

In situations where inbound traffic's DSCP markings cannot be trusted (similar to cases like Comcast Cable), it is recommended to use a single queue "besteffort" mode with the "wash" option. This means that all incoming traffic is treated as the default "best effort" class, and any potentially unreliable or mis-marked DSCP values are cleared before further processing.

In our airport analogy, using a single queue "besteffort" mode with "wash" would mean that regardless of the priority assigned at previous airports, all passengers are initially treated as standard passengers (best effort class) until their priority can be accurately determined and assigned at your airport.

This approach ensures that even if the DSCP markings of incoming traffic have been mis-marked or modified during transit, the traffic is treated fairly and uniformly within your network, without relying on potentially unreliable markings from external sources.

By applying the "wash" option in CAKE, network administrators can mitigate the impact of mis-marked or modified DSCP markings, providing a more consistent and reliable Quality of Service (QoS) treatment within their network domain.

## Diffserv RFC2474 and RFC2475

Diffserv (Differentiated Services) is a mechanism used to prioritize and classify network traffic based on the Diffserv field in the IP packet header. CAKE (Common Applications Kept Enhanced) provides Diffserv support, allowing traffic to be divided into "tins" (traffic classes) and applying different treatment to each tin. Here's a breakdown of the Diffserv presets in CAKE along with real-world examples:

**besteffort** - The "besteffort" preset in CAKE disables priority queuing and places all traffic into a single tin. This means that all traffic is treated equally without any specific prioritization. *This preset can be suitable for non-critical or low-priority traffic, such as general web browsing or background file downloads, where equal treatment is sufficient.*

**precedence** - The "precedence" preset enables the legacy interpretation of the TOS (Type of Service) "Precedence" field. However, its usage on the modern internet is discouraged, as it is an outdated mechanism. *In the past, this field was used to indicate different levels of priority, such as high, medium, or low, but it is no longer widely used or recommended.*

**diffserv4** - The "diffserv4" preset provides a general-purpose Diffserv implementation with four tins:

1. **Bulk**: This tin corresponds to CS1 (Class Selector 1) or LE (Lower Effort), and it has a threshold of 6.25%. Traffic in this tin typically has a low priority.
2. **Best Effort**: This tin is for general traffic that doesn't fall into any specific Diffserv class. It has a threshold of 100%, meaning it receives all remaining bandwidth.
3. **Video**: This tin encompasses AF4x, AF3x, CS3, AF2x, CS2, TOS4, and TOS1. It has a threshold of 50%, providing a moderate priority for video traffic.
4. **Voice**: This tin covers CS7, CS6, EF (Expedited Forwarding), VA (Voice Admit), CS5, and CS4. It has a threshold of 25%, giving high priority to voice traffic.

*In a network where video streaming, voice over IP (VoIP), and general internet traffic coexist, this preset can ensure that video and voice traffic receive appropriate priority, while bulk and best-effort traffic are handled accordingly.*

**diffserv3**(default) - The "diffserv3" preset is the default Diffserv implementation in CAKE, providing three tins:

1. **Bulk**: Similar to the "diffserv4" preset, this tin represents CS1 or LE with a 6.25% threshold, serving as a low-priority traffic class.
2. **Best Effort:** This tin is for general traffic and has a threshold of 100%, treating all remaining traffic equally.
3. **Voice**: This tin covers CS7, CS6, EF, VA, and TOS4. It has a threshold of 25% and applies a reduced CoDel (Controlled Delay) interval, giving high priority to voice traffic.

*In a network where voice traffic requires high priority, such as a VoIP system, while other traffic falls into a general category, the "diffserv3" preset can ensure appropriate priority for voice packets while maintaining fairness for other traffic.*

**diffserv8**- is a more advanced purpose diffserv with 8 tins:

The 8 classes in DiffServ8 are mapped to different types of network traffic based on their importance, using decimal values for Differentiated Services Code Point (DSCP):

1. **Network Control** (48-63): Highest priority, often used for critical network traffic like routing information.
2. **Telephony** (46): Traffic sensitive to latency, such as VoIP.
3. **Signaling** (32-39): Control signals for real-time applications.
4. **Multimedia Conferencing** (24-31): Video conferencing traffic.
5. **Real-time Interactive** (40-45): Interactive applications, such as gaming.
6. **Multimedia Streaming** (16-23): Streaming video and audio.
7. **Low Latency Data** (8-15): Traffic requiring low latency, like financial transactions.
8. **Best Effort** (0-7): Default traffic class with no special priority.

## Autorate Ingress

When using the `cake-autorate-ingress` option in the CAKE queue discipline, CAKE automatically determines the download speed based on observed packet arrival times. Here's how it works:

1. **Monitoring Packet Arrival Times**: CAKE continuously monitors the arrival times of incoming packets. It keeps track of the time intervals between consecutive packets to estimate the rate at which packets are being received.
2. **Calculating Average Packet Arrival Rate**: CAKE calculates the average packet arrival rate based on the observed arrival times. By dividing the number of received packets by the total time elapsed, it determines the average rate at which packets are arriving.
3. **Deriving Download Speed**: From the average packet arrival rate, CAKE infers the download speed or throughput of the network connection. It assumes that the packet arrival rate corresponds to the download speed, given that each packet represents a certain amount of data.
4. **Dynamic Adjustment**: As CAKE continues to monitor packet arrival times, it adjusts the download speed estimation dynamically. If the arrival rate increases, CAKE will update the download speed estimate to reflect the higher throughput. Conversely, if the arrival rate decreases, CAKE will adjust the estimate accordingly.

By automatically determining the download speed, CAKE adapts to changes in the network conditions and ensures that traffic shaping and queuing algorithms are adjusted to optimize the utilization of available bandwidth.

It's worth noting that while CAKE can estimate the download speed based on packet arrival times, it does not have direct knowledge of the link capacity or the true download speed as reported by the network equipment or service provider. Instead, it relies on observed packet arrival rates to approximate the download speed for traffic shaping purposes.
