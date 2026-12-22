---
sidebar_key: "bridging-and-switching"
title: "桥接与交换"
description: "RouterOS 网桥将类以太网接口连接为一个二层网络。本页涵盖网桥和端口设置、生成树、主机表和多播表、硬件卸载、VLAN 过滤、Fast Forward、DHCP snooping、ARP inspection、IP Source Guard、RA guard 以及网桥防火墙。"
tags:
  - 'bridging'
  - 'stp'
  - 'arp'
source: https://manual.mikrotik.com/docs/bridging-and-switching
captured_at: '2026-12-21T10:04:37.938Z'
sidebar_label: "桥接与交换"
translated_at: "2026-12-22T03:26:24.076Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Station A on LAN 1 and Station B on LAN 2, joined by a bridge device whose bridge connects MAC 1 and MAC 2 below the IP layer](/img/341670d0f71b9c56.webp)

MAC 网桥将类似以太网的网络（以太网、Ethernet over IP、处于 `ap-bridge` 或 `bridge` 模式的 IEEE 802.11、WDS、VLAN）连接成一个网络。这样，不同 LAN 上的主机就像连接到同一个 LAN 一样工作。借助 EoIP，只要网络之间存在任意类型的 IP 连接，还可以桥接地理位置分散的网络。网桥是透明的：它不会出现在 traceroute 中，任何工具都无法判断某台主机位于一个 LAN 还是另一个已桥接的 LAN 上。主机之间的延迟和数据速率仍可能不同，具体取决于各 LAN 的连接方式。

复杂拓扑可能有意或无意地包含网络环路。如果不做特殊处理，环路会使数据包像雪崩一样成倍增加，导致网络无法工作。生成树协议（STP、RSTP 和 MSTP）使网桥能够相互通信并协商出无环拓扑。会形成环路的备用连接处于待机状态，因此当主连接发生故障时，可以由另一条连接接管。网桥会定期交换配置消息，即网桥协议数据单元（BPDU），从而使每个网桥都能获知拓扑变化。该协议会选出一个根网桥，由它负责网络重新配置，例如阻断和打开其他网桥上的端口。根网桥是网桥 ID 最低的网桥。

## 网桥接口设置 {#bridge-interface-setup}

