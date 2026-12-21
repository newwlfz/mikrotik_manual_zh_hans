---
sidebar_key: "user-guides/routing-and-networking-protocols/mpls/ldp"
sidebar_position: 2
title: "LDP"
description: "在 RouterOS 中配置 LDP：环回地址和 IGP 前提条件、包含标签映射和转发表的四路由器示例、会话认证、MPLS 网络中的 Traceroute、标签绑定过滤器，以及 IPv6 和双栈链路上的 LDP。"
tags:
  - 'mpls'
  - 'ldp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/mpls/ldp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

RouterOS 为 IPv4 和 IPv6 实现标签分发协议（LDP，[RFC 5036](https://www.rfc-editor.org/rfc/rfc5036) 和 [RFC 7552](https://www.rfc-editor.org/rfc/rfc7552)）。LDP 路由器（标签交换路由器，LSR）交换其路由表中路由的标签，从而沿路由协议的路径建立标签交换路径（LSP）。标签交换的工作方式请参阅 [MPLS](/docs/user-guides/routing-and-networking-protocols/mpls/ldp)。

## MPLS 前提条件 {#prerequisites-for-mpls}

### 环回地址 {#loopback-address}

为 MPLS 网络中的每台路由器配置一个环回地址：内置 `lo` 接口上的 /32 地址，该地址不依赖于任何物理接口的状态。将其用作 LSR ID 和 LDP 传输地址。这不是硬性要求，但有以下好处：

- 两台路由器之间只有一个 LDP 会话，无论它们之间有多少条链路相连。以环回地址作为传输地址时，会话不依赖于某条链路的状态或地址。
- 以环回地址作为传输地址时，当数据包携带多个标签时（例如 VPLS 场景），倒数第二跳弹出（PHP）会按预期工作。

```ros
/ip/address
add address=10.255.255.1/32 interface=lo
```

### IP 连通性 {#ip-connectivity}

LDP 为活动路由分发标签，因此必须首先确保 IP 路由正常工作。默认情况下，LDP 为活动 IGP 路由分发标签：直连路由、静态路由以及从路由协议学习到的路由，但不包括 BGP。请按照各自页面中的说明配置 IGP，例如 [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) 或[静态路由](/docs/user-guides/routing-and-networking-protocols/routing-decision)。LDP 支持 ECMP 路由。

配置 LDP 之前，先检查每台路由器是否都能到达其他路由器的 loopback 地址：从 loopback 地址向 loopback 地址执行 Ping 或 Traceroute。

## 示例配置 {#example-setup}

本示例在一条由四台路由器组成的链路上构建 LDP。每台路由器都有一个 loopback 地址 10.255.255.N，链路上运行 OSPF 并宣告这些 loopback 地址。

```mermaid
graph LR
    R1["<b>R1</b><br/>lo 10.255.255.1"]
    R2["<b>R2</b><br/>lo 10.255.255.2"]
    R3["<b>R3</b><br/>lo 10.255.255.3"]
    R4["<b>R4</b><br/>lo 10.255.255.4"]

    R1 ---|"ether2 - ether2<br/>10.0.12.0/30"| R2
    R2 ---|"ether3 - ether2<br/>10.0.23.0/30"| R3
    R3 ---|"ether3 - ether2<br/>10.0.34.0/30"| R4
```

### IP 可达性 {#ip-reachability}

四台路由器的 IP 和 OSPF 配置：

**R1**

```ros
/ip/address
add address=10.255.255.1/32 interface=lo
add address=10.0.12.1/30 interface=ether2
/routing/ospf/instance
add name=ospf-v2 router-id=10.255.255.1
/routing/ospf/area
add name=backbone instance=ospf-v2
/routing/ospf/interface-template
add area=backbone interfaces=ether2 type=ptp
add area=backbone interfaces=lo passive
```

**R2**

```ros
/ip/address
add address=10.255.255.2/32 interface=lo
add address=10.0.12.2/30 interface=ether2
add address=10.0.23.1/30 interface=ether3
/routing/ospf/instance
add name=ospf-v2 router-id=10.255.255.2
/routing/ospf/area
add name=backbone instance=ospf-v2
/routing/ospf/interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=lo passive
```

**R3**

```ros
/ip/address
add address=10.255.255.3/32 interface=lo
add address=10.0.23.2/30 interface=ether2
add address=10.0.34.1/30 interface=ether3
/routing/ospf/instance
add name=ospf-v2 router-id=10.255.255.3
/routing/ospf/area
add name=backbone instance=ospf-v2
/routing/ospf/interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=lo passive
```

**R4**

```ros
/ip/address
add address=10.255.255.4/32 interface=lo
add address=10.0.34.2/30 interface=ether2
/routing/ospf/instance
add name=ospf-v2 router-id=10.255.255.4
/routing/ospf/area
add name=backbone instance=ospf-v2
/routing/ospf/interface-template
add area=backbone interfaces=ether2 type=ptp
add area=backbone interfaces=lo passive
```

检查环回地址是否可达，例如从 R4 到 R1：

```text
[admin@MikroTik] > /tool/traceroute 10.255.255.1 src-address=10.255.255.4 count=3
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV
#  ADDRESS       LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV
0  10.0.34.1     0%       3  0.5ms  0.5  0.5   0.5          0
1  10.0.23.1     0%       3  0.7ms  0.7  0.7   0.7          0
2  10.255.255.1  0%       3  1.2ms  1.2  1.1   1.2          0
```

### LDP 配置 {#ldp-setup}

在连接到其他 LDP 路由器的接口上启用 LDP。不要在连接到客户网络的接口上启用。在 R1 上：

```ros
/mpls/ldp
add afi=ip lsr-id=10.255.255.1 transport-addresses=10.255.255.1
/mpls/ldp/interface
add interface=ether2
```

使用 `transport-addresses=10.255.255.1` 时，路由器从该地址建立 LDP 会话，并将其作为传输地址通告给 LDP 邻居。

R2:

```ros
/mpls/ldp
add afi=ip lsr-id=10.255.255.2 transport-addresses=10.255.255.2
/mpls/ldp/interface
add interface=ether2
add interface=ether3
```

R3:

```ros
/mpls/ldp
add afi=ip lsr-id=10.255.255.3 transport-addresses=10.255.255.3
/mpls/ldp/interface
add interface=ether2
add interface=ether3
```

R4:

```ros
/mpls/ldp
add afi=ip lsr-id=10.255.255.4 transport-addresses=10.255.255.4
/mpls/ldp/interface
add interface=ether2
```

### 检查 LDP 会话和标签 {#check-the-ldp-sessions-and-labels}

当会话建立后，R2 有两个 LDP 邻居。`O` 标记表示会话处于运行状态。`p` 标记表示该邻居在本路由器上为被动角色：在两个邻居中，传输地址较高的一方发起 TCP 连接。地址列表包含该邻居的所有地址，也包括未运行 LDP 的接口的地址，例如位于 192.168.99.0/24 中的管理接口。

```text
[admin@MikroTik] > /mpls/ldp/neighbor/print
Flags: D - DYNAMIC; O - OPERATIONAL; p - PASSIVE
Columns: TRANSPORT, LOCAL-TRANSPORT, PEER, ADDRESSES
#     TRANSPORT     LOCAL-TRANSPORT  PEER            ADDRESSES
0 DO  10.255.255.1  10.255.255.2     10.255.255.1:0  10.0.12.1
                                                     10.255.255.1
                                                     192.168.99.1
1 DOp 10.255.255.3  10.255.255.2     10.255.255.3:0  10.0.23.2
                                                     10.0.34.1
                                                     10.255.255.3
                                                     192.168.99.3
```

本地映射表显示路由器为每条路由分配的标签，以及该绑定被通告给哪些对等体。路由器为其自身的直连网络通告隐式空标签（`impl-null`）。本节中的每次 print 输出仅限示例中的网络：

```text
[admin@MikroTik] > /mpls/ldp/local-mapping/print where dst-address in 10.0.0.0/8
Flags: I - INACTIVE; D - DYNAMIC; E - EGRESS; G - GATEWAY; L - LOCAL
Columns: VRF, DST-ADDRESS, LABEL, PEERS
#       VRF   DST-ADDRESS   LABEL      PEERS
0 IDE L main  10.0.12.0/30  impl-null  10.255.255.1:0
                                       10.255.255.3:0
1 IDE L main  10.0.23.0/30  impl-null  10.255.255.1:0
                                       10.255.255.3:0
2  D G  main  10.0.34.0/30  16         10.255.255.1:0
                                       10.255.255.3:0
3  D G  main  10.255.255.1  17         10.255.255.1:0
                                       10.255.255.3:0
4 IDE L main  10.255.255.2  impl-null  10.255.255.1:0
                                       10.255.255.3:0
5  D G  main  10.255.255.3  18         10.255.255.1:0
                                       10.255.255.3:0
6  D G  main  10.255.255.4  19         10.255.255.1:0
                                       10.255.255.3:0
```

远程映射表显示邻居为各路由分配的标签，以及通告给本路由器的标签：

```text
[admin@MikroTik] > /mpls/ldp/remote-mapping/print where dst-address in 10.0.0.0/8
Flags: I - INACTIVE; D - DYNAMIC
Columns: VRF, DST-ADDRESS, NEXTHOP, LABEL, PEER
 #    VRF   DST-ADDRESS   NEXTHOP    LABEL      PEER
 0 ID main  10.255.255.2             18         10.255.255.1:0
 1  D main  10.255.255.1  10.0.12.1  impl-null  10.255.255.1:0
 2 ID main  10.255.255.3             19         10.255.255.1:0
 3 ID main  10.255.255.4             20         10.255.255.1:0
 4 ID main  10.0.12.0/30             impl-null  10.255.255.1:0
 5 ID main  10.0.23.0/30             16         10.255.255.1:0
 6 ID main  10.0.34.0/30             17         10.255.255.1:0
 7 ID main  10.0.12.0/30             16         10.255.255.3:0
 8 ID main  10.0.23.0/30             impl-null  10.255.255.3:0
 9  D main  10.0.34.0/30  10.0.23.2  impl-null  10.255.255.3:0
10 ID main  10.255.255.2             18         10.255.255.3:0
11 ID main  10.255.255.1             17         10.255.255.3:0
12  D main  10.255.255.3  10.0.23.2  impl-null  10.255.255.3:0
13  D main  10.255.255.4  10.0.23.2  19         10.255.255.3:0
```

R2 从两个邻居（R1 和 R3）接收了所有路由的标签绑定（自由标签保留）。只有当通告该映射的邻居是路由的下一跳时，远程映射才处于活动状态。例如，通往 10.255.255.4 的路由经由 10.0.23.2（R3）：

```text
[admin@MikroTik] > /ip/route/print where dst-address=10.255.255.4/32
Flags: D - DYNAMIC; A - ACTIVE; o - OSPF
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY           ROUTING-TABLE  DISTANCE
DAo 10.255.255.4/32  10.0.23.2%ether3  main                110
```

因此，10.255.255.4 的唯一活动映射来自 R3，标签为 19（条目 13）。当 R2 将流量路由到 10.255.255.4 时，会添加标签 19。

转发表包含标签交换规则：

```text
[admin@MikroTik] > /mpls/forwarding-table/print
Flags: L - LDP
Columns: LABEL, VRF, PREFIX, NEXTHOPS
#   LA  VRF   PREFIX        NEXTHOPS
0 L 17  main  10.255.255.1  { label=impl-null; nh=10.0.12.1; interface=ether2 }
1 L 16  main  10.0.34.0/30  { label=impl-null; nh=10.0.23.2; interface=ether3 }
2 L 18  main  10.255.255.3  { label=impl-null; nh=10.0.23.2; interface=ether3 }
3 L 19  main  10.255.255.4  { label=19; nh=10.0.23.2; interface=ether3 }
```

条目 3 表示，当 R2 收到带有标签 19 的数据包时，会将标签替换为标签 19（由 R3 分配），并将数据包发送到 R3。标签在路径上不必唯一：每台路由器自行分配自己的标签。

对于 10.255.255.3，出站标签为 `impl-null`。R3 是其自身环回地址的出口路由器：流量在 R3 终止，无需标签，因此 R3 为其通告隐式空标签。隐式空标签指示 R2 在向 R3 发送 10.255.255.3 的流量时不带标签。同样，R3 向 R4 发送 10.255.255.4 的流量时也不带标签。

:::note
当路由器移除该标签而不是将其替换为真实标签时，会执行倒数第二跳弹出（penultimate hop popping）。
这样，出口路由器就无需为其本身就要路由的数据包查找标签。
:::

要让标签一直保留到出口路由器，请在出口路由器的 LDP 实例上设置 `use-explicit-null=yes`，并重启其 LDP 实例。此后，路由器针对其自身网络通告显式空标签而不是隐式空标签：IPv4 网络使用 `expl-null`（标签 0），IPv6 网络使用 `expl-null6`（标签 2）。

## LDP 会话认证 {#authenticate-ldp-sessions}

当对端要求时使用 TCP MD5 认证，例如对端是其他厂商的路由器，或者需要拒绝没有密钥的路由器发起的 LDP 会话。RouterOS 使用 TCP MD5 签名（[RFC 2385](https://www.rfc-editor.org/rfc/rfc2385)）对 LDP 会话的 TCP 连接进行认证。会话两端必须使用相同的密钥。密钥是一个最长 80 个字符的字符串。

要对 LDP 实例的所有会话进行验证，请在实例上设置 `tcp-md5-key`。在示例中的每台路由器上：

```ros
/mpls/ldp
set [find] tcp-md5-key=Ex4mple-ldp-key
```

当密钥不同时，TCP 连接会失败，邻居无法进入运行状态：
`/mpls/ldp/neighbor/print` 不会为其显示 `O` 标志。更改实例密钥会重启实例，因此其所有 LDP 会话都会中断并重新建立。

要为某个邻居使用不同的密钥，请在 [`/mpls/ldp/neighbor`](/docs/cli-reference/mpls/ldp/neighbor) 中的静态条目上设置 `tcp-md5-key`。对于该邻居，邻居密钥优先于实例密钥。在 R1 上：

```ros
/mpls/ldp/neighbor
add transport=10.255.255.2 tcp-md5-key=Ex4mple-peer-key
```

在 R2 上：

```ros
/mpls/ldp/neighbor
add transport=10.255.255.1 tcp-md5-key=Ex4mple-peer-key
```

邻居条目按传输地址匹配邻居。更改静态邻居的密钥会终止与该邻居的会话。

该密钥属于敏感参数。`print` 会将其隐藏，`/export` 在不添加 `show-sensitive` 的情况下不会输出它。

## 在 MPLS 网络中使用 traceroute {#use-traceroute-in-mpls-networks}

[RFC 4950](https://www.rfc-editor.org/rfc/rfc4950) 为 ICMP 增加了 MPLS 扩展：ICMP 报文可以携带导致该报文的那个数据包上的标签栈。对 MPLS 而言，相关的 ICMP 报文是 Time Exceeded 和 Fragmentation Needed。

标签既携带标签值，也携带 TTL 字段。在 [`/mpls/settings`](/docs/cli-reference/mpls/settings) 中设置 `propagate-ttl=yes`（默认值）时，为 IP 数据包添加标签的路由器会把 IP TTL 复制到标签中，而移除最后一个标签的路由器会把标签 TTL 复制回 IP 首部。因此，支持该 MPLS 扩展的 traceroute 会显示 MPLS 网络内部的路由器及其收到的标签。以下是 R1 到 R4 的 traceroute：

```text
[admin@MikroTik] > /tool/traceroute 10.255.255.4 src-address=10.255.255.1 count=3
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV, STATUS
#  ADDRESS       LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV  STATUS
0  10.0.12.2     0%       3  1.4ms  1.3  1.3   1.4    0        <MPLS:L=19,E=0>
1  10.0.23.2     0%       3  1.1ms  1.1  1.1   1.2    0        <MPLS:L=19,E=0>
2  10.255.255.4  0%       3  1ms    1.1  1     1.3    0.1
```

STATUS 列显示数据包在触发 ICMP Time Exceeded 消息时所携带的标签。R2 收到带有标签 19 的探测包，该标签是 R2 为 10.255.255.4 通告的标签。R3 也收到标签 19，因为 R2 将标签 19 替换为标签 19。R4 收到不带标签的探测包，因为 R3 执行了倒数第二跳弹出。

在入口路由器上使用 `propagate-ttl=no` 时，路由器不会将 IP TTL 复制到标签，Traceroute 仅显示目标。

### ICMP 错误经标签交换传输 {#icmp-errors-are-label-switched}

对带标签数据包产生 ICMP 错误的路由器不会将该错误路由回数据包的源。在 MPLS 网络中，路由器可能没有到该源的路由，例如在使用非对称 LSP 或 MPLS VPN 流量的情况下。相反，路由器会沿原始数据包的 LSP 继续转发该 ICMP 错误。LSP 末端路由器会将该错误路由回源。

因此，在 MPLS 网络中进行 Traceroute 时，无法像在 IP 网络中那样定位故障点。如果 LSP 在产生错误的路由器之后的任何位置断开，或者 LSP 的端点无法将错误路由回源端，则该跳不会返回 ICMP 应答。

## 优化标签分发 {#optimize-label-distribution}

### 标签绑定过滤器 {#label-binding-filters}

示例中的标签绑定并非全部必要。例如，R1 和 R3 从不使用彼此的 IP 路由绑定。如果 MPLS 网络仅通过 VPLS 连接客户的以太网段，则路由器之间链路的绑定也不需要。真正重要的路由是通往隧道端点和客户网络的 /32 路由。

标签绑定过滤器可减少路由器分发的绑定，从而降低资源占用和网络负载。RouterOS 有两个过滤器列表：

- [`/mpls/ldp/advertise-filter`](/docs/cli-reference/mpls/ldp/advertise-filter)：路由器向 LDP 邻居通告哪些标签绑定。
- [`/mpls/ldp/accept-filter`](/docs/cli-reference/mpls/ldp/accept-filter)：路由器从 LDP 邻居接受哪些标签绑定。

每个列表都有顺序。规则匹配绑定的条件为：规则的 prefix 包含绑定的 prefix，且规则的 neighbor 匹配（未配置 neighbor 时匹配所有邻居）。未匹配任何规则的绑定会被通告或接受。

在示例中，所有路由器只能通告环回地址的绑定，这些地址可达隧道端点。在所有路由器上添加以下两条规则：

```ros
/mpls/ldp/advertise-filter
add prefix=10.255.255.0/24 advertise=yes
add prefix=0.0.0.0/0 advertise=no
```

第一条规则通告 10.255.255.0/24 内路由的绑定，该范围包含环回地址。第二条规则是必需的，因为不匹配任何规则的绑定会被通告。无需接受过滤器：没有路由器会通告其他绑定。

过滤器更改不会影响邻居已有的映射。要应用过滤器，请通过在各台更改了过滤器的路由器上禁用并重新启用 LDP 实例来重启 LDP 会话。动态邻居无法从邻居表中移除。

```ros
/mpls/ldp/disable [find]
/mpls/ldp/enable [find]
```

随后，R2 的远程映射表仅包含环回地址：

```text
[admin@MikroTik] > /mpls/ldp/remote-mapping/print where dst-address in 10.0.0.0/8
Flags: I - INACTIVE; D - DYNAMIC
Columns: VRF, DST-ADDRESS, NEXTHOP, LABEL, PEER
 #    VRF   DST-ADDRESS   NEXTHOP    LABEL      PEER
14 ID main  10.255.255.2             16         10.255.255.1:0
15  D main  10.255.255.1  10.0.12.1  impl-null  10.255.255.1:0
16 ID main  10.255.255.3             17         10.255.255.1:0
17 ID main  10.255.255.4             18         10.255.255.1:0
18 ID main  10.255.255.2             17         10.255.255.3:0
19 ID main  10.255.255.1             16         10.255.255.3:0
20  D main  10.255.255.3  10.0.23.2  impl-null  10.255.255.3:0
21  D main  10.255.255.4  10.0.23.2  18         10.255.255.3:0
```

## 在 IPv6 和双栈链路上运行 LDP {#ldp-on-ipv6-and-dual-stack-links}

RouterOS 在双栈链路上为 LDP 实现了 [RFC 7552](https://www.rfc-editor.org/rfc/rfc7552)。LDP 实例通过 `afi` 选择支持的地址族（AFI），每个 LDP 接口可通过自身的 `afi` 进一步限制。

以下命令让 R1 的实例使用 IPv4 和 IPv6，会话优先使用 IPv6，并添加一个 IPv6 环回地址作为第二个传输地址。IPv6 环回地址必须可通过 IPv6 路由到达，IPv4 环回地址则必须可通过 IPv4 路由到达。

```ros
/mpls/ldp
set [find] afi=ip,ipv6 preferred-afi=ipv6 \
    transport-addresses=10.255.255.1,fd00::1
```

当两端邻居都按此方式配置时，会话使用 IPv6 传输地址，路由器交换 IPv4 和 IPv6 路由的标签。在 `/mpls/ldp/neighbor` 中，`used-afi` 字段会显示这两个地址族。

`afi=ip` 的 LDP 接口仅发送 IPv4 hello 报文。该链路上优先使用 IPv6 的邻居会在延迟后建立 IPv4 会话（同时该邻居可能显示 `T` 标志，表示被限流），路由器仅交换 IPv4 标签：`used-afi` 显示 `ip`。链路两端应使用相同的 AFI 设置。

本节其余内容描述 RouterOS 如何选择地址族。

路由器按以下方式发送 hello：

- 如果接口只有一个 AFI：
  - 路由器不发送 dual-stack 元素。
  - 仅当接口具有该 AFI 的 IP 地址时，路由器才发送 hello。
- 如果接口同时具有两个 AFI：
  - 路由器始终发送 dual-stack 元素，其值为 `preferred-afi`。
  - 路由器为接口具有地址的每个 AFI 发送 hello。

根据收到的 hello，对端决定连接使用哪个 AFI，以及为哪些 AFI 绑定并发送标签。要使用某个 AFI，LDP 必须收到该 AFI 的 hello：hello 中携带传输地址。主动和被动角色由收到的传输地址决定。

路由器按如下方式接收并处理 Hello 消息：

- 如果 LDP 实例只有一个 AFI（所有接口都只能使用该 AFI）：
  - 丢弃其他 AFI 的 Hello 消息。
  - 忽略双栈元素。
  - 确定角色，并仅针对该 AFI 发送标签。
- 如果 LDP 实例同时具有这两个 AFI（接口可以具有不同的 AFI 组合）：
  - 丢弃接口不支持的 AFI 的 Hello 消息。
  - 如果接口只支持一个 AFI，则忽略双栈元素。
  - 如果接收到的双栈元素中的 preference 与自身的 `preferred-afi` 不匹配，则丢弃该 Hello 消息。

如果 Hello 消息发生变化，路由器仅在用于标签的地址族发生变化时结束现有会话。

路由器仅在同时支持这两个 AFI 的接口上设置双栈元素：

此类接口应接收两个 AFI 的 hello：
  - LDP 会等待首选 AFI 的 hello，然后才继续。
  - 如果只收到一个 AFI 的 hello：
    - 如果缺少的 hello 属于首选 AFI，则为错误。
    - 否则，LDP 会等待缺失的 hello 达三个 hello 间隔：
      - 如果 hello 在该时间内到达，则对端为双栈。
      - 如果未到达，则对端为单栈。
      - 如果稍后到达，LDP 会重启会话。
- dual-stack 元素告知对端，LDP 希望为两个 AFI 分发标签。

使用 `preferred-afi=ipv6` 时，收到的 hello（IPv4、IPv6，带或不带 dual-stack 元素 `ds6`）会产生以下结果：

1. ipv4：等待三个 hello 间隔。如果没有变化，则使用 IPv4 会话并分发 IPv4 标签。
2. ipv4+ds6：等待 IPv6 hello，因为 dual-stack 元素表明 IPv6 即将到来。
3. ipv6：等待三个 hello 间隔。如果没有变化，则使用 IPv6 会话并分发 IPv6 标签。
4. ipv6+ds6：使用 IPv6 会话并分发 IPv6 标签。
5. ipv4,ipv6：使用 IPv6 会话并分发 IPv4 和 IPv6 标签。
6. ipv4,ipv6+ds6：使用 IPv6 会话并分发 IPv4 和 IPv6 标签。

所有 LDP 参数均在 [LDP CLI 参考](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) 中进行了描述。
