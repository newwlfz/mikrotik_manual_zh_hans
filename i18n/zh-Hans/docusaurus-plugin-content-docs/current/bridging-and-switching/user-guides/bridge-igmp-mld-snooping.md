---
sidebar_key: "bridging-and-switching/user-guides/bridge-igmp-mld-snooping"
sidebar_position: 2
title: "Bridge IGMP/MLD snooping"
description: "本页介绍 MikroTik RouterOS 网桥的 IGMP/MLD 侦听功能：通过将组播流过滤到已订阅端口，实现高效的组播流量转发。内容涵盖 IGMP/MLD 版本配置选项、查询器检测、组播路由器状态，以及用于管理组播数据库条目的监控工具。"
tags:
  - 'igmp'
  - 'mld'
  - 'sdvoe'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T14:46:15.379Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

---

IGMP（Internet Group Management Protocol）和 MLD（Multicast Listener Discovery）侦听是网桥功能，使网桥能够被动侦听 IGMP/MLD 网络通信，并利用这些信息对组播流量进行智能转发决策。默认情况下，网桥会将所有组播流量泛洪到每个网桥端口，类似广播流量的处理方式。对于组播视频流或 SDVoE（Software Defined Video over Ethernet）部署等某些应用，这种默认行为可能并不理想。IGMP/MLD 侦听通过仅将组播流量转发到感兴趣的客户端已订阅的端口来解决此问题。请参阅下方的 IGMP/MLD 网络概念图。

RouterOS 网桥实现支持 IGMP 版本 1、2 和 3，以及 MLD 版本 1 和 2。该实现基于 RFC4541，各协议的规范分别定义于 RFC1112（IGMPv1）、RFC2236（IGMPv2）、RFC3376（IGMPv3）、RFC2710（MLDv1）和 RFC3810（MLDv2）。

:::warning
IGMPv3 和 MLDv2 不支持源特定组播转发。
:::

![IGMP/MLD querier router sends queries through a snooping bridge to three clients, which answer with membership reports (join, leave)](/img/bda205876bdd0bb4.webp)

