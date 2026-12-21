---
sidebar_key: "user-guides/routing-and-networking-protocols/mpls/traffic-eng"
sidebar_position: 3
title: "流量工程"
description: "在 RouterOS 中配置 RSVP-TE 流量工程隧道：OSPF TE 扩展、TE 接口、CSPF 和显式路径、带有主路径和备路径的隧道、基于隧道的 VPLS、如何检查隧道和 RSVP 流，以及重新优化。"
tags:
  - 'traffic-eng'
  - 'reoptimization'
  - 'explicit-route'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/mpls/traffic-eng
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T04:52:41.242Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "流量工程"
---

流量工程（TE）隧道是由头端路由器通过 RSVP-TE 建立的标签交换路径。
该隧道沿显式路径，或沿头端路由器根据 OSPF 泛洪的 TE 信息（每条链路的 TE 度量值和可用带宽）
使用基于约束的最短路径优先（CSPF）计算出的路径。路径上的每台路由器在其出链路上预留该隧道的
带宽。

当隧道终止于伪线的远端端点时，RouterOS 通过 TE 隧道发送 VPLS 流量：
发往隧道 `to-address` 处路由器的、由 LDP 或 BGP 信令建立的 VPLS 伪线使用该隧道，而不是 LDP 路径。
隧道不是接口，路由不能将其用作网关：发往隧道 `to-address` 的 IP 流量仍保留 IGP 路径的
LDP 标签。

配置位于 [`/mpls/traffic-eng`](/docs/user-guides/routing-and-networking-protocols/mpls/traffic-eng)：

- [`interface`](/docs/cli-reference/mpls/traffic-eng/interface)：运行 RSVP-TE 的链路，以及其可预留带宽和
  TE 度量值。
- [`path`](/docs/cli-reference/mpls/traffic-eng/path)：动态（CSPF）路径或显式跳列表。
- [`tunnel`](/docs/cli-reference/mpls/traffic-eng/tunnel)：头端路由器上的隧道，包含其目的地址、
  带宽、主路径和备用路径。
- [`flow`](/docs/cli-reference/mpls/traffic-eng/flow)：经过、起始或终止于
  该路由器的 RSVP 会话。

带宽设置（例如 TE 接口或隧道的 `bandwidth`）以比特每秒为单位。

## 前提条件 {#prerequisites}

- 具有环回地址和 IGP 的 MPLS 网络，参见 [LDP 示例](/docs/user-guides/routing-and-networking-protocols/mpls/ldp)。
- 对于 CSPF，OSPF 在一个区域内泛洪 TE 信息：在每台路由器的 OSPF 实例上设置 `mpls-te-area`（区域 ID）和 `mpls-te-address`
  （环回地址）。
- 在每台路由器上，为隧道可使用的每条链路配置 TE 接口。

## 示例设置 {#example-setup}

该示例在 [LDP 示例](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) 的基础上添加了 R1 与 R4 之间的链路，使四台路由器形成一个环。R2 是通往 R4 的隧道的头端。从 R2 到 R4 有两条路径：经由 R3 和经由 R1。R1 与 R4 之间链路的 TE 度量为 20，因此 CSPF 优先选择经由 R3 的路径。

```mermaid
graph LR
    R1["<b>R1</b><br/>lo 10.255.255.1"]
    R2["<b>R2</b><br/>lo 10.255.255.2"]
    R3["<b>R3</b><br/>lo 10.255.255.3"]
    R4["<b>R4</b><br/>lo 10.255.255.4"]

    R1 ---|"10.0.12.0/30"| R2
    R2 ---|"10.0.23.0/30"| R3
    R3 ---|"10.0.34.0/30"| R4
    R4 ---|"ether3 - ether3<br/>10.0.14.0/30<br/>TE metric 20"| R1
```

R1 上的新链路：

```ros
/ip/address
add address=10.0.14.1/30 interface=ether3
/routing/ospf/interface-template
add area=backbone interfaces=ether3 type=ptp
/mpls/ldp/interface
add interface=ether3
```

在 R4 上：

