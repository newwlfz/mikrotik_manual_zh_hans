---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/ospf"
title: "OSPF"
description: "在 RouterOS 中配置 OSPF：实例、区域和接口模板，OSPFv2 和 OSPFv3 的多区域示例，被动接口，开销，认证，BFD，路由重分发，默认路由和故障排查。"
tags:
  - 'routing'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/ospf
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

OSPF（Open Shortest Path First）是一种链路状态内部网关协议（IGP）。RouterOS 运行用于 IPv4 的 OSPF 版本 2 和用于 IPv6 的 OSPF 版本 3。每个版本都是独立的实例，拥有各自的区域、邻居和链路状态数据库。

RouterOS 中的 OSPF 配置包含三个部分：

- [`/routing/ospf/instance`](/docs/cli-reference/routing/ospf/instance) 中的实例用于设置版本、Router ID、重分发、默认路由和路由过滤器。
- [`/routing/ospf/area`](/docs/cli-reference/routing/ospf/area) 中的区域隶属于某个实例，用于设置区域 ID 和区域类型。
- [`/routing/ospf/interface-template`](/docs/cli-reference/routing/ospf/interface-template) 中的接口模板按名称或按网络选择接口，并将其加入某个区域，同时设置网络类型、开销、计时器和认证。

RouterOS 根据这些模板在 [`/routing/ospf/interface`](/docs/cli-reference/routing/ospf/interface) 中创建动态条目。邻居显示在 [`/routing/ospf/neighbor`](/docs/cli-reference/routing/ospf/neighbor) 中，链路状态数据库显示在 [`/routing/ospf/lsa`](/docs/cli-reference/routing/ospf/lsa) 中。

该协议本身在以下页面中说明：

| 页面 | 主题 |
| :-- | :-- |
| [了解 OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/understanding-ospf) | 术语和支持的标准。 |
| [邻居关系](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship) | 数据包、各网络类型上的邻居发现、DR 和 BDR、数据库同步。 |
| [路由表计算](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/routing-calculation) | 开销、SPF 计算、转发地址。 |
| [区域和虚链路](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links) | 区域类型、LSA 类型、外部路由、路由汇总、虚链路。 |
| [故障排查](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/faq) | 无法建立的邻居关系、缺失的路由。 |

## 在三台路由器上配置 OSPF {#configure-ospf-on-three-routers}

该示例通过区域边界路由器（ABR）连接两个站点：

- R1 位于区域 1。它通过以太网（广播网络类型）连接到 R2，并有一个 LAN，192.168.1.0/24。
- R2 是 ABR。它在区域 1 中连接到 R1，并通过点对点链路在骨干区域中连接到 R3。
- R3 位于骨干区域，并有一个 LAN，192.168.3.0/24。

路由器之间使用的端口不是网桥端口，R2 运行默认的防火墙配置。
每台路由器都有一个环回地址（`lo` 接口上的 /32），用作其 Router ID。环回地址不依赖于物理接口的状态。

```mermaid
flowchart LR
  LAN1["192.168.1.0/24"] --- R1
  R1 -- "ether4 10.0.12.1/30<br/>area 1, broadcast<br/>ether2 10.0.12.2/30" --- R2
  R2 -- "ether3 10.0.23.1/30<br/>backbone, ptp<br/>ether10 10.0.23.2/30" --- R3
  R3 --- LAN3["192.168.3.0/24"]
```

**R1**

```ros
/ip/address
add address=10.255.255.1/32 interface=lo
add address=10.0.12.1/30 interface=ether4
add address=192.168.1.1/24 interface=bridge
/routing/ospf/instance
add name=ospf-v2 version=2 router-id=10.255.255.1
/routing/ospf/area
add name=area1 area-id=0.0.0.1 instance=ospf-v2
/routing/ospf/interface-template
add area=area1 interfaces=ether4
add area=area1 interfaces=lo,bridge passive
```

**R2**

