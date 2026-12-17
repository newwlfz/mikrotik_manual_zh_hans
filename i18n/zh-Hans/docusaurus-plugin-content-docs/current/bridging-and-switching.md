---
sidebar_key: "bridging-and-switching"
title: "Bridging and Switching"
tags:
  - 'bridging'
  - 'stp'
  - 'arp'
source: https://manual.mikrotik.com/docs/bridging-and-switching
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T17:41:13.860Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

---

![Station A on LAN 1 and Station B on LAN 2, joined by a bridge device whose bridge connects MAC 1 and MAC 2 below the IP layer](/img/341670d0f71b9c56.webp)

类以太网网络（Ethernet、Ethernet over IP、IEEE 802.11（ap-bridge 或 bridge 模式）、WDS、VLAN）可以使用 MAC 网桥连接在一起。网桥功能允许将连接到不同 LAN 的主机互连（使用 EoIP 时，如果地理上分散的网络之间存在任何类型的 IP 网络互连，也可以对这些网络进行桥接），如同它们连接在同一个 LAN 上。由于网桥是透明的，因此不会出现在 traceroute 列表中；如果这些 LAN 已桥接，任何工具都无法区分位于一个 LAN 中的主机与位于另一个 LAN 中的主机。但是，取决于 LAN 的互连方式，主机之间的延迟和数据速率可能会有所不同。

在复杂拓扑中，可能会出现网络环路（有意或无意）。如果不进行任何特殊处理，环路将阻止网络正常运行，因为它们会导致雪崩式数据包倍增。每个网桥都会运行一种算法，用于计算如何防止环路。(R/M)STP 允许网桥相互通信，从而协商出无环拓扑。所有其他原本会形成环路的备用连接都处于待命状态，这样一旦主连接发生故障，另一条连接就可以接替它。该算法定期交换配置消息（BPDUs - Bridge Protocol Data Unit），从而使所有网桥都获得有关网络拓扑变化的最新信息。(R/M)STP 会选择根网桥，根网桥负责网络重新配置，例如在其他网桥上阻塞和打开端口。根网桥是网桥 ID 最低的网桥。

## 网桥接口设置 {#bridge-interface-setup}

---

