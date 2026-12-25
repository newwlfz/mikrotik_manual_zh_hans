---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/is-is"
sidebar_position: 4
title: "IS-IS"
description: "在 RouterOS 中配置 IS-IS：实例、区域和系统 ID，Level 1 和 Level 2 路由，点对点和广播链路，被动接口，度量值，默认路由，路由重分发，路由过滤器和 IPv6，并附带一个三路由器示例。"
tags:
  - 'is-is'
  - 'routing'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/is-is
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

IS-IS（Intermediate System to Intermediate System）是一种内部网关协议（IGP），用于在一个自治系统内分发 IP 路由信息。它最初针对 CLNP 设计，后来扩展至支持 IP（Integrated IS-IS）。RouterOS 将其用于 IPv4 和 IPv6。

IS-IS 是一种链路状态协议。每台路由器在链路状态 PDU（LSP）中描述其链路和前缀，并将其泛洪至同一级别的所有路由器。随后每台路由器都拥有相同的数据库，并据此计算通往每个目的地的最短路径。

IS-IS 按两个级别进行路由。Level 1（L1）路由在区域内运行。Level 2（L2）路由连接各个区域。路由器可以参与 L1、参与 L2，或同时参与两者（位于区域边缘的 L1/L2 路由器）。

## Standards