```ros
/ip/address
add address=10.255.255.2/32 interface=lo
add address=10.0.12.2/30 interface=ether2
add address=10.0.23.1/30 interface=ether3
/routing/ospf/instance
add name=ospf-v2 version=2 router-id=10.255.255.2
/routing/ospf/area
add name=backbone area-id=0.0.0.0 instance=ospf-v2
add name=area1 area-id=0.0.0.1 instance=ospf-v2
/routing/ospf/interface-template
add area=area1 interfaces=ether2
add area=backbone interfaces=ether3 type=ptp
add area=backbone interfaces=lo passive
/ip/firewall/filter
add chain=input protocol=ospf in-interface=ether2 action=accept \
    comment="accept OSPF" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input protocol=ospf in-interface=ether3 action=accept \
    comment="accept OSPF" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

**R3**

```ros
/ip/address
add address=10.255.255.3/32 interface=lo
add address=10.0.23.2/30 interface=ether10
add address=192.168.3.1/24 interface=bridge
/routing/ospf/instance
add name=ospf-v2 version=2 router-id=10.255.255.3
/routing/ospf/area
add name=backbone area-id=0.0.0.0 instance=ospf-v2
/routing/ospf/interface-template
add area=backbone interfaces=ether10 type=ptp
add area=backbone interfaces=lo,bridge passive
```

配置说明：

- 模板按名称选择接口。模板也可以按网络选择接口，例如 `networks=10.0.12.0/30`，详情请参阅 [邻居关系](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship)。
- 被动接口会被通告，但 OSPF 不会在其上发送 Hello 数据包，也不会建立邻接关系。除非 LAN 上还有其他路由器，否则请将 LAN 接口设为被动。
- R2 与 R3 之间的链路只有两台路由器，因此 `type=ptp` 会跳过 DR 和 BDR 选举。请在两端设置相同的网络类型。
- 在采用默认配置的路由器上，input 链会丢弃所有不是来自 `LAN` 接口列表的流量。其他接口上的 OSPF 数据包也会被丢弃，因此不会建立邻接关系。R2 的配置在该规则之前接受 OSPF。请在每台防火墙会丢弃 OSPF 接口上流量的路由器上添加相同的规则。

## 检查 OSPF {#check-ospf}

在 R2 上，两个邻居都处于 `Full` 状态。在通往 R1 的广播链路上，R2 是指定路由器（`dr=10.0.12.2`），R1 是备份指定路由器：

```ros
[admin@R2] > /routing/ospf/neighbor/print
Flags: D - DYNAMIC
0 D instance=ospf-v2 area=area1 interface=ether2 address=10.0.12.1 priority=128
    router-id=10.255.255.1 dr=10.0.12.2 bdr=10.0.12.1 state="Full"
    state-changes=6 adjacency=15s timeout=40s

1 D instance=ospf-v2 area=backbone interface=ether3 address=10.0.23.2
    router-id=10.255.255.3 state="Full" state-changes=6 adjacency=50s
    timeout=30s
```

接口列表显示每个 OSPF 接口的状态（`dr`、`bdr`、`dr-other`、`ptp`、`passive`）以及模板设置的值：

```ros
[admin@R2] > /routing/ospf/interface/print
Flags: D - DYNAMIC
0  D interface=lo address=10.255.255.2%lo area=backbone instance-id=0
     state=passive type=broadcast cost=1 priority=128 passive
     retransmit-interval=5s transmit-delay=1s hello-interval=10s
     dead-interval=40s

1  D interface=ether2 address=10.0.12.2%ether2 area=area1 instance-id=0
     state=dr type=broadcast bdr=10.0.12.1 cost=1 priority=128
     retransmit-interval=5s transmit-delay=1s hello-interval=10s
     dead-interval=40s

2  D interface=ether3 address=10.0.23.1%ether3 area=backbone instance-id=0
     state=ptp type=ptp cost=1 priority=128 retransmit-interval=5s
     transmit-delay=1s hello-interval=10s dead-interval=40s
```

R2 上区域 1 的链路状态数据库包含 R1 和 R2 的路由器 LSA、R2 作为 DR 产生的网络 LSA，以及 `inter-area-prefix` LSA（类型 3），R2 作为 ABR 通过这些 LSA 将骨干网络通告到区域 1：

```ros
[admin@R2] > /routing/ospf/lsa/print where area=area1
Flags: S - SELF-ORIGINATED; D - DYNAMIC
0   D instance=ospf-v2 area=area1 type="router" originator=10.255.255.1
      id=10.255.255.1 sequence=0x80000004 age=15 checksum=0x680B body=
         options=E
             type=network id=10.0.12.2 data=10.0.12.1 metric=1
             type=stub id=10.255.255.1 data=255.255.255.255 metric=1
             type=stub id=192.168.1.0 data=255.255.255.0 metric=1