```ros
/ip/address
add address=10.0.14.2/30 interface=ether3
/routing/ospf/interface-template
add area=backbone interfaces=ether3 type=ptp
/mpls/ldp/interface
add interface=ether3
```

### OSPF TE 扩展和 TE 接口 {#ospf-te-extensions-and-te-interfaces}

在每台路由器上，在骨干区域（区域 ID 0.0.0.0）中启用 OSPF 的 TE 扩展，并将链路添加为 TE 接口，同时配置其可预留带宽。

R1:

```ros
/routing/ospf/instance
set ospf-v2 mpls-te-address=10.255.255.1 mpls-te-area=0.0.0.0
/mpls/traffic-eng/interface
add interface=ether2 bandwidth=1M
add interface=ether3 bandwidth=1M te-metric=20
```

R2:

```ros
/routing/ospf/instance
set ospf-v2 mpls-te-address=10.255.255.2 mpls-te-area=0.0.0.0
/mpls/traffic-eng/interface
add interface=ether2 bandwidth=1M
add interface=ether3 bandwidth=1M
```

R3:

```ros
/routing/ospf/instance
set ospf-v2 mpls-te-address=10.255.255.3 mpls-te-area=0.0.0.0
/mpls/traffic-eng/interface
add interface=ether2 bandwidth=1M
add interface=ether3 bandwidth=1M
```

R4:

```ros
/routing/ospf/instance
set ospf-v2 mpls-te-address=10.255.255.4 mpls-te-area=0.0.0.0
/mpls/traffic-eng/interface
add interface=ether2 bandwidth=1M
add interface=ether3 bandwidth=1M te-metric=20
```

链路的 TE 度量值在其两端的路由器上设置，因为每台路由器都会通告该链路的自身方向。没有 `te-metric` 的 TE 接口，其 TE 度量值为 1，即使该链路的 OSPF 开销更高也是如此。OSPF 会将其泛洪到该链路的 TE 信息中（不透明 LSA 中为 `metric=1`）。

### 具有备用路径的隧道 {#tunnel-with-a-secondary-path}

在 R2 上，创建由 CSPF 计算的动态路径，以及一条经过 R1 的显式路径。显式路径的每一跳都是一个带有 `/strict`（下一跳必须是该地址，且为直连）或 `/loose` 的地址。然后创建通往 R4 的隧道，将动态路径作为主路径，显式路径作为备用路径：

```ros
/mpls/traffic-eng/path
add name=dynamic use-cspf=yes record-route=yes
add name=via-r1 use-cspf=no record-route=yes \
    hops=10.0.12.1/strict,10.0.14.2/strict
/mpls/traffic-eng/tunnel
add name=te-r4 from-address=10.255.255.2 to-address=10.255.255.4 \
    bandwidth=200k primary-path=dynamic secondary-paths=via-r1
```

### 检查隧道 {#check-the-tunnel}

`F` 标志表明隧道正在转发流量。`forwarding-on` 显示正在使用的路径、出接口、下一跳和标签。在 `primary` 中，`ExplRoute` 是隧道信令所使用的路径，`RecRoute` 是记录路由，包含每一跳分配的标签。出口路由器 R4 分配了标签 0，即显式空标签：TE 隧道一直保留标签直到出口路由器。RSVP 数据中的 `Bw` 值以字节/秒为单位（25000 字节/秒即 200 kbit/s）。

```text
[admin@MikroTik] > /mpls/traffic-eng/tunnel/print detail
Flags: F - FORWARDING
0  F name="te-r4" from-address=10.255.255.2 to-address=10.255.255.4
     bandwidth=200kbps primary-path=dynamic secondary-paths=via-r1
     session="10.255.255.4|1|10.255.255.2"
     forwarding-on="primary, Iface=ether3, Nexthop=10.0.23.2, Label=35"
     primary="Path=dynamic, Bw=25000, Sender=10.255.255.2|1,
        ExplRoute={10.0.23.2|strict,10.0.34.1|strict,10.0.34.2|strict},
        RecRoute={10.0.34.1,*35*,10.0.34.2,*0*}"
```