要将多个网络合并到一个网桥中，应先创建网桥接口。随后，应将所有需要的接口设置为其端口。默认情况下，网桥 MAC 地址会根据网桥端口配置自动选择。为避免不必要的 MAC 地址变更，建议禁用 [`auto-mac`](/docs/cli-reference/interface/bridge#auto-mac)，并通过 [`admin-mac`](/docs/cli-reference/interface/bridge#admin-mac) 手动指定 MAC 地址。

:::warning

更改某些属性会重启网桥生成树，因此非边缘端口可能会被阻塞一段时间，直到拓扑重新计算完成，在此期间数据包会被丢弃。在生产网络中请考虑这一点。此类属性包括 [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering)、[`protocol-mode`](/docs/cli-reference/interface/bridge#protocol-mode)、[`igmp-snooping`](/docs/cli-reference/interface/bridge#igmp-snooping)、[`fast-forward`](/docs/cli-reference/interface/bridge#fast-forward) 等。
:::

### 示例 {#example}

以下示例演示如何创建并验证用于简单二层交换的基本网桥接口。该配置会创建一个网桥，将多个以太网端口组合成单个交换网段。

```ros
/interface bridge
add name=bridge1
/interface bridge port
add bridge=bridge1 interface=sfp-sfpplus1
add bridge=bridge1 interface=sfp-sfpplus2
add bridge=bridge1 interface=sfp-sfpplus3
add bridge=bridge1 interface=sfp-sfpplus4
[admin@MikroTik] > interface bridge print 
Flags: R - RUNNING
0 R name="bridge1" mtu=auto actual-mtu=1500 l2mtu=1584 arp=enabled
    arp-timeout=auto mac-address=DC:2C:6E:8C:D2:C3 protocol-mode=rstp
    fast-forward=yes igmp-snooping=no auto-mac=yes ageing-time=5m
    priority=0x8000 max-message-age=20s forward-delay=15s transmit-hold-count=6
    vlan-filtering=no dhcp-snooping=no dhcpv6-snooping=no ra-guard=no
    port-cost-mode=long max-learned-entries=auto mlag-peer-port=none
    mlag-priority=128 mlag-heartbeat=5s mlag-init-delay=1m
    mlag-lacp-fallback=no current-mac=DC:2C:6E:8C:D2:C3 current-mac-src=3
```

### 网桥监控 {#bridge-monitoring}

要监控网桥接口的当前状态，请使用 [`monitor`](/docs/docs/cli-reference/interface/bridge/monitor) 命令。

```ros
[admin@MikroTik] /interface/bridge/monitor bridge1
                  state: enabled                 
    current-mac-address: DC:2C:6E:8C:D2:C3       
              bridge-id: 0x8000.DC:2C:6E:8C:D2:C3
            root-bridge: no                      
         root-bridge-id: 0x1000.08:55:31:A5:9D:49
         root-path-cost: 2000                    
              root-port: sfp-sfpplus1            
             port-count: 4                       
  designated-port-count: 3                       
       topology-changes: 7                       
   last-topology-change: 5h43m12s                
                max-age: 20s                     
             hello-time: 2s                      
          forward-delay: 15s                     
           fast-forward: no                      
```

## Spanning Tree Protocol

---

RouterOS 网桥接口能够运行 Spanning Tree Protocol，以确保拓扑无环且具备冗余性。对于仅有 2 台网桥的小型网络，STP 带来的好处不多；但对于较大的网络，正确配置 STP 至关重要，将 STP 相关值保留为默认值，即使只有一台网桥发生故障，也可能导致网络完全不可达。要实现正确的无环且冗余拓扑，必须正确设置网桥优先级、端口路径开销和端口优先级。

:::warning
网桥优先级接受 0 到 65535 之间的任意值，但 IEEE 802.1W 标准要求该值以 4096 为步长。配置为其他值时，RouterOS 会按输入值存储，但忽略最低 12 位，因此实际通告的优先级会向下取整到最接近的 4096 的倍数。例如，`1234` 通告为 `0`，`65535` 通告为 `0xF000`。为避免不兼容或具误导性的值，仅使用 0（`0x0000`）、4096（`0x1000`）、8192（`0x2000`）……61440（`0xF000`）。
:::

STP 有多个变体；目前 RouterOS 支持 STP、RSTP 和 MSTP。可根据需要选用其中一种；部分设备能够通过硬件卸载运行其中某些协议；有关哪些设备支持该功能的详细信息，请参阅“硬件卸载”章节。STP 被认为已经过时且速度较慢；在所有网络拓扑中，它几乎已完全被 RSTP 取代，而 RSTP 与 STP 向后兼容。对于依赖 VLAN 的网络拓扑，建议使用 MSTP，因为它是 VLAN 感知协议，并且能够按 VLAN 组进行负载均衡。设计启用 STP 的网络时需要考虑诸多因素，更详细的案例研究请参阅 [Spanning Tree Protocol](/docs/bridging-and-switching/user-guides/spanning-tree-protocol) 一文。在 RouterOS 中，`protocol-mode` 属性控制所使用的 STP 变体。

:::info
RouterOS 的网桥不支持 PVST 及其变体。PVST BPDU（MAC 目的地址为 01:00:0C:CC:CC:CD）会被 RouterOS 网桥视为典型的组播数据包。简单来说，它们会经过 RouterOS 网桥/交换机的转发逻辑，并可能被加上标记（tagged）或不加标记（untagged）。
:::

:::info
根据 IEEE 802.1ad 标准，符合 IEEE 802.1Q 的网桥所发送的 BPDU 与 IEEE 802.1ad 网桥不兼容。这意味着，在同一个 Layer2 域内的所有网桥上都应使用相同的网桥 VLAN 协议；否则，(R/M)STP 将无法正常工作。
:::

### Per-port STP

在某些情况下，您可能需要限制单个端口或多个端口上的 STP 功能。下面给出了不同使用场景的示例。

:::warning
更改默认的 (R/M)STP 功能时请务必小心；确保已了解 STP 和 BPDU 的工作原理。配置不当的 (R/M)STP 可能导致意外行为。
:::

#### 创建边缘端口并启用 BPDU Guard {#create-edge-ports-and-enable-bpdu-guard}

边缘端口连接不参与 STP 的终端设备，例如工作站或路由器。设置 `edge=yes` 后，端口可跳过 STP 的 listening 和 learning 状态，并直接进入 forwarding 状态。为保护网络免受连接到边缘端口的未经授权的网桥或交换机的影响，还应启用 `bpdu-guard=yes`。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 edge=yes bpdu-guard=yes
add bridge=bridge1 interface=ether2
```

当受保护端口收到 BPDU 时，网桥端口变为 inactive 状态，并添加以下日志条目：

```text
2026-09-21 13:46:30 bridge,stp,warning bpdu-guard disabling ether1 due to received bpdu
```

该端口保持 inactive 状态，直至手动重新启用。打印网桥端口表，以查看 `I`（inactive）标志和 BPDU Guard 说明性注释：

```ros
[admin@MikroTik] /interface/bridge/port/print
Flags: I - INACTIVE; H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, TRUSTED-ARP, FAST-LEAVE, BPDU-GUARD, EDGE, POINT-TO-POINT, PVID, FRAME-TYPES
#    INTERFACE  BRIDGE   HW   HORIZON  TRUSTED  TRUSTED-RA  TRUSTED-DHCPV6  TRUSTED-ARP  FAST-LEAVE  BPDU-GUARD  EDGE  POINT-TO-POINT  PVID  FRAME-TYPES
;;; BPDU guard changed port role to disabled due to received BPDU frame, manual bridge port re-enable is required
0 IH ether1     bridge1  yes  none     no       no          no              no           no          yes         yes   auto               1  admit-all
1  H ether2     bridge1  yes  none     no       no          no              no           no          no          auto  auto               1  admit-all
```

先移除未授权的网桥，或更正 BPDU 源。端口重新启用后，inactive 标志和 BPDU Guard 注释将被清除：

```ros
[admin@MikroTik] /interface/bridge/port/disable [find interface=ether1]
[admin@MikroTik] /interface/bridge/port/enable [find interface=ether1]
[admin@MikroTik] /interface/bridge/port/print
Flags: H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, TRUSTED-ARP, FAST-LEAVE, BPDU-GUARD, EDGE, POINT-TO-POINT, PVID, FRAME-TYPES
#   INTERFACE  BRIDGE   HW   HORIZON  TRUSTED  TRUSTED-RA  TRUSTED-DHCPV6  TRUSTED-ARP  FAST-LEAVE  BPDU-GUARD  EDGE  POINT-TO-POINT  PVID  FRAME-TYPES
0 H ether1     bridge1  yes  none     no       no          no              no           no          yes         yes   auto               1  admit-all
1 H ether2     bridge1  yes  none     no       no          no              no           no          no          auto  auto               1  admit-all
```

#### Enable Root Guard

Root Guard 是一种生成树安全功能，可防止端口成为根端口，从而保护活动生成树拓扑不受外部网桥影响。在本示例中，**ether1** 配置了 `restricted-role=yes`。无论该端口的最佳生成树优先级向量如何，此设置都会阻止它成为 CIST 或任何 MSTI 的根端口。此类端口将被选为 Alternate Port（处于 discarding 状态），并且只要持续收到更优的 BPDU，就会保持该状态。当它不再检测到更优的根路径时，将自动转换为 forwarding 状态。网络管理员可以启用此设置，以防止外部网桥影响活动生成树。

```ros
/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether1 restricted-role=yes
add bridge=bridge1 interface=ether2
[admin@MikroTik] /interface/bridge/port/monitor [find]
                  interface: ether1                   ether2            
                     status: in-bridge                in-bridge          
                    port-id: 0x80.1                   0x80.2            
                       role: alternate-port           designated-port
                  edge-port: no                       yes           
        edge-port-discovery: yes                      yes            
        point-to-point-port: yes                      yes            
               external-fdb: no                       no             
               sending-rstp: yes                      yes            
                   learning: no                       yes            
                 forwarding: no                       yes            
           actual-path-cost: 2000                     2000           
    internal-root-path-cost: 2000                                    
       designated-bridge-id: 0x7000.64:D1:54:C7:3A:6E                
   designated-internal-cost: 0                        0              
         designated-port-id: 0x80.1                   0x80.2         
  designated-remaining-hops: 20                       20             
                 tx-rx-bpdu: 2/363                    4/1049         
        discard-transitions: 0                        0              
        forward-transitions: 0                        0              
                   tx-rx-tc: 0/2                      2/4            
           topology-changes: 0                        1              
       last-topology-change:                          34m53s         
                 host-moves: 0                        0              
           multicast-router: no                       yes            
           hw-offload-group: switch1                  switch1        
          declared-vlan-ids:                          
        registered-vlan-ids:                          
```

## 网桥设置 {#bridge-settings}

---

在网桥设置菜单中，可以控制所有网桥接口的某些功能，并监控全局网桥计数器。

:::warning
如果要为网桥转发的流量指定 Simple Queues 或全局 Queue Trees，则需要启用 [`use-ip-firewall`](/docs/cli-reference/interface/bridge/settings#use-ip-firewall) 属性。不使用该属性时，网桥流量将永远无法到达 postrouting 链。Simple Queues 和全局 Queue Trees 均在 postrouting 链中生效。要为网桥中的 VLAN 或 PPPoE 流量指定 Simple Queues 或全局 Queue Trees，还应启用相应属性。
:::

## 端口设置 {#port-settings}

---

Port 子菜单用于通过 [`interface`](/docs/cli-reference/interface/bridge/port#interface)、[`bridge`](/docs/cli-reference/interface/bridge/port#bridge)、[`pvid`](/docs/cli-reference/interface/bridge/port#pvid)、[`priority`](/docs/cli-reference/interface/bridge/port#priority) 和 [`path-cost`](/docs/cli-reference/interface/bridge/port#path-cost) 设置，将接口添加到特定网桥中。

:::info
RouterOS 每个网桥最多可处理 1024 个桥接接口；该上限是固定的，无法修改。如果尝试将更多接口添加为网桥端口，可能会导致不可预测的行为。
:::

### 示例 {#example-1}

此示例演示如何将以太网端口添加到现有网桥接口，以创建简单的二层交换配置。将 **ether1** 和 **ether2** 添加到 **bridge1** 后，这些物理端口便成为同一交换网段的一部分，连接到任一端口的设备可以像在同一 LAN 中一样相互通信。

首先，将各端口添加到网桥接口：

```ros
/interface bridge port
add bridge=bridge1 interface=ether1
add bridge=bridge1 interface=ether2
```

通过显示网桥端口表来验证配置：

```ros
[admin@MikroTik] /interface/bridge/port/print
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE       BRIDGE       HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0     ether1          bridge1      yes  100     0x80         10                 10       none
 1     ether2          bridge1      yes  200     0x80         10                 10       none
```

输出结果确认两个端口现已桥接在一起。**H** 标志表示硬件卸载已启用，即由交换芯片负责转发数据包，以获得最佳性能。每个端口的默认 PVID（端口 VLAN ID）分别为 100 和 200，且均使用标准 STP 优先级 0x80。

### 接口列表 {#interface-lists}

接口列表可以作为网桥端口添加并进行排序。接口列表通过将多个接口分组，简化防火墙规则的配置。以下示例演示如何将接口列表添加到网桥：

```ros
/interface/list
add name=LAN1
add name=LAN2
/interface/list/member
add interface=ether1 list=LAN1
add interface=ether2 list=LAN1
add interface=ether3 list=LAN2
add interface=ether4 list=LAN2
/interface/bridge/port
add bridge=bridge1 interface=LAN1
add bridge=bridge1 interface=LAN2
```

将接口列表添加到网桥后，列表中的各个端口会显示为动态端口条目：

```ros
[admin@MikroTik] /interface/bridge/port> pr
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE       BRIDGE       HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0     LAN1            bridge1      yes    1     0x80         10                 10       none
 1  D  ether1          bridge1      yes    1     0x80         10                 10       none
 2  D  ether2          bridge1      yes    1     0x80         10                 10       none
 3     LAN2            bridge1      yes    1     0x80         10                 10       none
 4  D  ether3          bridge1      yes    1     0x80         10                 10       none
 5  D  ether4          bridge1      yes    1     0x80         10                 10       none
```

可以使用 `move` 命令重新排列接口列表的显示顺序。第二个参数指定所选接口列表应放置在其之前的位置。以下示例演示如何对接口列表进行排序：

```ros
/interface bridge port move 3 0
[admin@MikroTik] > /interface/bridge/port/print
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload 
 #     INTERFACE       BRIDGE       HW  PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
 0     LAN2            bridge1      yes    1     0x80         10                 10       none
 1  D  ether3          bridge1      yes    1     0x80         10                 10       none
 2  D  ether4          bridge1      yes    1     0x80         10                 10       none
 3     LAN1            bridge1      yes    1     0x80         10                 10       none
 4  D  ether1          bridge1      yes    1     0x80         10                 10       none
 5  D  ether2          bridge1      yes    1     0x80         10                 10       none
```

:::warning
使用 `move` 命令时，第二个参数表示“before id”位置，它决定了所选接口列表将被移动到何处。如果将第一个接口列表移动到第二个接口列表的位置，该命令不会产生任何效果，因为第一个列表本来就已经位于第二个列表之前。
:::

### VLAN 表中的接口列表 {#interface-lists-in-vlan-table}

界面列表可用于网桥 VLAN 表中的 [`tagged`](/docs/cli-reference/interface/bridge/vlan#tagged) 和 [`untagged`](/docs/cli-reference/interface/bridge/vlan#untagged) 属性。这样可以灵活地为端口分配 VLAN：只需修改界面列表成员，无需逐一更新每个网桥 VLAN 条目。

如果为 [`tagged`](/docs/cli-reference/interface/bridge/vlan#tagged) 和 [`untagged`](/docs/cli-reference/interface/bridge/vlan#untagged) 设置指定了不同的接口列表，且接口成员之间存在重叠，则 [`untagged`](/docs/cli-reference/interface/bridge/vlan#untagged) 列表优先。可使用 `print` 命令，通过 [`current-tagged`](/docs/cli-reference/interface/bridge/vlan#current-tagged) 和 [`current-untagged`](/docs/cli-reference/interface/bridge/vlan#current-untagged) 属性查看当前接口配置。

以下示例演示如何将新接口添加到现有接口列表，从而自动更新网桥端口和 VLAN 表，而无需直接修改这些菜单中的设置：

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
add bridge=bridge1 frame-types=admit-only-untagged-and-priority-tagged interface=vlan10_untagged pvid=10
add bridge=bridge1 frame-types=admit-only-untagged-and-priority-tagged interface=vlan20_untagged pvid=20
add bridge=bridge1 frame-types=admit-only-vlan-tagged interface=vlan_tagged
/interface/bridge/vlan
add bridge=bridge1 tagged=vlan_tagged vlan-ids=10
add bridge=bridge1 tagged=vlan_tagged vlan-ids=20

[admin@MikroTik] /interface/bridge/port/print 
Flags: D - DYNAMIC; H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, HORIZON
#    INTERFACE        BRIDGE   HW   PVID  PRIORITY  HORIZON
0    vlan10_untagged  bridge1  yes    10  0x80      none   
1 DH ether2           bridge1  yes    10  0x80      none   
2 DH ether3           bridge1  yes    10  0x80      none   
3    vlan20_untagged  bridge1  yes    20  0x80      none   
4 DH ether4           bridge1  yes    20  0x80      none   
5    vlan_tagged      bridge1  yes     1  0x80      none   
6 DH sfp-sfpplus1     bridge1  yes     1  0x80      none   

[admin@MikroTik] /interface/bridge/vlan/print
Flags: D - DYNAMIC
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
#   BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; added by pvid
0 D bridge1        10                  ether2          
                                       ether3          
;;; added by pvid
1 D bridge1        20                  ether4          
2   bridge1        10  sfp-sfpplus1                    
3   bridge1        20  sfp-sfpplus1                 

# make necessary changes to interface list members:
/interface/list/member/add list=vlan20_untagged interface=ether5
/interface/list/member/add list=vlan_tagged interface=sfp-sfpplus2 

# verify changes in bridge port and vlan menus:
[admin@MikroTik] > /interface/bridge/port/print 
Flags: D - DYNAMIC; H - HW-OFFLOAD
Columns: INTERFACE, BRIDGE, HW, PVID, PRIORITY, HORIZON
#    INTERFACE        BRIDGE   HW   PVID  PRIORITY  HORIZON
0    vlan10_untagged  bridge1  yes    10  0x80      none   
1 DH ether2           bridge1  yes    10  0x80      none   
2 DH ether3           bridge1  yes    10  0x80      none   
3    vlan20_untagged  bridge1  yes    20  0x80      none   
4 DH ether4           bridge1  yes    20  0x80      none   
5 DH ether5           bridge1  yes    20  0x80      none   
6    vlan_tagged      bridge1  yes     1  0x80      none   
7 DH sfp-sfpplus1     bridge1  yes     1  0x80      none   
8 DH sfp-sfpplus2     bridge1  yes     1  0x80      none   

[admin@MikroTik] > /interface/bridge/vlan/print 
Flags: D - DYNAMIC
Columns: BRIDGE, VLAN-IDS, CURRENT-TAGGED, CURRENT-UNTAGGED
#   BRIDGE   VLAN-IDS  CURRENT-TAGGED  CURRENT-UNTAGGED
;;; added by pvid
0 D bridge1        10                  ether2          
                                       ether3          
;;; added by pvid
1 D bridge1        20                  ether4          
                                       ether5          
2   bridge1        10  sfp-sfpplus1                    
                       sfp-sfpplus2                    
3   bridge1        20  sfp-sfpplus1                    
                       sfp-sfpplus2                    
```

### 网桥端口监控 {#bridge-port-monitoring}

要监控网桥端口的当前状态，请使用 [`monitor`](/docs/docs/cli-reference/interface/bridge/port/monitor) 命令。

输出会报告端口的 [`status`](/docs/docs/cli-reference/interface/bridge/port/monitor#status)、[`role`](/docs/docs/cli-reference/interface/bridge/port/monitor#role)、[`edge-port`](/docs/docs/cli-reference/interface/bridge/port/monitor#edge-port)、[`forwarding`](/docs/docs/cli-reference/interface/bridge/port/monitor#forwarding)、[`actual-path-cost`](/docs/docs/cli-reference/interface/bridge/port/monitor#actual-path-cost) 和 [`topology-changes`](/docs/docs/cli-reference/interface/bridge/port/monitor#topology-changes)。

```ros
[admin@MikroTik] /interface/bridge/port/monitor [find interface=ether1] 
                  interface: ether1                  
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
    internal-root-path-cost: 20000                   
       designated-bridge-id: 0x1000.2C:C8:1B:FF:92:F4
   designated-internal-cost: 0                       
         designated-port-id: 0x80.1                  
  designated-remaining-hops: 20                      
                 tx-rx-bpdu: 3/63                    
        discard-transitions: 0                       
        forward-transitions: 1                       
                   tx-rx-tc: 2/0                     
           topology-changes: 1                       
       last-topology-change: 2m5s                    
                 host-moves: 1                       
           multicast-router: no                      
           hw-offload-group: switch1                 
          declared-vlan-ids: 1                       
        registered-vlan-ids: 1                       
```

## 主机表 {#hosts-table}

---

hosts 表显示已在网桥接口上学习到的 MAC 地址。每个条目显示 [`mac-address`](/docs/cli-reference/interface/bridge/host#mac-address)、[`vid`](/docs/cli-reference/interface/bridge/host#vid)、学习到该地址的 [`on-interface`](/docs/cli-reference/interface/bridge/host#on-interface) 以及所属的 [`bridge`](/docs/cli-reference/interface/bridge/host#bridge)。该表还显示各种标志，提供有关每个 host 条目的附加信息。通过 `/interface/bridge/host` 子菜单访问 hosts 表。

### 监控 {#monitoring}

要查看活动主机表，请使用 `print` 命令。该表显示已在网桥接口上学习到的所有 MAC 地址，以及标志指示和连接详情。

```ros
[admin@MikroTik] /interface/bridge/host/print
Flags: X - disabled, I - invalid, D - dynamic, L - local, E - external 
 #       MAC-ADDRESS        VID ON-INTERFACE            BRIDGE
0   D   B8:69:F4:C9:EE:D7      ether1                  bridge1
1   D   B8:69:F4:C9:EE:D8      ether2                  bridge1
2   DL  CC:2D:E0:E4:B3:38      bridge1                 bridge1
3   DL  CC:2D:E0:E4:B3:39      ether2                  bridge1
4   DE  AA:BB:CC:00:00:09      ether2                  bridge1
```

输出如下：

- **D** 标志：动态学习的 MAC 地址
- **DL** 标志：本地接口 MAC 地址（网桥本身及其各端口接口）
- **DE** 标志：动态学习且同时从外部表（例如交换机芯片或 Wireless 注册表）学习到的 MAC 地址
- **VID**：与主机条目关联的 VLAN ID
- **ON-INTERFACE**：学习到该主机的网桥端口
- **BRIDGE**：该主机所属的网桥接口

### 静态条目 {#static-entries}

网桥主机表支持配置静态 MAC 地址条目。静态条目主要用于两种场景：将特定流量引导至指定端口，以及禁用动态 MAC 学习、仅依赖预配置的静态条目来保障设备资源。

静态条目会设置 [`mac-address`](/docs/cli-reference/interface/bridge/host#mac-address)、固定到的 [`interface`](/docs/cli-reference/interface/bridge/host#interface) 以及适用的 [`vid`](/docs/cli-reference/interface/bridge/host#vid)。

**示例：** 要将目标 MAC 地址为 **4C:5E:0C:4D:12:43** 的全部流量仅通过 **ether2** 转发，请使用以下命令：

```ros
/interface/bridge/host
add bridge=bridge1 interface=ether2 mac-address=4C:5E:0C:4D:12:43
```

## 组播表 {#multicast-table}

---

组播表显示通过 IGMP/MLD 监听学习到的组播组成员信息。在网桥上启用 IGMP/MLD 监听后，设备会主动监视 IGMP/MLD 网络通信，以构建由活动组播组及其订阅端口成员组成的组播数据库（MDB）。随后，网桥利用这些信息，将组播流量智能地仅转发到连接了感兴趣接收设备的端口，而不是把组播流量泛洪到所有端口。

请注意，发往链路本地组播组 224.0.0.0/24 和 ff02::1 的数据包是该行为的例外——这些地址始终无限制地泛洪到所有端口和 VLAN，因为它们用于网络协议操作。

要查看当前多播数据库条目表，请在 multicast database 子菜单中执行 `print` 命令。

```ros
[admin@MikroTik] /interface/bridge/mdb/print 
Flags: D - DYNAMIC
Columns: GROUP, VID, ON-PORTS, BRIDGE
 #   GROUP              VID  ON-PORTS  BRIDGE 
 0 D ff02::2              1  bridge1   bridge1
 1 D ff02::6a             1  bridge1   bridge1
 2 D ff02::1:ff00:0       1  bridge1   bridge1
 3 D ff02::1:ff01:6a43    1  bridge1   bridge1
 4 D 229.1.1.1           10  ether2    bridge1
 5 D 229.2.2.2           10  ether3    bridge1
                             ether2           
 6 D ff02::2             10  ether5    bridge1
                             ether3           
                             ether2           
                             ether4           
```

### 静态条目 {#static-entries-1}

可以为 IPv4 和 IPv6 组播组创建静态 MDB 表项。

例如，要在 VLAN 10 的端口 ether2 和 ether3 上为组播组 229.10.10.10 创建静态 MDB 条目，请使用以下命令：

```ros
/interface/bridge/mdb
add bridge=bridge1 group=229.10.10.10 interface=ether2,ether3 vid=10
```

使用 `print` 命令验证结果：

```ros
[admin@MikroTik] > /interface/bridge/mdb/print where group=229.10.10.10
Columns: GROUP, VID, ON-PORTS, BRIDGE
 # GROUP         VID  ON-PORTS  BRIDGE 
12 229.10.10.10   10  ether2    bridge1
                      ether3   
```

如果某个 IPv6 组播组不需要被侦听，并且希望将其泛洪到所有端口和 VLAN，则可以在所有 VLAN 和端口（包括网桥接口本身）上创建静态 MDB 条目。使用以下命令为组播组 ff02::2 在所有 VLAN 和端口上创建静态 MDB 条目（请根据实际环境修改 `ports` 设置）：

```ros
/interface/bridge/mdb
add bridge=bridge1 group=ff02::2 interface=bridge1,ether2,ether3,ether4,ether5

[admin@MikroTik] > /interface/bridge/mdb/print where group=ff02::2
Flags: D - DYNAMIC
Columns: GROUP, VID, ON-PORTS, BRIDGE
 #   GROUP    VID  ON-PORTS  BRIDGE 
 0   ff02::2                 bridge1
15 D ff02::2    1  bridge1   bridge1
16 D ff02::2   10  bridge1   bridge1
                   ether2           
                   ether3           
                   ether4           
                   ether5           
17 D ff02::2   20  bridge1   bridge1
                   ether2           
                   ether3           
18 D ff02::2   30  bridge1   bridge1
                   ether2           
                   ether3     
```

## 网桥硬件卸载 {#bridge-hardware-offloading}

---

如果设备带有内置交换芯片，就可以将多个端口组合在一起进行交换。网桥是一种会消耗 CPU 资源的软件功能，而网桥硬件卸载允许使用内置交换芯片以线速转发数据包。配置正确时，这有助于实现更高的吞吐量。

![RouterBOARD with ether1-ether5 connected to the switch logic, and routing, bridging, firewall and QoS in the CPU above it](/img/8d426fcfc1794e99.webp)

从某个端口接收到的数据包总是先经过交换逻辑。交换逻辑决定数据包应发往哪些端口，通常依据目的 MAC 地址。硬件转发的数据包在 RouterOS 中不可见（只有统计信息会显示数据包已通过）。这是因为数据包已由交换芯片处理，从未到达 CPU。

数据包可通过交换机 CPU 端口转发到 CPU，用于管理访问、路由、防火墙规则或流量控制。这需要根据具体设备和应用场景进行配置。请查阅具体设备的手册页面：

- [Marvell Prestera switch chip features](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)
- [CRS1xx/2xx series switches](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)
- [Non-CRS series switches](/docs/bridging-and-switching/switch-chip-features)

:::danger
某些网桥和以太网端口属性与交换芯片设置直接相关。更改此类属性可能会触发 **交换芯片复位**，暂时禁用所有以太网端口。在生产环境中更改属性时，务必考虑这一点。此类属性包括 DHCP Snooping、IGMP Snooping、VLAN filtering、L2MTU、Flow Control 等。可触发交换芯片复位的具体设置取决于设备型号。
:::

:::warning
[CRS1xx/2xx 系列交换机](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples#multiple-switch-groups)的每颗交换芯片支持多个硬件卸载网桥。其他所有设备仅支持一个。在 `/interface/bridge/port` 下使用 `hw=yes/no` 选择哪个网桥使用硬件卸载。
:::

以下表格列出了每种交换芯片类型下，哪些网桥功能支持硬件卸载（✓），哪些会禁用硬件卸载（✗）：

### 搭载 Marvell Prestera 交换芯片的 MikroTik 设备 {#mikrotik-devices-with-marvell-prestera-switch}

例如：CRS3xx、CRS4xx、CRS5xx、CRS8xx、CCR2116、CCR2216、RDS2216。请参阅 [Marvell Prestera 交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)。

| 功能 | HW Offload |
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

¹ 仅 `mode=802.3ad`（LACP）、`mode=balance-xor`（静态 LAG）和 `mode=active-backup` bonding 接口支持硬件卸载。其他模式不支持硬件卸载。交换机始终使用 Layer2+Layer3+Layer4 作为发送哈希策略，更改发送哈希策略不会产生任何效果。

### 88E6393X, 88E6191X, 88E6190

例如：RB5009 系列、L009 系列、CCR2004-16G-2S+。请参阅 [交换机芯片功能](/docs/bridging-and-switching/switch-chip-features)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN Filtering¹ | ✓ |
| IGMP Snooping² | ✓ |
| DHCP Snooping² | ✓ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| Bonding³ | ✓ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 不支持 `ether-type=0x88a8` 或 `ether-type=0x9100`（仅支持默认的 `ether-type=0x8100`）。不支持 `tag-stacking=yes`。使用这些功能会禁用硬件卸载。  
² 不支持 QinQ，仅解析第一个 VLAN 标签。带双标签的 DHCP 或 IGMP 数据包可能会被错误处理。  
³ 仅 `mode=802.3ad`（LACP）、`mode=balance-xor`（静态 LAG）和 `mode=active-backup` bonding 接口支持硬件卸载。其他模式不支持硬件卸载。仅限于 Layer2 发送哈希，更改发送哈希策略不会产生任何效果。

### MT7621, MT7531, EN7523, RTL8367

例如：hEX S、hAP ax lite、hEX Refresh、RBM33G、RB4011、RB1100AHx4。请参阅 [交换芯片功能](/docs/bridging-and-switching/switch-chip-features)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| MSTP | ✓ |
| VLAN Filtering¹ | ✓ |
| IGMP Snooping | ✗ |
| DHCP Snooping | ✗ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 不支持 `ether-type=0x88a8` 或 `ether-type=0x9100`（仅支持默认的 `ether-type=0x8100`）。不支持 `tag-stacking=yes`。使用这些功能会禁用 HW offload。

### CRS1xx/CRS2xx series

例如：CRS105、CRS106、CRS109、CRS112、CRS125、CRS210、CRS212、CRS226。请参阅 [CRS1xx/2xx 系列交换机](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)。

| 功能 | HW Offload |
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

¹ 在 VLAN 交换配置中，该功能无法正常工作。

### QCA8337, Atheros8327, Atheros8316

例如：RB3011、RB1100AHx2、RB850Gx2、cAP ac、wAP ac、Audience、mANTBox、CCR1009。请参阅 [交换机芯片功能](/docs/bridging-and-switching/switch-chip-features)。

| 功能 | HW Offload |
| :-- | :--: |
| STP/RSTP | ✓ |
| DHCP Snooping¹ | ✓ |
| ARP Inspection | ✗ |
| IP Source Guard | ✗ |
| MSTP | ✗ |
| VLAN Filtering | ✗ |
| IGMP Snooping | ✗ |
| DHCPv6 Snooping | ✗ |
| RA Guard | ✗ |
| Bonding | ✗ |
| MLAG | ✗ |
| Horizon | ✗ |

¹ 在 VLAN 交换配置中，该功能无法正常工作。

### Atheros8227, Atheros7240

例如：hAP lite、hEX lite、PowerBox、wsAP ac lite、RBmAP2nD。请参阅 [交换机芯片功能](/docs/bridging-and-switching/switch-chip-features)。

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

例如：hAP ax 系列、cAP ax、Chateau ax 系列、CCR2004-1G-12S+2XS。请参阅[交换芯片功能](/docs/bridging-and-switching/switch-chip-features)。

| 功能 | HW Offload |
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
在 **IPQ-PPE** 上使用 `protocol-mode=none` 会启用硬件卸载网桥，并可能导致问题。  
建议保持默认的 `protocol-mode=rstp` 设置，或在 `/interface/bridge/port` 下手动设置 `hw=no`，以使用非硬件卸载网桥。
:::

### QCA8386

例如：hAP be³ Media。请参阅[交换机芯片功能](/docs/bridging-and-switching/switch-chip-features)。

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

¹ 仅 `mode=802.3ad`（LACP）、`mode=balance-xor`（静态 LAG）和 `mode=active-backup` 的 bonding 接口支持硬件卸载。`mode=balance-rr` 禁用硬件卸载。

### 示例 {#example-2}

以下示例演示如何使用启用了硬件卸载的网桥来配置端口交换。该配置会创建一个网桥接口，并将多个以太网接口添加为网桥端口。默认使用 `hw=yes` 网桥端口设置。

```ros
/interface bridge
add name=bridge1
/interface bridge port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
```

检查网桥端口表中的 **H** 标志，以确认硬件卸载已启用：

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

---

网桥 VLAN 过滤支持 VLAN 感知的二层转发，并允许在网桥内修改 VLAN 标签。该功能使网桥的运行方式更接近传统以太网交换机，并有助于解决将 VLAN 接口加入网桥时可能出现的生成树兼容性问题。强烈建议配置网桥 VLAN 过滤，以符合 STP（IEEE 802.1D）和 RSTP（IEEE 802.1W）标准；在 RouterOS 中必须启用 MSTP（IEEE 802.1s）支持。

主要的 VLAN 设置是 [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering)，该设置全局控制网桥的 VLAN 感知和 VLAN 标签处理。当 [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering) 设置为 `no` 时，网桥会忽略 VLAN 标签，以共享 VLAN 学习（SVL）模式运行，并且无法修改数据包的 VLAN 标签。启用 [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering) 会激活所有与网桥 VLAN 相关的功能，并切换到独立 VLAN 学习（IVL）模式。除了将端口加入以进行二层转发之外，网桥本身也充当接口，因此具有端口 VLAN ID（pvid）。

:::warning
目前，配备 Marvell Prestera 交换芯片以及 RTL8367、88E6393X、88E6191X、88E6190、MT7621、MT7531、EN7523 和 QCA8386 交换芯片的 MikroTik 设备可以同时使用网桥 VLAN 过滤和硬件卸载。启用网桥 VLAN 过滤时，其他设备无法利用内置交换芯片的优势。这些设备应按照《Basic VLAN switching 指南》中所述的方法进行配置。配置方法不当可能会导致网络吞吐量出现问题。
:::

### 网桥 VLAN 表 {#bridge-vlan-table}

网桥 VLAN 表定义各 VLAN 的端口成员关系，并指定出站流量的 VLAN 标签处理方式。配置为 [`tagged`](/docs/cli-reference/interface/bridge/vlan#tagged) 的端口在发送帧时携带相应的 VLAN ID，而配置为 [`untagged`](/docs/cli-reference/interface/bridge/vlan#untagged) 的端口则在发送帧前移除 VLAN 标签。[`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) 设置为 `admit-all` 或 `admit-only-untagged-and-priority-tagged` 的网桥端口，会自动作为 untagged 端口加入其已配置的 PVID。

:::danger
[`vlan-ids`](/docs/cli-reference/interface/bridge/vlan#vlan-ids) 参数可以指定一组或一个范围的 VLAN，但只应将其用于 tagged 端口配置。当为接入端口配置指定多个 VLAN 时，带标签的数据包可能会以不带标签的数据包形式从错误的接入端口发送出去，而与 PVID 值无关。
:::

:::warning
使用网桥 VLAN 过滤时，请确保所有必需的接口都已添加到网桥 VLAN 表。

要在同一设备上通过使用网桥 VLAN 过滤的端口使路由功能正常工作，必须允许访问网桥接口（使用硬件卸载的 VLAN 过滤时，这包括 switch-cpu 端口）。可以手动将网桥接口本身作为带标签端口添加到 VLAN 表来完成此操作。当 VLAN 接口添加到启用了 VLAN 过滤的网桥时，此操作会自动完成（在 `/interface/bridge/vlan` 菜单下会出现一条注释为“added by vlan on bridge”的动态条目）。更多示例请参阅 VLAN 间路由和管理访问章节。

当同一 VLAN ID 跨越多个交换芯片，或同时用于硬件端口和软件端口时，会添加一条名为“added by switch-cpu”的动态带标签条目。
:::

:::danger
允许访问 CPU 时，即允许从特定端口访问路由器/交换机本身。这并不总是可取。当允许从特定 VLAN ID 和端口访问 CPU 时，请确保实施适当的防火墙过滤规则以保护设备。使用防火墙过滤规则仅允许访问所需服务。
:::

:::warning
配置不当的网桥 VLAN 过滤可能导致安全问题。在生产环境中部署设备之前，请确保完全了解[网桥 VLAN 表](/docs/bridging-and-switching/user-guides/bridge-vlan-table)的工作方式。
:::

### 网桥端口设置 {#bridge-port-settings}

每个网桥端口都有多个与 VLAN 相关的设置，用于控制未标记 VLAN 的成员关系、VLAN 标记与去标记行为，以及基于 VLAN 标记是否存在的数据包过滤。

与 VLAN 相关的端口设置 [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types)、[`ingress-filtering`](/docs/cli-reference/interface/bridge/port#ingress-filtering)、[`pvid`](/docs/cli-reference/interface/bridge/port#pvid) 和 [`tag-stacking`](/docs/cli-reference/interface/bridge/port#tag-stacking) 的说明请参阅 [bridge port CLI reference](/docs/cli-reference/interface/bridge/port)。

### 网桥主机表 {#bridge-host-table}

网桥主机表显示在网桥接口上学习到的 MAC 地址。启用 vlan-filtering 后，该表还会显示每个学习到的 MAC 地址关联的 VLAN ID，从而启用独立 VLAN 学习（IVL）模式。

```ros
[admin@MikroTik] > /interface/bridge/host/print where !local 
Flags: X - disabled, I - invalid, D - dynamic, L - local, E - external 
 #       MAC-ADDRESS        VID ON-INTERFACE       BRIDGE
0   D   CC:2D:E0:E4:B3:AA  300 ether3             bridge1
1   D   CC:2D:E0:E4:B3:AB  400 ether4             bridge1
```

### VLAN 示例：Trunk 端口与 Access 端口 {#vlan-example-trunk-and-access-ports}

本节演示如何配置基本的 VLAN 环境：一个 trunk 端口和多个 access 端口。trunk 端口（ether2）在交换机之间或至路由器之间承载带标签的 VLAN 流量，而 access 端口（ether6、ether7、ether8）用于连接终端设备，并使用不带标签的 VLAN 流量。

![Switch with trunk port ether2 carrying VLAN 200, 300 and 400 tagged, and access ports ether6, ether7 and ether8 untagged in VLAN 200, 300 and 400](/img/dcbdce357964f958.webp)

#### 步骤 1：创建网桥接口 {#step-1-create-the-bridge-interface}

创建网桥接口，并保持 [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering) 处于禁用状态。这一点很重要，因为启用 VLAN 过滤会立即限制流量，可能在配置完成前就使你无法访问设备。有关在 VLAN 配置期间管理设备访问的详细信息，请参阅[管理访问配置](/docs/bridging-and-switching#management-access-configuration)一节。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### 步骤 2：添加网桥端口并配置 PVID {#step-2-add-bridge-ports-and-configure-pvid}

将物理接口添加到网桥，并为接入端口配置 Port VLAN ID（pvid）。pvid 决定未标记流量进入网桥时被分配到哪个 VLAN。[`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) 设置控制每个端口接受何种流量：仅标记、仅未标记或两者皆可。

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 frame-types=admit-only-untagged-and-priority-tagged
```

#### 步骤 3：创建网桥 VLAN 表条目 {#step-3-create-bridge-vlan-table-entries}

创建网桥 VLAN 表条目。trunk 端口（ether2）必须配置为带标签成员，这意味着它将发送和接收带有 VLAN 标签的帧。接入端口会根据其 pvid 设置自动添加为不带标签成员，因此只需在每个 VLAN 条目中指定带标签端口。

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 vlan-ids=200
add bridge=bridge1 tagged=ether2 vlan-ids=300
add bridge=bridge1 tagged=ether2 vlan-ids=400
```

#### 步骤 4：启用 VLAN 过滤 {#step-4-enable-vlan-filtering}

配置完所有 VLAN 设置后，在网桥上启用 VLAN 过滤，以激活 VLAN 功能。

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

#### 步骤 5：（可选）拒绝未标记流量 {#step-5-optional-reject-untagged-traffic}

作为可选的安全措施，可通过更改 frame-type 将网桥设置为拒绝未标记流量。这样可避免使用默认的 VLAN 1（pvid=1），并确保仅接受正确标记的流量。

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

### VLAN 示例 - Trunk 和 Hybrid 端口 {#vlan-example---trunk-and-hybrid-ports}

![Switch with trunk port ether2 carrying VLAN 200, 300 and 400 tagged, and hybrid ports ether6, ether7 and ether8, each untagged in one VLAN and tagged in the other two](/img/90b987271e134d95.webp)

创建网桥时禁用 [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering)，以免在 VLAN 完全配置完成之前失去对路由器的访问。如果需要通过网桥进行管理访问，请参阅[管理访问配置](/docs/bridging-and-switching#management-access-configuration)一节。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

添加网桥端口，并在混合 VLAN 端口上指定 `pvid`，以便将未打标签的流量分配到目标 VLAN。使用 [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) 设置，使 ether2 仅接受带标签的数据包。

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200
add bridge=bridge1 interface=ether7 pvid=300
add bridge=bridge1 interface=ether8 pvid=400
```

添加 Bridge VLAN 条目，并在其中指定带标签的端口。在本示例中，ether6、ether7、ether8 端口也进行出方向的 VLAN 打标签，从而使它们成为混合端口。将 [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) 设置为 `admit-all` 的网桥端口，会自动作为 `pvid` VLAN 的未打标签端口添加。

```ros
/interface/bridge/vlan 
add bridge=bridge1 tagged=ether2,ether7,ether8 vlan-ids=200
add bridge=bridge1 tagged=ether2,ether6,ether8 vlan-ids=300
add bridge=bridge1 tagged=ether2,ether6,ether7 vlan-ids=400
```

最后，VLAN 配置完成后，启用 Bridge VLAN Filtering。

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

可选步骤：在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，以禁用默认的无标签 VLAN 1（`pvid=1`）。

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

:::danger
无需将接入端口添加为无标签端口，因为系统会将其作为无标签端口动态添加，并带有 `pvid` 中指定的 VLAN ID；只需将 Trunk 端口指定为带标签端口即可。所有设置了相同 `pvid` 的端口都将以单条条目添加为无标签端口。必须考虑到网桥本身也是一个端口，同样具有 `pvid` 值；这意味着对于具有相同 `pvid` 的端口，网桥端口也会被添加为无标签端口。可以通过以下方式规避此行为：为所有端口（包括 Trunk 端口和网桥本身）设置不同的 `pvid`，或者将 `frame-type` 设置为 `accept-only-vlan-tagged`。
:::

### VLAN 示例：通过网桥进行 InterVLAN 路由 {#vlan-example---intervlan-routing-by-bridge}

![Switch with access ports ether6, ether7 and ether8 untagged in VLAN 200, 300 and 400, and bridge1 tagged in all three VLANs with the addresses 20.0.0.1/24, 30.0.0.1/24 and 40.0.0.1/24](/img/f659d62947a98802.webp)

创建网桥时禁用 [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering)，以免在 VLAN 完全配置完成之前失去对路由器的访问。如果需要通过网桥进行管理访问，请参阅[管理访问配置](/docs/bridging-and-switching#management-access-configuration)一节。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

添加网桥端口，并为 VLAN 接入端口指定 `pvid`，以将其未标记流量分配到目标 VLAN。使用 [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) 设置仅接受未标记数据包。

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether6 pvid=200 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 frame-types=admit-only-untagged-and-priority-tagged
```

添加网桥 VLAN 条目，并在其中指定标记端口。在此示例中，**bridge1** 接口是 VLAN 中继，将进一步转发流量以进行 InterVLAN 路由。将 [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) 设置为 `admit-only-untagged-and-priority-tagged` 的网桥端口会自动添加为 `pvid` VLAN 的未标记端口。

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1 vlan-ids=200
add bridge=bridge1 tagged=bridge1 vlan-ids=300
add bridge=bridge1 tagged=bridge1 vlan-ids=400
```

在 **bridge1** 上配置 VLAN 接口，以允许在路由层面处理带标签的 VLAN 流量，并设置 IP 地址，确保按规划实现 VLAN 间路由。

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

最后，VLAN 配置完成后，启用 Bridge VLAN Filtering：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

可选步骤：在网桥接口上设置 `frame-types=admit-only-vlan-tagged`，以禁用默认的未标记 VLAN 1（`pvid=1`）。

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

在特定设备上，可以通过 L3 硬件卸载来转发流量。更多详情请参阅 [L3 Hardware Offloading](/docs/bridging-and-switching/l3-hardware-offloading)。

### 管理访问配置 {#management-access-configuration}

在使用网桥 VLAN 过滤的设备上，有多种方式可以设置管理访问。以下是一些最常用的方法，用于正确启用对路由器/交换机的访问。首先创建一个未启用 VLAN 过滤的网桥：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### 无 VLAN 过滤的未标记访问 {#untagged-access-without-vlan-filtering}

在网桥上未启用 VLAN 过滤，且需要通过未标记流量进行管理访问时，配置很简单。唯一必需的步骤是直接将 IP 地址分配给网桥接口本身。由于网桥在二层运行且不进行 VLAN 标记，任何进入网桥端口的未标记流量都无需额外配置即可与分配给网桥接口的 IP 地址通信。

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

当网络设计中不包含 VLAN 过滤时，此方法提供了用于管理目的访问路由器或交换机的最简单方式。

#### 不使用 VLAN 过滤的带标签访问 {#tagged-access-without-vlan-filtering}

当需要通过带标签的 VLAN 流量管理路由器/交换机，但不启用网桥 VLAN 过滤时，可使用此方法。在此场景中，会在网桥之上创建独立的 VLAN 接口，以处理带标签的管理流量。当需要通过特定 VLAN ID 访问设备，同时保持网桥配置简单直接时，此方法非常有用。

要配置带标签的管理访问，请先在网桥上创建具有所需 VLAN ID 的 VLAN 接口，然后为该 VLAN 接口分配 IP 地址。这样，路由器即可通过带标签的 VLAN 访问，同时网桥保持默认状态（未启用 VLAN 过滤）。VLAN 接口作为逻辑子接口，继承父网桥接口的 MAC 地址。

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

此配置在网桥上创建管理 VLAN（VLAN 99），使设备可通过任何承载 VLAN 99 带标签流量的端口，使用 IP 地址 192.168.99.1 访问。

#### 使用 VLAN 过滤的带标签访问 {#tagged-access-with-vlan-filtering}

在网桥上启用 VLAN 过滤且需要通过带标签流量进行管理访问的场景中，需要进行额外的配置步骤。该方法允许您通过指定端口上的带标签流量，使用特定的 VLAN ID（本示例中为 VLAN 99）访问路由器/交换机的管理接口。

首先，在网桥之上创建 VLAN 接口，并为其分配 IP 地址。该 VLAN 接口将处理带标签的管理流量：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

接下来，必须在网桥 VLAN 表中添加相应的条目，以允许在发起管理访问的端口上传输带标签流量。例如，如果需要使用 VLAN 99 的带标签流量从 **ether3**、**ether4** 和 **sfp-sfpplus1** 端口访问设备，请将 **bridge1** 接口本身加入带标签端口列表（网桥接口必须带标签，VLAN 接口才能与交换机 CPU 通信）：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether3,ether4,sfp-sfpplus1 vlan-ids=99
```

在 VLAN 表配置正确后，即可在网桥上启用 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

此配置通过带标签的 VLAN 99 流量启用管理访问，同时保留 VLAN 过滤的安全优势。网桥接口本身也作为带标签成员包含在内，以确保 VLAN 接口与交换机 CPU 之间能够为路由和管理目的正常通信。

### 使用 VLAN 过滤时的未标记访问 {#untagged-access-with-vlan-filtering}

当启用网桥 VLAN 过滤且需要使用未标记流量访问设备时，必须确保管理 VLAN 接口使用与未标记端口 VLAN ID（通过 `pvid` 参数配置）相同的 VLAN ID。这可确保来自接入端口的未标记流量能够与路由器的管理接口正常通信。

首先，在网桥上创建 VLAN 接口并为其分配 IP 地址，方法与上一个示例相同。该 VLAN 接口将处理管理流量：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

例如，如果希望未打标签的端口 **ether2** 和 **ether3** 能够与 VLAN 99 管理接口通信，则必须为这些端口配置与管理工作 VLAN ID 相匹配的 `pvid` 值。此外，还需要将网桥接口本身作为带标签端口成员添加到 VLAN 表中，这样路由器才能处理带标签的管理流量。如果特定网络拓扑需要，也可以添加其他带标签端口（带标签端口配置的更多详细信息请参阅前面的示例）：

```ros
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan 
add bridge=bridge1 tagged=bridge1 untagged=ether2,ether3 vlan-ids=99
```

完成 VLAN 表配置后，可以在网桥上启用 VLAN filtering。这将激活所有与 VLAN 相关的功能，并开始根据 VLAN 设置过滤流量：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

#### 更改网桥接口的无标签 VLAN {#changing-untagged-vlan-for-the-bridge-interface}

如果使用 VLAN 过滤，可以通过 `pvid` 设置更改网桥接口的未标记 VLAN ID。请注意，创建可路由的 VLAN 接口并允许网桥上的带标记流量是更灵活且通常更推荐的选择。

首先，在网桥接口上创建 IP 地址。

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

例如，未标记的 **bridge1** 流量应当能够与未标记的 **ether2** 和 **ether3** 端口以及 VLAN 99 中带标记的 **sfp-sfpplus1** 端口通信。为此，应为 **bridge1**、**ether2**、**ether3** 配置相同的 `pvid`，并将 sfp-sfpplus1 添加为带标记成员。

```ros
/interface/bridge
set [find name=bridge1] pvid=99
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=bridge1,ether2,ether3 vlan-ids=99
```

之后即可启用 VLAN 过滤：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

:::warning
如果不需要通过 IP 地址连接路由器/交换机，则可以跳过添加 IP 地址的步骤，因为通过二层协议（例如 MAC-telnet）连接路由器/交换机在两种情况下都能正常工作。
:::

### VLAN Tunneling (QinQ)

RouterOS 网桥符合 IEEE 802.1ad 标准，并且可以基于 Service VLAN ID（0x88a8）而不是 Customer VLAN ID（0x8100）来过滤 VLAN ID。可以应用与 IEEE 802.1Q VLAN filtering 相同的原则（可以使用相同的配置示例）。下面是一个常见 **提供商网桥** 的拓扑：

![SW1 and SW2 connected on ether3 with SVID 200 and SVID 300, R1 and R3 on ether1 in SVID 200, R2 and R4 on ether2 in SVID 300](/img/0285416b3135c6c9.webp)

在此示例中，**R1**、**R2**、**R3** 和 **R4** 可能通过 802.1Q（CVID）发送任意带 VLAN 标记的流量，但 **SW1** 和 **SW2** 需要以某种方式隔离路由器之间的流量，使 **R1** 只能与 **R3** 通信，而 **R2** 只能与 **R4** 通信。为此，可以用 SVID 标记所有入站流量，并仅在特定端口上允许这些 VLAN。首先，在网桥上启用由 `802.1ad` 引入的服务标签 0x88a8。在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x88a8
```

在此设置中，**ether1** 和 **ether2** 将作为 Access 端口（untagged），使用 `pvid` 参数为每个端口的所有入向流量打上标签，请在 **SW1** 和 **SW2** 上执行以下命令：

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200
add interface=ether2 bridge=bridge1 pvid=300
add interface=ether3 bridge=bridge1
```

在网桥 VLAN 表中指定 tagged 和 untagged 端口。请在 **SW1** 和 **SW2** 上执行以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

配置好网桥 VLAN 表后，即可启用网桥 VLAN 过滤。请在 **SW1** 和 **SW2** 上执行以下命令：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

:::danger
启用 vlan-filtering 会过滤掉发往 CPU 的流量。在启用 VLAN 过滤之前，应确保已设置管理端口。

请注意，如果使用的是新的 EtherType/TPID 0x88a8（service tag），并且还需要为 Service VLAN 配置 VLAN 接口，则还必须在 VLAN 接口上应用 `use-service-tag` 参数。
:::

:::danger
当配置 `ether-type=0x8100` 时，网桥会检查外层 VLAN 标签，以确认其是否使用 EtherType `0x8100`。如果网桥收到的数据包外层标签使用不同的 EtherType，则会将数据包标记为 [`untagged`](/docs/cli-reference/interface/bridge/vlan#untagged)。由于 RouterOS 仅检查数据包的外层标签，因此在使用 802.1ad 协议时无法过滤 802.1Q 数据包。
:::

:::warning
目前，只有配备 Marvell Prestera 交换芯片的 MikroTik 设备能够使用 Service tag、EtherType/TPID `0x88a8` 实现硬件卸载的 VLAN 过滤。
:::

:::danger
搭载 Marvell-98DX3257 交换芯片的设备（例如 CRS354 系列）不支持在 1Gbps 以太网接口上针对其他 VLAN 类型（`0x88a8` 和 `0x9100`）进行 VLAN 过滤。
:::

### 标签堆叠 {#tag-stacking}

可以在任何现有 VLAN 标签之上强制添加新的 VLAN 标签。此功能可用于实现 CVID 堆叠设置，即在现有 CVID 标签之前添加 CVID（0x8100）标签。此类设置与 Provider bridge 设置非常相似。若要实现相同设置但使用多个 CVID 标签（CVID 堆叠），可以使用相同的拓扑：

![SW1 and SW2 connected on ether3 with CVID 200 and CVID 300, R1 and R3 on ether1 in CVID 200, R2 and R4 on ether2 in CVID 300](/img/ed256f307c0776d1.webp)

在此示例中，**R1**、**R2**、**R3** 和 **R4** 可能发送任意带 VLAN 标签的流量，可以是 802.1ad、802.1Q 或任何其他类型的流量，但 **SW1** 和 **SW2** 需要以某种方式隔离路由器之间的流量，使 **R1** 只能与 **R3** 通信，而 **R2** 只能与 **R4** 通信。为此，可以用新的 CVID 标签标记所有入站流量，并仅在某些端口上允许这些 VLAN。首先选择正确的 EtherType，然后在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x8100
```

在此设置中，**ether1** 和 **ether2** 将忽略所有现有的 VLAN 标签，并添加新的 VLAN 标签。使用 `pvid` 参数标记每个端口上的所有入站流量，并在这些端口上允许 `tag-stacking`。在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200 tag-stacking=yes
add interface=ether2 bridge=bridge1 pvid=300 tag-stacking=yes
add interface=ether3 bridge=bridge1
```

在网桥 VLAN 表中指定 tagged 和 untagged 端口。只需指定外层标签的 VLAN ID。在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

配置网桥 VLAN 表后，即可启用网桥 VLAN 过滤；只有启用该过滤，pvid 参数才会生效。在 **SW1** 和 **SW2** 上使用以下命令：

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::danger
启用 vlan-filtering 会过滤掉发往 CPU 的流量；在启用 VLAN 过滤之前，应确保已设置管理端口。
:::

### MVRP

Multiple VLAN Registration Protocol (MVRP) 是一种基于 Multiple Registration Protocol (MRP) 的协议，允许向桥接 LAN 的其他成员注册属性（对于 MVRP，即 VLAN ID）。

MRP 应用可以做出或撤销属性声明，从而使这些属性在其他 MRP 参与者处被注册或离开。

其工作原理如下。

MRP 由两部分组成：

- **Applicant** - 负责发送声明（或离开声明）。其行为可按端口通过 `mvrp-applicant-state` 设置进行配置，也可按 VLAN 通过 `mvrp-forbidden` 设置进行配置。
- **Registrar** - 负责注册接收到的声明。其配置可按端口通过 `mvrp-registrar-state` 设置，也可按 VLAN 通过 `mvrp-forbidden` 设置。

**注册传播：** 网桥端口上收到的注册会动态地将该特定端口变为带标签的 VLAN 成员。此外，与该注册关联的属性会以声明的形式传播到所有活动（转发）的网桥端口。

**声明操作：** 在 MVRP 中，已配置的 VLAN 会在每个端口上声明，但只有当从 LAN 收到声明时，才会将它们配置为这些 VLAN 的成员（Registrar 将注册该 VLAN）。从终端站点的角度看，单个声明会在整个 LAN 的每个上游端口上被注册。当另一个终端站点声明同一属性时，两个（或更多）终端站点之间会建立一条注册路径，见下图。

MVRP 有助于在网桥网络中动态传播 VLAN 信息，并仅在需要的端口上配置 VLAN。这样可以通过避免不必要的流量泛洪来提高网络效率。

如前所述，MVRP 仅在处于转发状态的端口上生效。在 MSTP 中，只有当端口在 VLAN 所映射到的 MSTI 中处于转发状态时，才会进行声明和注册。

点对点端口可加快注册（或离开）过程。手动配置 `point-to-point=yes` 对非以太网接口可能更有利。

![MVRP declarations (D) and registrations (R) between endpoints A to D and bridges X and Y](/img/33d81c5bbb103a21.webp)

#### 属性参考 {#property-reference}

端口菜单按端口分别控制 applicant 和 registrar（申请者与注册者）设置。[`mvrp-applicant-state`](/docs/cli-reference/interface/bridge/port#mvrp-applicant-state) 和 [`mvrp-registrar-state`](/docs/cli-reference/interface/bridge/port#mvrp-registrar-state) 属性在[网桥端口 CLI 参考](/docs/cli-reference/interface/bridge/port)中说明，其监控字段在[网桥端口监控 CLI 参考](/docs/docs/cli-reference/interface/bridge/port/monitor)中说明。

要监控当前声明和注册的 VLAN ID，请使用 `monitor` 命令。

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find interface=sfp-sfpplus1]
            interface: sfp-sfpplus1
               status: in-bridge
              port-id: 0x80.1
                 role: designated-port
            edge-port: no
  edge-port-discovery: yes
  point-to-point-port: yes
         external-fdb: no
         sending-rstp: yes
             learning: yes
           forwarding: yes
     actual-path-cost: 2000
     hw-offload-group: switch1
    declared-vlan-ids: 1,10,20-21
  registered-vlan-ids: 1,10,20,30-33
```

对于那些属于静态 VLAN 的端口，或者由端口 `pvid` 设置创建的动态无标记 VLAN 的端口，都会被当作“fixed”（固定）端口处理。这意味着注册器会忽略所有 MRP 消息，并且对这些 VLAN 保持已注册（IN）状态。

当 VLAN 既未手动配置，也不是由端口 `pvid` 设置创建时，网桥端口上的传入注册可以动态地将该特定端口指定为带标签的 VLAN 成员。借助 [`mvrp-forbidden`](/docs/cli-reference/interface/bridge/vlan#mvrp-forbidden) 功能，可以创建一个端口列表，限制这些端口注册到特定 VLAN ID。

静态或动态 VLAN 将由申请者声明，除非端口 `mvrp-applicant-state` 或 VLAN 的 [`mvrp-forbidden`](/docs/cli-reference/interface/bridge/vlan#mvrp-forbidden) 设置禁用了此功能。

```ros
[admin@Mikrotik] /interface/bridge/vlan/mvrp/print where vlan-id=10
Columns: BRIDGE, PORT, VLAN-ID, REGISTRAR-STATE, APPLICANT-STATE, LAST-EVENT
 #  BRIDGE    PORT           VLAN-ID  REGISTRAR-STATE  APPLICANT-STATE  LAST-EVENT
 1  bridge67  sfp-sfpplus1        10  IN               Quiet Active     JoinIn    
 9  bridge67  sfp-sfpplus5        10  MT               Quiet Active     JoinEmpty 
17  bridge67  sfp-sfpplus9        10  MT               Quiet Active     JoinEmpty 
25  bridge67  sfp-sfpplus13       10  IN               Quiet Active     JoinIn 
```

## 快速转发 {#fast-forward}

---

Fast Forward 可在特定条件下加快数据包转发。启用 Fast Forward 后，网桥处理数据包的速度会更快，因为它可以跳过多项与网桥相关的检查，包括 MAC 学习。以下列出使 Fast Forward 生效所**必须**满足的条件：

- 网桥的 `fast-forward` 设置为 `yes`。
- 网桥仅有 2 个处于运行状态的端口。
- 两个网桥端口均支持 [Fast Path](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path)，且 Fast Path 在端口上以及网桥全局均处于活动状态。
- 网桥硬件卸载已禁用。
- 网桥 VLAN 过滤已禁用。
- 网桥 DHCP snooping 已禁用。
- `unknown-multicast-flood` 设置为 `yes`。
- `unknown-unicast-flood` 设置为 `yes`。
- `broadcast-flood` 设置为 `yes`。
- 网桥的 MAC 地址与其中一个网桥从属端口的 MAC 地址相同。
- 两个端口的 `horizon` 均设置为 `none`。

:::warning
Fast Forward 会禁用 MAC 学习；这是为实现更快的数据包转发而做的有意设计。MAC 学习可防止流量泛洪到多个接口，但当数据包只能通过一个接口发出时，并不需要 MAC 学习。
:::

:::danger
启用硬件卸载时，Fast Forward 会被禁用。硬件卸载生效时可达到完整的线速性能，因为它会使用内置交换芯片（如果设备上有的话）。Fast forward 使用 CPU 转发数据包。比较吞吐量结果时，会得到如下结果：硬件卸载 > Fast Forward > Fast Path > Slow Path。
:::

可以检查 Fast Forward 已处理的数据包数量：

```ros
[admin@MikroTik] /interface/bridge/settings> pr
              use-ip-firewall: no
     use-ip-firewall-for-vlan: no
    use-ip-firewall-for-pppoe: no
              allow-fast-path: yes
      bridge-fast-path-active: yes
     bridge-fast-path-packets: 0
       bridge-fast-path-bytes: 0
  bridge-fast-forward-packets: 16423
    bridge-fast-forward-bytes: 24864422
```

:::warning
如果数据包由 Fast Path 处理，则 Fast Forward 未处于活动状态。数据包计数可作为 Fast Forward 是否处于活动状态的指示。
:::

可监控 Fast Forward 状态，例如：

```ros
[admin@MikroTik] /interface/bridge/monitor bridge1 
                  state: enabled
    current-mac-address: B8:69:F4:C9:EE:D7
            root-bridge: yes
         root-bridge-id: 0x8000.B8:69:F4:C9:EE:D7
         root-path-cost: 0
              root-port: none
             port-count: 2
  designated-port-count: 2
           fast-forward: yes
```

:::danger
禁用或启用 fast-forward 会暂时禁用所有网桥端口，以使设置生效。在生产环境中更改此属性时，必须考虑到这一点，因为这可能导致所有数据包被暂时丢弃。
:::

## IGMP/MLD Snooping

---

网桥支持 IGMP/MLD snooping。它控制组播流，并防止组播在不必要的端口上泛洪。其设置位于网桥菜单中，并且在每个网桥接口上独立生效。软件驱动的实现在所有搭载 RouterOS 的设备上均可工作，而配备 Marvell Prestera 交换芯片以及 88E6393X、88E6191X、88E6190 交换芯片的 MikroTik 设备还支持通过硬件卸载实现 IGMP/MLD snooping。更多详情请参阅 [IGMP/MLD snooping manual](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)。

## DHCP Snooping 和 DHCP Option 82 {#dhcp-snooping-and-dhcp-option-82}

---

DHCP Snooping 和 DHCP Option 82 由网桥支持。DHCP Snooping 是一种二层安全功能，可防止未经授权的 DHCP 服务器向用户提供恶意信息。在 RouterOS 中，可以指定哪些网桥端口为可信端口（已知 DHCP 服务器所在的位置，应转发 DHCP 报文），哪些为不可信端口（通常用于接入端口，收到的 DHCP 服务器报文将被丢弃）。DHCP Option 82 是由启用了 DHCP Snooping 的设备提供的附加信息（Agent Circuit ID 和 Agent Remote ID），用于识别设备本身和 DHCP 客户端。

默认情况下，DHCP snooping 应用于网桥的所有 VLAN。启用 [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering) 后，`dhcp-snooping-vlan-ids` 属性会将其限制为列出的 VLAN ID。其他 VLAN 中的 DHCP 报文将在不进行 DHCP snooping 的情况下转发，包括在不受信任端口上收到的 DHCP 服务器报文。

![DHCP snooping: SW1 and SW2 add option 82 and forward the DHCP Offer from the server on trusted ports, SW2 drops the Offer of a rogue DHCP server on untrusted ether3](/img/1e3b5abc626baf0c.webp)

在此示例中，SW1 和 SW2 是启用了 DHCP Snooping 和 Option 82 的设备。两台交换机均在 VLAN 10 中承载客户端流量。

创建启用 VLAN 过滤的网桥并分配接口。

On SW1:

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

On SW2:

- ether1 是来自 SW1 的可信带标签上行链路。
- ether2 是连接到 DHCP 服务器的可信带标签端口。
- ether3 是无标签接入端口，其上连接了未授权（恶意）的 DHCP 服务器。请保持其为不可信状态。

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
已包含 Option 82 的 DHCP 报文将根据 `dhcp-snooping-option82-policy` 处理。在不可信端口上，默认的 `drop` 策略会丢弃这些报文，`keep` 会携带原始选项转发，`replace` 则用 `dhcp-agent-circuit-id` 和 `dhcp-agent-remote-id` 的值覆盖该选项。在可信端口上收到的报文始终原样转发。
:::

然后启用 DHCP snooping。默认情况下它会应用于所有 VLAN。`dhcp-snooping-vlan-ids` 可将其限制为所列的 VLAN，如本例所示。Option 82 的值可使用预定义变量（`BRIDGEMAC`、`HOSTNAME`、`INTERFACE`、`VID`）。请参见 `dhcp-agent-circuit-id` 和 `dhcp-agent-remote-id`。如果您的 DHCP 服务器不支持 Option 82，此步骤为可选。在 SW1 和 SW2 上使用以下命令：

```ros
/interface/bridge
set [find where name="bridge"] dhcp-snooping=yes dhcp-snooping-vlan-ids=10 dhcp-agent-circuit-id="interface: \$(INTERFACE), vlan: \$(VID)" dhcp-agent-remote-id="ip: 192.168.88.1, identity: \$(HOSTNAME), mac: \$(BRIDGEMAC)"
```

现在两台设备都会分析网桥端口上收到的 DHCP 报文。**SW1** 添加并移除 DHCP Option 82。**SW2** 阻止恶意 DHCP 服务器接收发现报文，并丢弃来自 ether3 的恶意 DHCP 服务器报文。

:::info
在 bonding 接口上，DHCP snooping 支持硬件卸载。
:::

### DHCP Snooping 绑定表 {#dhcp-snooping-binding-table}

DHCP snooping 绑定数据库是由网桥生成的运行时表，用于存储连接到受信任端口的 DHCP 服务器所提供的 DHCP 租约。每个条目记录客户端的 MAC 地址、分配的 IP 地址、租约过期时间、VLAN ID，以及观察到该客户端的物理接口。网桥可利用此数据库提升安全性。具体而言，当帧到达不受信任的端口时，交换机会在转发数据包之前验证源 MAC/IP 对是否与存储的绑定匹配，从而阻止来自恶意 DHCP 服务器或伪造主机的流量，防止地址盗用攻击，并启用 IP-Source-Guard、ARP-Inspection 等功能。

当前 DHCPv4 侦听绑定表的实现是基于现有的 `/interface/bridge/host` 表构建的。相关 DHCP 信息从经过网桥的 DHCP 消息中获取。仅当启用 `arp-inspection` 或 `ip-source-guard` 时，才会维护绑定表。仅启用 `dhcp-snooping` 时，网桥仍会丢弃在非信任端口上接收到的 DHCP 服务器消息，但不会创建任何 `dhcpv4-*` 条目。

:::danger
每当更改网桥接口配置时，DHCP snooping 绑定表就会被清空，包括启用 `arp-inspection` 或 `ip-source-guard` 功能时。因此，不受信任端口上的 IPv4 和 ARP 流量会中断，直至客户端获取或续订 DHCP 租约。若要更快重新填充绑定表，请禁用并重新启用不受信任的 Ethernet 接口，或重启交换机。
:::

DHCP Client 的当前状态由 `dhcpv4-status` 指示。可能的状态值如下：`searching`、`requesting`、`bound`、`renewing`、`rebinding`、`expired` 和 `relay-agent`。最后一个状态仅当从隐藏于中继代理之后的 DHCP Client 收到 DHCP 请求报文时才会出现。

`dhcpv4-ip` 显示 DHCP 服务器授予的 IP 地址，而 `dhcpv4-server-id` 列表示服务器 ID。`dhcpv4-expires-after` 列显示 DHCP 服务器向客户端提供的当前租约期剩余时间，直至租约期结束。

在网桥上启用 VLAN 过滤后，每台主机不仅通过其 MAC 地址识别，还通过 MAC - VLAN ID 对识别。

Winbox 中的活动 DHCP 绑定表项：

![FDB with DHCP binding table in Winbox](/img/a51a51d564206202.png)

控制台中的活动 DHCP 绑定表项：

![FDB with DHCP binding table in console](/img/509a91e9576f9771.png)

### ARP Inspection 和 IP Source Guard {#arp-inspection-and-ip-source-guard}

ARP Inspection 和 IP Source Guard 是 Layer 2 安全功能，使用 DHCP snooping 绑定表防止地址欺骗攻击。ARP Inspection 根据绑定数据库验证 ARP 数据包，不匹配的数据包将被丢弃。IP Source Guard 验证 IPv4 数据包的源 IP 地址，若在入站端口的绑定条目中未找到，则丢弃该数据包。在受信任端口上，所有 ARP 数据包和 IP 流量均不经验证直接转发。

首先，在网桥上启用 DHCP snooping，并将连接到 DHCP Server 的端口标记为受信任：

```ros
/interface/bridge/set [find name="bridge1"] dhcp-snooping=yes
/interface/bridge/port/set [find interface=ether1] trusted=yes
```

启用 ARP Inspection，并指定受信任的 ARP 端口：

```ros
/interface/bridge/set [find name="bridge1"] arp-inspection=yes
/interface/bridge/port/set [find interface=ether1] trusted-arp=yes
```

启用 IP Source Guard：

```ros
/interface/bridge/set [find name="bridge1"] ip-source-guard=yes
```

要将单个接入端口从 IP Source Guard 中豁免，同时仍拒绝在该端口上接收到的 DHCP 服务器报文，请设置 `trusted-ipsg` 而非 `trusted`：

```ros
/interface/bridge/port/set [find interface=ether5] trusted-ipsg=yes
```

:::warning
IP Source Guard 会在非信任端口上阻止 RouterOS 的 MAC 接入功能。启用后，通过网桥的 MAC Telnet、MAC WinBox 和 MAC ping 将停止工作，因为它们的数据包携带源地址 `0.0.0.0`，且不匹配 DHCP snooping 绑定条目。
:::

打印网桥主机表以确认 DHCP 绑定是否已学习：

```ros
/interface/bridge/host/print where dhcpv4-status
```

检查 `/interface/ethernet/switch/rule` 以确认交换机 ACL 规则已应用（仅支持 Marvell Prestera 交换芯片）：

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

查找 `bridge,warning` 日志条目以检测被阻止的数据包：

```ros
/log/print where topics~"bridge" and topics~"warning"

2026-07-26 12:08:29 bridge,warning ether2: dropped IP packet on untrusted port - MAC/IP does not match binding table entry (IP=192.168.88.55, MAC=6c:3b:6b:eb:76:aa)

2026-07-26 13:55:02 bridge,warning ether2: dropped ARP packet on untrusted port - unknown MAC/IP combination (src IP=192.168.88.55, MAC=6c:3b:6b:eb:76:aa)
```

## DHCPv6 Snooping / DHCPv6 Shield

DHCPv6 Snooping 是一种二层安全功能，可防止未经授权的 DHCPv6 服务器向用户提供恶意信息。在 RouterOS 中，可以指定哪些网桥端口是受信任的（已知 DHCPv6 服务器所在的位置，DHCPv6 消息应转发到这些端口），哪些是不受信任的（通常用于接入端口，收到的 DHCPv6 服务器消息将被丢弃，从而有效实现 DHCPv6-Shield）。

DHCPv6 Option 18（Interface-Id）和 Option 37（Remote-Id）是启用了 DHCPv6 Snooping 的设备提供的附加信息，可用于识别设备自身和 DHCPv6 客户端。

IPv6 为 DHCPv6 Relay 代理过程提供了更精细的方法和更大的灵活性。在功能上，它们与 IPv4 的 Option 82 作用完全相同：Option 18 充当 Circuit ID（标识客户端所连接的具体端口/VLAN），Option 37 充当 Remote ID（标识中继代理或交换机硬件本身）。

- Option 18：标识接收到客户端消息的具体接口（端口）。它确保服务器准确知道请求来自哪里，从而能够应用正确的策略。
- Option 37：标识中继代理（交换机或路由器）本身。它包含唯一的呼叫方 ID（例如 DUID，即 DHCP Unique Identifier）。它告知服务器网络中的哪个具体设备正在与其通信。

## RA Guard

---

RA guard 功能用于丢弃到达用户指定为不受信任的网桥端口且包含路由器通告（RA）消息的 IPv6 数据包，从而防止潜在的基于恶意 RA 消息的攻击或意外的网络配置错误。启用后，可将每个网桥端口设置为受信任或不受信任（默认情况下，所有网桥端口均设置为 RA 不受信任）。

In this example, the gateway router is connected to ether1 of an access switch, and hosts are connected to ether2-ether4. Only ether1 is trusted. If a rogue router or an attacker on ether4 sends RAs, the switch drops them, and the hosts keep the gateway router as their IPv6 gateway:

```mermaid
graph TB
    gw["<b>Gateway router</b><br />sends the valid RAs"] ---|"ether1, trusted-ra=yes<br />RAs are forwarded"| sw["<b>Access switch</b><br />bridge1 with ra-guard=yes"]
    sw ---|"ether2, untrusted"| h1["Host PC 1"]
    sw ---|"ether3, untrusted"| h2["Host PC 2"]
    sw ---|"ether4, untrusted<br />RAs are dropped"| rogue["Rogue router<br />sends RAs"]
```

Enable RA guard on the bridge and mark the uplink port to the gateway router as trusted:

```ros
/interface/bridge/add name=bridge1 ra-guard=yes
/interface/bridge/port/add bridge=bridge1 interface=ether1 trusted-ra=yes
/interface/bridge/port/add bridge=bridge1 interface=ether2
/interface/bridge/port/add bridge=bridge1 interface=ether3
/interface/bridge/port/add bridge=bridge1 interface=ether4
```

### The Problem: Why is this needed?

In IPv6, devices use ICMPv6 to auto-configure themselves.

Router Advertisements (Type 134): Routers broadcast these messages to tell hosts: "I am the gateway, and here is your network prefix."

The Threat: If a user accidentally connects a consumer router (like a home Wi-Fi router) or a malicious actor launches a tool (like `Rogue RA`) on an access port, that device will start broadcasting RAs.

The Result: Other hosts on the network will auto-configure their IPv6 addresses based on the rogue device and set the rogue device as their default gateway. This causes a Man-in-the-Middle attack or a complete denial of service.

### The Core Principle: "Trust vs. Untrust"

The fundamental principle of IPv6 RA Guard is logically identical to DHCP Snooping in IPv4. It creates a security boundary within the Layer 2 switch infrastructure by categorizing switch ports into two roles:

- Trusted Ports: Ports connected to legitimate, authorized IPv6 routers. These ports are allowed to send Router Advertisement (RA) packets.
- Untrusted Ports: Ports connected to end-user hosts. These ports are blocked from sending RA packets.

### Packet parsing process

For ports not configured as RA Trusted, the RA Guard parser traverses the extension header chain until it encounters a non-extension header. The parsing process and subsequent actions are governed by the following rules:

**Transport Layer Termination**: If the parser encounters a valid transport layer header—such as TCP, UDP, ESP, RSVP, or an encapsulated IPv4/IPv6 header—parsing terminates and the packet is forwarded (subject to standard bridge checks).

- Drop Conditions - The packet is discarded if:

1. It fails to contain a transport layer header.
2. The final extension header in the chain does not specify NO\_NEXT\_HEADER (59) in its "Next Header" field.
3. If the ICMP message type is found to be 134, the packet is dropped.

- Fragmentation Handling: These parsing rules apply exclusively to the first fragment of fragmented IPv6 packets. Subsequent fragments are forwarded regardless of their content, as they do not contain the protocol headers necessary for RA identification.

## Bridge Firewall

---

The bridge firewall implements packet filtering and thereby provides security functions that are used to manage data flow to, from, and through the bridge.

[Packet flow diagram](/docs/firewall-and-quality-of-service/packet-flow-in-routeros) shows how packets are processed through the router. Traffic between bridge ports passes only the bridge firewall, not the IP/IPv6 firewall. To filter it with `/ip/firewall/filter` rules too, set `use-ip-firewall=yes` in `/interface/bridge/settings` (see Bridge Settings). Packets that the switch chip forwards in hardware never reach the CPU, so neither firewall sees them (see Bridge Hardware Offloading).

There are two bridge firewall tables:

- **filter** - bridge firewall with three predefined chains:
  - **input** - filters packets, where the destination is the bridge (including those packets that will be routed, as they are destined to the bridge MAC address anyway).
  - **output** - filters packets, which come from the bridge (including those packets that have been routed normally).
  - **forward** - filters packets, which are to be bridged (note: this chain is not applied to the packets that should be routed through the router, just to those that are traversing between the ports of the same bridge).
- **nat** - bridge network address translation provides ways for changing source/destination MAC addresses of the packets traversing a bridge. Has two built-in chains:
  - **srcnat** - used for "hiding" a host or a network behind a different MAC address. This chain is applied to the packets leaving the router through a bridged interface.
  - **dstnat** - used for redirecting some packets to other destinations.

You can put packet marks in the bridge firewall (filter and NAT), which are the same as the packet marks in the IP firewall configured by `'/ip/firewall/mangle'`. In this way, packet marks put by the bridge firewall can be used in the 'IP firewall', and vice versa.

Footnotes:

- STP matchers are only valid if the destination MAC address is `01:80:C2:00:00:00/FF:FF:FF:FF:FF:FF` (Bridge Group address), also STP should be enabled.

- ARP matchers are only valid if mac-protocol is `arp` or `rarp`.

- VLAN matchers are only valid for `0x8100` or `0x88a8` ethernet protocols.

- IP or IPv6 related matchers are only valid if mac-protocol is either set to `ip` or `ipv6`.

- 802.3 matchers are only consulted if the actual frame is compliant with IEEE 802.2 and IEEE 802.3 standards. These matchers are ignored for other packets.

### Bridge Packet Filter

This section describes specific bridge filter options.

### Bridge NAT

This section describes specific bridge NAT options.

## See also

---

- [CRS1xx/2xx series switches](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)
- [Marvell Prestera switch chip features](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)
- [Switch chip features](/docs/bridging-and-switching/switch-chip-features)
- [MTU on RouterBOARD](/docs/hardware/mtu-in-routeros)
- [Layer2 misconfiguration](/docs/bridging-and-switching/user-guides/layer2-misconfiguration)
- [Bridge VLAN Table](/docs/bridging-and-switching/user-guides/bridge-vlan-table)