1  SD instance=ospf-v2 area=area1 type="router" originator=10.255.255.2
      id=10.255.255.2 sequence=0x80000004 age=8 checksum=0xBB4B body=
         options=E bits=B
             type=network id=10.0.12.2 data=10.0.12.2 metric=1

2  SD instance=ospf-v2 area=area1 type="network" originator=10.255.255.2
      id=10.0.12.2 sequence=0x80000001 age=9 checksum=0xC859 body=
         netmask=255.255.255.252
             router-id=10.255.255.1
             router-id=10.255.255.2

3  SD instance=ospf-v2 area=area1 type="inter-area-prefix"
      originator=10.255.255.2 id=10.0.23.0 sequence=0x80000001 age=48
      checksum=0x7CB5 body=
         netmask=255.255.255.252
         metric=1

4  SD instance=ospf-v2 area=area1 type="inter-area-prefix"
      originator=10.255.255.2 id=10.255.255.2 sequence=0x80000001 age=48
      checksum=0x78CB body=
         netmask=255.255.255.255
         metric=1

5  SD instance=ospf-v2 area=area1 type="inter-area-prefix"
      originator=10.255.255.2 id=10.255.255.3 sequence=0x80000001 age=40
      checksum=0x78C9 body=
         netmask=255.255.255.255
         metric=2

6  SD instance=ospf-v2 area=area1 type="inter-area-prefix"
      originator=10.255.255.2 id=192.168.3.0 sequence=0x80000001 age=40
      checksum=0x469C body=
         netmask=255.255.255.0
         metric=2
```

R1 通过 R2 获得通往 R3 的 loopback 和 LAN 的路由：

```ros
[admin@R1] > /ip/route/print where ospf
Flags: D - DYNAMIC; A - ACTIVE; o - OSPF
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY           ROUTING-TABLE  DISTANCE
DAo 10.0.23.0/30     10.0.12.2%ether4  main                110
DAo 10.255.255.2/32  10.0.12.2%ether4  main                110
DAo 10.255.255.3/32  10.0.12.2%ether4  main                110
DAo 192.168.3.0/24   10.0.12.2%ether4  main                110
```

```ros
[admin@R1] > /ping 192.168.3.1 src-address=192.168.1.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.3.1                                56  63 1ms208us
    1 192.168.3.1                                56  63 507us
    2 192.168.3.1                                56  63 515us
    sent=3 received=3 packet-loss=0% min-rtt=507us avg-rtt=743us
   max-rtt=1ms208us
```

如果邻居未达到 `Full` 状态，请参阅[故障排除](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/faq)。

## IPv6 的 OSPFv3 {#ospfv3-for-ipv6}

OSPFv3 作为单独的实例运行，使用 `version=3`，并拥有自己的区域和模板。它使用相同的点分十进制 Router ID。邻居之间通过链路本地地址通信，因此路由器之间的链路不需要全局 IPv6 地址。请在上一个示例的基础上添加以下配置。

**R1**

```ros
/ipv6/address
add address=fd00:255::1/128 interface=lo advertise=no
add address=fd00:1::1/64 interface=bridge
/routing/ospf/instance
add name=ospf-v3 version=3 router-id=10.255.255.1
/routing/ospf/area
add name=area1-v3 area-id=0.0.0.1 instance=ospf-v3
/routing/ospf/interface-template
add area=area1-v3 interfaces=ether4
add area=area1-v3 interfaces=lo,bridge passive
```

**R2**

```ros
/ipv6/address
add address=fd00:255::2/128 interface=lo advertise=no
/routing/ospf/instance
add name=ospf-v3 version=3 router-id=10.255.255.2
/routing/ospf/area
add name=backbone-v3 area-id=0.0.0.0 instance=ospf-v3
add name=area1-v3 area-id=0.0.0.1 instance=ospf-v3
/routing/ospf/interface-template
add area=area1-v3 interfaces=ether2
add area=backbone-v3 interfaces=ether3 type=ptp
add area=backbone-v3 interfaces=lo passive
```

**R3**

```ros
/ipv6/address
add address=fd00:255::3/128 interface=lo advertise=no
add address=fd00:3::1/64 interface=bridge
/routing/ospf/instance
add name=ospf-v3 version=3 router-id=10.255.255.3
/routing/ospf/area
add name=backbone-v3 area-id=0.0.0.0 instance=ospf-v3
/routing/ospf/interface-template
add area=backbone-v3 interfaces=ether10 type=ptp
add area=backbone-v3 interfaces=lo,bridge passive
```

在默认配置的路由器上，与 IPv4 链一样，IPv6 input 链会丢弃 `LAN` 接口列表之外的接口上的 OSPF。在 R2 上接受该流量：

```ros
/ipv6/firewall/filter
add chain=input protocol=ospf in-interface=ether2 action=accept \
    comment="accept OSPF" \
    place-before=[find comment="defconf: drop everything else not coming from LAN"]
