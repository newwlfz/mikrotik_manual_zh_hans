---
sidebar_key: "cli-reference/interface/bonding"
title: "bonding"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bonding
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/bonding 
**类型：** Directory

[Bonding](/docs/cli-reference/interface/bonding) 用于高可用性解决方案中。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled.</ArgTableRow>
<ArgTableRow arg="R" typ="running">running.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">bonding 接口的名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">最大传输单元，单位为字节。必须小于或等于 bonding 从接口的最小 L2MTU 值。</ArgTableRow>
<ArgTableRow arg="forced-mac-address" typ="macAddr">默认情况下，bonding 接口将使用第一个选定从接口的 MAC 地址。此属性允许为 bond 接口配置静态 MAC 地址（全零、广播或组播地址不适用）。RouterOS 会自动更改从接口的 MAC 地址，并将在 [`/interface/ethernet`](/docs/cli-reference/interface/ethernet) 配置导出中可见</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">[地址解析协议](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together)模式。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">未从该 IP 收到数据包后，ARP 记录在 ARP 表中保留的时长。值 auto 等于 IP/Settings 中 arp-timeout 的值，默认为 30s。</ArgTableRow>
<ArgTableRow arg="slaves" typ="multi { array-id, slave: iface_enum
 }">至少两个类以太网接口，以逗号分隔，将用于绑定。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (balance-rr | active-backup | balance-xor | broadcast | 802.3ad | balance-tlb | balance-alb) { balance-rr:0, active-backup:1, balance-xor:2, broadcast:3, 802.3ad:4, balance-tlb:5, balance-alb:6 }">
指定一种 bonding 策略。
- `802.3ad` - LACP，IEEE 802.3ad 动态链路聚合。在此模式下，接口聚合为一个组，其中每个从接口共享相同速率。它提供容错和负载均衡。传出流量的从接口选择根据 `transmit-hash-policy` 进行。
- `active-backup` - 提供链路备份，同一时间只有一个从接口处于活动状态。
- `balance-alb` - 自适应负载均衡，传出和传入流量均进行均衡。设备驱动程序应支持更改其 MAC 地址。
- `balance-rr` - 轮询负载均衡。bonding 接口中的从接口将按顺序发送和接收数据。它提供负载均衡和容错。
- `balance-tlb` - 传出流量根据当前负载进行分配。传入流量不进行均衡，由当前从接口接收。如果接收从接口发生故障，则另一个从接口接管故障从接口的 MAC 地址。
- `balance-xor` - 静态 LAG，基于 `transmit-hash-policy` 进行传输。此模式提供负载均衡和容错。
- `broadcast` - 在所有接口上广播相同的数据。这提供容错，但会降低某些较慢机器上的流量吞吐量。
配备 Marvell Prestera 交换机和 88E6393X、88E6191X、88E6190 交换芯片的 MikroTik 设备支持 bonding 接口的网桥硬件卸载。  
只有 `802.3ad`（LACP）、`balance-xor`（静态 LAG）和 `active-backup` bonding 模式支持硬件卸载，其他 bonding 模式将使用 CPU 的资源。
</ArgTableRow>
<ArgTableRow arg="primary" typ="iface_enum { none:0 }">控制活动从接口之间的主接口，仅适用于 `active-backup`、`balance-tlb` 和 `balance-alb` 模式。对于 `active-backup` 模式，它控制由哪个运行中的接口负责发送和接收流量。对于 `balance-tlb` 模式，它控制由哪个运行中的接口负责接收全部流量；而对于 `balance-alb` 模式，它控制由哪个接口负责接收非均衡流量（即非 IPv4 流量）。如果未将任何接口选为主接口，设备会自动选择配置中的第一个接口。</ArgTableRow>
<ArgTableRow arg="link-monitoring" typ="enum (none | arp | mii) { none:0, arp:1, mii:2 }">
用于监控链路的模式。某些绑定模式需要特定的链路监控才能正常工作。
- `arp` - 使用 ARP 判断远端接口是否可达。
- `mii` - 使用媒体独立接口判断链路状态。链路状态的判断依赖于设备驱动程序。
- `none` - 不进行链路监控。
</ArgTableRow>

<ArgTableRow arg="arp-interval" typ="time">时间（毫秒），定义监控 ARP 请求的频率。</ArgTableRow>
<ArgTableRow arg="arp-ip-targets" typ="multi { array-id, arp-target: ipAddr
 }">当 `link-monitoring` 设置为 `arp` 时将监控的 IP 目标地址。可指定多个 IP 地址，用逗号分隔。</ArgTableRow>