要将多个网络合并为一个网桥，请创建网桥接口并将各接口添加为其端口。默认情况下，网桥会从其端口中自动选择 MAC 地址。为避免不必要的 MAC 地址变更，请禁用 [`auto-mac`](./cli-reference/interface/bridge.md#auto-mac)，并使用 [`admin-mac`](./cli-reference/interface/bridge.md#admin-mac) 设置 MAC 地址。

:::warning

更改某些属性会重启网桥生成树。非边缘端口随后可能被阻塞，直到拓扑重新计算完成，在此期间数据包会被丢弃。在生产网络中请考虑这一点。此类属性包括 [`vlan-filtering`](./cli-reference/interface/bridge.md#vlan-filtering)、[`protocol-mode`](./cli-reference/interface/bridge.md#protocol-mode)、[`igmp-snooping`](./cli-reference/interface/bridge.md#igmp-snooping)、[`fast-forward`](./cli-reference/interface/bridge.md#fast-forward) 等。
:::

### 创建网桥 {#create-a-bridge}

创建一个网桥，将 4 个端口作为一个二层网段进行交换：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
```

打印网桥以检查其设置：

```ros
[admin@MikroTik] > /interface/bridge/print
Flags: R - RUNNING
0 R name="bridge1" mtu=auto actual-mtu=1500 l2mtu=65535 arp=enabled
    arp-timeout=auto mac-address=06:43:1A:D3:AC:7F protocol-mode=rstp
    fast-forward=yes igmp-snooping=no auto-mac=yes ageing-time=5m
    priority=0x8000 max-message-age=20s forward-delay=15s transmit-hold-count=6
    vlan-filtering=no dhcp-snooping=no dhcpv6-snooping=no ra-guard=no
    port-cost-mode=long max-learned-entries=auto mlag-peer-port=none
    mlag-priority=128 mlag-heartbeat=5s mlag-init-delay=1m
    mlag-lacp-fallback=no
```

### 监控网桥 {#monitor-the-bridge}

[`monitor`](./cli-reference/interface/bridge/monitor.md) 命令显示网桥接口的当前状态。在此输出中，具有较低网桥 ID 的另一个网桥是根网桥，ether2 是根端口：

```ros
[admin@MikroTik] > /interface/bridge/monitor bridge1 once
                  state: enabled
    current-mac-address: 06:43:1A:D3:AC:7F
              bridge-id: 0x8000.06:43:1A:D3:AC:7F
            root-bridge: no
         root-bridge-id: 0x1000.92:30:51:D4:54:EC
         root-path-cost: 20000
              root-port: ether2
             port-count: 4
  designated-port-count: 0
       topology-changes: 2
   last-topology-change: 39s
                max-age: 20s
             hello-time: 2s
          forward-delay: 15s
           fast-forward: no
```

## Spanning Tree Protocol

RouterOS 网桥接口运行生成树协议，以保持拓扑无环且具备冗余。仅包含两个网桥的网络从 STP 中获益甚微，但在较大的网络中，正确配置的 STP 至关重要：使用默认 STP 值时，单个网桥故障即可导致整个网络不可达。要实现无环且冗余的拓扑，请设置网桥优先级、端口路径开销和端口优先级。

:::warning
网桥优先级接受 0 到 65535 之间的任意值，但 IEEE 802.1W 标准要求该值以 4096 为步长。配置为其他值时，RouterOS 会按输入值存储，但忽略最低 12 位，因此实际通告的优先级会向下取整到最接近的 4096 的倍数。例如，`1234` 通告为 `0`，`65535` 通告为 `0xF000`。为避免不兼容或具误导性的值，仅使用 0（`0x0000`）、4096（`0x1000`）、8192（`0x2000`）……61440（`0xF000`）。
:::

RouterOS 支持 STP、RSTP 和 MSTP，网桥的 [`protocol-mode`](./cli-reference/interface/bridge.md#protocol-mode) 属性用于选择具体变体。部分设备以硬件卸载方式运行这些协议，具体支持情况请参阅“网桥硬件卸载”。STP 已过时且速度慢。RSTP 向后兼容 STP，已在几乎所有网络拓扑中取代 STP。对于依赖 VLAN 的拓扑，请使用 MSTP：它支持 VLAN 感知，并可按 VLAN 组平衡负载。STP 网络需要精心设计；[Spanning Tree Protocol](./bridging-and-switching/user-guides/spanning-tree-protocol.md) 页面提供了详细的案例研究。

:::info
RouterOS 网桥不支持 PVST 及其变体。网桥将 PVST BPDU（目的 MAC 地址 01:00:0C:CC:CC:CD）视为普通组播数据包：它们会经过网桥转发逻辑，可被标记为 tagged 或 untagged。

根据 IEEE 802.1ad 标准，符合 IEEE 802.1Q 的网桥发出的 BPDU 与 IEEE 802.1ad 网桥不兼容。在同一二层域内的所有网桥上使用相同的网桥 VLAN 协议，否则 STP、RSTP 和 MSTP 无法正常工作。
:::

### 每端口 STP {#per-port-stp}

可以在一个或多个端口上限制 STP 功能。以下各节介绍典型场景。

:::warning
更改默认的 STP、RSTP 或 MSTP 行为时请谨慎操作。确保了解 STP 和 BPDU 的工作原理：生成树配置错误可能导致意外行为。
:::

#### 创建边缘端口并启用 BPDU guard {#create-edge-ports-and-enable-bpdu-guard}

边缘端口连接不参与 STP 的终端设备，例如工作站或路由器。使用 [`edge=yes`](./cli-reference/interface/bridge/port.md#edge) 后，端口会跳过 STP 侦听和学习状态，直接进入转发状态。为防止边缘端口上接入未经授权的网桥或交换机，还应启用 [`bpdu-guard`](./cli-reference/interface/bridge/port.md#bpdu-guard)：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 edge=yes bpdu-guard=yes
add bridge=bridge1 interface=ether3
```

当受保护端口收到 BPDU 时，网桥会禁用该端口并记录日志：

```text
2026-12-18 09:03:24 bridge,stp,warning bpdu-guard disabling ether2 due to received bpdu
```

该端口会保持非活动状态，直到再次启用。网桥端口表中会显示 `I`（非活动）标志，以及指明原因为 BPDU guard 的注释：

```ros
[admin@MikroTik] > /interface/bridge/port/print
Flags: I - INACTIVE
Columns: INTERFACE, BRIDGE, HW, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, TRUSTED-ARP, TRUSTED-IPSG, FAST-LEAVE, BPDU-GUARD, EDGE, POINT-TO-POINT, PVID, FRAME-TYPES
#   INTERFACE  BRIDGE   HW   HORIZON  TRUSTED  TRUSTED-RA  TRUSTED-DHCPV6  TRUSTED-ARP  TRUSTED-IPSG  FAST-LEAVE  BPDU-GUARD  EDGE  POINT-TO-POINT  PVID  FRAME-TYPES
;;; BPDU guard changed port role to disabled due to received BPDU frame, manual bridge port re-enable is required
0 I ether2     bridge1  yes  none     no       no          no              no           no            no          yes         yes   auto               1  admit-all
1   ether3     bridge1  yes  none     no       no          no              no           no            no          no          auto  auto               1  admit-all
```

先移除未经授权的网桥或其他 BPDU 来源。然后禁用并重新启用该端口。非活动标志和 BPDU guard 注释随即清除：

```ros
[admin@MikroTik] > /interface/bridge/port/disable [find interface=ether2]
[admin@MikroTik] > /interface/bridge/port/enable [find interface=ether2]
[admin@MikroTik] > /interface/bridge/port/print
Columns: INTERFACE, BRIDGE, HW, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, TRUSTED-ARP, TRUSTED-IPSG, FAST-LEAVE, BPDU-GUARD, EDGE, POINT-TO-POINT, PVID, FRAME-TYPES
# INTERFACE  BRIDGE   HW   HORIZON  TRUSTED  TRUSTED-RA  TRUSTED-DHCPV6  TRUSTED-ARP  TRUSTED-IPSG  FAST-LEAVE  BPDU-GUARD  EDGE  POINT-TO-POINT  PVID  FRAME-TYPES
0 ether2     bridge1  yes  none     no       no          no              no           no            no          yes         yes   auto               1  admit-all
1 ether3     bridge1  yes  none     no       no          no              no           no            no          no          auto  auto               1  admit-all
```

#### Enable root guard

Root guard 可防止端口成为根端口，因此连接到该端口的网桥无法接管当前活动的生成树。在本例中，ether2 具有 [`restricted-role=yes`](./cli-reference/interface/bridge/port.md#restricted-role)。无论其生成树优先级向量如何，该端口都不能成为 CIST 或任何 MSTI 的根端口。在接收到更优 BPDU 时，该端口为处于丢弃状态的替代端口。当不再接收到更优根路径时，它会自行进入转发状态。在外部网桥不得更改活动生成树的端口上使用此设置。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 restricted-role=yes
add bridge=bridge1 interface=ether3
```

在此输出中，具有更优网桥 ID 的相邻网桥同时连接到这两个端口。ether2 仍为替代端口，ether3 成为根端口：

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find] once
                      ;;; blocked by stp
               interface: ether2                   ether3
                  status: in-bridge                in-bridge
                 port-id: 0x80.1                   0x80.2
                    role: alternate-port           root-port
               edge-port: no                       no
     edge-port-discovery: yes                      yes
     point-to-point-port: yes                      yes
            external-fdb: no                       no
            sending-rstp: yes                      yes
                learning: no                       yes
              forwarding: no                       yes
        actual-path-cost: 20000                    20000
          root-path-cost: 20000                    20000
    designated-bridge-id: 0x1000.4E:B9:2B:25:D3:F0 0x1000.4E:B9:2B:25:D3:F0
         designated-cost: 0                        0
      designated-port-id: 0x80.1                   0x80.2
  designated-message-age: 0s                       0s
      designated-max-age: 20s                      20s
              tx-rx-bpdu: 2/19                     3/18
     discard-transitions: 0                        0
     forward-transitions: 0                        1
                tx-rx-tc: 0/2                      2/2
        topology-changes: 0                        1
    last-topology-change:                          35s
              host-moves: 0                        0
```

## 网桥设置 {#bridge-settings}

[`/interface/bridge/settings`](./cli-reference/interface/bridge/settings.md) 菜单包含所有网桥接口的设置以及全局网桥计数器。

:::warning
要将简单队列或全局队列树应用于网桥转发的流量，请启用 [`use-ip-firewall`](./cli-reference/interface/bridge/settings.md#use-ip-firewall) 属性。否则，网桥转发的流量永远不会到达 postrouting 链，而简单队列和全局队列树正是在该链上生效。对于网桥中的 VLAN 或 PPPoE 流量，还需启用 [`use-ip-firewall-for-vlan`](./cli-reference/interface/bridge/settings.md#use-ip-firewall-for-vlan) 或 [`use-ip-firewall-for-pppoe`](./cli-reference/interface/bridge/settings.md#use-ip-firewall-for-pppoe)。
:::

## 端口设置 {#port-settings}

[`/interface/bridge/port`](./cli-reference/interface/bridge/port.md) 菜单用于将接口添加到网桥。每个条目设置 [`interface`](./cli-reference/interface/bridge/port.md#interface) 和 [`bridge`](./cli-reference/interface/bridge/port.md#bridge)，并可选设置端口参数，例如 [`pvid`](./cli-reference/interface/bridge/port.md#pvid)、[`priority`](./cli-reference/interface/bridge/port.md#priority) 和 [`path-cost`](./cli-reference/interface/bridge/port.md#path-cost)。

:::info
RouterOS 每个网桥最多处理 1024 个网桥接口。该限制是固定的，无法更改。添加更多接口作为网桥端口可能导致不可预测的行为。
:::

### 向网桥添加端口 {#add-ports-to-a-bridge}

向现有 bridge1 添加 ether2 和 ether3。连接到任一端口的设备随后即可像位于同一 LAN 中一样通信：

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
```

打印网桥端口表以检查结果：

```ros
[admin@MikroTik] > /interface/bridge/port/print proplist=interface,bridge,hw,pvid,priority,horizon
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, HORIZON
# INTERFACE  BRIDGE   HW   PVID  PRIORITY  HORIZON
0 ether2     bridge1  yes     1  0x80      none
1 ether3     bridge1  yes     1  0x80      none
```

两个端口均位于 bridge1 中，使用默认端口 VLAN ID（`pvid=1`）和默认 STP 端口优先级 `0x80`。在带有交换芯片的设备上，`H` 标志表示交换芯片转发该端口的流量（请参阅“网桥硬件卸载”）。

### 接口列表 {#interface-lists}

可以将接口列表添加为网桥端口。随后，网桥会将列表中的每个成员添加为动态端口：

```ros
/interface/list
add name=LAN1
add name=LAN2
/interface/list/member
add interface=ether2 list=LAN1
add interface=ether3 list=LAN1
add interface=ether4 list=LAN2
add interface=ether5 list=LAN2
/interface/bridge/port
add bridge=bridge1 interface=LAN1
add bridge=bridge1 interface=LAN2
```

列表成员会在其列表之后显示为动态（`D`）端口条目：

```ros
[admin@MikroTik] > /interface/bridge/port/print proplist=interface,bridge,hw,pvid,priority,horizon
Flags: D - DYNAMIC
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, HORIZON
#   INTERFACE  BRIDGE   HW   PVID  PRIORITY  HORIZON
0   LAN1       bridge1  yes     1  0x80      none
1 D ether3     bridge1  yes     1  0x80      none
2 D ether2     bridge1  yes     1  0x80      none
3   LAN2       bridge1  yes     1  0x80      none
4 D ether4     bridge1  yes     1  0x80      none
5 D ether5     bridge1  yes     1  0x80      none
```

`move` 命令用于更改接口列表的顺序。第二个参数是第一个条目要放置在其之前的条目。将 LAN2 移到 LAN1 之前：

```ros
[admin@MikroTik] > /interface/bridge/port/move [find interface=LAN2] [find interface=LAN1]
[admin@MikroTik] > /interface/bridge/port/print proplist=interface,bridge,hw,pvid,priority,horizon
Flags: D - DYNAMIC
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, HORIZON
#   INTERFACE  BRIDGE   HW   PVID  PRIORITY  HORIZON
0   LAN2       bridge1  yes     1  0x80      none
1 D ether4     bridge1  yes     1  0x80      none
2 D ether5     bridge1  yes     1  0x80      none
3   LAN1       bridge1  yes     1  0x80      none
4 D ether3     bridge1  yes     1  0x80      none
5 D ether2     bridge1  yes     1  0x80      none
```

:::warning
`move` 的第二个参数是所选条目要放置在其之前的条目。将接口列表移到已经紧随其后的列表之前不会产生任何效果。
:::

### VLAN 表中的接口列表 {#interface-lists-in-vlan-table}

接口列表可用于网桥 VLAN 表的 [`tagged`](./cli-reference/interface/bridge/vlan.md#tagged) 和 [`untagged`](./cli-reference/interface/bridge/vlan.md#untagged) 属性。要更改端口的 VLAN 成员关系，请更改接口列表成员，而不是更改每个网桥 VLAN 条目。

当某个条目的 [`tagged`](./cli-reference/interface/bridge/vlan.md#tagged) 和 [`untagged`](./cli-reference/interface/bridge/vlan.md#untagged) 列表有共同成员时，[`untagged`](./cli-reference/interface/bridge/vlan.md#untagged) 列表优先。`print` 输出中的 [`current-tagged`](./cli-reference/interface/bridge/vlan.md#current-tagged) 和 [`current-untagged`](./cli-reference/interface/bridge/vlan.md#current-untagged) 属性显示结果端口。

在以下示例中，ether2 和 ether3 是 VLAN 10 的接入端口，ether4 是 VLAN 20 的接入端口，sfp-sfpplus1 是两个 VLAN 的中继端口：

```ros
/interface/list
add name=vlan10_untagged
add name=vlan20_untagged
add name=vlan_tagged
/interface/list/member
add interface=ether2 list=vlan10_untagged
add interface=ether3 list=vlan10_untagged
add interface=ether4 list=vlan20_untagged
add interface=sfp-sfpplus1 list=vlan_tagged
/interface/bridge
add frame-types=admit-only-vlan-tagged name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 frame-types=admit-only-untagged-and-priority-tagged \
    interface=vlan10_untagged pvid=10
add bridge=bridge1 frame-types=admit-only-untagged-and-priority-tagged \
    interface=vlan20_untagged pvid=20
add bridge=bridge1 frame-types=admit-only-vlan-tagged \
    interface=vlan_tagged
/interface/bridge/vlan
add bridge=bridge1 tagged=vlan_tagged vlan-ids=10
add bridge=bridge1 tagged=vlan_tagged vlan-ids=20
```

检查网桥端口和 VLAN 表：

```ros
[admin@MikroTik] > /interface/bridge/port/print proplist=interface,bridge,hw,pvid,priority,horizon
Flags: D - DYNAMIC
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, HORIZON
#   INTERFACE        BRIDGE   HW   PVID  PRIORITY  HORIZON
0   vlan10_untagged  bridge1  yes    10  0x80      none
1 D ether3           bridge1  yes    10  0x80      none
2 D ether2           bridge1  yes    10  0x80      none
3   vlan20_untagged  bridge1  yes    20  0x80      none
4 D ether4           bridge1  yes    20  0x80      none
5   vlan_tagged      bridge1  yes     1  0x80      none
6 D sfp-sfpplus1     bridge1  yes     1  0x80      none
[admin@MikroTik] > /interface/bridge/vlan/print
Flags: D - DYNAMIC
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
#   BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; added by pvid
0 D bridge1        10                  ether3
                                       ether2
;;; added by pvid
1 D bridge1        20                  ether4
2   bridge1        10  sfp-sfpplus1
3   bridge1        20  sfp-sfpplus1
```

要将一个 access 端口添加到 VLAN 20，并添加第二个 trunk 端口，请将这些接口添加到列表中。桥端口表和 VLAN 表在相应菜单中保持不变：

```ros
/interface/list/member
add list=vlan20_untagged interface=ether5
add list=vlan_tagged interface=sfp-sfpplus2
```

```ros
[admin@MikroTik] > /interface/bridge/port/print proplist=interface,bridge,hw,pvid,priority,horizon
Flags: D - DYNAMIC
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, HORIZON
#   INTERFACE        BRIDGE   HW   PVID  PRIORITY  HORIZON
0   vlan10_untagged  bridge1  yes    10  0x80      none
1 D ether3           bridge1  yes    10  0x80      none
2 D ether2           bridge1  yes    10  0x80      none
3   vlan20_untagged  bridge1  yes    20  0x80      none
4 D ether4           bridge1  yes    20  0x80      none
5 D ether5           bridge1  yes    20  0x80      none
6   vlan_tagged      bridge1  yes     1  0x80      none
7 D sfp-sfpplus1     bridge1  yes     1  0x80      none
8 D sfp-sfpplus2     bridge1  yes     1  0x80      none
[admin@MikroTik] > /interface/bridge/vlan/print
Flags: D - DYNAMIC
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
#   BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; added by pvid
0 D bridge1        10                  ether3
                                       ether2
;;; added by pvid
1 D bridge1        20                  ether4
                                       ether5
2   bridge1        10  sfp-sfpplus1
                       sfp-sfpplus2
3   bridge1        20  sfp-sfpplus1
                       sfp-sfpplus2
```

### 网桥端口监控 {#bridge-port-monitoring}

网桥端口 [`monitor`](./cli-reference/interface/bridge/port/monitor.md) 命令显示端口的 [`status`](./cli-reference/interface/bridge/port/monitor.md#status)、[`role`](./cli-reference/interface/bridge/port/monitor.md#role)、[`edge-port`](./cli-reference/interface/bridge/port/monitor.md#edge-port)、[`forwarding`](./cli-reference/interface/bridge/port/monitor.md#forwarding)、[`actual-path-cost`](./cli-reference/interface/bridge/port/monitor.md#actual-path-cost)、[`topology-changes`](./cli-reference/interface/bridge/port/monitor.md#topology-changes) 以及其他值。在此输出中，ether2 是 bridge1 的根端口：

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find interface=ether2] once
               interface: ether2
                  status: in-bridge
                 port-id: 0x80.1
                    role: root-port
               edge-port: no
     edge-port-discovery: yes
     point-to-point-port: yes
            external-fdb: no
            sending-rstp: yes
                learning: yes
              forwarding: yes
        actual-path-cost: 20000
          root-path-cost: 20000
    designated-bridge-id: 0x1000.92:30:51:D4:54:EC
         designated-cost: 0
      designated-port-id: 0x80.1
  designated-message-age: 0s
      designated-max-age: 20s
              tx-rx-bpdu: 5/21
     discard-transitions: 0
     forward-transitions: 1
                tx-rx-tc: 2/2
        topology-changes: 1
    last-topology-change: 39s
              host-moves: 0
```

## 主机表 {#hosts-table}

主机表列出在网桥接口上学习到的 MAC 地址。每个条目显示 [`mac-address`](./cli-reference/interface/bridge/host.md#mac-address)、[`vid`](./cli-reference/interface/bridge/host.md#vid)、学习到该地址的 [`on-interface`](./cli-reference/interface/bridge/host.md#on-interface) 及其所属的 [`bridge`](./cli-reference/interface/bridge/host.md#bridge)，以及各项标志。该表位于 [`/interface/bridge/host`](./cli-reference/interface/bridge/host.md) 菜单中。

### 打印主机表 {#print-the-hosts-table}

打印主机表：

```ros
[admin@MikroTik] > /interface/bridge/host/print
Flags: D - DYNAMIC; L - LOCAL
Columns: MAC-ADDRESS, ON-INTERFACE, BRIDGE
#    MAC-ADDRESS        ON-INTERFACE  BRIDGE
0 DL 06:43:1A:D3:AC:7F  ether2        bridge1
1 DL 52:D6:FF:4C:07:1A  ether4        bridge1
2 D  92:30:51:D4:54:EC  ether2        bridge1
3 DL CE:04:92:9B:B2:3B  ether3        bridge1
4 DL F2:FB:78:39:70:B2  ether5        bridge1
```

这些标志和列的含义如下：

- `D`：MAC 地址为动态学习。
- `L`：本地 MAC 地址，属于网桥自身或其某个端口。
- `E`：MAC 地址从外部表学习，例如交换芯片或无线注册表。
- `VID`：条目的 VLAN ID。当网桥启用 VLAN 过滤时显示该列。
- `ON-INTERFACE`：学习到主机的网桥端口。
- `BRIDGE`：主机所属的网桥。

### 静态条目 {#static-entries}

可以向主机表添加静态 MAC 地址条目。使用这些条目将特定 MAC 地址的流量引导至指定端口，或保障网络安全：在端口上禁用动态 MAC 学习，仅依赖静态条目。

静态条目设置其固定到的 [`mac-address`](./cli-reference/interface/bridge/host.md#mac-address)、[`interface`](./cli-reference/interface/bridge/host.md#interface)，以及在启用 VLAN 过滤时适用的 [`vid`](./cli-reference/interface/bridge/host.md#vid)。

要将 MAC 地址 4C:5E:0C:4D:12:43 的所有流量仅通过 ether2 转发：

```ros
/interface/bridge/host
add bridge=bridge1 interface=ether2 mac-address=4C:5E:0C:4D:12:43
```

```ros
[admin@MikroTik] > /interface/bridge/host/print where !dynamic
Columns: MAC-ADDRESS, ON-INTERFACE, BRIDGE
# MAC-ADDRESS        ON-INTERFACE  BRIDGE
5 4C:5E:0C:4D:12:43  ether2        bridge1
```

## 多播表 {#multicast-table}

[`/interface/bridge/mdb`](./cli-reference/interface/bridge/mdb.md) 中的多播表，即多播数据库（MDB），列出了网桥通过 IGMP/MLD 侦听学习到的多播组及其成员端口。在网桥上启用侦听后，网桥会侦听 IGMP 和 MLD 报文，并将每个多播流仅转发到存在感兴趣接收者的端口，而不是泛洪到所有端口。

链路本地多播组 224.0.0.0/24 和 ff02::1 的数据包是例外：网桥始终将它们泛洪到所有端口和 VLAN，因为网络协议依赖这些数据包。

[IGMP/MLD snooping](./bridging-and-switching/user-guides/bridge-igmp-mld-snooping.md) 页面介绍如何配置 snooping、打印组播表以及创建静态 MDB 表项。

## 网桥硬件卸载 {#bridge-hardware-offloading}

如果设备带有内置交换机芯片，就可以在硬件中将多个端口交换在一起。网桥是一项使用 CPU 资源的软件功能。网桥硬件卸载利用内置交换机芯片以线速转发数据包，因此配置正确的设备可获得更高的吞吐量。

![RouterBOARD with ether1-ether5 connected to the switch logic, and routing, bridging, firewall and QoS in the CPU above it](/img/8d426fcfc1794e99.webp)

从任一端口接收的数据包总是首先经过交换机逻辑。交换机逻辑通常根据目标 MAC 地址决定将数据包发往哪些端口。RouterOS 看不到由硬件转发的数据包，只有统计信息显示有数据包经过，因为交换机芯片已处理该数据包，它从未到达 CPU。

数据包可以通过交换机 CPU 端口转发到 CPU，用于管理访问、路由、防火墙规则或流量控制。这需要根据具体设备和用例进行配置。请查阅设备的手册页面：

- [Marvell Prestera 交换芯片功能](./bridging-and-switching/marvell-prestera-switch-chip-features.md)
- [CRS1xx/2xx series switches](./bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples.md)
- [Non-CRS series switches](./bridging-and-switching/switch-chip-features.md)

:::danger
某些网桥和以太网端口属性与交换芯片设置直接相关。更改此类属性可能触发**交换芯片复位**，从而暂时禁用所有以太网端口。在生产环境中更改属性时请考虑这一点。此类属性包括 DHCP Snooping、IGMP Snooping、VLAN filtering、L2MTU、Flow Control 等。哪些设置会触发交换芯片复位取决于设备型号。
:::

:::warning
[CRS1xx/2xx 系列交换机](./bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples.md#multiple-switch-groups) 支持每个交换芯片上多个硬件卸载网桥。其他所有设备仅支持一个。使用 `/interface/bridge/port` 中的 [`hw`](./cli-reference/interface/bridge/port.md#hw) 设置来选择由哪个网桥使用硬件卸载。
:::

以下表格按交换芯片类型列出了哪些网桥功能可与硬件卸载配合工作（✓），哪些会禁用硬件卸载（✗）。

### 配备 Marvell Prestera 交换芯片的 MikroTik 设备 {#mikrotik-devices-with-marvell-prestera-switch}

例如：CRS3xx、CRS4xx、CRS5xx、CRS8xx、CCR2116、CCR2216、RDS2216。请参阅 [Marvell Prestera 交换芯片功能](./bridging-and-switching/marvell-prestera-switch-chip-features.md)。

| 功能 | 硬件卸载 |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN Filtering | ✓ |
| IGMP Snooping | ✓ |
| DHCP Snooping | ✓ |
| ARP Inspection | ✓ |
| IP Source Guard | ✓ |
| DHCPv6 Snooping | ✓ |
| RA Guard | ✓ |
| Bonding¹ | ✓ |
| MLAG | ✓ |
| Horizon | ✗ |

¹ 仅 `mode=802.3ad`（LACP）、`mode=balance-xor`（静态 LAG）和 `mode=active-backup` 绑定接口支持硬件卸载。其他模式不支持硬件卸载。交换机始终使用 Layer2+Layer3+Layer4 作为发送哈希策略，更改发送哈希策略不会产生任何效果。

### 88E6393X, 88E6191X, 88E6190

例如：RB5009 系列、L009 系列、CCR2004-16G-2S+。请参阅 [交换机芯片功能](./bridging-and-switching/switch-chip-features.md)。

| 功能 | 硬件卸载（HW Offload） |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN 过滤¹ | ✓ |
| IGMP 侦听² | ✓ |
| DHCP 侦听² | ✓ |
| ARP 检测 | ✗ |
| IP 源防护 | ✗ |
| 绑定³ | ✓ |
| DHCPv6 侦听 | ✗ |
| RA 防护 | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 不支持 `ether-type=0x88a8` 或 `ether-type=0x9100`（仅支持默认的 `ether-type=0x8100`），也不支持 `tag-stacking=yes`。使用这些设置会禁用硬件卸载。  
² 不支持 QinQ：仅解析第一个 VLAN 标签。带双重标签的 DHCP 或 IGMP 数据包可能被错误处理。  
³ 仅 `mode=802.3ad`（LACP）、`mode=balance-xor`（静态 LAG）和 `mode=active-backup` 绑定接口支持硬件卸载。其他模式不支持硬件卸载。仅限于二层发送哈希，更改发送哈希策略不会产生效果。

### MT7621, MT7531, EN7523, RTL8367

例如：hEX S、hAP ax lite、hEX Refresh、RBM33G、RB4011、RB1100AHx4。请参阅 [交换芯片功能](./bridging-and-switching/switch-chip-features.md)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN 过滤¹ | ✓ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 不支持 `ether-type=0x88a8` 或 `ether-type=0x9100`（仅支持默认的 `ether-type=0x8100`），也不支持 `tag-stacking=yes`。使用这些设置会禁用硬件卸载。

### CRS1xx/CRS2xx series

例如：CRS105、CRS106、CRS109、CRS112、CRS125、CRS210、CRS212、CRS226。请参阅 [CRS1xx/2xx 系列交换机](./bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples.md)。

| 功能 | 硬件卸载 |
| :-- | :--: |
| STP/RSTP | ✓ |
| IGMP Snooping¹ | ✓ |
| DHCP Snooping¹ | ✓ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 该功能在 VLAN 交换设置中无法正常工作。

### QCA8337, Atheros8327, Atheros8316

例如：RB3011、RB1100AHx2、RB850Gx2、cAP ac、wAP ac、Audience、mANTBox、CCR1009。请参阅 [交换机芯片功能](./bridging-and-switching/switch-chip-features.md)。

| 功能 | 硬件卸载 |
| :-- | :--: |
| STP/RSTP | ✓ |
| DHCP 监听¹ | ✓ |
| ARP 检查 | ✗ |
| IP 源防护 | ✗ |
| MSTP | ✗ |
| VLAN 过滤 | ✗ |
| IGMP 监听 | ✗ |
| DHCPv6 监听 | ✗ |
| RA 防护 | ✗ |
| 绑定 | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 该功能在 VLAN 交换设置中无法正常工作。

### Atheros8227, Atheros7240

例如：hAP lite、hEX lite、PowerBox、wsAP ac lite、RBmAP2nD。请参阅 [交换机芯片功能](./bridging-and-switching/switch-chip-features.md)。

| 功能 | 硬件卸载 |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

### IPQ-PPE, PIPE 98PX1012

例如：hAP ax 系列、cAP ax、Chateau ax 系列、CCR2004-1G-12S+2XS。请参阅[交换芯片功能](./bridging-and-switching/switch-chip-features.md)。

| 功能 | 硬件卸载（HW Offload） |
| :-- | :--: |
| STP/RSTP | ✗ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

:::danger
在 **IPQ-PPE** 上，`protocol-mode=none` 会启用硬件卸载网桥，并可能导致问题。  
请使用不带硬件卸载的网桥：保留默认的 `protocol-mode=rstp`，或在 `/interface/bridge/port` 中设置 `hw=no`。
:::

### QCA8386

例如：hAP be³ Media。请参阅[交换机芯片功能](./bridging-and-switching/switch-chip-features.md)。

| 功能 | 硬件卸载 |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✗ |
| VLAN Filtering | ✓ |
| IGMP Snooping | ✓ |
| DHCP Snooping | ✓ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding¹ | ✓ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 仅 `mode=802.3ad`（LACP）、`mode=balance-xor`（静态 LAG）和 `mode=active-backup` 绑定接口支持硬件卸载。`mode=balance-rr` 会禁用硬件卸载。

### 支持硬件卸载的交换机端口 {#switch-ports-with-hardware-offloading}

创建网桥并添加以太网端口。网桥端口默认使用 `hw=yes`，因此交换机芯片会在这些端口之间转发流量：

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
```

网桥端口表中的 `H` 标志表示硬件卸载已启用：

```ros
[admin@MikroTik] /interface/bridge/port/print
Flags: H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, FAST-LEAVE, BPDU-GUARD, EDGE, POINT-TO-POINT, PVID, FRAME-TYPES
#   INTERFACE  BRIDGE   HW   HORIZON  TRUSTED  TRUSTED-RA  TRUSTED-DHCPV6  FAST-LEAVE  BPDU-GUARD  EDGE  POINT-TO-POINT  PVID  FRAME-TYPES
0 H ether2     bridge1  yes  none     no       no          no              no          no          auto  auto               1  admit-all
1 H ether3     bridge1  yes  none     no       no          no              no          no          auto  auto               1  admit-all
2 H ether4     bridge1  yes  none     no       no          no              no          no          auto  auto               1  admit-all
3 H ether5     bridge1  yes  none     no       no          no              no          no          auto  auto               1  admit-all
```

## 网桥 VLAN 过滤 {#bridge-vlan-filtering}

网桥 VLAN 过滤使二层转发能够识别 VLAN，并允许网桥更改 VLAN 标签。此时网桥的工作方式更接近传统以太网交换机，同时避免了网桥 VLAN 接口在生成树方面的兼容性问题。为符合 STP（IEEE 802.1D）和 RSTP（IEEE 802.1W）的要求，强烈建议启用网桥 VLAN 过滤；在 RouterOS 中，MSTP（IEEE 802.1s）也要求启用该功能。

主要的 VLAN 设置是 [`vlan-filtering`](./cli-reference/interface/bridge.md#vlan-filtering)，它在整个网桥上开启或关闭 VLAN 识别和 VLAN 标签处理。当 `vlan-filtering=no` 时，网桥忽略 VLAN 标签，以共享 VLAN 学习（SVL）模式工作，并且无法更改数据包的 VLAN 标签。当 `vlan-filtering=yes` 时，所有网桥 VLAN 功能均生效，网桥以独立 VLAN 学习（IVL）模式工作。除了将端口加入二层转发外，网桥本身也是一个接口，因此它同样具有端口 VLAN ID（[`pvid`](./cli-reference/interface/bridge.md#pvid)）。

:::warning
带有 Marvell Prestera 交换芯片以及 RTL8367、88E6393X、88E6191X、88E6190、MT7621、MT7531、EN7523 和 QCA8386 交换芯片的 MikroTik 设备可以同时使用网桥 VLAN 过滤和硬件卸载。其他设备在启用网桥 VLAN 过滤时无法使用内置交换芯片。请按照[基础 VLAN 交换](./bridging-and-switching/user-guides/basic-vlan-switching.md)页面所述的方法配置这些设备。错误的配置方法可能导致网络出现吞吐量问题。
:::

### 网桥 VLAN 表 {#bridge-vlan-table}

网桥 VLAN 表设置每个 VLAN 的端口成员关系以及出站流量的 VLAN 标签操作。列为 [`tagged`](./cli-reference/interface/bridge/vlan.md#tagged) 的端口发送带 VLAN 标签的帧，列为 [`untagged`](./cli-reference/interface/bridge/vlan.md#untagged) 的端口在发送前移除 VLAN 标签。网桥会自动将 [`frame-types`](./cli-reference/interface/bridge/port.md#frame-types) 设置为 `admit-all` 或 `admit-only-untagged-and-priority-tagged` 的端口作为其 `pvid` VLAN 的未标记端口添加。

:::danger
[`vlan-ids`](./cli-reference/interface/bridge/vlan.md#vlan-ids) 参数可以包含一组或一段 VLAN，但请仅对标记端口使用该参数。当接入端口的条目列出多个 VLAN 时，无论 PVID 值为何，带标签的数据包都可能作为未标记数据包从错误的接入端口发出。
:::

:::warning
使用网桥 VLAN 过滤时，将所有需要的接口添加到网桥 VLAN 表。

若要让同一设备上的路由功能通过启用了网桥 VLAN 过滤的端口正常工作，需允许访问网桥接口（当 VLAN 过滤由硬件卸载时，这包括交换芯片 CPU 端口）。具体做法是手动将网桥接口本身作为 tagged 端口添加到 VLAN 表。在启用了 VLAN 过滤的网桥上添加 VLAN 接口时，RouterOS 会自动完成此操作：`/interface/bridge/vlan` 中会出现一条注释为“added by vlan on bridge”的动态条目。VLAN 间路由和管理访问章节中有更多示例。

当同一 VLAN ID 跨越多个交换芯片，或同时用于硬件端口和软件端口时，会添加一条注释为“added by switch-cpu”的动态 tagged 条目。
:::

:::danger
允许访问 CPU 即允许从特定端口访问路由器或交换机本身，这并不总是可取的。当允许从某个 VLAN ID 和端口访问 CPU 时，应使用防火墙过滤规则保护设备，仅允许访问所需的服务。
:::

:::warning
配置不当的网桥 VLAN 过滤可能引发安全问题。在将设备投入生产网络之前，确保已了解 [网桥 VLAN 表](./bridging-and-switching/user-guides/bridge-vlan-table.md) 的工作方式。
:::

### 网桥端口设置 {#bridge-port-settings}

每个网桥端口都有 VLAN 设置，用于控制未标记 VLAN 的成员关系、添加和移除标记，以及根据是否存在 VLAN 标记进行过滤：[`frame-types`](./cli-reference/interface/bridge/port.md#frame-types)、[`ingress-filtering`](./cli-reference/interface/bridge/port.md#ingress-filtering)、[`pvid`](./cli-reference/interface/bridge/port.md#pvid) 和 [`tag-stacking`](./cli-reference/interface/bridge/port.md#tag-stacking)。[网桥端口 CLI 参考](./cli-reference/interface/bridge/port.md)中对这些设置进行了说明。

### 网桥主机表 {#bridge-host-table}

启用 VLAN 过滤后，网桥主机表中还会显示每个已学习 MAC 地址的 VLAN ID，因为网桥按 VLAN 学习地址（独立 VLAN 学习）。在此输出中，ether3 的 `pvid=300`，ether4 的 `pvid=400`：

```ros
[admin@MikroTik] > /interface/bridge/host/print where !local
Flags: D - DYNAMIC
Columns: MAC-ADDRESS, VID, ON-INTERFACE, BRIDGE
#   MAC-ADDRESS        VID  ON-INTERFACE  BRIDGE
0 D 12:66:33:38:AE:DF  300  ether3        bridge1
1 D EE:CD:8B:07:B3:EE  400  ether4        bridge1
```

### VLAN 示例：trunk 端口和 access 端口 {#vlan-example-trunk-and-access-ports}

此示例设置一个 trunk 端口和三个 access 端口。trunk 端口（ether2）向另一台交换机或路由器传输带标记的 VLAN 流量。access 端口（ether6、ether7 和 ether8）连接终端设备并传输未标记的流量。

![Switch with trunk port ether2 carrying VLAN 200, 300 and 400 tagged, and access ports ether6, ether7 and ether8 untagged in VLAN 200, 300 and 400](/img/dcbdce357964f958.webp)

#### 步骤 1：创建网桥接口 {#step-1-create-the-bridge-interface}

创建网桥时保持 [`vlan-filtering`](./cli-reference/interface/bridge.md#vlan-filtering) 禁用。VLAN 过滤一经启用就会限制流量，因此在配置完成前启用可能导致无法访问设备。Management access configuration 一节说明了如何保持对设备的访问。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### 步骤 2：添加网桥端口并配置 PVID {#step-2-add-bridge-ports-and-configure-pvid}

将接口添加到网桥，并在接入端口上设置端口 VLAN ID（`pvid`）。`pvid` 是进入该端口的无标记流量所归属的 VLAN。[`frame-types`](./cli-reference/interface/bridge/port.md#frame-types) 设置控制各端口接受的流量类型：仅标记、仅无标记或两者兼有。

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200 \
    frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 \
    frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 \
    frame-types=admit-only-untagged-and-priority-tagged
```

#### 步骤 3：创建网桥 VLAN 表条目 {#step-3-create-bridge-vlan-table-entries}

创建网桥 VLAN 表条目。trunk 端口（ether2）是 tagged 成员，因此它会发送和接收带有 VLAN 标签的帧。网桥会自动将 access 端口添加为其 `pvid` VLAN 的 untagged 成员，因此每个条目只需列出 tagged 端口。

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 vlan-ids=200
add bridge=bridge1 tagged=ether2 vlan-ids=300
add bridge=bridge1 tagged=ether2 vlan-ids=400
```

#### 步骤 4：启用 VLAN 过滤 {#step-4-enable-vlan-filtering}

所有 VLAN 设置就绪后，在网桥上启用 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

#### 步骤 5：（可选）拒绝未标记流量 {#step-5-optional-reject-untagged-traffic}

可选操作：将网桥接口设置为仅接受带标记的流量。这样可阻止使用网桥接口默认的未标记 VLAN 1（`pvid=1`）。

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

### VLAN 示例 - trunk 端口和 hybrid 端口 {#vlan-example---trunk-and-hybrid-ports}

![Switch with trunk port ether2 carrying VLAN 200, 300 and 400 tagged, and hybrid ports ether6, ether7 and ether8, each untagged in one VLAN and tagged in the other two](/img/90b987271e134d95.webp)

创建一个禁用 [`vlan-filtering`](./cli-reference/interface/bridge.md#vlan-filtering) 的网桥，以免在配置 VLAN 之前失去对路由器的访问。有关对网桥的管理访问，请参阅“管理访问配置”章节。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

添加网桥端口。在混合端口上设置 `pvid`，将其未标记流量分配到目标 VLAN，并设置 [`frame-types`](./cli-reference/interface/bridge/port.md#frame-types)，使 ether2 仅接受带标记的数据包：

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200
add bridge=bridge1 interface=ether7 pvid=300
add bridge=bridge1 interface=ether8 pvid=400
```

添加网桥 VLAN 条目及其带标记端口。ether6、ether7 和 ether8 还会为另外两个 VLAN 的出向流量添加标记，因此它们属于混合端口。网桥会自动将使用 `frame-types=admit-all` 添加的端口作为其 `pvid` VLAN 的未标记端口。

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2,ether7,ether8 vlan-ids=200
add bridge=bridge1 tagged=ether2,ether6,ether8 vlan-ids=300
add bridge=bridge1 tagged=ether2,ether6,ether7 vlan-ids=400
```

VLAN 配置完成后，启用网桥 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

（可选）在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，以禁用其默认的未标记 VLAN 1（`pvid=1`）：

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

:::danger
不必将接入端口添加为未标记端口：网桥会自动将它们添加为其 `pvid` VLAN 的未标记端口，因此只需将 Trunk 端口列为标记端口。所有具有相同 `pvid` 的端口会在单个条目中作为未标记端口添加。网桥本身也是一个端口，并且也有 `pvid`，因此对于具有相同 `pvid` 的端口，网桥接口也会作为未标记端口添加。为避免这种情况，请为所有端口（包括 Trunk 端口和网桥本身）设置不同的 `pvid`，或设置 `frame-types=admit-only-vlan-tagged`。
:::

### VLAN 示例 - 通过网桥实现 InterVLAN 路由 {#vlan-example---intervlan-routing-by-bridge}

![Switch with access ports ether6, ether7 and ether8 untagged in VLAN 200, 300 and 400, and bridge1 tagged in all three VLANs with the addresses 20.0.0.1/24, 30.0.0.1/24 and 40.0.0.1/24](/img/f659d62947a98802.webp)

创建网桥时禁用 [`vlan-filtering`](./cli-reference/interface/bridge.md#vlan-filtering)，这样在配置 VLAN 之前不会失去对路由器的访问。有关网桥的管理访问，请参阅“管理访问配置”一节。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

添加网桥端口，并在接入端口上设置 `pvid`，将其未标记流量分配到目标 VLAN。设置 [`frame-types`](./cli-reference/interface/bridge/port.md#frame-types)，使其仅接受未标记数据包：

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether6 pvid=200 \
    frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 \
    frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 \
    frame-types=admit-only-untagged-and-priority-tagged
```

添加网桥 VLAN 条目及其 tagged 端口。此处 bridge1 接口是承载流量的 VLAN 干道，用于在 VLAN 之间进行路由。网桥会自动将配置了 `frame-types=admit-only-untagged-and-priority-tagged` 的端口作为其 `pvid` VLAN 的 untagged 端口添加。

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1 vlan-ids=200
add bridge=bridge1 tagged=bridge1 vlan-ids=300
add bridge=bridge1 tagged=bridge1 vlan-ids=400
```

在 bridge1 上创建 VLAN 接口，在路由层面处理 tagged VLAN 流量，并为其分配 IP 地址，以便在 VLAN 之间路由：

```ros
/interface/vlan
add interface=bridge1 name=VLAN200 vlan-id=200
add interface=bridge1 name=VLAN300 vlan-id=300
add interface=bridge1 name=VLAN400 vlan-id=400
/ip/address
add address=20.0.0.1/24 interface=VLAN200
add address=30.0.0.1/24 interface=VLAN300
add address=40.0.0.1/24 interface=VLAN400
```

VLAN 配置完成后，启用网桥 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

可选：在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，禁用其默认的 untagged VLAN 1（`pvid=1`）：

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

某些设备可以通过三层硬件卸载来路由此流量。请参阅 [L3 硬件卸载](./bridging-and-switching/l3-hardware-offloading.md)。

### 管理访问配置 {#management-access-configuration}

可以通过多种方式在启用了网桥 VLAN 过滤的设备上设置管理访问。以下各节介绍最常见的方式。先从一个未启用 VLAN 过滤的网桥开始：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### 未启用 VLAN 过滤时的无标记访问 {#untagged-access-without-vlan-filtering}

当网桥上的 VLAN 过滤已禁用，且需要通过无标记流量进行管理访问时，为网桥接口本身添加 IP 地址。网桥不处理 VLAN 标记，因此来自任意网桥端口的无标记流量无需其他配置即可到达网桥接口的 IP 地址。

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

当网络设计中不包含 VLAN 过滤时，这是访问路由器或交换机的最简单方式。

#### 不使用 VLAN 过滤的带标签访问 {#tagged-access-without-vlan-filtering}

使用此方法，无需启用网桥 VLAN 过滤即可通过带标签的 VLAN 流量管理路由器或交换机。网桥之上的 VLAN 接口负责处理带标签的管理流量，因此可通过特定的 VLAN ID 访问设备，同时保持网桥配置简单。

在网桥上创建带有管理 VLAN ID 的 VLAN 接口，并为其分配 IP 地址。随后即可通过带标签的 VLAN 访问路由器，网桥保持默认状态，不启用 VLAN 过滤。VLAN 接口是逻辑子接口，使用网桥接口的 MAC 地址。

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

现在可以通过任何承载带 VLAN 99 标签流量的网桥端口，使用 192.168.99.1 访问设备。

#### VLAN 过滤下的带标签访问 {#tagged-access-with-vlan-filtering}

当网桥上启用了 VLAN 过滤，并且需要通过带标签流量进行管理访问时，还需执行几个额外步骤。该方法通过在选定端口上使用特定 VLAN ID（本示例中为 VLAN 99）的带标签流量访问路由器或交换机。

首先，在网桥之上创建 VLAN 接口并为其分配 IP 地址。该 VLAN 接口负责处理带标签的管理流量：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

然后向网桥 VLAN 表中添加一条表项，允许管理所用端口上的 tagged 流量。若要从 ether3、ether4 和 sfp-sfpplus1 通过 VLAN 99 tagged 流量访问，还需将 bridge1 接口本身也列为 tagged 端口。网桥接口必须为 tagged，这样 VLAN 接口才能与交换机 CPU 通信：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether3,ether4,sfp-sfpplus1 vlan-ids=99
```

VLAN 表配置完成后，在网桥上启用 VLAN filtering：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

现在可以通过 tagged VLAN 99 流量访问该设备，同时 VLAN filtering 仍保护其他 VLAN。网桥接口是 VLAN 99 的 tagged 成员，因此 VLAN 接口与交换机 CPU 可进行路由和管理通信。

#### 使用 VLAN filtering 的 untagged 访问 {#untagged-access-with-vlan-filtering}

启用网桥 VLAN 过滤后，如果需要通过不带标签的流量访问设备，管理 VLAN 接口必须使用与未标记端口的 `pvid` 相同的 VLAN ID。来自这些接入端口的不带标签流量随后会到达路由器的管理接口。

首先，在网桥上创建 VLAN 接口并为其分配 IP 地址，如前面的示例所示。该 VLAN 接口负责处理管理流量：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

要使不带标签的端口 ether2 和 ether3 能够访问 VLAN 99 管理接口，请将其 `pvid` 设置为管理 VLAN ID。同时将网桥接口本身添加为该 VLAN 的带标签成员，以便路由器处理带标签的管理流量。可以根据拓扑添加更多带标签端口，如前面的示例所示：

```ros
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1 untagged=ether2,ether3 vlan-ids=99
```

配置完 VLAN 表后，在网桥上启用 VLAN 过滤。所有 VLAN 功能随即生效，网桥开始按照 VLAN 设置过滤流量：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

#### 更改网桥接口的未标记 VLAN {#change-the-untagged-vlan-of-the-bridge-interface}

启用 VLAN filtering 后，网桥的 `pvid` 设置会更改网桥接口的未标记 VLAN ID。在网桥上使用带标记流量的可路由 VLAN 接口是更灵活的选择，也是推荐的做法。

首先，为网桥接口添加 IP 地址：

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

在此示例中，未标记的 bridge1 流量必须到达 VLAN 99 中的未标记端口 ether2 和 ether3 以及标记端口 sfp-sfpplus1。在 bridge1、ether2 和 ether3 上设置相同的 `pvid`，并将 sfp-sfpplus1 添加为标记成员：

```ros
/interface/bridge
set [find name=bridge1] pvid=99
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=bridge1,ether2,ether3 \
    vlan-ids=99
```

然后启用 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::warning
如果不需要通过 IP 地址访问路由器或交换机，可跳过 IP 地址相关步骤：二层访问（例如 MAC Telnet）在两种情况下均可正常工作。
:::

### VLAN 隧道（QinQ） {#vlan-tunneling-qinq}

RouterOS 网桥符合 IEEE 802.1ad 标准，可按服务 VLAN ID（EtherType 0x88a8）而非客户 VLAN ID（EtherType 0x8100）过滤 VLAN ID。其原理和配置示例与 IEEE 802.1Q VLAN 过滤相同。以下拓扑是典型的**运营商网桥**：

![SW1 and SW2 connected on ether3 with SVID 200 and SVID 300, R1 and R3 on ether1 in SVID 200, R2 and R4 on ether2 in SVID 300](/img/0285416b3135c6c9.webp)

R1、R2、R3 和 R4 可以发送任意带 802.1Q（CVID）标记的流量，但 SW1 和 SW2 必须将各路由器彼此隔离：R1 仅与 R3 通信，R2 仅与 R4 通信。为此，请为所有入站流量添加 SVID 标记，并仅允许这些 VLAN 通过特定端口。首先在网桥上启用 802.1ad 服务标签 0x88a8。在 SW1 和 SW2 上执行以下命令：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x88a8
```

在此设置中，ether1 和 ether2 为接入（无标记）端口。使用 `pvid` 参数为每个端口上的所有入站流量添加标记。在 SW1 和 SW2 上执行以下命令：

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200
add interface=ether2 bridge=bridge1 pvid=300
add interface=ether3 bridge=bridge1
```

在网桥 VLAN 表中指定带标记端口和无标记端口。在 SW1 和 SW2 上执行以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

配置好网桥 VLAN 表后，启用网桥 VLAN 过滤。在 SW1 和 SW2 上执行以下命令：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::danger
启用 VLAN 过滤后，网桥会过滤掉发往 CPU 的流量。在启用 VLAN 过滤之前，先设置管理端口。

如果使用 EtherType 0x88a8（服务标签），并且还需要为服务 VLAN 使用 VLAN 接口，请在 VLAN 接口上同时设置 `use-service-tag` 参数。
:::

:::danger
使用 `ether-type=0x8100` 时，网桥会检查数据包的外层 VLAN 标签是否使用 EtherType `0x8100`。外层标签使用其他 EtherType 的数据包会被视为未打标签。RouterOS 只检查数据包的外层标签，因此在使用 802.1ad 协议时无法过滤 802.1Q 数据包。
:::

:::danger
只有配备 Marvell Prestera 交换芯片的 MikroTik 设备才能将带服务标签（EtherType `0x88a8`）的 VLAN 过滤卸载到硬件。

配备 Marvell-98DX3257 交换芯片的设备（例如 CRS354 系列）不支持在 1 Gbps 以太网接口上对其他 VLAN 类型（`0x88a8` 和 `0x9100`）进行 VLAN 过滤。
:::

### 标签堆叠 {#tag-stacking}

网桥可以在数据包已有的任何 VLAN 标签前面添加新的 VLAN 标签。用于 CVID 堆叠，即在现有 CVID 标签前面添加一个 CVID（0x8100）标签。该设置与提供商网桥设置非常相似，使用相同的拓扑，但包含多个 CVID 标签：

![SW1 and SW2 connected on ether3 with CVID 200 and CVID 300, R1 and R3 on ether1 in CVID 200, R2 and R4 on ether2 in CVID 300](/img/ed256f307c0776d1.webp)

R1、R2、R3 和 R4 可以发送任意带 VLAN 标记的流量，包括 802.1ad、802.1Q 或任何其他类型，但 SW1 和 SW2 必须将这些路由器彼此隔离：R1 只与 R3 通信，R2 只与 R4 通信。为此，需为所有入站流量添加新的 CVID 标记，并仅允许这些 VLAN 通过特定端口。首先选择 EtherType。在 SW1 和 SW2 上使用以下命令：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x8100
```

在此配置中，ether1 和 ether2 会忽略数据包已有的 VLAN 标记，并添加新的 VLAN 标记。使用 `pvid` 参数为每个端口上的所有入站流量添加标记，并在这些端口上启用 `tag-stacking`。在 SW1 和 SW2 上使用以下命令：

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200 tag-stacking=yes
add interface=ether2 bridge=bridge1 pvid=300 tag-stacking=yes
add interface=ether3 bridge=bridge1
```

在网桥 VLAN 表中指定带标记端口和不带标记端口。只需外层标记的 VLAN ID。在 SW1 和 SW2 上使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

配置好网桥 VLAN 表后，启用网桥 VLAN 过滤。`pvid` 参数仅在启用 VLAN 过滤后才生效。在 SW1 和 SW2 上使用以下命令：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::danger
启用 VLAN 过滤后，网桥会过滤掉发往 CPU 的流量。请在启用 VLAN 过滤之前配置管理端口。
:::

### MVRP

Multiple VLAN Registration Protocol（MVRP）基于 Multiple Registration Protocol（MRP）。它向桥接局域网中的其他成员注册属性；对于 MVRP 而言，注册的属性为 VLAN ID。

MRP 应用会声明或撤销属性声明，这些声明会向其他 MRP 参与者注册或注销相应属性。

MRP 分为两部分：

- Applicant：发送声明和撤回。通过 [`mvrp-applicant-state`](./cli-reference/interface/bridge/port.md#mvrp-applicant-state) 按端口配置，通过 [`mvrp-forbidden`](./cli-reference/interface/bridge/vlan.md#mvrp-forbidden) 按 VLAN 配置。
- Registrar：注册收到的声明。通过 [`mvrp-registrar-state`](./cli-reference/interface/bridge/port.md#mvrp-registrar-state) 按端口配置，通过 [`mvrp-forbidden`](./cli-reference/interface/bridge/vlan.md#mvrp-forbidden) 按 VLAN 配置。

**注册传播：** 网桥端口收到的注册会使该端口成为该 VLAN 的动态 tagged 成员。网桥还会在其所有活动（转发）端口上声明已注册的属性。

**声明：** 使用 MVRP 时，配置的 VLAN 会在每个端口上声明，但端口只有在收到来自 LAN 的声明（registrar 注册该 VLAN）后才会成为这些 VLAN 的成员。从终端站的角度看，单个声明会在整个 LAN 的每个上游端口上被注册。当另一个终端站声明同一属性时，两个（或多个）终端站之间会建立一条注册路径，如下图所示。

MVRP 通过网桥网络传播 VLAN 信息，并且仅在需要 VLAN 的端口上配置 VLAN。这样可避免不必要的泛洪。

MVRP 仅在转发端口上生效。使用 MSTP 时，只有当端口在 VLAN 所映射到的 MSTI 中处于转发状态时，才会进行声明和注册。

点对点端口可加快注册和注销。在非以太网接口上，手动设置 `point-to-point=yes` 可能会有所帮助。

![MVRP declarations (D) and registrations (R) between endpoints A to D and bridges X and Y](/img/33d81c5bbb103a21.webp)

#### 属性参考 {#property-reference}

通过网桥的 [`mvrp`](./cli-reference/interface/bridge.md#mvrp) 设置启用 MVRP。[`mvrp-applicant-state`](./cli-reference/interface/bridge/port.md#mvrp-applicant-state) 和 [`mvrp-registrar-state`](./cli-reference/interface/bridge/port.md#mvrp-registrar-state) 端口属性控制每个端口的申请者和注册者。[网桥端口监视器 CLI 参考](./cli-reference/interface/bridge/port/monitor.md)介绍了 MVRP 监视值，[`/interface/bridge/vlan/mvrp`](./cli-reference/interface/bridge/vlan/mvrp.md) 菜单显示每个端口和 VLAN 的 MVRP 状态。

在本示例中，两台交换机通过 sfp-sfpplus1 连接。第一台交换机在该链路上配置了 VLAN 10、20 和 21：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes mvrp=yes
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus1
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 vlan-ids=10,20-21
```

第二台交换机采用相同配置，配置了 VLAN 10 和 30-33。在第一台交换机上，`monitor` 命令显示该端口已声明和已注册的 VLAN ID：

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find interface=sfp-sfpplus1] once
               interface: sfp-sfpplus1
                  status: in-bridge
                 port-id: 0x80.1
                    role: root-port
               edge-port: no
     edge-port-discovery: yes
     point-to-point-port: yes
            external-fdb: no
            sending-rstp: yes
                learning: yes
              forwarding: yes
        actual-path-cost: 20000
          root-path-cost: 20000
    designated-bridge-id: 0x8000.B2:A1:BF:DF:B7:C4
         designated-cost: 0
      designated-port-id: 0x80.1
  designated-message-age: 0s
      designated-max-age: 20s
              tx-rx-bpdu: 4/24
     discard-transitions: 0
     forward-transitions: 1
                tx-rx-tc: 2/2
        topology-changes: 1
    last-topology-change: 46s
              host-moves: 0
       declared-vlan-ids: 1
                          10
                          20-21
     registered-vlan-ids: 1
                          10
                          20-21
                          30-33
```

所有属于静态 VLAN 或由端口 `pvid` 设置创建的动态未标记 VLAN 的端口均为“固定”端口：注册器会忽略所有 MRP 消息，并为这些 VLAN 保持注册（IN）状态。在此输出中，VLAN 1（即 `pvid`）、10 和 20-21 为固定端口。

当某个 VLAN 既未配置，也未由端口 `pvid` 设置创建时，在网桥端口上收到的注册会使该端口成为该 VLAN 的动态标记成员。在本示例中，网桥将 sfp-sfpplus1 添加为 VLAN 30-33 的标记成员，而这些 VLAN 仅由第二台交换机配置。[`mvrp-forbidden`](./cli-reference/interface/bridge/vlan.md#mvrp-forbidden) 设置会列出不得注册 VLAN ID 的端口。

申请者声明静态 VLAN 和动态 VLAN，除非端口的 `mvrp-applicant-state` 或 VLAN 的 `mvrp-forbidden` 设置将其阻止。

```ros
[admin@MikroTik] > /interface/bridge/vlan/mvrp/print where vlan-id=10
Columns: BRIDGE, PORT, VLAN-ID, REGISTRAR-STATE, APPLICANT-STATE, LAST-EVENT
#  BRIDGE   PORT          VLAN-ID  REGISTRAR-STATE  APPLICANT-STATE  LAST-EVENT
0  bridge1  sfp-sfpplus1       10  IN               Quiet Active     JoinIn
1  bridge1  bridge1            10  MT               Quiet Active     JoinEmpty
[admin@MikroTik] > /interface/bridge/vlan/print
Flags: D - DYNAMIC
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
#   BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; added by pvid
0 D bridge1  1                         bridge1
                                       sfp-sfpplus1
1   bridge1  10        sfp-sfpplus1
             20-21
;;; added by mvrp
2 D bridge1  30-33     sfp-sfpplus1
```

## 快速转发 {#fast-forward}

Fast Forward 在特定条件下可更快地转发数据包。启用 Fast Forward 后，网桥会跳过若干网桥检查，其中包括 MAC 学习。仅当满足以下全部条件时，Fast Forward 才会生效：

- 网桥的 `fast-forward` 设置为 `yes`。
- 网桥仅有两个处于运行状态的端口。
- 两个网桥端口均支持 [Fast Path](./firewall-and-quality-of-service/packet-flow-in-routeros.md#fast-path)，并且 Fast Path 已在端口上和网桥全局启用。
- 网桥硬件卸载已禁用。
- 网桥 VLAN 过滤已禁用。
- 网桥 DHCP 侦听已禁用。
- `unknown-multicast-flood` 设置为 `yes`。
- `unknown-unicast-flood` 设置为 `yes`。
- `broadcast-flood` 设置为 `yes`。
- 网桥的 MAC 地址是其中一个网桥端口的 MAC 地址。
- 两个端口的 `horizon` 均设置为 `none`。

:::warning
Fast Forward 按设计会禁用 MAC 学习，以便更快地转发数据包。MAC 学习可防止流量在多个接口上泛洪，但当数据包只能从一个接口发出时，则不需要 MAC 学习。
:::

:::danger
启用硬件卸载后，Fast Forward 将被禁用。如果设备配备内置交换芯片，已激活的硬件卸载会使用该芯片，并达到线速。Fast Forward 则通过 CPU 转发数据包。按吞吐量比较：硬件卸载 > Fast Forward > Fast Path > 慢速路径。
:::

`/interface/bridge/settings/print` 中的 `bridge-fast-forward-packets` 和 `bridge-fast-forward-bytes` 计数器显示 Fast Forward 处理的数据包数和字节数。

:::warning
当 Fast Path 处理数据包时，Fast Forward 不会处于活动状态。数据包计数器可显示 Fast Forward 是否处于活动状态。
:::

网桥 `monitor` 命令的 `fast-forward` 值显示 Fast Forward 是否处于活动状态：

```ros
[admin@MikroTik] > /interface/bridge/monitor bridge1 once
                  state: enabled
    current-mac-address: 06:43:1A:D3:AC:7F
              bridge-id: 0x8000.06:43:1A:D3:AC:7F
            root-bridge: yes
         root-bridge-id: 0x8000.06:43:1A:D3:AC:7F
         root-path-cost: 0
              root-port: none
             port-count: 2
  designated-port-count: 2
       topology-changes: 0
                max-age: 20s
             hello-time: 2s
          forward-delay: 15s
           fast-forward: yes
```

:::danger
启用或禁用 `fast-forward` 会临时禁用所有网桥端口，以使设置生效。在生产环境中更改此属性时请考虑这一点，因为所有数据包可能会在短时间内被丢弃。
:::

## IGMP/MLD Snooping

网桥支持 IGMP/MLD snooping。Snooping 控制组播流，阻止其泛洪到不需要它们的端口。相关设置位于 bridge 菜单中，snooping 在每个网桥接口上独立工作。该软件实现适用于所有 RouterOS 设备。配备 Marvell Prestera 交换芯片以及 88E6393X、88E6191X 和 88E6190 交换芯片的 MikroTik 设备还支持带硬件卸载的 IGMP/MLD snooping。详情请参阅 [IGMP/MLD snooping](./bridging-and-switching/user-guides/bridge-igmp-mld-snooping.md) 页面。

## DHCP 侦听和 DHCP option 82 {#dhcp-snooping-and-dhcp-option-82}

网桥支持 DHCP snooping 和 DHCP option 82。DHCP snooping 是一项二层安全特性，可阻止未授权的 DHCP 服务器向用户提供恶意信息。需要标记哪些网桥端口是可信的（其后是已知的 DHCP 服务器，DHCP 报文会被转发），哪些是不可信的（通常是接入端口，其上收到的 DHCP 服务器报文会被丢弃）。Option 82 是启用 DHCP snooping 的设备所添加的附加信息（agent circuit ID 和 agent remote ID），使 DHCP 服务器能够识别该设备本身以及 DHCP 客户端。

默认情况下，DHCP snooping 应用于网桥的所有 VLAN。启用 [`vlan-filtering`](./cli-reference/interface/bridge.md#vlan-filtering) 后，[`dhcp-snooping-vlan-ids`](./cli-reference/interface/bridge.md#dhcp-snooping-vlan-ids) 属性会将其限制为所列出的 VLAN ID。其他 VLAN 中的 DHCP 报文将在不进行 snooping 的情况下转发，包括在不可信端口上收到的 DHCP 服务器报文。

![DHCP snooping: SW1 and SW2 add option 82 and forward the DHCP Offer from the server on trusted ports, SW2 drops the Offer of a rogue DHCP server on untrusted ether3](/img/1e3b5abc626baf0c.webp)

在此示例中，SW1 和 SW2 是启用了 DHCP snooping 和 option 82 的交换机。两者都在 VLAN 10 中承载客户端流量。

创建启用 VLAN filtering 的网桥，并添加接口。

在 SW1 上：

- ether1 是供 DHCP 客户端使用的未标记接入端口。
- ether2 是通往 SW2 的受信任带标签上行链路。

```ros
/interface/bridge
add name=bridge vlan-filtering=yes
/interface/bridge/port
add bridge=bridge interface=ether1 pvid=10
add bridge=bridge interface=ether2 trusted=yes
/interface/bridge/vlan
add bridge=bridge tagged=ether2 vlan-ids=10
```

在 SW2 上：

- ether1 是来自 SW1 的可信带标签上行链路。
- ether2 是通往 DHCP Server 的可信带标签端口。
- ether3 是未带标签的接入端口，连接着未授权的（恶意）DHCP Server。将其保持为不可信。

```ros
/interface/bridge
add name=bridge vlan-filtering=yes
/interface/bridge/port
add bridge=bridge interface=ether1 trusted=yes
add bridge=bridge interface=ether2 trusted=yes
add bridge=bridge interface=ether3 pvid=10
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2 vlan-ids=10
```

:::info
[`dhcp-snooping-option82-policy`](./cli-reference/interface/bridge.md#dhcp-snooping-option82-policy) 设置决定如何处理已包含 option 82 的 DHCP 消息。在不可信端口上，默认的 `drop` 策略会丢弃这些消息，`keep` 会保留原始 option 并转发，`replace` 则会用 `dhcp-agent-circuit-id` 和 `dhcp-agent-remote-id` 的值覆盖该 option。在可信端口上收到的消息始终原样转发。
:::

然后启用 DHCP snooping。默认情况下，它应用于所有 VLAN；在本示例中，`dhcp-snooping-vlan-ids` 将其限制为 VLAN 10。[`dhcp-agent-circuit-id`](./cli-reference/interface/bridge.md#dhcp-agent-circuit-id) 和 [`dhcp-agent-remote-id`](./cli-reference/interface/bridge.md#dhcp-agent-remote-id) 中的 option 82 值可以使用变量 `BRIDGEMAC`、`HOSTNAME`、`INTERFACE` 和 `VID`。如果 DHCP 服务器不支持 option 82，可以不配置这两项设置。在 SW1 和 SW2 上执行以下命令：

```ros
/interface/bridge
set [find where name="bridge"] dhcp-snooping=yes \
    dhcp-snooping-vlan-ids=10 \
    dhcp-agent-circuit-id="interface: \$(INTERFACE), vlan: \$(VID)" \
    dhcp-agent-remote-id="ip: 192.168.88.1, identity: \$(HOSTNAME), mac: \$(BRIDGEMAC)"
```

现在两台设备都会检查在网桥端口上收到的 DHCP 报文。SW1 添加并移除 DHCP option 82。SW2 阻止发现报文到达非法 DHCP 服务器，并丢弃来自 ether3 的恶意 DHCP 服务器报文。

:::info
在 bonding 接口上，DHCP snooping 支持硬件卸载。
:::

### DHCP snooping 绑定表 {#dhcp-snooping-binding-table}

DHCP snooping 绑定表是网桥的运行时表。它存储可信端口上的 DHCP 服务器所分配的 DHCP 租约。每个条目包含客户端 MAC 地址、分配的 IP 地址、租约到期时间、VLAN ID 以及发现该客户端的端口。网桥将该表用于安全目的。当帧到达非可信端口时，网桥会先检查其源 MAC 与 IP 地址对是否与已存储的绑定匹配，然后再转发数据包。这可阻止来自非法 DHCP 服务器和伪造主机的流量，防止地址盗用，并且是 IP Source Guard 和 ARP inspection 的基础。

DHCPv4 snooping 绑定表内置于 `/interface/bridge/host` 表中，网桥从经过它的 DHCP 消息中获取 DHCP 信息。仅当启用 `arp-inspection` 或 `ip-source-guard` 时，网桥才会保留绑定表。仅启用 `dhcp-snooping` 时，网桥仍会丢弃从非信任端口收到的 DHCP 服务器消息，但不会创建任何 `dhcpv4-*` 条目。

:::danger
只要网桥接口配置发生变化（包括启用 `arp-inspection` 或 `ip-source-guard`），网桥就会清空 DHCP snooping 绑定表。此时，非信任端口上的 IPv4 和 ARP 流量会中断，直到客户端获取或续订 DHCP 租约。要更快地填充绑定表，可禁用再启用非信任的以太网接口，或重启交换机。
:::

[`dhcpv4-status`](./cli-reference/interface/bridge/host.md#dhcpv4-status) 列显示 DHCP 客户端的状态：`searching`、`requesting`、`bound`、`renewing`、`rebinding`、`expired` 或 `relay-agent`。仅当 DHCP 请求来自中继代理后方的 DHCP 客户端时，才会出现 `relay-agent` 状态。

`dhcpv4-ip` 列显示 DHCP 服务器分配的 IP 地址，`dhcpv4-server-id` 显示服务器 ID。`dhcpv4-expires-after` 显示当前 DHCP 服务器租约到期前的剩余时间。

在网桥上启用 VLAN filtering 后，主机的标识依据是其 MAC 地址和 VLAN ID 的组合，而非仅凭 MAC 地址。

WinBox 中的活动 DHCP 绑定表条目：

![FDB with DHCP binding table in Winbox](/img/a51a51d564206202.png)

控制台中的相同条目：

```ros
[admin@MikroTik] > /interface/bridge/host/print where dhcpv4-status
Flags: D - DYNAMIC
Columns: MAC-ADDRESS, ON-INTERFACE, BRIDGE, DHCPV4-IP, DHCPV4-SERVER-ID, DHCPV4-STATUS, DHCPV4-EXPIRES-AFTER
#   MAC-ADDRESS        ON-INTERFACE  BRIDGE   DHCPV4-IP       DHCPV4-SERVER-ID  DHCPV4-STATUS  DHCPV4-EXPIRES-AFTER
0 D 92:30:51:D4:54:EC  ether2        bridge1  192.168.99.110  192.168.99.3      bound          9m35s
```

### ARP 检测和 IP Source Guard {#arp-inspection-and-ip-source-guard}

ARP inspection 和 IP Source Guard 是二层安全功能，借助 DHCP snooping 绑定表防范地址欺骗。ARP inspection 依据绑定表检查 ARP 数据包，并丢弃不匹配的数据包。IP Source Guard 检查 IPv4 数据包的源 IP 地址，并丢弃入接口上没有绑定条目的数据包。在信任端口上，所有 ARP 数据包和 IP 流量均直接转发，不做检查。

首先，在网桥上启用 DHCP snooping，并将连接 DHCP 服务器的端口标记为信任：

```ros
/interface/bridge/set [find name="bridge1"] dhcp-snooping=yes
/interface/bridge/port/set [find interface=ether1] trusted=yes
```

启用 ARP inspection，并标记信任的 ARP 端口：

```ros
/interface/bridge/set [find name="bridge1"] arp-inspection=yes
/interface/bridge/port/set [find interface=ether1] trusted-arp=yes
```

启用 IP Source Guard：

```ros
/interface/bridge/set [find name="bridge1"] ip-source-guard=yes
```

如需让单个接入端口不受 IP Source Guard 限制，同时仍拒绝在该端口上收到的 DHCP 服务器报文，请设置 [`trusted-ipsg`](./cli-reference/interface/bridge/port.md#trusted-ipsg) 而非 `trusted`。除非同时设置 `trusted-arp`，否则 ARP inspection 仍适用于该端口：

```ros
/interface/bridge/port/set [find interface=ether5] trusted-ipsg=yes
```

:::warning
IP Source Guard 会阻止非信任端口上的 RouterOS MAC 访问功能。启用后，通过网桥的 MAC Telnet、MAC WinBox 和 MAC ping 将停止工作，因为这些功能的数据包携带源地址 `0.0.0.0`，与 DHCP snooping 绑定条目不匹配。
:::

打印网桥主机表，检查网桥是否学习到 DHCP 绑定：

```ros
/interface/bridge/host/print where dhcpv4-status
```

在 Marvell Prestera 交换芯片上，网桥通过交换规则应用这些功能。请在 `/interface/ethernet/switch/rule` 中检查动态规则：

```ros
[admin@MikroTik] > /interface/ethernet/switch/rule/print
Flags: D - DYNAMIC
0 D ;;; DHCP Snooping
    switch=switch1 mac-protocol=ip protocol=udp src-port=67-68 dst-port=67-68 copy-to-cpu=no redirect-to-cpu=yes mirror=no

1 D ;;; ARP Inspection
    switch=switch1 ports=ether2,ether3,ether4 mac-protocol=arp copy-to-cpu=no redirect-to-cpu=yes mirror=no

2 D ;;; IPSG (Pass Untrusted)
    switch=switch1 ports=ether2 src-mac-address=D6:3F:38:20:8D:2B/FF:FF:FF:FF:FF:FF mac-protocol=ip src-address=192.168.88.8/255.255.255.255 copy-to-cpu=no redirect-to-cpu=no mirror=no

3 D ;;; IPSG (Pass Untrusted)
    switch=switch1 ports=ether3 src-mac-address=6C:3B:6B:EB:76:AA/FF:FF:FF:FF:FF:FF mac-protocol=ip src-address=192.168.88.9/255.255.255.255 copy-to-cpu=no redirect-to-cpu=no mirror=no

4 D ;;; IPSG (Drop Untrusted)
    switch=switch1 ports=ether2,ether3,ether4 mac-protocol=ip copy-to-cpu=no redirect-to-cpu=no mirror=no new-dst-ports=""
```

网桥使用 `bridge` 和 `warning` 主题记录被丢弃的数据包：

```ros
[admin@MikroTik] > /log/print where message~"dropped"
 2026-12-18 09:26:00 bridge,warning ether2: dropped IP packet on untrusted port - MAC/IP does not match binding table entry (IP=192.168.99.55, MAC=92:30:51:d4:54:ec)
 2026-12-18 09:26:12 bridge,warning ether2: dropped ARP packet on untrusted port - unknown MAC/IP combination (src IP=192.168.99.55, MAC=92:30:51:d4:54:ec)
 2026-12-18 09:26:18 bridge,warning ether2: dropped ARP packet on untrusted port - unknown MAC/IP combination (src IP=192.168.99.55, MAC=92:30:51:d4:54:ec)
```

## DHCPv6 snooping / DHCPv6 Shield

DHCPv6 snooping 是一种二层安全功能，用于阻止未经授权的 DHCPv6 服务器向用户提供恶意信息。可以标记受信任的网桥端口（已知 DHCPv6 服务器位于这些端口之后，DHCPv6 报文会被转发）和不受信任的端口（通常为接入端口，在这些端口上收到的 DHCPv6 服务器报文会被丢弃）。在不受信任的端口上丢弃服务器报文即可实现 DHCPv6-Shield。通过网桥的 [`dhcpv6-snooping`](./cli-reference/interface/bridge.md#dhcpv6-snooping) 设置启用该功能，并使用 [`trusted-dhcpv6`](./cli-reference/interface/bridge/port.md#trusted-dhcpv6) 标记受信任端口。

DHCPv6 选项 18（Interface-Id）和选项 37（Remote-Id）是启用 DHCPv6 snooping 的设备所添加的附加信息，使 DHCPv6 服务器能够识别设备本身和 DHCPv6 客户端。使用 [`dhcpv6-agent-circuit-id`](./cli-reference/interface/bridge.md#dhcpv6-agent-circuit-id) 和 [`dhcpv6-agent-remote-id`](./cli-reference/interface/bridge.md#dhcpv6-agent-remote-id) 进行设置。

这些选项为 IPv6 提供了更细粒度、更灵活的 DHCPv6 中继代理处理机制。它们与 IPv4 中的选项 82 作用相同：选项 18 是电路 ID（客户端的端口和 VLAN），选项 37 是远程 ID（中继代理或交换机本身）。

- 选项 18：标识接收到客户端报文的接口（端口）。服务器由此可知请求来自何处，从而应用正确的策略。
- 选项 37：标识中继代理（交换机或路由器）本身。它包含唯一标识符，例如 DHCP 唯一标识符（DUID），用于告知服务器网络中的哪台设备正在与其通信。

## RA Guard

RA guard 会丢弃从尚未标记为信任的网桥端口到达的、携带路由器通告（RA）消息的 IPv6 数据包。它可保护网络免受恶意 RA 攻击和意外错误配置的影响。启用 RA guard（[`ra-guard`](./cli-reference/interface/bridge.md#ra-guard)）后，每个网桥端口对 RA 而言要么是信任的，要么是不信任的（[`trusted-ra`](./cli-reference/interface/bridge/port.md#trusted-ra)）。默认情况下，所有网桥端口均为不信任状态。

在此示例中，网关路由器连接到接入交换机的 ether1，主机连接到 ether2-ether4。仅 ether1 受信任。如果 ether4 上的恶意路由器或攻击者发送 RA，交换机会丢弃这些 RA，主机则仍将网关路由器作为其 IPv6 网关：

```mermaid
graph TB
    gw["<b>Gateway router</b><br />sends the valid RAs"] ---|"ether1, trusted-ra=yes<br />RAs are forwarded"| sw["<b>Access switch</b><br />bridge1 with ra-guard=yes"]
    sw ---|"ether2, untrusted"| h1["Host PC 1"]
    sw ---|"ether3, untrusted"| h2["Host PC 2"]
    sw ---|"ether4, untrusted<br />RAs are dropped"| rogue["Rogue router<br />sends RAs"]
```

在网桥上启用 RA guard，并将通往网关路由器的上行链路端口标记为受信任：

```ros
/interface/bridge/add name=bridge1 ra-guard=yes
/interface/bridge/port/add bridge=bridge1 interface=ether1 \
    trusted-ra=yes
/interface/bridge/port/add bridge=bridge1 interface=ether2
/interface/bridge/port/add bridge=bridge1 interface=ether3
/interface/bridge/port/add bridge=bridge1 interface=ether4
```

### 为什么需要 RA guard {#why-ra-guard-is-needed}

在 IPv6 中，设备通过 ICMPv6 消息进行自我配置。

路由器发送路由器通告（ICMPv6 类型 134），告知主机：“我是网关，这是你的网络前缀。”

如果某人误将消费级路由器（例如家用 Wi-Fi 路由器）连接到接入端口，或者攻击者在某个端口上启动恶意的 RA 工具，该设备就会开始发送 RA。

网络中的其他主机会根据该恶意设备配置自己的 IPv6 地址，并将其用作默认网关。结果便是中间人攻击或完全的服务拒绝。

### 受信任端口和不受信任端口 {#trusted-and-untrusted-ports}

RA guard 的工作原理与 IPv4 中的 DHCP snooping 相同。它在二层交换网络中建立安全边界：将每个交换机端口归入以下两种角色之一：

- 受信任端口：连接到合法、已授权的 IPv6 路由器。这些端口可以发送 RA 数据包。
- 不受信任端口：连接到终端主机。来自这些端口的 RA 数据包会被阻止。

### 数据包解析过程 {#packet-parsing-process}

在未启用 RA 信任的端口上，RA guard 解析器会遍历 IPv6 扩展首部链，直到遇到不是扩展首部的首部。以下规则决定数据包的处理结果：

- 传输层首部：当解析器发现有效的传输层首部（例如 TCP、UDP、ESP、RSVP，或封装的 IPv4 或 IPv6 首部）时，解析停止，数据包被转发（受常规网桥检查约束）。
- 丢弃条件：满足以下任一条件时，数据包被丢弃：
  1. 不包含传输层首部。
  2. 链中最后一个扩展首部的 Next Header 字段不是 NO\_NEXT\_HEADER (59)。
  3. 是类型为 134 的 ICMPv6 消息。
- 分片：这些规则仅适用于分片的 IPv6 数据包的第一个分片。后续分片无论包含什么内容都会被网桥转发，因为它们不携带识别 RA 所需的协议首部。

## 网桥防火墙 {#bridge-firewall}

网桥防火墙对数据包进行过滤，从而管理进入、离开和经过网桥的数据流。

[数据包流向图](./firewall-and-quality-of-service/packet-flow-in-routeros.md)展示了路由器处理数据包的过程。网桥端口之间的流量只经过网桥防火墙，不经过 IP/IPv6 防火墙。如需同时用 `/ip/firewall/filter` 规则过滤这些流量，请在 `/interface/bridge/settings` 中设置 `use-ip-firewall=yes`（参阅“网桥设置”）。由交换芯片在硬件层面转发的数据包永远不会到达 CPU，因此两个防火墙都无法看到它们（参阅“网桥硬件卸载”）。

网桥防火墙有两个表：

- **filter**：网桥数据包过滤器，包含三个内置链：
  - **input**：过滤发往网桥的数据包，包括被路由的数据包，因为它们同样以网桥的 MAC 地址为目的地址。
  - **output**：过滤来自网桥的数据包，包括被路由的数据包。
  - **forward**：过滤在同一网桥各端口之间桥接的数据包。该链不适用于经路由器路由的数据包。
- **nat**：网桥网络地址转换会更改经过网桥的数据包的源 MAC 地址或目的 MAC 地址。它包含两个内置链：
  - **srcnat**：将主机或网络隐藏在不同的 MAC 地址之后。该链适用于经桥接接口离开路由器的数据包。
  - **dstnat**：将数据包重定向到其他目的地。

网桥防火墙（filter 和 NAT）可以设置数据包标记。这些标记与 `/ip/firewall/mangle` 中的标记相同，因此网桥防火墙设置的数据包标记可在 IP 防火墙中使用，反之亦然。

部分匹配器仅对特定数据包有效：

- STP 匹配器仅在目标 MAC 地址为 `01:80:C2:00:00:00/FF:FF:FF:FF:FF:FF`（网桥组地址）且启用了 STP 时有效。
- ARP 匹配器仅在 `mac-protocol` 为 `arp` 或 `rarp` 时有效。
- VLAN 匹配器仅对 `0x8100` 和 `0x88a8` 以太网协议有效。
- IP 和 IPv6 匹配器仅在 `mac-protocol` 为 `ip` 或 `ipv6` 时有效。
- 802.3 匹配器仅在帧符合 IEEE 802.2 和 IEEE 802.3 标准时才会检查，对其他数据包则忽略。

### 网桥数据包过滤器 {#bridge-packet-filter}

[bridge filter](./cli-reference/interface/bridge/filter.md) 菜单包含网桥过滤规则及其匹配条件和动作。

### 网桥 NAT {#bridge-nat}

[bridge NAT](./cli-reference/interface/bridge/nat.md) 菜单包含网桥 NAT 规则及其匹配条件和动作。

## 另请参阅 {#see-also}

- [CRS1xx/2xx series switches](./bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples.md)
- [Marvell Prestera 交换芯片功能](./bridging-and-switching/marvell-prestera-switch-chip-features.md)
- [交换芯片功能](./bridging-and-switching/switch-chip-features.md)
- [MTU on RouterBOARD](./hardware/mtu-in-routeros.md)
- [第 2 层配置错误](./bridging-and-switching/user-guides/layer2-misconfiguration.md)
- [网桥 VLAN 表](./bridging-and-switching/user-guides/bridge-vlan-table.md)