add chain=input protocol=ospf in-interface=ether3 action=accept \
    comment="accept OSPF" \
    place-before=[find comment="defconf: drop everything else not coming from LAN"]
```

邻居将以链路本地地址显示：

```ros
[admin@R2] > /routing/ospf/neighbor/print where instance=ospf-v3
Flags: D - DYNAMIC
0 D instance=ospf-v3 area=area1-v3 interface=ether2 address=fe80::ff:fe00:104
    priority=128 router-id=10.255.255.1 dr=10.255.255.2 bdr=10.255.255.1
    state="Full" state-changes=6 adjacency=16s timeout=40s

1 D instance=ospf-v3 area=backbone-v3 interface=ether3
    address=fe80::ff:fe00:310 router-id=10.255.255.3 state="Full"
    state-changes=6 adjacency=51s timeout=40s
```

IPv6 路由使用邻居的链路本地地址作为网关：

```ros
[admin@R1] > /ipv6/route/print where ospf
Flags: D - DYNAMIC; A - ACTIVE; o - OSPF
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY                   ROUTING-TABLE  DISTANCE
DAo fd00:3::/64      fe80::ff:fe00:202%ether4  main                110
DAo fd00:255::2/128  fe80::ff:fe00:202%ether4  main                110
DAo fd00:255::3/128  fe80::ff:fe00:202%ether4  main                110
```

```ros
[admin@R1] > /ping fd00:3::1 src-address=fd00:1::1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 fd00:3::1                                  56  63 595us      echo reply
    1 fd00:3::1                                  56  63 623us      echo reply
    2 fd00:3::1                                  56  63 601us      echo reply
    sent=3 received=3 packet-loss=0% min-rtt=595us avg-rtt=606us
   max-rtt=623us
```

以下章节使用 `[find interfaces=ether4]` 之类的选择器更改接口模板。在 OSPFv3 配置已存在的情况下，此类选择器也会匹配 OSPFv3 模板，因此更改会同时应用于两个实例。若要只更改一个实例，请在选择器中添加其区域，例如 `[find interfaces=ether4 and area=area1]`。

## 更改链路的开销 {#change-the-cost-of-a-link}

OSPF 选择总开销最低的路径。接口的 [`cost`](/docs/cli-reference/routing/ospf/interface-template#cost) 默认为 1，且在所有链路速率下均如此，因此不做更改时 OSPF 按跳数计算。开销适用于离开该接口的流量，因此请在链路两端都进行设置，以更改两个方向上的路径。

要使某条链路不那么优先（例如备份链路），请在链路两端提高其 cost。这样，只要存在其他路径，OSPF 就会使用其他路径，而仅在该路径失效时才使用备份链路。在示例网络中，R2 与 R3 之间的链路是唯一路径，因此该修改只会提高经过它的路由的 metric。在 R2 上：

```ros
/routing/ospf/interface-template
set [find interfaces=ether3] cost=100
```

在 R3 上：

```ros
/routing/ospf/interface-template
set [find interfaces=ether10] cost=100
```

OSPF 路由的 metric 位于 `ospf.metric` 字段中：

```ros
/routing/route/print detail where dst-address=192.168.3.0/24
```

## 对 OSPF 数据包进行认证 {#authenticate-ospf-packets}

认证用于保护邻接关系，防止未携带密钥的路由器发送 OSPF 数据包。请在链路两端设置相同的 [`auth`](/docs/cli-reference/routing/ospf/interface-template#auth) 类型、[`auth-key`](/docs/cli-reference/routing/ospf/interface-template#auth-key) 和 [`auth-id`](/docs/cli-reference/routing/ospf/interface-template#auth-id)。在 R1 上：

```ros
/routing/ospf/interface-template
set [find interfaces=ether4] auth=sha256 auth-key=Ex4mple-key auth-id=1
```

在 R2 上：

```ros
/routing/ospf/interface-template
set [find interfaces=ether2] auth=sha256 auth-key=Ex4mple-key auth-id=1
```

在两个端点都使用相同设置之前，路由器会丢弃彼此的数据包，邻接关系会在 dead interval 到期时断开。接口打印输出显示的是 `auth` 和 `auth-id`，而不是密钥。

## 使用 BFD 检测链路故障 {#detect-link-failures-with-bfd}

当在 dead interval 内未收到 Hello 时，OSPF 会声明邻居断开，该间隔默认为 40 秒。
[BFD](/docs/user-guides/routing-and-networking-protocols/unicast/bfd) 可在约 1 秒内检测到链路故障。BFD 仅在
[`/routing/bfd/configuration`](/docs/cli-reference/routing/bfd/configuration) 条目允许的接口上运行。
在 R2 上：

```ros
/routing/bfd/configuration
add interfaces=ether3
/routing/ospf/interface-template
set [find interfaces=ether3 and area=backbone] use-bfd=yes
/ip/firewall/filter
add chain=input protocol=udp dst-port=3784 action=accept \
    comment="accept BFD" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