<ArgTableRow arg="mii-interval" typ="time">监控链路故障的频率（仅在 `link-monitoring` 为 `mii` 时使用）。</ArgTableRow>
<ArgTableRow arg="down-delay" typ="time">如果检测到链路故障，bonding 接口将在 down-delay 时间内被禁用。仅当 link-monitoring 设置为 mii 时生效。</ArgTableRow>
<ArgTableRow arg="up-delay" typ="time">如果链路已启动，bonding 接口将在 up-delay 时间内被禁用。仅当 link-monitoring 设置为 mii 时生效。</ArgTableRow>
<ArgTableRow arg="lacp-rate" typ="enum (30secs | 1sec) { 30secs:0, 1sec:1 }">LACP rate 指定 bonding 对等体之间交换 LACPDU 的频率。`1sec` - 短超时。`30secs` - 长超时。</ArgTableRow>
<ArgTableRow arg="transmit-hash-policy" typ="enum (layer-2 | layer-3-and-4 | layer-2-and-3 | encap-2-and-3 | encap-3-and-4) { layer-2:0, layer-3-and-4:1, layer-2-and-3:2, encap-2-and-3:3, encap-3-and-4:4 }">
选择 balance-xor 和 802.3ad 模式下用于选择从接口的传输哈希策略。
- `layer-2` - 使用硬件 MAC 地址的 XOR 生成哈希。此算法会将发往特定网络对等体的所有流量放在同一从接口上。此算法符合 802.3ad。
- `layer-2-and-3` - 此策略结合第 2 层和第 3 层协议信息生成哈希。使用硬件 MAC 地址和 IP 地址的 XOR 生成哈希。此算法会将发往特定网络对等体的所有流量放在同一从接口上。对于非 IP 流量，公式与 layer2 传输哈希策略相同。此策略旨在提供比仅使用 layer2 更均衡的流量分布，尤其是在需要通过第 3 层网关设备才能访问大多数目标的环境中。此算法符合 802.3ad。
- `layer-3-and-4` - 此策略在可用时使用上层协议信息生成哈希。这允许发往特定网络对等体的流量跨越多个从接口，但单个连接不会跨越多个从接口。对于分片的 TCP 或 UDP 数据包以及所有其他 IP 协议流量，会省略源端口和目标端口信息。对于非 IP 流量，公式与 layer2 传输哈希策略相同。此算法不完全符合 802.3ad。
- `encap-2-and-3` - 此策略在流量分配方面与 layer-2-and-3 方法类似，但还会通过一个处理过程分析封装数据包的头部。如果使用封装协议（如隧道），它可能会选择内层头部而非外层头部。当 6to4、GRE、GRE6、IPIP、IPIP6、PPPoE 或 PPTP 等隧道运行在 bonding 接口上时，RouterOS 可以使用此功能。
- `encap-3-and-4` - 此策略在流量分配方面与 layer-3-and-4 方法类似，但还会通过一个处理过程分析封装数据包的头部。如果使用封装协议（如隧道），它可能会选择内层头部而非外层头部。当 6to4、GRE、GRE6、IPIP、IPIP6、PPPoE 或 PPTP 等隧道运行在 bonding 接口上时，RouterOS 可以使用此功能。
</ArgTableRow>

<ArgTableRow arg="min-links" typ="num">需要多少个活动从链路才能使 bonding 激活。</ArgTableRow>
<ArgTableRow arg="mlag-id" typ="num">更改 bonding 接口的 [MLAG](/docs/high-availability-solutions/multi-chassis-link-aggregation-group) ID。两台对等设备上应使用相同的 MLAG ID，才能成功创建单个 MLAG。[`mlag-peer-port`](/docs/cli-reference/interface/bridge#mlag-peer-port) 不应配置 MLAG ID。</ArgTableRow>
<ArgTableRow arg="lacp-user-key" typ="num">指定端口键的高 10 位。低 6 位根据各端口的链路速率和双工模式自动分配。</ArgTableRow>
<ArgTableRow arg="lacp-mode" typ="enum (passive | active) { passive:0, active:1 }">
指定端口以主动方式还是被动方式参与 LACP。
- `active` - 端口主动发起 LACP 通信。
- `passive` - 端口仅响应 LACP 报文。
</ArgTableRow>

<ArgTableRow arg="lacp-strict" typ="bool">
启用后，`min-links` 仅统计处于活动聚合器（aggregator）中、且处于 collecting 和 distributing 状态的从属接口。只有当相应数量的从属接口完成 LACP 协商后，bond 才会报告为 running。禁用后，它统计活动聚合器中链路正常的从属接口数量；在没有 LACP 对端的情况下，该数量通常为 1。请与 `min-links` 一起使用。详情请参阅 [Bonding](/docs/cli-reference/interface/bonding)。仅适用于 `802.3ad` 模式。  
默认值：no。
</ArgTableRow>
<ArgTableRow arg="lacp-system-id" typ="macAddr">指定用于 LACP 协商的 LACP system ID。</ArgTableRow>
<ArgTableRow arg="lacp-system-priority" typ="num">指定用于 LACP 协商的 LACP system priority。</ArgTableRow>
<ArgTableRow arg="esi" typ="object { esi-value: super { byte0: string
, [byte1] :string
, [byte2] :string
, [byte3] :string
, [byte4] :string
, [byte5] :string
, [byte6] :string
, [byte7] :string
, [byte8] :string
, [byte9] :string
 }
 }">EVPN 多归属的以太网段标识符（ESI）：10 字节十六进制数，以冒号分隔，例如 `00:00:00:00:00:00:03:33:33:33`。为将同一主机连接到多台 leaf 的各个 bond 配置相同的值。随后 leaf 会为其发布以太网段路由和自动发现路由（请参阅 [`/routing/bgp/evpn/esi`](/docs/cli-reference/routing/bgp/evpn/esi) 和 [EVPN](/docs/cli-reference/routing/bgp/evpn) 页面）。仅适用于 `802.3ad` 模式。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr">bonding 接口的 MAC 地址。</ArgTableRow>
</ArgTable>