仅当启用 [`igmp-snooping`](/docs/cli-reference/interface/bridge#igmp-snooping) 时，网桥才会处理 IGMP/MLD 消息。此外，网桥必须具有活动的 IPv6 地址才能处理 MLD 数据包。初始状态下，网桥不限制任何组播流量，并泛洪所有组播数据包。一旦检测到 IGMP/MLD 查询器（即收到 IGMP/MLD 查询消息，该消息可来自外部组播路由器，也可在启用 `multicast-querier` 时由本地网桥接口发出），网桥便开始限制未知的 IP 组播流量，并且仅转发组播数据库（MDB）中已知的组播流。IGMP 和 MLD 查询器检测相互独立运行；检测到 IGMP 查询器不会影响 IPv6 组播转发，反之亦然。查询器检测也不会限制非 IP 组播以及子网组和全节点组 224.0.0.0/24 和 ff02::1 的转发。

:::danger
配备 Marvell-98DX3236、Marvell-98DX224S 或 Marvell-98DX226S 交换芯片的 CRS3xx 系列设备，在检测到 IGMP 或 MLD 查询器后，无法区分非 IP、IPv4 和 IPv6 组播数据包。这意味着检测到查询器时，交换机会停止转发所有未知组播流量（无论采用何种协议）。该限制不适用于某些链路本地组播地址范围，例如 224.0.0.0/24 或 ff02::1。
:::

## 配置选项 {#configuration-options}

---

本节介绍网桥的 IGMP 和 MLD 侦听配置选项。

[`fast-leave`](/docs/cli-reference/interface/bridge/port#fast-leave)、[`multicast-router`](/docs/cli-reference/interface/bridge/port#multicast-router) 和 [`unknown-multicast-flood`](/docs/cli-reference/interface/bridge/port#unknown-multicast-flood) 属性在 [bridge port CLI 参考](/docs/cli-reference/interface/bridge/port) 中有说明。

## 监控与故障排除 {#monitoring-and-troubleshooting}

---

本节介绍 IGMP/MLD snooping 网桥的监控与故障排除选项。

要监控已学习的组播数据库（MDB）条目，请使用 `print` 命令。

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

要监控网桥接口的当前状态，请使用 `monitor` 命令。

```ros
[admin@MikroTik] /interface/bridge/monitor bridge1
                  state: enabled
    current-mac-address: 64:D1:54:C7:3A:59
            root-bridge: yes
         root-bridge-id: 0x8000.64:D1:54:C7:3A:59
         root-path-cost: 0
              root-port: none
             port-count: 3
  designated-port-count: 3
           fast-forward: no
       multicast-router: no
           igmp-querier: ether2 192.168.10.10
            mld-querier: ether2 fe80::e68d:8cff:fe39:3824
```

要监控网桥端口的当前状态，请使用 `monitor` 命令。

[`multicast-router`](/docs/bridging-and-switching/user-guides/docs/cli-reference/interface/bridge/port/monitor#multicast-router) 字段在 [bridge port monitor CLI 参考](/docs/bridging-and-switching/user-guides/docs/cli-reference/interface/bridge/port/monitor) 中说明。

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find]
              interface: ether2          ether3          ether4
                 status: in-bridge       in-bridge       in-bridge
            port-id: 0x80.1             0x80.2          0x80.3
                   role: designated-port designated-port designated-port
              edge-port: no              yes             yes
    edge-port-discovery: yes             yes             yes
    point-to-point-port: yes             yes             yes
           external-fdb: no              no              no
           sending-rstp: yes             yes             yes
               learning: yes             yes             yes
             forwarding: yes             yes             yes
       multicast-router: yes             no              no
       hw-offload-group: switch1         switch1         switch1
```

## 配置示例 {#configuration-examples}

---

下面介绍最常见的配置示例。部分示例使用带 VLAN 过滤的网桥，因此请务必先理解过滤原理：[网桥 VLAN 过滤](/docs/bridging-and-switching#bridge-vlan-filtering)、[网桥 VLAN 表](/docs/bridging-and-switching/user-guides/bridge-vlan-table)。

### 基本 IGMP snooping 配置 {#basic-igmp-snooping-configuration}

第一个示例仅由一个 IGMP snooping 网桥、一个组播源设备和几个组播客户端设备组成。参见下方的网络示意图。

![IGMP snooping bridge with a multicast server on ether2 and IGMP clients on ether3, ether4 and ether5](/img/33992ed3c8365049.webp)

首先，创建一个启用 IGMP snooping 的网桥接口。本示例中没有活动的 IGMP 查询器（没有组播路由器或代理），因此必须在同一网桥上启用本地 IGMP 查询器。可通过 [`multicast-querier`](/docs/cli-reference/interface/bridge#multicast-querier) 设置项完成。如果 LAN 中没有活动的 IGMP 查询器，未注册的 IP 组播流量将被泛洪，组播表项将始终从组播数据库中超时失效。

```ros
/interface/bridge
add igmp-snooping=yes multicast-querier=yes name=bridge1
```

然后，将必要的接口添加为网桥端口。

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
```

基本的 IGMP snooping 配置已完成。使用 "`/interface/bridge/mdb/print"` 命令监控活动的组播组。如有必要，可以在同一网桥接口上配置 IP 地址和 [DHCP server](/docs/network-management/dhcp/server#configuration-examples)。

### 使用 VLAN 的 IGMP snooping 配置 {#igmp-snooping-configuration-with-vlans}

第二个示例增加了一些复杂性。这里有两个 IGMP snooping 网桥，需要将组播流量隔离到不同的 VLAN 上。网络拓扑图如下。

![Two IGMP snooping bridges linked on sfp-sfpplus1, Bridge1 is the querier, multicast server and IGMP clients in untagged VLAN 10, PC1 and PC2 in VLAN 20, the link carries VLAN 10 untagged and VLANs 20 and 99 tagged](/img/106ab87a1a96eb99.webp)

首先，在两台设备上创建网桥，并将所需接口添加为网桥端口。要更改网桥端口的未标记 VLAN，请使用 `pvid` 设置。Bridge1 将充当 IGMP 查询器。以下是 Bridge1 的配置命令：

```ros
/interface/bridge
add igmp-snooping=yes multicast-querier=yes name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2 pvid=10
add bridge=bridge1 interface=ether3 pvid=10
add bridge=bridge1 interface=ether4 pvid=10
add bridge=bridge1 interface=ether5 pvid=20
add bridge=bridge1 interface=sfp-sfpplus1 pvid=10
```

Bridge2 的配置如下：

```ros
/interface/bridge
add igmp-snooping=yes name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether3 pvid=10
add bridge=bridge1 interface=ether4 pvid=10
add bridge=bridge1 interface=ether5 pvid=20
add bridge=bridge1 interface=sfp-sfpplus1 pvid=10
```

:::warning
网桥 IGMP 查询器的实现只能发送未打标签的 IGMP 查询。若需要发送带标签的 IGMP 查询，或需要在多个 VLAN 中生成 IGMP 查询，可以配合 [IGMP Proxy](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy) 或 [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) 配置 VLAN 接口。IGMP Proxy 的下游接口以及 PIM-SM 接口均可作为 IGMP 查询器运行。
:::

请务必为设备配置[管理访问](/docs/bridging-and-switching#management-access-configuration)。在使用 VLAN 过滤配置网桥时，这一步至关重要。在本示例中，将一个带有 IP 地址的 VLAN 99 接口添加到网桥。该 VLAN 将允许在带标签的 sfp-sfpplus1 端口上通过。以下是 Bridge1 的配置命令：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT network=192.168.99.0
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,sfp-sfpplus1 vlan-ids=99
```

Bridge2 的配置如下：

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.2/24 interface=MGMT network=192.168.99.0
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,sfp-sfpplus1 vlan-ids=99
```

添加网桥 VLAN 条目，并指定带标签和未打标签的端口。VLAN 99 条目已在配置管理访问时创建；现在只需添加 VLAN 10 和 VLAN 20。以下是 Bridge1 的配置命令：

```ros
/interface/bridge/vlan
add bridge=bridge1 untagged=ether2,ether3,ether4,sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=ether5 vlan-ids=20
```

Bridge2 的配置如下：

```ros
/interface/bridge/vlan
add bridge=bridge1 untagged=ether3,ether4,sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=ether5 vlan-ids=20
```

最后，启用 VLAN 过滤。以下是 Bridge1 和 Bridge2 的配置命令：

```ros
/interface/bridge/set [find name=bridge1] vlan-filtering=yes
```

此时，VLAN 和 IGMP snooping 已配置完成，设备应能通过端口通信。不过，建议更进一步，应用一些额外的过滤选项。在网桥端口上启用 `ingress-filtering` 和 `frame-types`。以下是 Bridge1 的配置命令：

```ros
/interface/bridge/port
set [find interface=ether2] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether3] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether4] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether5] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=sfp-sfpplus1] ingress-filtering=yes
```

Bridge2 的配置如下：

```ros
/interface/bridge/port
set [find interface=ether3] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether4] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether5] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=sfp-sfpplus1] ingress-filtering=yes
```

### 静态 MDB 条目 {#static-mdb-entries}

可以为 IPv4 和 IPv6 组播组创建静态 MDB 表项。例如，要在 VLAN 10 的 ether2 和 ether3 端口上为组播组 229.10.10.10 创建静态 MDB 表项，请使用以下命令：

```ros
/interface/bridge/mdb
add bridge=bridge1 group=229.10.10.10 ports=ether2,ether3 vid=10
```

使用 `print` 命令验证结果：

```ros
[admin@MikroTik] > /interface/bridge/mdb/print where group=229.10.10.10
Columns: GROUP, VID, ON-PORTS, BRIDGE
 # GROUP         VID  ON-PORTS  BRIDGE 
12 229.10.10.10   10  ether2    bridge1
                      ether3   
```

如果某个 IPv6 组播组不需要进行 snooping（监听），而是希望在所有端口和 VLAN 上泛洪，则可以在所有 VLAN 和端口（包括网桥接口本身）上创建静态 MDB 条目。使用以下命令为组播组 ff02::2 在所有 VLAN 和端口上创建静态 MDB 条目（请根据实际环境修改 `ports` 设置）：

```ros
/interface/bridge/mdb
add bridge=bridge1 group=ff02::2 ports=bridge1,ether2,ether3,ether4,ether5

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