在 R3 上：

```ros
/routing/bfd/configuration
add interfaces=ether10
/routing/ospf/interface-template
set [find interfaces=ether10 and area=backbone] use-bfd=yes
```

BFD 控制数据包使用 UDP 端口 3784，因此运行默认防火墙的 R2 需要添加接受规则。
`area=backbone` 选择器仅为 OSPFv2 实例启用 BFD。检查会话：

```ros
/routing/bfd/session/print
```

当 BFD 会话进入 down 状态时，OSPF 不必等待 dead interval 即会断开邻居，并记录日志 `bfd down`。

## 重分发路由并生成默认路由 {#redistribute-routes-and-originate-a-default-route}

发布来自 OSPF 之外的路由的路由器是自治系统边界路由器（ASBR）。[`redistribute`](/docs/cli-reference/routing/ospf/instance#redistribute) 将所列类型的活动路由作为外部路由发布。这些路由的 metric 为 1，外部类型为 1。例如，要发布 R3 的静态路由：

```ros
/routing/ospf/instance
set [find name=ospf-v2] redistribute=static
```

静态默认路由同样是静态路由，因此这也会发布 R3 的默认路由。使用 [`originate-default`](/docs/cli-reference/routing/ospf/instance#originate-default) 控制默认路由：

- `never` 不发布默认路由，即使重分发协议带有默认路由也是如此。
- `always` 通告 `0.0.0.0/0`，即使路由器没有默认路由也是如此。
- `if-installed` 在路由器存在活动默认路由期间通告 `0.0.0.0/0`。

要将 R3 的静态路由和默认路由通告给网络中的其他设备：

```ros
/routing/ospf/instance
set [find name=ospf-v2] redistribute=static \
    originate-default=if-installed
```

要更改度量值或外部类型，请在
[`out-filter-chain`](/docs/cli-reference/routing/ospf/instance#out-filter-chain) 中使用路由过滤器。以下
过滤器将外部路由通告为类型 2，度量值为 50：

```ros
/routing/filter/rule
add chain=ospf-out \
    rule="set ospf-ext-type type2; set ospf-ext-metric 50; accept"
/routing/ospf/instance
set [find name=ospf-v2] out-filter-chain=ospf-out
```

该过滤器同样适用于来自 `originate-default` 的默认路由：它会更改其属性，而
`reject` 会将其移除。[区域和虚拟链路](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links) 说明了外部路由类型以及重分发和过滤器的应用顺序。

## 汇总区域间的路由 {#summarize-routes-between-areas}

ABR 会将某个区域的每个前缀都通告到骨干区域。区域范围会用一条汇总路由替换这些前缀。在 R2 上，要将区域 1 中 192.168.0.0/23 的网络作为一条路由通告：

```ros
/routing/ospf/area/range
add area=area1 prefix=192.168.0.0/23 advertise=yes cost=10
```

之后骨干区域收到的是 192.168.0.0/23，而不是 192.168.1.0/24。只要该范围内至少有一个区域 1 的前缀存在，R2 就会为其安装一条 blackhole 路由，因此发往该范围内未使用部分的流量会在 R2 上被丢弃。设置 `advertise=no` 后，该范围内的任何前缀都不会被通告到区域之外。

CLI 参考列出了所有 OSPF 参数：[`/routing/ospf`](/docs/cli-reference/routing/ospf/instance)。