- [RFC 1195](https://datatracker.ietf.org/doc/html/rfc1195) 在 TCP/IP 和双环境中使用 OSI IS-IS 进行路由
- [RFC 5302](https://datatracker.ietf.org/doc/html/rfc5302) 使用两级 IS-IS 进行域范围前缀分发
- [RFC 5303](https://datatracker.ietf.org/doc/html/rfc5303) IS-IS 点对点邻接的三次握手
- [RFC 5305](https://datatracker.ietf.org/doc/html/rfc5305) 用于流量工程的 IS-IS 扩展（仅支持宽度量值）
- [RFC 5308](https://datatracker.ietf.org/doc/html/rfc5308) 使用 IS-IS 路由 IPv6

## 术语 {#terms}

- **IS**（Intermediate System）— 路由器。
- **LSP**（Link State PDU）— 路由器对其链路、邻居和前缀的描述。RouterOS 在 [`/routing/isis/lsp`](../../../cli-reference/routing/isis/lsp.md) 中显示该数据库。
- **SPF**（shortest path first）— 根据 LSP 数据库计算路由的算法。
- **邻接关系**（Adjacency）— 完成 Hello 交换后与邻居路由器建立的链路。RouterOS 在 [`/routing/isis/neighbor`](../../../cli-reference/routing/isis/neighbor.md) 中显示邻接关系。
- **DIS**（Designated Intermediate System）— 在数据库中代表广播链路、并保持该链路上各路由器同步的路由器。L1 和 L2 各自选举独立的 DIS。
- **Level 1（L1）路由** — 区域内的路由。L1 路由器仅与同一区域的路由器形成邻接关系。
- **Level 2（L2）路由** — 区域之间的路由。
- **NSAP**（Network Service Access Point）— 用于标识 IS-IS 节点的地址。
- **NET**（Network Entity Title）— 最后一个字节置为零的 NSAP 地址。

## 地址：区域和系统 ID {#addresses-area-and-system-id}

IS-IS 使用 OSI 编址。NSAP 地址属于节点，而不属于接口。它由以下部分组成：

```text
+-----+------+-----------+----+
| AFI | Area | System-ID | NS |
+-----+------+-----------+----+
```

- **AFI** - 第一个字节，定义地址其余部分的含义。
- **Area ID** - 两个字节。
- **System ID** - 六个字节，每个路由器唯一。
- **NS**（N-selector）- 一个字节，在 IS-IS 中始终为零。

地址以十六进制表示，各组之间用点分隔。例如，NET
`49222211112222aded00` 写作 `49.2222.1111.2222.aded.00`：

- 第一个点位于 AFI 之后（2 个字符）。
- 其后是 Area ID（4 个字符）。
- 接着是 System ID，分为三组，每组 4 个字符。
- 最后一个点将 System ID 与 N-selector 分隔开。

RouterOS 将 NET 拆分为两个实例属性。AFI 和 Area ID（前三个字节）
放入 [`areas`](../../../cli-reference/routing/isis/instance.md#areas)，System ID 放入
[`system-id`](../../../cli-reference/routing/isis/instance.md#system-id)。N-selector 始终为零
且无需配置。

AFI `49` 是私有地址空间，类似于 IPv4 私有地址范围。某些其他厂商的路由器可能要求特定的 AFI，例如经典 ISO NSAP 地址使用 `47`。

## 配置两个区域之间的 IS-IS {#configure-is-is-between-two-areas}

本示例连接三台路由器。R1 是区域 49.0001 中的 L1 路由器。R2 是 L1/L2 路由器：它面向同一区域中的 R1 运行 L1，面向 R3 运行 L2。R3 是区域 49.0002 中的 L2 路由器。R1 和 R3 各有一个 LAN，每台路由器都有一个环回地址。

```text
 LAN 192.168.1.0/24                                    LAN 192.168.3.0/24
        |                                                      |
 +------+------+  10.0.12.0/30  +-------------+  10.0.23.0/30  +------+------+
 |     R1      |ether4    ether2|     R2      |ether3   ether10|     R3      |
 | L1, 49.0001 |----------------| L1/L2,      |----------------| L2, 49.0002 |
 | 10.255.255.1|  L1, broadcast | 49.0001     | L2, point-to-  | 10.255.255.3|
 +-------------+                | 10.255.255.2|     point      +-------------+
                                +-------------+
```

每台路由器都需要在 [`/routing/isis/instance`](../../../cli-reference/routing/isis/instance.md) 中创建一个包含其区域和系统 ID 的实例，并为每组接口在 [`/routing/isis/interface-template`](../../../cli-reference/routing/isis/interface-template.md) 中创建一个接口模板。模板必须设置 `levels`。否则，RouterOS 会以 `levels must be configured` 拒绝该模板。请将接口名称替换为你自己的名称。

R1，L1 路由器。LAN 网桥和 loopback 为被动接口：IS-IS 会通告其前缀，但不会在这些接口上建立邻接关系。

```ros
/ip/address
add address=10.255.255.1/32 interface=lo
add address=10.0.12.1/30 interface=ether4
add address=192.168.1.1/24 interface=bridge
/routing/isis/instance
add name=isis1 afi=ip areas=49.0001 system-id=0000.0000.0001
/routing/isis/interface-template
add instance=isis1 interfaces=ether4 levels=l1
add instance=isis1 interfaces=lo,bridge levels=l1 passive
```

R2，L1/L2 路由器。通往 R1 的链路运行 L1，通往 R3 的链路作为点对点链路运行 L2。loopback 在两个层级均会通告。

```ros
/ip/address
add address=10.255.255.2/32 interface=lo
add address=10.0.12.2/30 interface=ether2
add address=10.0.23.1/30 interface=ether3
/routing/isis/instance
add name=isis1 afi=ip areas=49.0001 system-id=0000.0000.0002
/routing/isis/interface-template
add instance=isis1 interfaces=ether2 levels=l1
add instance=isis1 interfaces=ether3 levels=l2 ptp
add instance=isis1 interfaces=lo levels=l1,l2 passive
```

R3，位于另一区域的 L2 路由器：

```ros
/ip/address
add address=10.255.255.3/32 interface=lo
add address=10.0.23.2/30 interface=ether10
add address=192.168.3.1/24 interface=bridge
/routing/isis/instance
add name=isis1 afi=ip areas=49.0002 system-id=0000.0000.0003
/routing/isis/interface-template
add instance=isis1 interfaces=ether10 levels=l2 ptp
add instance=isis1 interfaces=lo,bridge levels=l2 passive
```

### 检查是否正常工作 {#check-that-it-works}

在 R2 上，两个邻居均已处于 up 状态：

```ros
[admin@R2] > /routing/isis/neighbor/print
Flags: D - DYNAMIC
0  D instance=isis1 interface=ether2 level-type=l1 snpa=92:E8:17:7B:46:CC
     srcid="0000.0000.0001" state=up

1  D instance=isis1 interface=ether3 snpa=C6:A7:13:F6:0B:71
     srcid="0000.0000.0003" state=up
```

R2 上的 LSP 数据库包含区域 49.0001 的 L1 LSP，以及 R2 和 R3 的 L2 LSP。LSP ID 由 system ID、伪节点字节和分片号组成。`0000.0000.0001.01-00` 是 R1 作为广播链路的 DIS 向 R2 发送的伪节点 LSP。

```ros
[admin@R2] > /routing/isis/lsp/print proplist=level,lsp-id,sequence
Flags: D - DYNAMIC
0  D level=l1 lsp-id="0000.0000.0001.00-00" sequence=0x2

1  D level=l1 lsp-id="0000.0000.0001.01-00" sequence=0x1

2  D level=l1 lsp-id="0000.0000.0002.00-00" sequence=0x3

3  D level=l2 lsp-id="0000.0000.0002.00-00" sequence=0x5

4  D level=l2 lsp-id="0000.0000.0003.00-00" sequence=0x2
```

R3 拥有通往 R1 的 LAN、R1 与 R2 之间的链路以及 R1 和 R2 的 loopback 的路由，这些路由全部经过 R2。R2 在其 L2 LSP 中通告其所在区域的 L1 前缀，并为其加上到达这些前缀的路径开销。通往 `10.0.23.0/30` 的路由未处于活动状态，因为 R3 拥有通往该网段的直连路由：

```ros
[admin@R3] > /ip/route/print where is-is
Flags: D - DYNAMIC; A - ACTIVE; i - IS-IS
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY            ROUTING-TABLE  DISTANCE
DAi 10.0.12.0/30     10.0.23.1%ether10  main                115
D i 10.0.23.0/30     10.0.23.1%ether10  main                115
DAi 10.255.255.1/32  10.0.23.1%ether10  main                115
DAi 10.255.255.2/32  10.0.23.1%ether10  main                115
DAi 192.168.1.0/24   10.0.23.1%ether10  main                115
```

R1 和 R3 的 LAN 可以互相访问：

```ros
[admin@R3] > /ping 192.168.1.1 src-address=192.168.3.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.1.1                                56  63 2ms306us
    1 192.168.1.1                                56  63 861us
    2 192.168.1.1                                56  63 1ms970us
    sent=3 received=3 packet-loss=0% min-rtt=861us avg-rtt=1ms712us
   max-rtt=2ms306us
```

## 点对点链路和广播链路 {#point-to-point-and-broadcast-links}

除非设置了 `ptp` 开关，否则接口模板为广播链路。在广播链路上，路由器为每个层级选举一个 DIS。优先级最高的接口胜出（`bcast.l1.priority`、`bcast.l2.priority`，默认 64）。优先级相同时，MAC 地址最高的接口胜出。DIS 为该链路发送伪节点 LSP，每秒发送 Hello，每 10 秒发送一次完整序列号 PDU（CSNP），以便其他路由器发现并请求缺失的 LSP。

点对点链路（`ptp`）没有 DIS，也没有伪节点 LSP。仅在恰好连接两台路由器的链路上使用，例如两台路由器之间的 `/30`。两端必须使用相同的链路类型：只有一端配置 `ptp` 的链路无法建立邻接关系。

`ptp.hello-3way` 开关将 RFC 5303 的三次握手添加到点对点 Hello 中。该开关默认关闭。两端均开启该开关时，[`/routing/isis/interface`](../../../cli-reference/routing/isis/interface.md) 显示 `3way-state=up`。仅一端开启该开关时，邻接关系仍会建立，但该端显示 `3way-state=down`。

`ptp`、`passive` 和 `ptp.hello-3way` 是开关型参数：写入参数名即可开启，写入带 `!` 的参数名即可关闭（`ptp`、`!ptp`）。不接受 `ptp=yes`。

## 被动接口 {#passive-interfaces}

带有 `passive` 的模板会通告其接口的前缀，但不发送 Hello 报文，也不建立邻接关系。可将其用于环回接口以及没有其他 IS-IS 路由器的 LAN。被动接口的前缀以度量值 0 通告。

## 级别和区域 {#levels-and-areas}

- 模板上的 `levels` 设置其接口上运行的级别：`l1`、`l2` 或 `l1,l2`。实例没有级别设置：路由器运行其模板所设置的级别。
- 两台路由器仅在两端都运行的级别上形成邻接关系。一端为 `levels=l1`、另一端为 `levels=l2` 的链路不会形成邻接关系。
- L1 邻接关系仅在同一区域的路由器之间形成。不同区域的路由器通过 L2 连接。
- L1/L2 路由器在其 L2 LSP 中通告本区域的 L1 前缀，并加上到达这些前缀的路径开销。

## 度量值 {#metrics}

每个接口在每个级别上都有一个度量值：点对点链路上为 `ptp.l1.metric` 和 `ptp.l2.metric`，广播链路上为 `bcast.l1.metric` 和 `bcast.l2.metric`。默认值为 20。

实例上的 [`metric-type`](../../../cli-reference/routing/isis/instance.md#metric-type) 选择承载度量值的 TLV：

- `old` - 仅窄度量（TLV 2 和 128）。
- `wide` - 仅宽度量（TLV 22 和 135）。
- `both` - 两者。未设置 `metric-type` 的路由器会同时发送两者。

## 默认路由 {#default-route}

`l1.originate-default` 和 `l2.originate-default` 在该级别通告默认路由（`0.0.0.0/0`）：

- `always` - 路由器始终通告默认路由。
- `if-installed` - 仅当路由器自身存在活动默认路由时才通告该路由。
- `never` - 路由器不通告该路由。

未设置该值的路由器不会通告默认路由。例如，R2 可以为其所在区域的 L1
路由器提供默认路由：

```ros
/routing/isis/instance
set [find name=isis1] l1.originate-default=always
```

这样 R1 就有了经由 R2 的默认路由。IS-IS 路由的距离为 115，因此距离更小的默认路由（此处为 R1 的 DHCP 客户端提供的默认路由）会保持活跃：

```ros
[admin@R1] > /ip/route/print where dst-address=0.0.0.0/0
Flags: D - DYNAMIC; A - ACTIVE; i - IS-IS, d - DHCP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS  GATEWAY           ROUTING-TABLE  DISTANCE
DAd 0.0.0.0/0    198.51.100.1      main                  1
D i 0.0.0.0/0    10.0.12.2%ether4  main                115
```

## 路由重分发 {#redistribution}

`l1.redistribute` 和 `l2.redistribute` 用于在该级别通告来自其他来源的路由（静态、直连、OSPF、BGP
等）。例如，R3 在 L2 级别通告一条静态路由：

```ros
/ip/route
add dst-address=172.16.0.0/16 blackhole
/routing/isis/instance
set [find name=isis1] l2.redistribute=static
```

R2 通过 IS-IS 学习该路由：

```ros
[admin@R2] > /ip/route/print where dst-address=172.16.0.0/16
Flags: D - DYNAMIC; A - ACTIVE; i - IS-IS
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS    GATEWAY           ROUTING-TABLE  DISTANCE
DAi 172.16.0.0/16  10.0.23.2%ether3  main                115
```

## 路由过滤器 {#route-filters}

`in-filter-chain` 在路由器安装 IS-IS 路由之前，先让这些路由经过路由过滤链。该过滤器只更改本路由器的路由表：LSP 仍会泛洪，因此其他路由器会保留这些路由。规则语法请参阅
[路由选择与过滤](../route-selection-and-filtering.md)。

例如，R2 不安装 R3 的 LAN：

```ros
/routing/filter/rule
add chain=isis-in rule="if (dst == 192.168.3.0/24) { reject; }"
add chain=isis-in rule="accept"
/routing/isis/instance
set [find name=isis1] in-filter-chain=isis-in
```

该路由保留在 `/routing/route` 中，带有 `F`（filtered）标志，且不会安装到 `/ip/route`：

```ros
[admin@R2] > /routing/route/print where dst-address=192.168.3.0/24
Flags: F - FILTERED; i - ISIS
Columns: DST-ADDRESS, GATEWAY, AFI, ROUTING-TABLE, DISTANCE, SCOPE,
         TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS     GATEWAY           AFI  ROUT  DIS  SC  TA  IMMEDIATE-GW
Fi 192.168.3.0/24  10.0.23.2%ether3  ip   main  115  20  10  10.0.23.2%ether3
```

## IPv6

`afi` 用于选择实例的地址族：`ip`、`ipv6` 或两者皆选（`afi=ip,ipv6`）。一个实例即可通过相同的邻接关系承载这两种地址族。IPv6 路由使用邻居的链路本地地址作为网关。要为示例添加 IPv6，请在每台路由器上添加环回地址（R1 上为 `fd00:255::1/128`，R2 上为 `fd00:255::2/128`，R3 上为 `fd00:255::3/128`）并启用该地址族。在 R2 上：

```ros
/ipv6/address
add address=fd00:255::2/128 interface=lo advertise=no
/routing/isis/instance
set [find name=isis1] afi=ip,ipv6
```

此时 R2 已具备通往 R1 和 R3 环回地址的 IPv6 路由：

```ros
[admin@R2] > /ipv6/route/print where dst-address in fd00:255::/64
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, i - IS-IS
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY                           ROUTING-TABLE  DISTANCE
DAi fd00:255::1/128  fe80::90e8:17ff:fe7b:46cc%ether2  main                115
DAc fd00:255::2/128  lo                                main                  0
DAi fd00:255::3/128  fe80::c4a7:13ff:fef6:b71%ether3   main                115
```

## 连接到 Cisco 路由器 {#connect-to-a-cisco-router}

Cisco 路由器通过一个 NET 加入同一个 IS-IS 域，该 NET 的区域与其 L1 邻居的 RouterOS `areas` 相匹配（在本配置中为 `49.2222`），并在每个运行 IS-IS 的接口上配置 `ip router isis`：

```text
interface Loopback0
 ip address 10.255.255.162 255.255.255.255
 ip router isis
!
interface GigabitEthernet1
 ip address dhcp
 ip router isis
 negotiation auto
!
router isis
 net 49.2222.1111.2222.aded.00
```

在点到点链路上，请参阅关于三次握手的故障排查条目。

## 监控 IS-IS {#monitor-is-is}

- [`/routing/isis/neighbor`](../../../cli-reference/routing/isis/neighbor.md) - 邻接关系及其状态。
- [`/routing/isis/interface`](../../../cli-reference/routing/isis/interface.md) - 模板创建的接口，以及正在使用的计时器和度量值。
- [`/routing/isis/lsp`](../../../cli-reference/routing/isis/lsp.md) - LSP 数据库。
- `/ip/route/print where is-is` 和 `/routing/route/print where isis` - IS-IS 路由。

LSP 的主体列出其内容：`areas`、协议（`nlpid`）、IS 邻居（`is-reach`、`is-reach-ext`）以及带度量值的前缀（`ip-reach`、`ip-reach-ext`、`ip6-reach`）。R2 所看到的 R1 的 LSP：

```ros
[admin@R2] > /routing/isis/lsp/print where lsp-id="0000.0000.0001.00-00"
Flags: D - DYNAMIC
0  D instance=isis1 level=l1 lsp-id="0000.0000.0001.00-00" age=1020
     checksum=0x43DC sequence=0x2 body=
        areas: 4901
        nlpid: IP
        is-reach:
            0000.0000.0001.01 20
        ip-reach:
            10.0.12.0/30 20
            10.255.255.1 0
            192.168.1.0/24 0
        is-reach-ext:
            0000.0000.0001.01 20
        ip-reach-ext:
            10.0.12.0/30 20
            10.255.255.1 0
            192.168.1.0/24 0
```

## 技术细节 {#technical-details}

- **定时器。** Hello 每 3 秒发送一次。广播链路上的 DIS 每秒发送一次。路由器通告的保持时间是 Hello 间隔乘以 Hello 乘数（10）：30 秒，DIS 为 10 秒。DIS 每 10 秒发送一次 CSNP。点到点链路在邻接关系建立时发送 CSNP。用于确认和请求 LSP 的部分序列号 PDU（PSNP）的间隔为 2 秒。正在使用的定时器和度量值显示在 [`/routing/isis/interface`](../../../cli-reference/routing/isis/interface.md) 中。
- **LSP 生存时间。** 发送的 LSP 剩余生存时间为 1200 秒。
- **实例更改。** 更改实例的属性会重启该实例：其邻接关系会重新建立，路由也会重新计算。
- **防火墙。** IS-IS 数据包不是 IP 数据包，因此 IP 防火墙不会对它们进行过滤。

## 故障排除 {#troubleshooting}

### 无邻接 {#no-adjacency}

- 在 L1，检查两台路由器在 `areas` 中是否具有相同的区域。
- 检查链路两端是否运行相同级别（`levels`）。
- 检查链路两端是否使用相同的链路类型：两端均为 `ptp`，或两端均不为 `ptp`。

### IS-IS 无法工作且日志显示“invalid 3way tlv” {#is-is-does-not-work-and-the-log-shows-invalid-3way-tlv}

邻居很可能未遵循 RFC 5303 中针对点对点链路的三次握手。
例如，在 Cisco 上，必须在接口上启用 `isis three-way-handshake ietf`，才能具有 15 字节的 TLV。

## Reference

- [`/routing/isis/instance`](../../../cli-reference/routing/isis/instance.md)
- [`/routing/isis/interface-template`](../../../cli-reference/routing/isis/interface-template.md)
- [`/routing/isis/interface`](../../../cli-reference/routing/isis/interface.md)
- [`/routing/isis/neighbor`](../../../cli-reference/routing/isis/neighbor.md)
- [`/routing/isis/lsp`](../../../cli-reference/routing/isis/lsp.md)
