---
sidebar_key: "bridging-and-switching"
title: "Bridging and Switching"
tags:
  - 'bridging'
  - 'stp'
  - 'arp'
source: https://manual.mikrotik.com/docs/bridging-and-switching
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T15:43:46.266Z"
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

The VLAN-related port settings [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types), [`ingress-filtering`](/docs/cli-reference/interface/bridge/port#ingress-filtering), [`pvid`](/docs/cli-reference/interface/bridge/port#pvid) and [`tag-stacking`](/docs/cli-reference/interface/bridge/port#tag-stacking) are described in the [bridge port CLI reference](/docs/cli-reference/interface/bridge/port).

### Bridge host table

The Bridge host table displays MAC addresses that have been learned on a bridge interface. When vlan-filtering is enabled, the table also shows the VLAN ID associated with each learned MAC address, enabling independent VLAN learning (IVL) mode.

```ros
[admin@MikroTik] > /interface/bridge/host/print where !local 
Flags: X - disabled, I - invalid, D - dynamic, L - local, E - external 
 #       MAC-ADDRESS        VID ON-INTERFACE       BRIDGE
0   D   CC:2D:E0:E4:B3:AA  300 ether3             bridge1
1   D   CC:2D:E0:E4:B3:AB  400 ether4             bridge1
```

### VLAN Example: Trunk and Access Ports

This section demonstrates how to configure a basic VLAN setup with one trunk port and multiple access ports. The trunk port (ether2) carries tagged VLAN traffic between switches or to a router, while access ports (ether6, ether7, ether8) connect to end devices and use untagged VLAN traffic.

![Switch with trunk port ether2 carrying VLAN 200, 300 and 400 tagged, and access ports ether6, ether7 and ether8 untagged in VLAN 200, 300 and 400](/img/dcbdce357964f958.webp)

#### Step 1: Create the Bridge Interface

Create a bridge interface with [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering) disabled. This is important because enabling VLAN filtering immediately restricts traffic, which could lock you out of the device before the configuration is complete. For detailed information on managing access to the device during VLAN configuration, refer to the [Management access configuration](/docs/bridging-and-switching#management-access-configuration) section.

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### Step 2: Add Bridge Ports and Configure PVID

Add the physical interfaces to the bridge and configure the Port VLAN ID (pvid) for access ports. The pvid determines which VLAN untagged traffic is assigned to when entering the bridge. The [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) setting controls what kind of traffic each port accepts: tagged only, untagged only, or both.

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 frame-types=admit-only-untagged-and-priority-tagged
```

#### Step 3: Create Bridge VLAN Table Entries

Create the bridge VLAN table entries. The trunk port (ether2) must be configured as a tagged member, meaning it will send and receive frames with VLAN tags. Access ports are automatically added as untagged members based on their pvid setting, so you only need to specify the tagged port in each VLAN entry.

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 vlan-ids=200
add bridge=bridge1 tagged=ether2 vlan-ids=300
add bridge=bridge1 tagged=ether2 vlan-ids=400
```

#### Step 4: Enable VLAN Filtering

Once all VLAN settings are configured, enable VLAN filtering on the bridge to activate the VLAN functionality.

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

#### Step 5: (Optional) Reject Untagged Traffic

As an optional security measure, you can set the bridge to reject untagged traffic by changing the frame-type. This prevents the default VLAN 1 (pvid=1) from being used and ensures only properly tagged traffic is accepted.

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

### VLAN Example - Trunk and Hybrid Ports

![Switch with trunk port ether2 carrying VLAN 200, 300 and 400 tagged, and hybrid ports ether6, ether7 and ether8, each untagged in one VLAN and tagged in the other two](/img/90b987271e134d95.webp)

Create a bridge with disabled [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering) to avoid losing access to the router before VLANs are completely configured. If you need management access to the bridge, see the [Management access configuration](/docs/bridging-and-switching#management-access-configuration) section.

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

Add bridge ports and specify `pvid` on hybrid VLAN ports to assign untagged traffic to the intended VLAN.  Use the [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) setting to accept only tagged packets on ether2.

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2 frame-types=admit-only-vlan-tagged
add bridge=bridge1 interface=ether6 pvid=200
add bridge=bridge1 interface=ether7 pvid=300
add bridge=bridge1 interface=ether8 pvid=400
```

Add Bridge VLAN entries and specify tagged ports in them. In this example, egress VLAN tagging is done on ether6, ether7, ether8 ports too, making them into hybrid ports. Bridge ports with [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) set to `admit-all` will be automatically added as untagged ports for the `pvid` VLAN.

```ros
/interface/bridge/vlan 
add bridge=bridge1 tagged=ether2,ether7,ether8 vlan-ids=200
add bridge=bridge1 tagged=ether2,ether6,ether8 vlan-ids=300
add bridge=bridge1 tagged=ether2,ether6,ether7 vlan-ids=400
```

In the end, when VLAN configuration is complete, enable Bridge VLAN Filtering.

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

An Optional step is to set `frame-types=admit-only-vlan-tagged` on the bridge interface in order to disable the default untagged VLAN 1 (`pvid=1`).

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

:::danger
You don't have to add access ports as untagged ports, because they will be added dynamically as untagged ports with the VLAN ID that is specified in `pvid`, you can specify just the trunk port as a tagged port. All ports that have the same `pvid` set will be added as untagged ports in a single entry. You must take into account that the bridge itself is a port and it also has a `pvid` value, this means that the bridge port also will be added as an untagged port for the ports that have the same `pvid`. You can circumvent this behavior by either setting different `pvid` on all ports (even the trunk port and bridge itself), or using `frame-type` set to `accept-only-vlan-tagged`.
:::

### VLAN Example - InterVLAN Routing by Bridge

![Switch with access ports ether6, ether7 and ether8 untagged in VLAN 200, 300 and 400, and bridge1 tagged in all three VLANs with the addresses 20.0.0.1/24, 30.0.0.1/24 and 40.0.0.1/24](/img/f659d62947a98802.webp)

Create a bridge with disabled [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering) to avoid losing access to the router before VLANs are completely configured.  If you need management access to the bridge, see the [Management access configuration](/docs/bridging-and-switching#management-access-configuration) section.

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

Add bridge ports and specify `pvid` for VLAN access ports to assign their untagged traffic to the intended VLAN. Use the [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) setting to accept only untagged packets.

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether6 pvid=200 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether7 pvid=300 frame-types=admit-only-untagged-and-priority-tagged
add bridge=bridge1 interface=ether8 pvid=400 frame-types=admit-only-untagged-and-priority-tagged
```

Add Bridge VLAN entries and specify tagged ports in them. In this example **bridge1** interface is the VLAN trunk that will send traffic further to do InterVLAN routing. Bridge ports with [`frame-types`](/docs/cli-reference/interface/bridge/port#frame-types) set to `admit-only-untagged-and-priority-tagged` will be automatically added as untagged ports for the `pvid` VLAN.

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1 vlan-ids=200
add bridge=bridge1 tagged=bridge1 vlan-ids=300
add bridge=bridge1 tagged=bridge1 vlan-ids=400
```

Configure VLAN interfaces on the **bridge1** to allow handling of tagged VLAN traffic at the routing level and set IP addresses to ensure routing between VLANs as planned.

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

In the end, when VLAN configuration is complete, enable Bridge VLAN Filtering:

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

An optional step is to set `frame-types=admit-only-vlan-tagged` on the bridge interface in order to disable the default untagged VLAN 1 (`pvid=1`).

```ros
/interface/bridge/set bridge1 frame-types=admit-only-vlan-tagged
```

Traffic can be routed with L3 HW offloading on certain devices. See more details on [L3 Hardware Offloading](/docs/bridging-and-switching/l3-hardware-offloading).

### Management access configuration

There are multiple ways to set up management access on a device that uses bridge VLAN filtering. Below are some of the most popular approaches to properly enable access to a router/switch. Start by creating a bridge without VLAN filtering enabled:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no
```

#### Untagged Access Without VLAN Filtering

In cases where VLAN filtering is not enabled on the bridge and management access via untagged traffic is required, the configuration is straightforward. The only necessary step is to assign an IP address directly to the bridge interface itself. Since the bridge operates at Layer 2 without VLAN tagging, any untagged traffic entering the bridge ports will be able to communicate with the IP address assigned to the bridge interface without additional configuration.

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

This approach provides the simplest method for accessing the router or switch for management purposes when VLAN filtering is not part of the network design.

#### Tagged Access Without VLAN Filtering

This method is used when you want to manage the router/switch using tagged VLAN traffic, but without enabling bridge VLAN filtering. In this scenario, a separate VLAN interface is created on top of the bridge to handle the tagged management traffic. This approach is useful when you need to access the device through a specific VLAN ID while keeping the bridge configuration simple and straightforward.

To configure tagged management access, first create a VLAN interface on the bridge with the desired VLAN ID, then assign an IP address to that VLAN interface. This allows the router to be reachable through the tagged VLAN while maintaining the bridge in its default state (without VLAN filtering enabled). The VLAN interface acts as a logical sub-interface that inherits the MAC address from the parent bridge interface.

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

This configuration creates a management VLAN (VLAN 99) on the bridge, making the device accessible at IP address 192.168.99.1 through any port that carries VLAN 99 tagged traffic.

#### Tagged Access with VLAN Filtering

In scenarios where VLAN filtering is enabled on the bridge and management access through tagged traffic is required, additional configuration steps are necessary. This method allows you to reach the router/switch management interface using a specific VLAN ID (VLAN 99 in this example) through tagged traffic on designated ports.

First, create a VLAN interface on top of the bridge and assign an IP address to it. This VLAN interface will handle the tagged management traffic:

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

Next, you must add the appropriate entries to the bridge VLAN table to permit tagged traffic on the ports where management access will be initiated. For instance, if you need to access the device from ports **ether3**, **ether4**, and **sfp-sfpplus1** using VLAN 99 tagged traffic, include the **bridge1** interface itself in the tagged port list (the bridge interface must be tagged to allow the VLAN interface to communicate with the switch CPU):

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,ether3,ether4,sfp-sfpplus1 vlan-ids=99
```

Once the VLAN table is properly configured, you can enable VLAN filtering on the bridge:

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

This configuration enables management access through tagged VLAN 99 traffic while maintaining the security benefits of VLAN filtering. The bridge interface itself is included as a tagged member to ensure proper communication between the VLAN interface and the switch CPU for routing and management purposes.

### Untagged Access with VLAN Filtering

When bridge VLAN filtering is enabled and you need to access the device using untagged traffic, you must ensure that the management VLAN interface uses the same VLAN ID as the untagged port VLAN ID (configured via the `pvid` parameter). This ensures that untagged traffic from access ports can properly communicate with the router's management interface.

First, create a VLAN interface on the bridge and assign an IP address to it, just as you would in the previous example. This VLAN interface will handle the management traffic:

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT
```

For example, if you want untagged ports **ether2** and **ether3** to be able to communicate with the VLAN 99 management interface, these ports must be configured with a `pvid` value that matches the management VLAN ID. Additionally, you need to add the bridge interface itself as a tagged port member in the VLAN table, which allows the router to process the tagged management traffic. You can also add additional tagged ports if needed for your specific network topology (see the previous examples for more details on tagged port configuration):

```ros
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan 
add bridge=bridge1 tagged=bridge1 untagged=ether2,ether3 vlan-ids=99
```

Once you have completed the VLAN table configuration, you can enable VLAN filtering on the bridge. This will activate all VLAN-related functionality and begin filtering traffic based on your VLAN settings:

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

#### Changing untagged VLAN for the bridge interface

In case VLAN filtering is used, it is possible to change the untagged VLAN ID for the bridge interface using the `pvid` setting. Note that creating routable VLAN interfaces and allowing tagged traffic on the bridge is a more flexible and generally recommended option.

First, create an IP address on the bridge interface.

```ros
/ip/address
add address=192.168.99.1/24 interface=bridge1
```

For example, untagged **bridge1** traffic should be able to communicate with untagged **ether2** and **ether3** ports and tagged **sfp-sfpplus1** port in VLAN 99. In order to achieve this, **bridge1**, **ether2**, **ether3** should be configured with the same `pvid` and sfp-sfpplus1 should be added as a tagged member.

```ros
/interface/bridge
set [find name=bridge1] pvid=99
/interface/bridge/port
set [find interface=ether2] pvid=99
set [find interface=ether3] pvid=99
/interface/bridge/vlan
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=bridge1,ether2,ether3 vlan-ids=99
```

After that you can enable VLAN filtering:

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

:::warning
If the connection to the router/switch through an IP address is not required, then steps for adding an IP address can be skipped since a connection to the router/switch through Layer2 protocols (e.g. MAC-telnet) will be working either way.
:::

### VLAN Tunneling (QinQ)

The RouterOS bridge is IEEE 802.1ad compliant and can filter VLAN IDs based on the Service VLAN ID (0x88a8) rather than the Customer VLAN ID (0x8100). The same principles can be applied as with IEEE 802.1Q VLAN filtering (the same setup examples can be used). Below is a topology for a common **Provider bridge**:

![SW1 and SW2 connected on ether3 with SVID 200 and SVID 300, R1 and R3 on ether1 in SVID 200, R2 and R4 on ether2 in SVID 300](/img/0285416b3135c6c9.webp)

In this example, **R1**, **R2**, **R3,** and **R4** might be sending any VLAN tagged traffic by 802.1Q (CVID), but **SW1** and **SW2** need to isolate traffic between routers in a way that **R1** is able to communicate only with **R3**, and **R2** is only able to communicate with **R4**. To do so, you can tag all ingress traffic with an SVID and only allow these VLANs on certain ports. Start by enabling the service tag 0x88a8, introduced by `802.1ad`, on the bridge. Use these commands on **SW1** and **SW2**:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x88a8
```

In this setup, **ether1** and **ether2** are going to be access ports (untagged), use the `pvid` parameter to tag all ingress traffic on each port, use these commands on **SW1** and **SW2**:

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200
add interface=ether2 bridge=bridge1 pvid=300
add interface=ether3 bridge=bridge1
```

Specify tagged and untagged ports in the bridge VLAN table. Use these commands on **SW1** and **SW2**:

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

When the bridge VLAN table is configured, you can enable bridge VLAN filtering. Use these commands on **SW1** and **SW2:**

```ros
/interface/bridge/set bridge1 vlan-filtering=yes 
```

:::danger
By enabling vlan-filtering you will be filtering out traffic destined to the CPU. Before enabling VLAN filtering you should make sure that you set up a Management port.

Note that if you are using the new EtherType/TPID 0x88a8 (service tag) and you also need a VLAN interface for your Service VLAN, you will also have to apply the `use-service-tag` parameter on the VLAN interface.
:::

:::danger
When `ether-type=0x8100` is configured, the bridge checks the outer VLAN tag to see if it is using EtherType `0x8100`. If the bridge receives a packet with an outer tag that has a different EtherType, it will mark the packet as [`untagged`](/docs/cli-reference/interface/bridge/vlan#untagged). Since RouterOS only checks the outer tag of a packet, it is not possible to filter 802.1Q packets when the 802.1ad protocol is used.
:::

:::warning
Currently, only MikroTik devices with Marvell Prestera switch are capable of hardware offloaded VLAN filtering using the Service tag, EtherType/TPID `0x88a8`.
:::

:::danger
Devices with switch chip Marvell-98DX3257 (e.g. CRS354 series) do not support VLAN filtering on 1Gbps Ethernet interfaces for other VLAN types (`0x88a8` and `0x9100`).
:::

### Tag stacking

A new VLAN tag can be forcefully added over any existing VLAN tags. This feature can be used to achieve a CVID stacking setup, where a CVID (0x8100) tag is added before an existing CVID tag. This type of setup is very similar to the Provider bridge setup. To achieve the same setup but with multiple CVID tags (CVID stacking) we can use the same topology:

![SW1 and SW2 connected on ether3 with CVID 200 and CVID 300, R1 and R3 on ether1 in CVID 200, R2 and R4 on ether2 in CVID 300](/img/ed256f307c0776d1.webp)

In this example **R1**, **R2**, **R3,** and **R4** might be sending any VLAN tagged traffic, it can be 802.1ad, 802.1Q or any other type of traffic, but **SW1** and **SW2** need to isolate traffic between routers in a way that **R1** is able to communicate only with **R3**, and **R2** is only able to communicate with **R4**. To do so, you can tag all ingress traffic with a new CVID tag and only allow these VLANs on certain ports. Start by selecting the proper EtherType, use these commands on **SW1** and **SW2**:

```ros
/interface/bridge
add name=bridge1 vlan-filtering=no ether-type=0x8100
```

In this setup, **ether1** and **ether2** will ignore any VLAN tags that are present and add a new VLAN tag. Use the `pvid` parameter to tag all ingress traffic on each port and allow `tag-stacking` on these ports. Use these commands on **SW1** and **SW2**:

```ros
/interface/bridge/port
add interface=ether1 bridge=bridge1 pvid=200 tag-stacking=yes
add interface=ether2 bridge=bridge1 pvid=300 tag-stacking=yes
add interface=ether3 bridge=bridge1
```

Specify tagged and untagged ports in the bridge VLAN table. You only need to specify the VLAN ID of the outer tag. Use these commands on **SW1** and **SW2**:

```ros
/interface/bridge/vlan
add bridge=bridge1 tagged=ether3 untagged=ether1 vlan-ids=200
add bridge=bridge1 tagged=ether3 untagged=ether2 vlan-ids=300
```

When the bridge VLAN table is configured, you can enable bridge VLAN filtering, which is required in order for the pvid parameter to have any effect. Use these commands on **SW1** and **SW2:**

```ros
/interface/bridge/set bridge1 vlan-filtering=yes
```

:::danger
By enabling vlan-filtering you will be filtering out traffic destined to the CPU; before enabling VLAN filtering you should make sure that you set up a Management port.
:::

### MVRP

Multiple VLAN Registration Protocol (MVRP) is a protocol based on Multiple Registration Protocol (MRP) which allows registering attributes (VLAN IDs in the case of MVRP) with other members of a Bridged LAN.

An MRP application can make or withdraw declarations of attributes which result in registration or leaving of those attributes with other MRP participants.

Here's how it works.

MRP consists of two parts:

- **Applicant** - responsible for sending declarations (or leaves). Its behavior can be configured on a per-port basis using the setting called `mvrp-applicant-state`, and per-VLAN using the `mvrp-forbidden` setting.
- **Registrar** - responsible for registering incoming declarations. Its configuration can be set per-port using the `mvrp-registrar-state` setting, and per-VLAN using the `mvrp-forbidden` setting.

**Registration Propagation:** Incoming registration on a bridge port dynamically makes that specific port a tagged VLAN member. Additionally, the attributes associated with this registration are spread to all active (forwarding) bridge ports as a declaration.

**Declaration Operation:** In case of MVRP, the configured VLANs get declared on each port, but they will only get configured as members of those VLANs when a declaration is received from the LAN (Registrar will register the VLAN). From the perspective of an end-station, a single declaration will be registered on each upstream port across the entire LAN. When another end-station declares the same attribute, a path of registrations will be made between the two (or more) end stations, see the picture below.

MVRP helps to dynamically propagate VLAN information throughout the bridged network and configure VLANs only on the needed ports. This makes the network efficient by avoiding unnecessary traffic flooding.

As noted before, MVRP is only active on ports that are forwarding. In the case of MSTP, declarations and registrations are made only if the port is forwarding in the MSTI in which the VLAN is mapped.

The point-to-point ports speed up the process of registration (or leaving). Manually configuring `point-to-point=yes` can be advantageous for non-Ethernet interfaces.

![MVRP declarations (D) and registrations (R) between endpoints A to D and bridges X and Y](/img/33d81c5bbb103a21.webp)

#### Property Reference

The port menu controls the applicant and registrar settings on a per-port basis. The [`mvrp-applicant-state`](/docs/cli-reference/interface/bridge/port#mvrp-applicant-state) and [`mvrp-registrar-state`](/docs/cli-reference/interface/bridge/port#mvrp-registrar-state) properties are described in the [bridge port CLI reference](/docs/cli-reference/interface/bridge/port), and their monitoring fields in the [bridge port monitor CLI reference](/docs/docs/cli-reference/interface/bridge/port/monitor).

To monitor the currently declared and registered VLAN IDs, use the `monitor` command.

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

All ports that are members of static VLANs or dynamic untagged VLANs created by the port `pvid` setting are treated as "fixed." This means the registrar disregards all MRP messages and remains registered (IN) for those VLANs.

When a VLAN is neither manually configured nor created by the port `pvid` setting, incoming registrations on a bridge port can dynamically designate that specific port as a tagged VLAN member. The [`mvrp-forbidden`](/docs/cli-reference/interface/bridge/vlan#mvrp-forbidden) feature allows creating a list of ports that are restricted from registering for a specific VLAN ID.

VLANs that are static or dynamic will be declared by the applicants unless this functionality is disabled by the port's `mvrp-applicant-state`, or by the VLAN's [`mvrp-forbidden`](/docs/cli-reference/interface/bridge/vlan#mvrp-forbidden) setting.

```ros
[admin@Mikrotik] /interface/bridge/vlan/mvrp/print where vlan-id=10
Columns: BRIDGE, PORT, VLAN-ID, REGISTRAR-STATE, APPLICANT-STATE, LAST-EVENT
 #  BRIDGE    PORT           VLAN-ID  REGISTRAR-STATE  APPLICANT-STATE  LAST-EVENT
 1  bridge67  sfp-sfpplus1        10  IN               Quiet Active     JoinIn    
 9  bridge67  sfp-sfpplus5        10  MT               Quiet Active     JoinEmpty 
17  bridge67  sfp-sfpplus9        10  MT               Quiet Active     JoinEmpty 
25  bridge67  sfp-sfpplus13       10  IN               Quiet Active     JoinIn 
```

## Fast Forward

---

Fast Forward allows forwarding packets faster under special conditions. When Fast Forward is enabled, then the bridge can process packets even faster since it can skip multiple bridge-related checks, including MAC learning. Below you can find a list of conditions that **MUST** be met in order for Fast Forward to be active:

- Bridge has `fast-forward` set to `yes`.
- Bridge has only 2 running ports.
- Both bridge ports support [Fast Path](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path), Fast Path is active on ports and globally on the bridge.
- Bridge Hardware Offloading is disabled.
- Bridge VLAN Filtering is disabled.
- Bridge DHCP snooping is disabled.
- `unknown-multicast-flood` is set to `yes`.
- `unknown-unicast-flood` is set to `yes`.
- `broadcast-flood` is set to `yes`.
- MAC address for the bridge matches a MAC address from one of the bridge slave ports.
- `horizon` for both ports is set to `none`.

:::warning
Fast Forward disables MAC learning; this is by design to achieve faster packet forwarding. MAC learning prevents traffic from flooding multiple interfaces, but MAC learning is not needed when a packet can only be sent out through just one interface.
:::

:::danger
Fast Forward is disabled when hardware offloading is enabled. Hardware offloading can achieve full wire-speed performance when it is active since it will use the built-in switch chip (if such exists on your device). Fast forward uses the CPU to forward packets. When comparing throughput results, you would get such results: Hardware offloading > Fast Forward > Fast Path > Slow Path.
:::

It is possible to check how many packets were processed by Fast Forward:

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
If packets are processed by Fast Path, then Fast Forward is not active. Packet count can be used as an indicator of whether Fast Forward is active or not.
:::

Fast Forward status can be monitored, for example:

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
Disabling or enabling fast-forward will temporarily disable all bridge ports for settings to take effect. This must be taken into account whenever changing this property in production environments since it can cause all packets to be temporarily dropped.
:::

## IGMP/MLD Snooping

---

The bridge supports IGMP/MLD snooping. It controls multicast streams and prevents multicast flooding on unnecessary ports. Its settings are placed in the bridge menu and it works independently on every bridge interface. Software-driven implementation works on all devices with RouterOS, but MikroTik devices with Marvell Prestera switch, and 88E6393X, 88E6191X, 88E6190 switch chips also support IGMP/MLD snooping with hardware offloading. See more details on [IGMP/MLD snooping manual](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping).

## DHCP Snooping and DHCP Option 82

---

DHCP Snooping and DHCP Option 82 are supported by bridge. The DHCP Snooping is a Layer2 security feature that prevents unauthorized DHCP servers from providing malicious information to users. In RouterOS, you can specify which bridge ports are trusted (where a known DHCP server resides and DHCP messages should be forwarded) and which are untrusted (usually used for access ports, received DHCP server messages will be dropped). The DHCP Option 82 is additional information (Agent Circuit ID and Agent Remote ID) provided by DHCP Snooping enabled devices that allows identifying the device itself and DHCP clients.

By default, DHCP snooping applies to all VLANs of the bridge. When [`vlan-filtering`](/docs/cli-reference/interface/bridge#vlan-filtering) is enabled, the `dhcp-snooping-vlan-ids` property limits it to the listed VLAN IDs. DHCP messages in other VLANs are forwarded without snooping, including DHCP server messages received on untrusted ports.

![DHCP snooping: SW1 and SW2 add option 82 and forward the DHCP Offer from the server on trusted ports, SW2 drops the Offer of a rogue DHCP server on untrusted ether3](/img/1e3b5abc626baf0c.webp)

In this example, SW1 and SW2 are DHCP Snooping and Option 82-enabled devices. Both switches carry client traffic in VLAN 10.

Create a bridge with VLAN filtering and assign the interfaces.

On SW1:

- ether1 is an untagged access port for DHCP clients.
- ether2 is the trusted tagged uplink to SW2.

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

- ether1 is the trusted tagged uplink from SW1.
- ether2 is the trusted tagged port to the DHCP server.
- ether3 is an untagged access port with an unauthorized (rogue) DHCP server connected to it. Leave it untrusted.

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
DHCP messages that already contain Option 82 are handled according to `dhcp-snooping-option82-policy`. On untrusted ports the default `drop` policy discards them, `keep` forwards them with the original option, and `replace` overwrites it with the values from `dhcp-agent-circuit-id` and `dhcp-agent-remote-id`. Messages received on trusted ports are always forwarded unchanged.
:::

Then enable DHCP snooping. By default it applies to all VLANs. `dhcp-snooping-vlan-ids` limits it to the listed VLANs, as in this example. Option 82 values can use predefined variables (`BRIDGEMAC`, `HOSTNAME`, `INTERFACE`, `VID`). See `dhcp-agent-circuit-id` and `dhcp-agent-remote-id`. If your DHCP server does not support Option 82, this step is optional. Use these commands on SW1 and SW2:

```ros
/interface/bridge
set [find where name="bridge"] dhcp-snooping=yes dhcp-snooping-vlan-ids=10 dhcp-agent-circuit-id="interface: \$(INTERFACE), vlan: \$(VID)" dhcp-agent-remote-id="ip: 192.168.88.1, identity: \$(HOSTNAME), mac: \$(BRIDGEMAC)"
```

Now both devices analyze the DHCP messages received on bridge ports. **SW1** adds and removes DHCP Option 82. **SW2** prevents rogue DHCP servers from receiving discovery messages and drops malicious DHCP server messages from ether3.

:::info
DHCP snooping is supported with hardware offloading on bonding interfaces.
:::

### DHCP Snooping Binding Table

The DHCP snooping binding database is a runtime table generated by a bridge and intended to store DHCP leases provided by DHCP servers connected to trusted ports. Each entry records the client’s MAC address, assigned IP address, lease expiration time, VLAN ID, and the physical interface on which the client was seen. The bridge can utilize this database to enhance security. Namely, when a frame arrives on an untrusted port, the switch verifies that the source MAC/IP pair matches a stored binding before forwarding the packet, thereby blocking traffic from rogue DHCP servers or spoofed hosts, preventing address‑theft attacks, and enabling features such as IP‑Source‑Guard, ARP‑Inspection.

The present implementation of the DHCPv4 snooping binding table has been built on top of the existing `/interface/bridge/host` table. The relevant DHCP information is retrieved from DHCP messages traversing the bridge. The binding table is only maintained when `arp-inspection` or `ip-source-guard` is enabled. With `dhcp-snooping` alone, the bridge still drops DHCP server messages received on untrusted ports, but no `dhcpv4-*` entries are created.

:::danger
The DHCP snooping binding table is cleared whenever the bridge interface configuration is changed, including enabling the `arp-inspection` or `ip-source-guard` features. As a result, IPv4 and ARP traffic on untrusted ports is interrupted until clients obtain or renew their DHCP leases. To repopulate the binding table more quickly, disable and re-enable the untrusted Ethernet interfaces or reboot the switch.
:::

The current status of the DHCP client is indicated by the `dhcpv4-status`. The possible status values are as follows: `searching`, `requesting`, `bound`, `renewing`, `rebinding`, `expired`, and `relay-agent`. The last one can appear only when a DHCP request message is received from a DHCP client hiding behind a relay agent.

The `dhcpv4-ip` shows the IP addresses granted by DHCP servers, while the `dhcpv4-server-id` column indicates the server ID. The `dhcpv4-expires-after` column shows the time left till the end of the current lease period provided by the DHCP server to a client.

When VLAN filtering is enabled on the bridge each host is identified not only by its MAC address, but by a pair MAC - VLAN ID.

The active DHCP binding table entries in Winbox:

![FDB with DHCP binding table in Winbox](/img/a51a51d564206202.png)

The active DHCP binding table entries in console:

![FDB with DHCP binding table in console](/img/509a91e9576f9771.png)

### ARP Inspection and IP Source Guard

ARP Inspection and IP Source Guard are Layer 2 security features that use the DHCP snooping binding table to prevent address spoofing attacks. ARP Inspection validates ARP packets against the binding database, dropping any that do not match. IP Source Guard validates the source IP address of IPv4 packets, dropping those not found in a binding entry for the ingress port. On trusted ports, all ARP packets and IP traffic are forwarded without verification.

First, enable DHCP snooping on the bridge and mark the ports connected to your DHCP server as trusted:

```ros
/interface/bridge/set [find name="bridge1"] dhcp-snooping=yes
/interface/bridge/port/set [find interface=ether1] trusted=yes
```

Enable ARP inspection and designate trusted ARP ports:

```ros
/interface/bridge/set [find name="bridge1"] arp-inspection=yes
/interface/bridge/port/set [find interface=ether1] trusted-arp=yes
```

Enable IP Source Guard:

```ros
/interface/bridge/set [find name="bridge1"] ip-source-guard=yes
```

To exempt a single access port from IP Source Guard while still rejecting DHCP server messages received on it, set `trusted-ipsg` instead of `trusted`:

```ros
/interface/bridge/port/set [find interface=ether5] trusted-ipsg=yes
```

:::warning
IP Source Guard blocks RouterOS MAC access features on untrusted ports. When you enable it, MAC Telnet, MAC WinBox and MAC ping through the bridge stop working, because their packets carry source address `0.0.0.0` and do not match a DHCP snooping binding entry.
:::

Print the bridge host table to verify that DHCP bindings are being learned:

```ros
/interface/bridge/host/print where dhcpv4-status
```

Check the `/interface/ethernet/switch/rule` to verify switch ACL rules are applied (supported only on Marvell Prestera switch chips):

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

Look for `bridge,warning` log entries to detect blocked packets:

```ros
/log/print where topics~"bridge" and topics~"warning"

2026-07-26 12:08:29 bridge,warning ether2: dropped IP packet on untrusted port - MAC/IP does not match binding table entry (IP=192.168.88.55, MAC=6c:3b:6b:eb:76:aa)

2026-07-26 13:55:02 bridge,warning ether2: dropped ARP packet on untrusted port - unknown MAC/IP combination (src IP=192.168.88.55, MAC=6c:3b:6b:eb:76:aa)
```

## DHCPv6 Snooping / DHCPv6 Shield

DHCPv6 Snooping is a Layer2 security feature that prevents unauthorized DHCPv6 servers from providing malicious information to users. In RouterOS, you can specify which bridge ports are trusted (where the known DHCPv6 server resides and DHCPv6 messages should be forwarded) and which are untrusted (usually used for access ports, received DHCPv6 server messages will be dropped, effectively implementing DHCPv6-Shield).

The DHCPv6 Option 18 (Interface-Id) and Option 37 (Remote-Id) are additional information provided by DHCPv6 Snooping enabled devices that allow identifying the device itself and DHCPv6 clients.

IPv6 allows a more granular approach as well as flexibility with the DHCPv6 Relay agent process. Functionally, these serve the exact same purpose as IPv4's Option 82: Option 18 acts as the Circuit ID (identifying the specific port/VLAN the client is attached to), and Option 37 acts as the Remote ID (identifying the relay agent or switch hardware itself).

- Option 18 - identifies the specific interface (port) on which the client's message was received. It ensures the server knows exactly where the request came through so it can apply the correct policy.
- Option 37 - identifies the relay agent (the switch or router) itself. It contains a unique caller ID (like the DUID—DHCP Unique Identifier). It tells the server which specific device in the network is talking to it.

## RA Guard

---

The RA guard feature is intended for discarding IPv6 packets containing router advertisement (RA) messages arriving on bridge ports specified by the user as untrusted ones, thereby allowing one to prevent potential rogue RA message-based attacks or accidental network misconfiguration. When enabled, it is possible to set each bridge port either as trusted or untrusted (by default all the bridge ports are set as RA untrusted).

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