该隧道的 RSVP 流：在头端 R2 上，该流具有 `N`（入口）和 `R`（预留）标志：

```text
[admin@MikroTik] > /mpls/traffic-eng/flow/print
Flags: N - INGRESS; R - RESERVATION
Columns: VRF, SESSION, SENDER, BW
#    VRF   SESSION                      SENDER          BW
0 NR main  10.255.255.4|1|10.255.255.2  10.255.255.2|1  200.0kbps
```

在尾端 R4 上，它具有 `E`（egress）标志：

```text
[admin@MikroTik] > /mpls/traffic-eng/flow/print
Flags: E - EGRESS
Columns: VRF, SESSION, SENDER, BW
#   VRF   SESSION                      SENDER          BW
0 E main  10.255.255.4|1|10.255.255.2  10.255.255.2|1  200.0kbps
```

### 隧道上的 VPLS {#vpls-over-the-tunnel}

[VPLS 示例](/docs/user-guides/routing-and-networking-protocols/mpls/vpls) 有一条从 R2 到 R4、由 LDP 信令建立的伪线 `b-r4`。隧道启用后，该伪线会使用该隧道：`te-tunnel` 显示该隧道，传输标签就是该隧道的标签。

```text
[admin@MikroTik] > /interface/vpls/monitor b-r4 once
   remote-label: 21
    local-label: 21
  remote-status:
      te-tunnel: te-r4
       nexthops: { label=35; nh=10.0.23.2; interface=ether3 }
```

## Reoptimization

处于 up 状态的隧道在网络发生变化时仍保持在其路径上，即使出现了更优路径也是如此。例如，R3 到 R4 链路上的 TE 度量值为 100，会使经由 R1 的路径成为更优路径。在 R3 上：

```ros
/mpls/traffic-eng/interface
set [find interface=ether3] te-metric=100
```

隧道仍使用经过 R3 的路径：

```text
[admin@MikroTik] > /mpls/traffic-eng/tunnel/print detail
Flags: F - FORWARDING
0  F name="te-r4" from-address=10.255.255.2 to-address=10.255.255.4
     bandwidth=200kbps primary-path=dynamic secondary-paths=via-r1
     session="10.255.255.4|1|10.255.255.2"
     forwarding-on="primary, Iface=ether3, Nexthop=10.0.23.2, Label=35"
     primary="Path=dynamic, Bw=25000, Sender=10.255.255.2|1,
        ExplRoute={10.0.23.2|strict,10.0.34.1|strict,10.0.34.2|strict},
        RecRoute={10.0.34.1,*35*,10.0.34.2,*0*}"
```

当 CSPF 路径上启用了 `reoptimize-interval` 时，头端会按该间隔重新计算路径，并在找到更优路径时迁移隧道。在 R2 上：

```ros
/mpls/traffic-eng/path
set [find name=dynamic] reoptimize-interval=1m
```

下一次重新优化后，隧道使用经过 R1 的路径。头端将新路径作为新的 RSVP 会话进行信令交互，`session` 中的隧道编号从 1 变为 2：

```text
[admin@MikroTik] > /mpls/traffic-eng/tunnel/print detail
Flags: F - FORWARDING
0  F name="te-r4" from-address=10.255.255.2 to-address=10.255.255.4
     bandwidth=200kbps primary-path=dynamic secondary-paths=via-r1
     session="10.255.255.4|2|10.255.255.2"
     forwarding-on="primary, Iface=ether2, Nexthop=10.0.12.1, Label=19"
     primary="Path=dynamic, Bw=25000, Sender=10.255.255.2|119,
        ExplRoute={10.0.12.1|strict,10.0.14.1|strict,10.0.14.2|strict},
        RecRoute={10.0.14.1,*19*,10.0.14.2,*0*}"
```

如需立即重新优化，无需等待该间隔，可在头端运行 `reoptimize` 命令。该命令没有用于选择隧道的参数：

```ros
/mpls/traffic-eng/tunnel/reoptimize
```

所有 TE 参数均已在 [流量工程 CLI 参考](/docs/user-guides/routing-and-networking-protocols/mpls/traffic-eng) 中说明。
