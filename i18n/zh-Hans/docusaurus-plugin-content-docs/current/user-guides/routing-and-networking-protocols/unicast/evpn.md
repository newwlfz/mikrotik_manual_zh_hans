---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/evpn"
sidebar_position: 3
title: "EVPN"
description: "在 RouterOS 中配置使用 VXLAN 的 BGP EVPN：包括 spine 和 leaf 叠加网络，通过 BGP 实现动态 VTEP 发现和 MAC 学习，配置路由区分符和路由目标，在每个 leaf 上配置多个 VLAN，在 bond 上使用以太网段标识符 (ESI) 实现多宿主，部署路由反射器叠加网络，并与 Arista EOS 互操作。"
tags:
  - 'bgp'
  - 'evpn'
  - 'vxlan'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/evpn
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

以太网虚拟专用网络（EVPN）通过路由 IP 网络在站点或机架之间扩展二层网络。
BGP 是控制平面：路由器在 BGP 更新中交换其后方主机的 MAC 地址以及自身隧道端点的地址，而不是通过泛洪流量来学习这些地址。RouterOS 在 [VXLAN](/docs/bridging-and-switching/vxlan) 中承载以太网帧。

[RFC 7432](https://www.rfc-editor.org/rfc/rfc7432) 定义了以 BGP 作为控制平面、面向 MPLS 数据平面的 EVPN。[RFC 8365](https://www.rfc-editor.org/rfc/rfc8365) 增加了其他数据平面（其中包括 VXLAN），并将 EVPN 描述为网络虚拟化叠加（NVO）。

RouterOS EVPN 路由器（leaf）执行以下操作：

- 通告其网桥在本地端口上学习到的 MAC 地址，并将其他 leaf 通告的 MAC 地址安装到网桥主机表中。
- 为每个 VNI 通告其 VXLAN 隧道端点（VTEP），并将其他 leaf 的 VTEP 作为动态条目添加到 VXLAN 接口。广播、未知单播和组播帧通过入口复制发送到这些 VTEP。
- 为主机连接到两个 leaf 的情况通告以太网段，在 LACP 绑定上使用以太网段标识符（ESI），并为每个 VLAN 选举指定转发者。

## EVPN 的工作原理 {#how-evpn-works}

本页使用的术语：

- NVO（Network Virtualization Overlay）：在 IP 底层网络之上提供二层和三层 VPN 服务的网络。
- NVE（Network Virtualization Edge）：NVO 的运营商边缘（PE）路由器，负责封装和解封装 VPN 流量。在 VXLAN 中，NVE 即 VTEP（VXLAN 隧道端点）。
- VNI：二层段的 VXLAN 网络标识符。
- EVI：EVPN 实例。在 RouterOS 中，指 [`/routing/bgp/evpn`](/docs/user-guides/routing-and-networking-protocols/unicast/evpn) 中的一条条目及其 VNI。
- RD：[路由区分符](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target#route-distinguisher)，一个 64 位值，用于使每个 leaf 和实例的路由保持唯一。
- RT：[路由目标](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target#route-targets)，一种扩展 BGP 团体属性，决定哪个实例导入某条路由。
- MAC-VRF：PE（VTEP）上单个 EVPN 实例的 MAC 地址表。
- BUM：广播、未知单播和组播流量，即二层段的多目的地流量。
- 入口复制：入口 VTEP 向该 VNI 的每个 VTEP 各发送一份 BUM 帧副本。EVPN 通过这些 inclusive multicast（IMET）路由发现这些 VTEP。
- ESI：以太网段标识符，即连接主机与多个 leaf 的链路或链路聚合的名称。

EVPN 路由使用 BGP 地址族 AFI 25（L2VPN）和 SAFI 70（EVPN）。EVPN 路由的下一跳是通告该路由的 VTEP 的 IP 地址。EVPN 定义了五种路由类型：

- Type 1，以太网自动发现（`ad`）：通告多宿主以太网段的可达性。RFC 7432 定义了两种类型：每个以太网段一条路由，使远端 leaf 在失去链路时用一条路由撤销该段的所有 MAC 地址（批量撤销）；每个 EVPN 实例一条路由，使远端 leaf 也能通过连接到该段的其他 leaf 到达该段的 MAC 地址（别名）。
- Type 2，MAC/IP 通告（`macip`）：通告在 EVPN 实例中学习到的 MAC 地址，或带有其 IP 地址的 MAC 地址。
- Type 3，包含式组播以太网标签（`imet`）：通告某 VTEP 是二层段的成员，以便其他 VTEP 找到它。
- Type 4，以太网段（`es`）：查找连接到同一以太网段的 VTEP，用于多宿主（active-active 或 active-standby 转发）。
- Type 5，IP 前缀：向 EVPN 域通告 IP 前缀，用于三层 VPN 服务。

路由的封装扩展团体属性指明数据平面：8 为 VXLAN，9 为 NVGRE，10 为 MPLS，11 为 MPLS over GRE。RouterOS 使用 VXLAN，并发送封装团体属性为 8 的路由。

[RFC 9135](https://www.rfc-editor.org/rfc/rfc9135) 描述了使用 EVPN 在子网间路由的两种方式：对称和非对称集成路由与桥接（IRB）。采用对称 IRB 时，入向和出向 VTEP 均执行路由和桥接，VTEP 之间的路由流量使用带自身三层 VNI 的 IP-VRF。采用非对称 IRB 时，入向 VTEP 执行路由和桥接，出向 VTEP 仅执行桥接。本页示例均为二层（桥接）服务。

## 配置二层 EVPN 覆盖网络 {#configure-a-layer-2-evpn-overlay}

该示例通过两台 leaf 和一台 spine 连接 VLAN 10 中的两台主机。leaf 将 VLAN 10 映射到 VNI 1010。

| Router | AS | Loopback | Links |
| :-- | :-- | :-- | :-- |
| Spine | 65000 | 192.0.2.10 | `ether2` 172.16.1.1/30 to Leaf1, `ether3` 172.16.2.1/30 to Leaf2 |
| Leaf1 | 65001 | 192.0.2.1 | `ether2` 172.16.1.2/30 to the spine, `ether3` to Host1 |
| Leaf2 | 65002 | 192.0.2.2 | `ether2` 172.16.2.2/30 to the spine, `ether3` to Host2 |

Host1 的地址为 192.168.10.11/24，Host2 的地址为 192.168.10.12/24，两者在 leaf 端口上均为 untagged。

### Underlay 配置 {#underlay-configuration}

underlay 负责路由 BGP 会话和 VXLAN 隧道所使用的 loopback 地址。它可以使用 eBGP、
[OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf)、IS-IS 或静态路由。该示例使用 OSPF。

Spine:

```ros
/ip/address
add address=192.0.2.10 interface=lo
add address=172.16.1.1/30 interface=ether2
add address=172.16.2.1/30 interface=ether3
/routing/ospf/instance
add name=evpn-underlay router-id=192.0.2.10
/routing/ospf/area
add name=evpn-underlay-bb instance=evpn-underlay
/routing/ospf/interface-template
add area=evpn-underlay-bb networks=172.16.0.0/16
add area=evpn-underlay-bb interfaces=lo passive
```

Leaf1:

```ros
/ip/address
add address=192.0.2.1 interface=lo
add address=172.16.1.2/30 interface=ether2
/routing/ospf/instance
add name=evpn-underlay router-id=192.0.2.1
/routing/ospf/area
add name=evpn-underlay-bb instance=evpn-underlay
/routing/ospf/interface-template
add area=evpn-underlay-bb networks=172.16.0.0/16
add area=evpn-underlay-bb interfaces=lo passive
```

Leaf2:

```ros
/ip/address
add address=192.0.2.2 interface=lo
add address=172.16.2.2/30 interface=ether2
/routing/ospf/instance
add name=evpn-underlay router-id=192.0.2.2
/routing/ospf/area
add name=evpn-underlay-bb instance=evpn-underlay
/routing/ospf/interface-template
add area=evpn-underlay-bb networks=172.16.0.0/16
add area=evpn-underlay-bb interfaces=lo passive
```

在 Leaf1 上检查其他路由器的 loopback 是否可达：

```text
[admin@MikroTik] > /ip/route/print where dst-address in 192.0.2.0/24
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, o - OSPF
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS    GATEWAY            ROUTING-TABLE  DISTANCE
DAc 192.0.2.1/32   lo                 main                  0
DAo 192.0.2.2/32   172.16.1.1%ether2  main                110
DAo 192.0.2.10/32  172.16.1.1%ether2  main                110
```

### BGP EVPN overlay

overlay 是 loopback 地址之间的 [multihop](/docs/cli-reference/routing/bgp/connection#multihop) eBGP，仅使用 EVPN 地址族（请参阅 [BGP](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp) 和[对等会话](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions)）。

在 spine 上，由一个[模板](/docs/cli-reference/routing/bgp/template)保存公共设置，由一个[连接](/docs/cli-reference/routing/bgp/connection)监听整个 loopback 范围。spine 无需更改配置即可接受该范围内的新 leaf，无论该 leaf 使用哪个 AS 号。

在 eBGP spine 上将 [`nexthop-choice`](/docs/cli-reference/routing/bgp/connection#nexthop-choice) 设置为 `propagate`。否则 spine 会将自身设置为所传递路由的下一跳，leaf 便会把发往远端 MAC 地址的 VXLAN 流量发送到 spine，而 spine 没有 VTEP，会丢弃该流量。其他厂商的 spine 需要启用保持 EVPN 路由下一跳不变的相应设置。使用 iBGP overlay 时，spine 是路由反射器并保留下一跳（请参阅路由反射器章节）。

Spine:

```ros
/routing/bgp/instance
add name=evpn-overlay as=65000 router-id=192.0.2.10
/routing/bgp/template
add name=evpn-leafs afi=evpn multihop=yes nexthop-choice=propagate
/routing/bgp/connection
add name=evpn-leafs instance=evpn-overlay templates=evpn-leafs \
    local.address=192.0.2.10 .role=ebgp remote.address=192.0.2.0/24
```

Leaf1:

```ros
/routing/bgp/instance
add name=evpn-overlay as=65001 router-id=192.0.2.1
/routing/bgp/connection
add name=to-spine instance=evpn-overlay afi=evpn multihop=yes \
    local.address=192.0.2.1 .role=ebgp \
    remote.address=192.0.2.10 .as=65000
```

Leaf2:

```ros
/routing/bgp/instance
add name=evpn-overlay as=65002 router-id=192.0.2.2
/routing/bgp/connection
add name=to-spine instance=evpn-overlay afi=evpn multihop=yes \
    local.address=192.0.2.2 .role=ebgp \
    remote.address=192.0.2.10 .as=65000
```

在 BGP 实例中设置 `router-id`：自动生成的路由区分符由它生成。在 Leaf1 上检查 [session](/docs/cli-reference/routing/bgp/session)：

```text
[admin@MikroTik] > /routing/bgp/session/print
Flags: E - ESTABLISHED
0  E name="to-spine-1" instance=evpn-overlay remote.address=192.0.2.10
     .as=65000 .id=192.0.2.10 .capabilities=mp,rr,enhe,gr,as4 .afi=evpn
     .messages=1 .bytes=19 .eor="" local.address=192.0.2.1 .as=65001
     .id=192.0.2.1 .cluster-id=192.0.2.1 .capabilities=mp,rr,enhe,gr,as4
     .afi=evpn .messages=1 .bytes=19 .eor="" output.procid=20 input.procid=20
     ebgp multihop=yes hold-time=3m keepalive-time=1m uptime=10s630ms
     last-started=2026-12-02 08:27:16 prefix-count=0
```

### VXLAN 和 EVPN 配置 {#vxlan-and-evpn-configuration}

每个 leaf 都有一个支持 VLAN 感知的网桥，主机端口位于 VLAN 10 中，并有一个 VNI 为 1010 的 VXLAN 接口。`bridge` 和 `bridge-pvid` 将该 VXLAN 接口作为 VLAN 10 的未标记成员添加到网桥中。`local-address` 为环回地址，与 BGP 会话使用的地址相同。

在由 EVPN 控制的 VXLAN 接口上设置 `learning=no`：其他 leaf 后面的 MAC 地址来自 EVPN 路由。[`/routing/bgp/evpn`](/docs/user-guides/routing-and-networking-protocols/unicast/evpn) 条目将 BGP 实例关联到该 VNI。EVPN 控制具有相同 VNI 的 VXLAN 接口。VNI 未出现在任何 EVPN 条目中的 VXLAN 接口无法从 EVPN 获取 VTEP。

Leaf1:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether3 pvid=10
/interface/vxlan
add name=vxlan1010 vni=1010 local-address=192.0.2.1 learning=no \
    bridge=bridge1 bridge-pvid=10
/routing/bgp/evpn
add name=evpn1010 instance=evpn-overlay vni=1010
```

Leaf2:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether3 pvid=10
/interface/vxlan
add name=vxlan1010 vni=1010 local-address=192.0.2.2 learning=no \
    bridge=bridge1 bridge-pvid=10
/routing/bgp/evpn
add name=evpn1010 instance=evpn-overlay vni=1010
```

对于每个 VNI 对应一条 EVPN 条目的情况，无需设置路由区分符或路由目标：RouterOS 会自动设置（请参阅下一节）。

### 检查叠加网络 {#check-the-overlay}

每个叶节点为其 VTEP 通告一条 `imet` 路由。本地产生的 EVPN 路由带有 `e` 标志。来自 BGP 的路由带有 `b` 标志：

```text
[admin@MikroTik] > /routing/route/print where afi=evpn
Flags: A - ACTIVE; b - BGP, e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE
   DST-ADDRESS                             GATEWAY    AFI   DIS  SCOPE  TA
 e [192.0.2.1:7]imet:0|192.0.2.1           192.0.2.1  evpn  200     40  10
Ab [192.0.2.2:7]macip:0|A2:66:B1:A3:C6:51  192.0.2.2  evpn   20     40  30
Ab [192.0.2.2:7]imet:0|192.0.2.2           192.0.2.2  evpn   20     40  30
```

另一叶节点的 VTEP 是 VXLAN 接口的动态条目：

```text
[admin@MikroTik] > /interface/vxlan/vteps/print where dynamic
Flags: D - DYNAMIC
Columns: INTERFACE, REMOTE-IP
#   INTERFACE  REMOTE-IP
0 D vxlan1010  192.0.2.2
```

从 Host1 Ping Host2：

```text
[admin@MikroTik] > /ping 192.168.10.12 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.10.12                              56  64 1ms948us
    1 192.168.10.12                              56  64 1ms690us
    2 192.168.10.12                              56  64 1ms978us
    sent=3 received=3 packet-loss=0% min-rtt=1ms690us avg-rtt=1ms872us
   max-rtt=1ms978us
```

每个 leaf 在 `macip` 路由中通告其在主机端口上学到的 MAC 地址。在 Leaf1 上，Host2 的 MAC 地址位于网桥主机表中，带有 `E`（external）标记，该地址是从 EVPN 学到的：

```text
[admin@MikroTik] > /interface/bridge/host/print where bridge=bridge1
Flags: D - DYNAMIC; L - LOCAL; E - EXTERNAL
Columns: MAC-ADDRESS, VID, ON-INTERFACE, BRIDGE
#     MAC-ADDRESS        VID  ON-INTERFACE  BRIDGE
0 DL  92:E8:17:7B:46:CC       bridge1       bridge1
1 DL  C6:D7:3E:5B:DC:3D       vxlan1010     bridge1
2 DL  92:E8:17:7B:46:CC    1  bridge1       bridge1
3 D   62:D8:BC:CD:96:A9   10  ether3        bridge1
4 DL  92:E8:17:7B:46:CC   10  ether3        bridge1
5 D E A2:66:B1:A3:C6:51   10  vxlan1010     bridge1
6 DL  C6:D7:3E:5B:DC:3D   10  vxlan1010     bridge1
```

```text
[admin@MikroTik] > /routing/route/print where afi=evpn
Flags: A - ACTIVE; b - BGP, e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE
   DST-ADDRESS                             GATEWAY    AFI   DIS  SCOPE  TA
 e [192.0.2.1:7]macip:0|62:D8:BC:CD:96:A9  192.0.2.1  evpn  200     40  10
 e [192.0.2.1:7]imet:0|192.0.2.1           192.0.2.1  evpn  200     40  10
Ab [192.0.2.2:7]macip:0|A2:66:B1:A3:C6:51  192.0.2.2  evpn   20     40  30
Ab [192.0.2.2:7]imet:0|192.0.2.2           192.0.2.2  evpn   20     40  30
```

## 路由区分符和路由目标 {#route-distinguishers-and-route-targets}

当未设置 EVPN 条目的 `rd` 和路由目标时，RouterOS 会设置它们：

- Route distinguisher：`<BGP router ID>:<n>`，其中 `n` 是 EVPN 条目的内部 ID，可通过 `/routing/bgp/evpn/print show-ids` 查看。
- 导出 route target：`<local AS>:<VNI>`。
- 导入：来自任意 AS、route target 形式为 `<AS>:<VNI>` 的路由。示例中的各 leaf 处于不同的 AS 编号，但仍能相互导入对方的路由。带有 IP 地址的 route target（例如 `192.0.2.2:1010`）不会被自动导入。

Leaf2 上某条路由的详细信息会显示 route target、作为 `label` 的 VNI，以及作为 `.pmsi` 的 VTEP：

```text
[admin@MikroTik] > /routing/route/print detail where afi=evpn and bgp
Flags: A - ACTIVE; b - BGP
Ab afi=evpn contribution=active
   dst-address=[192.0.2.2:7]macip:0|A2:66:B1:A3:C6:51 label=1010
   gateway=192.0.2.2 immediate-gw=172.16.1.1%ether2 distance=20 scope=40
   target-scope=30 belongs-to="bgp-EVPN-192.0.2.10" bgp.session=to-spine-1
   .as-path="65000,65002" .ext-communities=rt:65002:1010,encap:8 .origin=igp
   .esi="00:00:00:00:00:00:00:00:00:00"

Ab afi=evpn contribution=active dst-address=[192.0.2.2:7]imet:0|192.0.2.2
   gateway=192.0.2.2 immediate-gw=172.16.1.1%ether2 distance=20 scope=40
   target-scope=30 belongs-to="bgp-EVPN-192.0.2.10" bgp.session=to-spine-1
   .as-path="65000,65002" .ext-communities=rt:65002:1010,encap:8
   .pmsi="ingr-repl-192.0.2.2" .origin=igp
```

由于自动导入会忽略 AS 编号，leaf 也会导入另一个网络的路由，只要该网络使用相同的 VNI 并通过相同的 BGP 会话到达该 leaf。当自动导入不适用时（例如上述情况，或其他厂商的 leaf 使用不同值时），请自行设置 route target。route target 与 `import.route-targets` 不匹配的路由不会被导入：该 leaf 的 VTEP 及其 MAC 地址都不会出现。在两台 leaf 上：

```ros
/routing/bgp/evpn
set [find name=evpn1010] import.route-targets=65000:1010 \
    export.route-targets=65000:1010
```

```text
[admin@MikroTik] > /routing/bgp/evpn/print
0  name="evpn1010" instance=evpn-overlay vni=1010
   import.route-targets=65000:1010 export.route-targets=65000:1010
```

```text
[admin@MikroTik] > /interface/vxlan/vteps/print where dynamic
Flags: D - DYNAMIC
Columns: INTERFACE, REMOTE-IP
#   INTERFACE  REMOTE-IP
1 D vxlan1010  192.0.2.2
```

## 承载多个 VLAN {#carry-several-vlans}

将每个 VLAN 映射到各自的 VNI 和 VXLAN 接口。该示例将 VLAN 20 添加为 VNI 1020，并在两台 leaf 的主机端口上标记
（Host1 在 VLAN 20 上为 192.168.20.11/24，Host2 为 192.168.20.12/24）。

Leaf1:

```ros
/interface/bridge/vlan
add bridge=bridge1 vlan-ids=20 tagged=ether3
/interface/vxlan
add name=vxlan1020 vni=1020 local-address=192.0.2.1 learning=no \
    bridge=bridge1 bridge-pvid=20
/routing/bgp/evpn
add name=evpn1020 instance=evpn-overlay vni=1020
```

Leaf2:

```ros
/interface/bridge/vlan
add bridge=bridge1 vlan-ids=20 tagged=ether3
/interface/vxlan
add name=vxlan1020 vni=1020 local-address=192.0.2.2 learning=no \
    bridge=bridge1 bridge-pvid=20
/routing/bgp/evpn
add name=evpn1020 instance=evpn-overlay vni=1020
```

```text
[admin@MikroTik] > /ping 192.168.20.12 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.20.12                              56  64 1ms777us
    1 192.168.20.12                              56  64 1ms781us
    2 192.168.20.12                              56  64 1ms975us
    sent=3 received=3 packet-loss=0% min-rtt=1ms777us avg-rtt=1ms844us
   max-rtt=1ms975us
```

每个 EVPN 条目都有各自的自动路由区分符：

```text
[admin@MikroTik] > /routing/route/print where afi=evpn
Flags: A - ACTIVE; b - BGP, e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE
   DST-ADDRESS                             GATEWAY    AFI   DIS  SCOPE  TA
 e [192.0.2.1:7]macip:0|62:D8:BC:CD:96:A9  192.0.2.1  evpn  200     40  10
 e [192.0.2.1:7]imet:0|192.0.2.1           192.0.2.1  evpn  200     40  10
 e [192.0.2.1:8]macip:0|62:D8:BC:CD:96:A9  192.0.2.1  evpn  200     40  10
 e [192.0.2.1:8]imet:0|192.0.2.1           192.0.2.1  evpn  200     40  10
Ab [192.0.2.2:7]macip:0|A2:66:B1:A3:C6:51  192.0.2.2  evpn   20     40  30
Ab [192.0.2.2:7]imet:0|192.0.2.2           192.0.2.2  evpn   20     40  30
Ab [192.0.2.2:8]macip:0|A2:66:B1:A3:C6:51  192.0.2.2  evpn   20     40  30
Ab [192.0.2.2:8]imet:0|192.0.2.2           192.0.2.2  evpn   20     40  30
```

一个 EVPN 条目也可以承载一段 VNI 范围（VLAN 感知捆绑包）。范围需要显式指定 `rd`，RouterOS
不会为其设置路由目标，因此也需要手动设置。若未指定 `rd`，该条目会显示注释
`rd must be specified for bundled vlans`。Leaf1（在 Leaf2 上使用 `rd=192.0.2.2:100`）：

```ros
/routing/bgp/evpn
remove [find name=evpn1020]
set [find name=evpn1010] vni=1010-1020 rd=192.0.2.1:100 \
    import.route-targets=65000:100 export.route-targets=65000:100
```

```text
[admin@MikroTik] > /interface/vxlan/vteps/print where dynamic
Flags: D - DYNAMIC
Columns: INTERFACE, REMOTE-IP
#   INTERFACE  REMOTE-IP
0 D vxlan1010  192.0.2.2
1 D vxlan1020  192.0.2.2
```

```text
[admin@MikroTik] > /ping 192.168.20.12 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.20.12                              56  64 1ms731us
    1 192.168.20.12                              56  64 1ms822us
    2 192.168.20.12                              56  64 1ms864us
    sent=3 received=3 packet-loss=0% min-rtt=1ms731us avg-rtt=1ms805us
   max-rtt=1ms864us
```

在捆绑包中，路由会在 Ethernet tag 字段中携带 VNI（`macip:1010`、`imet:1020`）：

```text
[admin@MikroTik] > /routing/route/print where afi=evpn
Flags: A - ACTIVE; b - BGP, e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE
   DST-ADDRESS                                  GATEWAY    AFI   DIS  SC  TA
 e [192.0.2.1:100]macip:1010|62:D8:BC:CD:96:A9  192.0.2.1  evpn  200  40  10
 e [192.0.2.1:100]macip:1020|62:D8:BC:CD:96:A9  192.0.2.1  evpn  200  40  10
 e [192.0.2.1:100]imet:1010|192.0.2.1           192.0.2.1  evpn  200  40  10
 e [192.0.2.1:100]imet:1020|192.0.2.1           192.0.2.1  evpn  200  40  10
Ab [192.0.2.2:100]macip:1010|A2:66:B1:A3:C6:51  192.0.2.2  evpn   20  40  30
Ab [192.0.2.2:100]macip:1020|A2:66:B1:A3:C6:51  192.0.2.2  evpn   20  40  30
Ab [192.0.2.2:100]imet:1010|192.0.2.2           192.0.2.2  evpn   20  40  30
Ab [192.0.2.2:100]imet:1020|192.0.2.2           192.0.2.2  evpn   20  40  30
```

## 使用以太网段为主机实现多归属 {#multihome-a-host-with-an-ethernet-segment}

主机可以通过一条 LACP 链路聚合连接到两台 leaf，每台 leaf 一条链路（EVPN 多归属，也称为 ESI-LAG 或 EVPN-LAG）。每台 leaf 将各自的链路放入具有相同 `esi` 的 `802.3ad` [bond](/docs/cli-reference/interface/bonding) 中。同时为两个 bond 配置相同的 `lacp-system-id`，使两台 leaf 对主机使用相同的 LACP system ID。RouterOS 仅接受 `802.3ad` 模式 bond 上的 `esi`。

在两台 leaf 上，将 `ether4` 连接到主机：

```ros
/interface/bonding
add name=bond1 slaves=ether4 mode=802.3ad \
    lacp-system-id=02:00:00:33:33:33 esi=00:00:00:00:00:00:03:33:33:33
/interface/bridge/port
add bridge=bridge1 interface=bond1 pvid=10
```

leaf 通过以太网段路由相互发现，并为该段的每个 VLAN 选举指定转发器（DF）。VLAN 的 DF 是按 VTEP 地址排序（从 0 开始计数）的该段 leaf 列表中位置为 `<VLAN ID> mod <number of leaves>` 的 leaf：有两台 leaf 时，地址较低的 leaf 是偶数 VLAN ID 的 DF，另一台则是奇数 VLAN ID 的 DF。[`/routing/bgp/evpn/esi`](/docs/cli-reference/routing/bgp/evpn/esi) 菜单显示该段、另一台 leaf 以及每个 VLAN 的角色。

Leaf1:

```text
[admin@MikroTik] > /routing/bgp/evpn/esi/print
0  esi=00:00:00:00:00:00:03:33:33:33 bond=bond1 peers=192.0.2.2
   bds=vlan-10/vxlan1010/df
```

Leaf2:

```text
[admin@MikroTik] > /routing/bgp/evpn/esi/print
0  esi=00:00:00:00:00:00:03:33:33:33 bond=bond1 peers=192.0.2.1
   bds=vlan-10/vxlan1010/non-df
```

每个 leaf 通告一条以太网段路由（`es`）、一条按段的自动发现路由（`ad`，标签为 4294967295）以及按实例的自动发现路由（`ad`，Ethernet 标签为 0，或如此处 bundle 的每个 VNI）：

```text
[admin@MikroTik] > /routing/route/print where afi=evpn and dst-address~"]es:|]ad:"
Flags: A - ACTIVE; b - BGP, e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI
   DST-ADDRESS                                               GATEWAY    AFI
 e [192.0.2.1:0]ad:4294967295|00:00:00:00:00:00:03:33:33:33  192.0.2.1  evpn
 e [192.0.2.1:0]es:00:00:00:00:00:00:03:33:33:33|192.0.2.1   192.0.2.1  evpn
 e [192.0.2.1:100]ad:1010|00:00:00:00:00:00:03:33:33:33      192.0.2.1  evpn
 e [192.0.2.1:100]ad:1020|00:00:00:00:00:00:03:33:33:33      192.0.2.1  evpn
Ab [192.0.2.2:0]ad:4294967295|00:00:00:00:00:00:03:33:33:33  192.0.2.2  evpn
Ab [192.0.2.2:0]es:00:00:00:00:00:00:03:33:33:33|192.0.2.2   192.0.2.2  evpn
Ab [192.0.2.2:100]ad:1010|00:00:00:00:00:00:03:33:33:33      192.0.2.2  evpn
Ab [192.0.2.2:100]ad:1020|00:00:00:00:00:00:03:33:33:33      192.0.2.2  evpn
```

`es` 路由携带 ES-import route target，由 ESI 的第 2 至第 7 个字节构成（示例的 ESI 对应 `es-import:00:00:00:00:00:03`）。按段的 `ad` 路由携带该段所有 EVPN 条目的 route target，以及 ESI 标签团体属性 `es-label:all:0`（all-active）。按实例的 `ad` 路由将 VNI 作为 `label` 携带。

当某个 leaf 的 bond 断开时，该 leaf 会撤销其 `es` 和 `ad` 路由。此时另一个 leaf 在该段上没有任何对等体，并成为其所有 VLAN 的 DF。当 bond 恢复后，各 leaf 重新选举 DF。

主机侧是两条链路的 `802.3ad` bond。在 RouterOS 主机上，与 leaf 的 bond 一样在 VLAN 10 中为 untagged：

```ros
/interface/bonding
add name=bond1 slaves=ether2,ether3 mode=802.3ad
/ip/address
add address=192.168.10.13/24 interface=bond1
```

本节输出显示该网段的控制平面：`es` 和 `ad` 路由、每个 VLAN 的 DF，以及 bond 断开时 DF 角色的变化。这些输出不显示 bond 上的流量。

## 使用路由反射器代替 eBGP {#use-a-route-reflector-instead-of-ebgp}

覆盖网络也可以使用 iBGP：所有路由器位于同一个 AS 中，spine 作为路由反射器。路由反射器会保留其反射路由的下一跳，因此不需要 `nexthop-choice=propagate`。要更改该示例，请在 spine 上执行：

```ros
/routing/bgp/template
set [find name=evpn-leafs] nexthop-choice=default
/routing/bgp/connection
set [find name=evpn-leafs] local.role=ibgp-rr
```

在两台 leaf 上：

```ros
/routing/bgp/instance
set [find name=evpn-overlay] as=65000
/routing/bgp/connection
set [find name=to-spine] local.role=ibgp
```

更改后约 10 秒，spine 上的会话情况如下。此时到 Leaf2 的会话显示 `prefix-count=0`：

```text
[admin@MikroTik] > /routing/bgp/session/print
Flags: E - ESTABLISHED
0  E name="evpn-leafs-1" instance=evpn-overlay remote.address=192.0.2.1
     .as=65000 .id=192.0.2.1 .capabilities=mp,rr,enhe,gr,as4 .afi=evpn
     .messages=8 .bytes=831 .eor="" local.role=ibgp-rr .address=192.0.2.10
     .as=65000 .id=192.0.2.10 .cluster-id=192.0.2.10
     .capabilities=mp,rr,enhe,gr,as4 .afi=evpn .messages=6 .bytes=697 .eor=""
     output.procid=20 input.procid=20 ibgp multihop=yes hold-time=3m
     keepalive-time=1m uptime=9s840ms last-started=2026-12-02 08:29:41
     last-stopped=2026-12-02 08:29:41 prefix-count=8

1  E name="evpn-leafs-2" instance=evpn-overlay remote.address=192.0.2.2
     .as=65000 .id=192.0.2.2 .capabilities=mp,rr,enhe,gr,as4 .afi=evpn
     .messages=8 .bytes=831 .eor="" local.role=ibgp-rr .address=192.0.2.10
     .as=65000 .id=192.0.2.10 .cluster-id=192.0.2.10
     .capabilities=mp,rr,enhe,gr,as4 .afi=evpn .messages=6 .bytes=697 .eor=""
     output.procid=21 input.procid=21 ibgp multihop=yes hold-time=3m
     keepalive-time=1m uptime=9s350ms last-started=2026-12-02 08:29:42
     last-stopped=2026-12-02 08:29:41 prefix-count=0
```

几秒后，Leaf1 获得了来自 Leaf2 的路由，这些路由仍以 Leaf2 的 VTEP 作为网关：

```text
[admin@MikroTik] > /routing/route/print where afi=evpn and bgp
Flags: A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI
   DST-ADDRESS                                               GATEWAY    AFI
Ab [192.0.2.2:0]ad:4294967295|00:00:00:00:00:00:03:33:33:33  192.0.2.2  evpn
Ab [192.0.2.2:0]es:00:00:00:00:00:00:03:33:33:33|192.0.2.2   192.0.2.2  evpn
Ab [192.0.2.2:100]ad:1010|00:00:00:00:00:00:03:33:33:33      192.0.2.2  evpn
Ab [192.0.2.2:100]ad:1020|00:00:00:00:00:00:03:33:33:33      192.0.2.2  evpn
Ab [192.0.2.2:100]macip:1010|A2:66:B1:A3:C6:51               192.0.2.2  evpn
Ab [192.0.2.2:100]macip:1020|A2:66:B1:A3:C6:51               192.0.2.2  evpn
Ab [192.0.2.2:100]imet:1010|192.0.2.2                        192.0.2.2  evpn
Ab [192.0.2.2:100]imet:1020|192.0.2.2                        192.0.2.2  evpn
```

## 与 Arista EOS 互操作 {#interoperate-with-arista-eos}

本示例通过一台 RouterOS spine（ros_spine）连接 Arista EOS leaf（eos_leaf）和 RouterOS leaf（ros_leaf_3），并各自使用独立的地址和 AS 号。本节中的配置和输出来自早先与 Arista EOS 进行的互操作性测试。

![Arista EOS and RouterOS leaves connected to a RouterOS spine, with one host behind each leaf](/img/63c06c8d554b8099.jpg#gh-light-mode-only)
![Arista EOS and RouterOS leaves connected to a RouterOS spine, with one host behind each leaf](/img/f73b2ee3f50a5d80.png#gh-dark-mode-only)

- 203.0.255.0/24 是环回网段。
- 172.16.0.0/16 中的子网连接叶节点和脊节点。
- 192.168.0.0/16 中的子网是主机 VLAN。

在本示例的配置和输出中，host_1（192.168.10.132，untagged）位于 ros_leaf_3 之后，host_3（192.168.10.129，VLAN 10 tagged）位于 eos_leaf 之后。图中两个主机的顺序相反。

### 底层网络 {#underlay}

底层网络使用 OSPF，与 RouterOS 示例中相同。

ros_spine:

```ros
/ip/address
add address=203.0.255.138 interface=lo
add address=172.16.1.1/30 interface=ether3
add address=172.16.2.1/30 interface=ether4
add address=172.16.3.1/30 interface=ether5
add address=172.16.4.1/30 interface=ether6
add address=172.16.5.1/30 interface=ether7

/routing/ospf/instance
add name=evpn_underlay
/routing/ospf/area
add disabled=no instance=evpn_underlay name=evpn-underlay-bb
/routing/ospf/interface-template
add area=evpn-underlay-bb disabled=no networks=172.16.0.0/16
add area=evpn-underlay-bb disabled=no interfaces=lo passive
```

ros_leaf_3:

```ros
/ip/address
add address=203.0.255.133 interface=lo
add address=172.16.3.2/30 interface=ether10

/routing/ospf/instance
add name=evpn_underlay
/routing/ospf/area
add disabled=no instance=evpn_underlay name=evpn-underlay-bb
/routing/ospf/interface-template
add area=evpn-underlay-bb disabled=no networks=172.16.0.0/16
add area=evpn-underlay-bb disabled=no interfaces=lo passive
```

eos_leaf:

```text
interface Ethernet1
   no switchport
   ip address 172.16.5.2/30
!
interface Loopback0
   ip address 203.0.255.128/32
!
ip routing
!
router ospf 100
   router-id 203.0.255.128
   redistribute connected
   network 172.16.5.0/30 area 0.0.0.0
!
```

### 使用 EOS 的 BGP EVPN overlay {#bgp-evpn-overlay-with-eos}

此处 spine 使用 `default` 模板，并设置 `nexthop-choice=propagate`，整个 loopback 范围使用一个连接。

ros_spine:

```ros
/routing/bgp/instance
add as=65000 name=bgp-instance-1
/routing/bgp/template
set default afi=evpn multihop=yes nexthop-choice=propagate
/routing/bgp/connection
add instance=bgp-instance-1 local.address=203.0.255.138 .role=ebgp \
    name=evpn_leafs remote.address=203.0.255.0/24 templates=default
```

ros_leaf_3:

```ros
/routing/bgp/instance
add as=65003 disabled=no name=bgp-instance-1
/routing/bgp/connection
add afi=evpn instance=bgp-instance-1 local.address=203.0.255.133 \
    .role=ebgp multihop=yes name=to_spine remote.address=203.0.255.138
```

eos_leaf:

```text
service routing protocols model multi-agent
!
router bgp 65005
   neighbor SPINE_EVPN peer group
   neighbor SPINE_EVPN remote-as 65000
   neighbor SPINE_EVPN update-source Loopback0
   neighbor SPINE_EVPN ebgp-multihop 10
   neighbor SPINE_EVPN send-community extended
   neighbor 203.0.255.138 peer group SPINE_EVPN
   !
   address-family evpn
      neighbor SPINE_EVPN activate
!
```

eos_leaf 和 ros_leaf_3 上的会话：

```text
localhost#show bgp summary
BGP summary information for VRF default
Router identifier 203.0.255.128, local AS number 65005
Neighbor               AS Session State AFI/SAFI                AFI/SAFI State   NLRI Rcd   NLRI Acc
------------- ----------- ------------- ----------------------- -------------- ---------- ----------
203.0.255.138       65000 Established   IPv4 Unicast            Advertised              0          0
203.0.255.138       65000 Established   L2VPN EVPN              Negotiated              6          6
```

```text
[admin@ros_leaf_3] /routing/bgp/session> print
Flags: E - established
 0 E name="to_spine-1" instance=bgp-instance-1
     remote.address=203.0.255.138 .as=65000 .id=203.0.255.138 .capabilities=mp,rr,gr,as4 .afi=evpn .messages=7 .bytes=682 .eor=""
     local.address=203.0.255.133 .as=65003 .id=203.0.255.133 .cluster-id=203.0.255.133 .capabilities=mp,rr,gr,as4 .afi=evpn .messages=7
     .bytes=698 .eor=""
     output.procid=20
     input.procid=20 ebgp
     multihop=yes hold-time=3m keepalive-time=1m uptime=1s620ms last-started=2025-05-29 11:01:38 prefix-count=0
```

### 使用 EOS 的 VLAN 和 VXLAN {#vlan-and-vxlan-with-eos}

EOS leaf 对 VNI 1010 使用路由目标 1010:1010。RouterOS leaf 的自动导入接受该路由目标（其格式为 `<AS>:<VNI>`），但 ros_leaf_3 的自动导出路由目标为 65003:1010，而 EOS leaf 不会导入它。请将 `export.route-targets` 设置为 EOS 使用的值。ros_leaf_3 会将两个路由目标都设置为 `1010:1010`。

ros_leaf_3，其中 host_1 在 `ether11` 上为不带标签：

```ros
/interface/bridge
add name=bridge1 pvid=10 vlan-filtering=yes
/interface/vxlan
add bridge=bridge1 bridge-pvid=10 learning=no \
    local-address=203.0.255.133 mac-address=C2:16:F6:B2:CC:D3 \
    name=vxlan1 vni=1010
/interface/bridge/port
add bridge=bridge1 interface=ether11 pvid=10
/ip/address
add address=192.168.10.133/24 interface=bridge1
/routing/bgp/evpn
add disabled=no export.route-targets=1010:1010 \
    import.route-targets=1010:1010 instance=bgp-instance-1 \
    name=bgp-evpn-1 vni=1010
```

eos_leaf，其中 VLAN 10 以带标签方式接入 host_3：

```text
vlan 10
!
interface Ethernet2
   switchport trunk allowed vlan 10
   switchport mode trunk
!
interface Vlan10
   ip address 192.168.10.128/24
!
interface Vxlan1
   vxlan source-interface Loopback0
   vxlan vlan 10 vni 1010
!
router bgp 65005
   vlan 10
      rd 203.0.255.128:1010
      route-target both 1010:1010
      redistribute learned
```

host_1:

```ros
/ip/address
add address=192.168.10.132/24 interface=ether2
```

host_3:

```ros
/interface/vlan
add interface=ether2 name=vlan10 vlan-id=10
/ip/address
add address=192.168.10.129/24 interface=vlan10
```

### 检查 EOS 互操作 {#check-the-eos-interoperation}

ros_leaf_3 上的 IMET 路由和 VTEP：

```text
[admin@ros_leaf_3] /routing/route> print where dst-address~"imet"
Flags: A - ACTIVE; b - BGP, e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS                               GATEWAY        AFI   DISTANCE  SCOPE  TARGET-SCOPE  IMMEDIATE-GW
Ab [203.0.255.128:1010]imet:0|203.0.255.128  203.0.255.128  evpn        20     40            30  172.16.3.1%ether10
 e [203.0.255.133:256]imet:0|203.0.255.133   203.0.255.133  evpn       200     40            10

[admin@ros_leaf_3] /interface/vxlan/vteps> print
Flags: D - DYNAMIC
Columns: INTERFACE, REMOTE-IP
#   INTERFACE  REMOTE-IP
0 D vxlan1     203.0.255.128
```

eos_leaf 上的 IMET 路由和泛洪列表。第一个输出的头部显示该 leaf 早期配置的路由器 ID 203.0.255.135 和 AS 号 65501，其余输出显示 203.0.255.128 和 65005：

```text
localhost#show bgp evpn route-type imet
BGP routing table information for VRF default
Router identifier 203.0.255.135, local AS number 65501
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >      RD: 203.0.255.128:1010 imet 203.0.255.128
                                 -                     -       -       0       i
 * >      RD: 203.0.255.133:256 imet 203.0.255.133
                                 203.0.255.133         -       100     0       65000 65003 i

localhost#show interfaces vxlan1
Vxlan1 is up, line protocol is up (connected)
  Hardware is Vxlan
  Source interface is Loopback0 and is active with 203.0.255.128
  Listening on UDP port 4789
  Replication/Flood Mode is headend with Flood List Source: EVPN
  Remote MAC learning via EVPN
  VNI mapping to VLANs
  Static VLAN to VNI mapping is
    [10, 1010]
  Note: All Dynamic VLANs used by VCS are internal VLANs.
        Use 'show vxlan vni' for details.
  Static VRF to VNI mapping is not configured
  Headend replication flood vtep list is:
    10 203.0.255.133
  Shared Router MAC is 0000.0000.0000

localhost#show vxlan flood vtep vlan 10
          VXLAN Flood VTEP Table
--------------------------------------------------------------------------------

VLANS                            Ip Address
-----------------------------   ------------------------------------------------
10                              203.0.255.133
```

从 host_1 Ping host_3。接口打印信息显示 host_1 和 host_3 的 MAC 地址：

```text
[admin@host_1] /interface> print
...
1 R ether2  ether           1500  0C:50:85:84:00:01

[admin@host_1] /ip/address> /ping 192.168.10.129
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.10.129                             56  64 17ms26us
    1 192.168.10.129                             56  64 13ms119us
    2 192.168.10.129                             56  64 17ms192us
```

```text
[admin@host_3] /interface> print
...
1 R ether2  ether           1500  0C:74:39:88:00:01
```

在 ros_leaf_3 上，eos_leaf（203.0.255.128）为 host_3 的 MAC 地址发送了 `macip` 路由，其中一条带有其 IP 地址。
ros_leaf_3 通告 host_1 的 MAC 地址：

```text
[admin@ros_leaf_3] /routing/route> print where dst-address~"macip"
Flags: A - ACTIVE; b - BGP, e - EVPN
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS                                                   GATEWAY        AFI   DISTANCE  SCOPE  TARGET-SCOPE  IMMEDIATE-GW
Ab [203.0.255.128:1010]macip:0|0C:74:39:88:00:01                 203.0.255.128  evpn        20     40            30  172.16.3.1%ether10
 e [203.0.255.133:256]macip:0|0C:50:85:84:00:01                  203.0.255.133  evpn       200     40            10
Ab [203.0.255.128:1010]macip:0|0C:74:39:88:00:01|192.168.10.129  203.0.255.128  evpn        20     40            30  172.16.3.1%ether10
```

在 EOS 上，远端 MAC 地址位于 VXLAN 地址表中，而 MAC 地址表中也包含本地 MAC 地址：

```text
localhost#show bgp evpn route-type mac-ip detail
BGP routing table information for VRF default
Router identifier 203.0.255.128, local AS number 65005
BGP routing table entry for mac-ip 0c50.8584.0001, Route Distinguisher: 203.0.255.133:256
 Paths: 1 available
  65000 65003
    203.0.255.133 from 203.0.255.138 (203.0.255.138)
      Origin IGP, metric -, localpref 100, weight 0, tag 0, valid, external, best
      Extended Community: Route-Target-AS:1010:1010 TunnelEncap:tunnelTypeVxlan
      VNI: 0 ESI: 0000:0000:0000:0000:0000
BGP routing table entry for mac-ip 0c74.3988.0001, Route Distinguisher: 203.0.255.128:1010
 Paths: 1 available
  Local
    - from - (0.0.0.0)
      Origin IGP, metric -, localpref -, weight 0, tag 0, valid, local, best
      Extended Community: Route-Target-AS:1010:1010 TunnelEncap:tunnelTypeVxlan
      VNI: 1010 ESI: 0000:0000:0000:0000:0000
BGP routing table entry for mac-ip 0c74.3988.0001 192.168.10.129, Route Distinguisher: 203.0.255.128:1010
 Paths: 1 available
  Local
    - from - (0.0.0.0)
      Origin IGP, metric -, localpref -, weight 0, tag 0, valid, local, best
      Extended Community: Route-Target-AS:1010:1010 TunnelEncap:tunnelTypeVxlan
      VNI: 1010 ESI: 0000:0000:0000:0000:0000

localhost#show vxlan address-table vlan 10
          Vxlan Mac Address Table
----------------------------------------------------------------------

VLAN  Mac Address     Type      Prt  VTEP             Moves   Last Move
----  -----------     ----      ---  ----             -----   ---------
  10  0c50.8584.0001  EVPN      Vx1  203.0.255.133    1       1:30:49 ago
Total Remote Mac Addresses for this criterion: 1

localhost#show mac address-table vlan 10
          Mac Address Table
------------------------------------------------------------------

Vlan    Mac Address       Type        Ports      Moves   Last Move
----    -----------       ----        -----      -----   ---------
  10    0c50.8584.0001    DYNAMIC     Vx1        1       1:31:17 ago
  10    0c74.3988.0001    DYNAMIC     Et2        1       1 day, 23:45:18 ago
Total Mac Addresses for this criterion: 2

          Multicast Mac Address Table
------------------------------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       ----        -----
Total Mac Addresses for this criterion: 0
```

### 使用 Arista EOS 叶节点的 ESI-LAG {#esi-lag-with-arista-eos-leaves}

在此拓扑扩展中，host_2 是一台 RouterOS 路由器，通过 LACP bond 连接到两台 Arista 叶节点（eos_leaf_2 和 eos_leaf_4），构成全活多宿主（all-active multihomed）设置。

![The Arista EOS topology with two more EOS leaves and host_2 connected to both of them](/img/f668d4d418b4df89.jpg#gh-light-mode-only)
![The Arista EOS topology with two more EOS leaves and host_2 connected to both of them](/img/cab72d55ae5e371e.png#gh-dark-mode-only)

两台 EOS 叶节点上的 port channel 配置相同：

```text
interface Port-Channel3
   switchport access vlan 10
   switchport trunk allowed vlan 10
   switchport mode trunk
   !
   evpn ethernet-segment
      identifier 0000:0000:0000:0333:3333
      route-target import 00:00:03:33:33:33
   lacp system-id 0000.0333.3333
!
interface Ethernet2
   channel-group 3 mode active
```

host_2，配置 LACP bond 并在其上标记 VLAN 10：

```ros
/interface/bonding
add mode=802.3ad name=bond1 slaves=ether2,ether3
/interface/vlan
add interface=bond1 mtu=1496 name=vlan10 vlan-id=10
/ip/address
add address=192.168.10.130/24 interface=vlan10
```

两台 EOS leaf 均为该网段通告 Type 1（`ad`）和 Type 4（`es`）路由。在 ros_spine 上：

```text
[admin@ros_spine] /routing/route>  print where afi=evpn dst-address~"(ad|es)"
Flags: A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE
   DST-ADDRESS                                                      GATEWAY        AFI   DISTANCE  SCOPE  TA
Ab [203.0.255.127:1]ad:4294967295|00:00:00:00:00:00:03:33:33:33     203.0.255.127  evpn        20     40  30
Ab [203.0.255.127:1]es:00:00:00:00:00:00:03:33:33:33|203.0.255.127  203.0.255.127  evpn        20     40  30
Ab [203.0.255.127:1010]ad:0|00:00:00:00:00:00:03:33:33:33           203.0.255.127  evpn        20     40  30

Ab [203.0.255.134:1]ad:4294967295|00:00:00:00:00:00:03:33:33:33     203.0.255.134  evpn        20     40  30
Ab [203.0.255.134:1]es:00:00:00:00:00:00:03:33:33:33|203.0.255.134  203.0.255.134  evpn        20     40  30
Ab [203.0.255.134:1010]ad:0|00:00:00:00:00:00:03:33:33:33           203.0.255.134  evpn        20     40  30
```

EOS leaf 选举 203.0.255.127（eos_leaf_4）为指定转发者：

```text
eos_leaf_2#show bgp evpn instance vlan 10
EVPN instance: VLAN 10
  Route distinguisher: 203.0.255.134:1010
  Route target import: Route-Target-AS:1010:1010
  Route target export: Route-Target-AS:1010:1010
  Service interface: VLAN-based
  Local VXLAN IP address: 203.0.255.134
  VXLAN: enabled
  MPLS: disabled
  Local ethernet segment:
    ESI: 0000:0000:0000:0333:3333
      Type: 0 (administratively configured)
      Interface: Port-Channel3
      Mode: all-active
      State: up
      ES-Import RT: 00:00:03:33:33:33
      DF election algorithm: modulus
      Designated forwarder: 203.0.255.127
      Non-Designated forwarder: 203.0.255.134
```

当 host_2 到 eos_leaf_4 的链路被挂起时，eos_leaf_4 撤回其 `es` 和 `ad` 路由，eos_leaf_2
成为指定转发者，流量随之转移到另一条 LACP 链路：

```text
eos_leaf_2#show bgp evpn instance vlan 10
EVPN instance: VLAN 10
  Route distinguisher: 203.0.255.134:1010
  Route target import: Route-Target-AS:1010:1010
  Route target export: Route-Target-AS:1010:1010
  Service interface: VLAN-based
  Local VXLAN IP address: 203.0.255.134
  VXLAN: enabled
  MPLS: disabled
  Local ethernet segment:
    ESI: 0000:0000:0000:0333:3333
      Type: 0 (administratively configured)
      Interface: Port-Channel3
      Mode: all-active
      State: up
      ES-Import RT: 00:00:03:33:33:33
      DF election algorithm: modulus
      Designated forwarder: 203.0.255.134
```

```text
[admin@ros_spine] /routing/route>  print interval=1 where dst-address~"ad|es"
Flags: A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE
   DST-ADDRESS                                                      GATEWAY        AFI   DISTANCE  SCOPE  TA
Ab [203.0.255.134:1]ad:4294967295|00:00:00:00:00:00:03:33:33:33     203.0.255.134  evpn        20     40  30
Ab [203.0.255.134:1]es:00:00:00:00:00:00:03:33:33:33|203.0.255.134  203.0.255.134  evpn        20     40  30
Ab [203.0.255.134:1010]ad:0|00:00:00:00:00:00:03:33:33:33           203.0.255.134  evpn        20     40  30
```

```text
[admin@host_2] /interface/bonding> /ping 192.168.10.132 interval=500ms
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.10.132                             56  64 2ms90us
    1 192.168.10.132                             56  64 2ms172us
    2 192.168.10.132                             56  64 2ms503us
    3 192.168.10.132                                               timeout
    4 192.168.10.132                                               timeout
    5 192.168.10.132                                               timeout
    6 192.168.10.132                             56  64 2ms191us
    7 192.168.10.132                             56  64 2ms31us
```

## 技术细节 {#technical-details}

### 路由表中的 EVPN 路由 {#evpn-routes-in-the-routing-table}

RouterOS 在 [`/routing/route`](/docs/cli-reference/routing/route) 中以 `afi=evpn` 显示本地和接收到的 EVPN 路由。本地路由带有 `e`（EVPN）标志，距离为 200。通过 eBGP 接收的路由距离为 20，通过 iBGP 接收的路由距离为 200。

EVPN 路由的 `dst-address` 编码了该路由：

```text
[rd]type:x|y
 ^   ^   ^ ^
 |   |   | +- type-specific data: MAC address, MAC and IP address (IPv4 or IPv6), VTEP address, ESI
 |   |   +--- Ethernet tag (0, or the VNI in a bundle), or the ESI of an es route
 |   +------- route type: ad, macip, imet, es
 +----------- route distinguisher
```

### VTEP 发现和 MAC 学习 {#vtep-discovery-and-mac-learning}

- 每条 `imet` 路由都在其 PMSI 属性中携带 VTEP 地址（`.pmsi="ingr-repl-<address>"`）。RouterOS 会将该地址作为 VXLAN 接口的动态 VTEP 添加，并使用该路由的 VNI，在路由撤销时将其移除。
- 来自 `macip` 路由的 MAC 地址会以 `E` 标志加入网桥主机表，位于 VXLAN 接口上。
- `evpn` 日志主题显示添加和移除的 VTEP，以及通告和学习的 MAC 地址。

### 邻居地址的 MAC-IP 路由 {#mac-ip-routes-for-neighbor-addresses}

网桥中具有 EVPN VLAN 的 VLAN 接口的 leaf 会通告 `macip` 路由，为其在该接口上邻居的 IP 地址，前提是该邻居的 MAC 地址是从本地网桥端口学习到的。它从 ARP 表获取 IPv4 邻居，从邻居发现（ND）获取 IPv6 邻居。链路本地 IPv6 地址不会被通告。对于作为路由器的 IPv6 邻居，RouterOS 会添加 ARP/ND 扩展团体属性（[RFC 9047](https://www.rfc-editor.org/rfc/rfc9047)），并设置 `R`（路由器）标志。

当 leaf 收到带有 IP 地址的 `macip` 路由，且网桥中存在对应路由 VLAN 的 VLAN 接口时，它会在该 VLAN 接口上为远程主机安装邻居条目，使用该路由中的 MAC 地址，并带有 `noarp` 状态。带有 `R` 标志的 IPv6 路由会将该邻居标记为路由器。路由撤销时，RouterOS 会移除该邻居条目。

RouterOS 不会为这些地址抑制 ARP：叶节点不回应针对这些地址的 ARP 请求，主机的广播 ARP 请求会通过 overlay 到达远端主机。

### MTU

VXLAN 会为每个帧添加外层以太网、IP、UDP 和 VXLAN 头部（IPv4 下为 50 字节，参见 [RFC 7348](https://www.rfc-editor.org/rfc/rfc7348)）。示例中的 EVPN VXLAN 接口 MTU 为 1500。在 underlay MTU 为 1500 的情况下，带有 `do-not-fragment` 的 1450 字节 Ping 数据包可在主机之间通过，而 1500 字节的数据包无法通过。当主机发送全尺寸帧时，请提高 underlay MTU 或降低主机 MTU。

所有 EVPN 属性均见 [`/routing/bgp/evpn`](/docs/user-guides/routing-and-networking-protocols/unicast/evpn) CLI 参考。
