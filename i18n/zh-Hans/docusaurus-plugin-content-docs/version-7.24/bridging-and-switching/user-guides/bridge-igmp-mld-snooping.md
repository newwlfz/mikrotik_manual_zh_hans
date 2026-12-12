---
title: "Bridge IGMP/MLD snooping"
description: 'This page documents MikroTik RouterOS bridge features for IGMP/MLD snooping, enabling efficient multicast traffic forwarding by filtering streams to subscribed ports. It covers configuration options for IGMP/MLD versions, querier detection, multicast router states, and monitoring tools to manage multicast database entries.'
tags:
  - 'igmp'
  - 'mld'
  - 'sdvoe'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching/user-guides/bridge-igmp-mld-snooping
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T13:39:24.476Z"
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

![IGMP Configuration Diagram](/img/bda205876bdd0bb4.webp)

仅当启用 `igmp-snooping` 时，网桥才会处理 IGMP/MLD 消息。此外，网桥必须具有活动的 IPv6 地址才能处理 MLD 数据包。初始情况下，网桥不限制任何组播流量，并泛洪所有组播数据包。一旦检测到 IGMP/MLD 查询器（通过接收 IGMP/MLD 查询消息，该消息来自外部组播路由器，或在启用 `multicast-querier` 时从网桥接口本地发出），网桥就开始限制未知 IP 组播流量，并仅转发来自组播数据库（MDB）的已知组播流。IGMP 和 MLD 查询器检测相互独立；检测到 IGMP 查询器不会影响 IPv6 组播转发，反之亦然。查询器检测也不会限制非 IP 和链路本地组播组的转发，例如 224.0.0.0/24 和 ff02::1。

:::danger
配备 Marvell-98DX3236、Marvell-98DX224S 或 Marvell-98DX226S 交换芯片的 CRS3xx 系列设备，在检测到 IGMP 或 MLD 查询器后，无法区分非 IP、IPv4 和 IPv6 组播数据包。这意味着检测到查询器时，交换机会停止转发所有未知组播流量（无论采用何种协议）。该限制不适用于某些链路本地组播地址范围，例如 224.0.0.0/24 或 ff02::1。
:::

## 配置选项 {#configuration-options}

---

本节介绍网桥的 IGMP 和 MLD 侦听配置选项。

**子菜单：** `/interface/bridge`

| 属性 | 描述 |
| :-- | :-- |
| **igmp-snooping** （*yes \| no*；默认值：**no**） | 启用 IGMP 和 MLD 侦听。 |
| **igmp-version** （*2 \| 3*；默认值：**2**） | 当网桥接口作为 IGMP 查询器时，选择生成 IGMP 成员查询所使用的 IGMP 版本。仅当 `igmp-snooping` 和 `multicast-querier` 均设置为 `yes` 时，该属性才生效。 |
| **last-member-interval** （*time*；默认值：**1s**） | 当网桥端口上的最后一个客户端退订某个组播组，且网桥作为主动查询器时，网桥将发送组特定的 IGMP/MLD 查询，以确保没有其他客户端仍在订阅。该设置会更改这些查询的响应时间。如果在特定时间段内（<code>last-member-interval</code> * <code>last-member-query-count</code>）未收到成员报告，则该组播组会从组播数据库（MDB）中移除。 <br/> 如果网桥端口配置了 fast-leave，则会立即移除该组播组，不发送任何查询。 <br/> 仅当 <code>igmp-snooping</code> 和 <code>multicast-querier</code> 均设置为 <code>yes</code> 时，该属性才生效。 |
| **last-member-query-count** （*integer: 0..4294967295*；默认值：**2**） | `last-member-interval` 需要经过多少次，IGMP/MLD 侦听网桥才会停止转发某个组播流。仅当 `igmp-snooping` 和 `multicast-querier` 均设置为 `yes` 时，该属性才生效。 |
| **membership-interval** （*time*；默认值：**4m20s**） | 当在网桥端口上未收到 IGMP/MLD 成员报告时，组播数据库（MDB）中的条目在多长时间后被移除。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **mld-version** （*1 \| 2*；默认值：**1**） | 当网桥接口作为 MLD 查询器时，选择生成 MLD 成员查询所使用的 MLD 版本。仅当网桥具有活动的 IPv6 地址，且 `igmp-snooping` 和 `multicast-querier` 均设置为 `yes` 时，该属性才生效。 |
| **multicast-querier** （*yes \| no*；默认值：**no**） | 组播查询器会周期性生成 IGMP/MLD 通用成员查询，所有支持 IGMP/MLD 的设备都会以 IGMP/MLD 成员报告进行响应，通常由 PIM（组播）路由器或 IGMP Proxy 生成这些查询。 <br/> 通过此属性，你可以让启用了 IGMP/MLD 侦听的网桥生成 IGMP/MLD 通用成员查询。当二层网络中没有活动的查询器（PIM 路由器或 IGMP Proxy）时，应使用此属性。如果二层网络中没有组播查询器，组播数据库（MDB）将不会更新，已学习的条目会超时，IGMP/MLD 侦听将无法正常工作。 <br/> 仅生成未打标签的 IGMP/MLD 通用成员查询，IGMP 查询以网桥接口自身的 IPv4 地址作为源地址发送（参见 <code>querier-uses-bridge-address</code>），MLD 查询以网桥接口的 IPv6 链路本地地址发送。如果检测到外部 IGMP/MLD 查询器，网桥将不会发送查询（参见监控值 <code>igmp-querier</code> 和 <code>mld-querier</code>）。 <br/> 仅当 <code>igmp-snooping</code> 设置为 <code>yes</code> 时，该属性才生效。 |
| **multicast-router** （*disabled \| permanent \| temporary-query*；默认值：**temporary-query**） | 组播路由器端口是指连接组播路由器或查询器的端口。未注册的组播流和 IGMP/MLD 成员报告将发送到此端口。该设置会更改网桥接口自身的组播路由器状态。此属性可用于将 IGMP/MLD 成员报告和组播流量发送到网桥接口，以便进行进一步的组播路由或代理。仅当 <code>igmp-snooping</code> 设置为 <code>yes</code> 时，该属性才生效。<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 禁用网桥接口上的组播路由器状态。无论网桥接口上配置了什么，未注册的组播流和 IGMP/MLD 成员报告都不会发送到网桥接口。</li><li><span className="ros-icon-success"><code>permanent</code></span> - 启用网桥接口上的组播路由器状态。无论网桥接口上配置了什么，未注册的组播流和 IGMP/MLD 成员报告都会发送到网桥接口本身。</li><li><span className="ros-icon-success"><code>temporary-query</code></span> - 使用 IGMP/MLD 查询自动检测网桥接口上的组播路由器状态。</li></ul> |
| **querier-interval** （*time*；默认值：**4m15s**） | 更改检测到的查询器和组播路由器端口的超时时间。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **querier-uses-bridge-address** （*yes \| no*；默认值：**yes**） | 启用后，网桥 IGMP 查询器使用网桥接口自身的 IPv4 地址作为 IGMP 查询数据包的源地址，而不是默认的 0.0.0.0。某些组播客户端认为来自 0.0.0.0 的查询无效而不予响应，这可能导致侦听表条目超时时组播流中断。仅当 `igmp-snooping` 和 `multicast-querier` 均设置为 `yes` 且网桥接口已分配 IPv4 地址时，该属性才生效。此设置仅适用于 IPv4（IGMP）。MLD 查询始终使用网桥接口的 IPv6 链路本地地址。 |
| **query-interval** （*time*；默认值：**2m5s**） | 当网桥接口作为 IGMP/MLD 查询器时，更改发送 IGMP/MLD 通用成员查询的间隔。该间隔在发送最后一个启动查询后生效。仅当 `igmp-snooping` 和 `multicast-querier` 均设置为 `yes` 时，该属性才生效。 |
| **query-response-interval** （*time*；默认值：**10s**） | 当网桥作为 IGMP/MLD 查询器时，该设置会更改通用 IGMP/MLD 查询的响应时间。仅当 `igmp-snooping` 和 `multicast-querier` 均设置为 `yes` 时，该属性才生效。 |
| **startup-query-count** （*integer: 0..4294967295*；默认值：**2**） | 指定当网桥接口启用或活动查询器超时时，必须发送通用 IGMP/MLD 查询的次数。仅当 `igmp-snooping` 和 `multicast-querier` 均设置为 `yes` 时，该属性才生效。 |
| **startup-query-interval** （*time*；默认值：**31s250ms**） | 指定启动通用 IGMP/MLD 查询之间的间隔。仅当 `igmp-snooping` 和 `multicast-querier` 均设置为 `yes` 时，该属性才生效。 |

**子菜单：** `/interface/bridge/port`

| 属性 | 描述 |
| :-- | :-- |
| **fast-leave** （*yes \| no*；默认值：**no**） | 在网桥端口上启用 IGMP/MLD 快速离开功能。当收到 IGMP/MLD 离开消息时，网桥将停止向该网桥端口转发组播流量。仅当 `igmp-snooping` 设置为 `yes` 时，该属性才生效。 |
| **multicast-router** （*disabled \| permanent \| temporary-query*；默认值：**temporary-query**） | 组播路由器端口是指连接组播路由器或查询器的端口。未注册的组播流和 IGMP/MLD 成员报告将发送到此端口。该设置会更改网桥端口的组播路由器状态。此属性可用于将 IGMP/MLD 成员报告和组播流发送到特定网桥端口，以便进行进一步的组播路由或代理。仅当 <code>igmp-snooping</code> 设置为 <code>yes</code> 时，该属性才生效。<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 禁用网桥端口上的组播路由器状态。无论连接到该端口的是什么，未注册的组播流和 IGMP/MLD 成员报告都不会发送到该网桥端口。</li><li><span className="ros-icon-success"><code>permanent</code></span> - 启用网桥端口上的组播路由器状态。无论连接到该端口的是什么，未注册的组播流和 IGMP/MLD 成员报告都会发送到该网桥端口。</li><li><span className="ros-icon-success"><code>temporary-query</code></span> - 使用 IGMP/MLD 查询自动检测网桥端口上的组播路由器状态。</li></ul> |
| **unknown-multicast-flood** （*yes \| no*；默认值：**yes**） | 更改网桥端口上的组播泛洪选项。它仅控制出方向流量。启用时，网桥允许将组播数据包泛洪到指定的网桥端口；禁用时，网桥会限制组播流量泛洪到指定的网桥端口。该设置影响所有组播流量，包括非 IP、IPv4、IPv6 以及链路本地组播范围（例如 224.0.0.0/24 和 ff02::1）。 <br/> 请注意，当启用 <code>igmp-snooping</code> 且检测到 IGMP/MLD 查询器时，网桥会自动限制未知 IP 组播的泛洪，因此对于 IGMP/MLD 侦听部署而言，该设置并非必需。 <br/> 当此设置与 <code>igmp-snooping</code> 一起使用时，网桥端口上唯一允许的组播流量是来自 MDB 表的已知组播。 |

**子菜单：** `/interface/bridge/mdb`

| Property | Description |
| :-- | :-- |
| **bridge** (*name*; Default: ) | The bridge interface to which the MDB entry is going to be assigned. |
| **disabled** (*yes \| no*; Default: **no**) | Disables or enables the static MDB entry. |
| **group** (*ipv4 \| ipv6 address*; Default: ) | The IPv4 or IPv6 multicast address. Static entries for link-local multicast groups 224.0.0.0/24 and ff02::1 cannot be created, as these packets are always flooded on all ports and VLANs. |
| **ports** (*name*; Default: ) | The list of bridge ports to which the multicast group will be forwarded. |
| **vid** (*integer: 1..4094*; Default: ) | The VLAN ID on which the MDB entry will be created, only applies when `vlan-filtering` is enabled. When the VLAN ID is not specified, the entry will work in shared-VLAN mode and dynamically apply on all defined VLAN IDs for particular ports. |

## Monitoring and troubleshooting

---

This section describes the IGMP/MLD snooping bridge monitoring and troubleshooting options.

To monitor learned multicast database (MDB) entries, use the `print` command.

**Sub-menu:** `/interface/bridge/mdb`

| Property | Description |
| :-- | :-- |
| **bridge** (*read-only: *name**) | Shows the bridge interface the entry belongs to. |
| **group** (*read-only:* *ipv4 \| ipv6 address*) | Shows a multicast group address. |
| **on-ports** (*read-only: name*) | Shows the bridge ports that are subscribed to a certain multicast group. |
| **vid** (*read-only: integer*) | Shows the VLAN ID for the multicast group, only applies when `vlan-filtering` is enabled. |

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

To monitor the current status of a bridge interface, use the `monitor` command.

**Sub-menu:** `/interface/bridge`

| Property | Description |
| :-- | :-- |
| **igmp-querier** (*none*\| *interface & IPv4 address*) | Shows a bridge port and source IP address from the detected IGMP querier. Only shows the detected external IGMP querier, the local bridge IGMP querier (including IGMP proxy and PIM) will not be displayed. The monitoring value appears only when `igmp-snooping` is enabled. |
| **mld-querier** (*none*\| *interface & IPv6 address*) | Shows a bridge port and source IPv6 address from the detected MLD querier. Only shows the detected external MLD querier, the local bridge MLD querier will not be displayed. The monitoring value appears only when `igmp-snooping` is enabled and the bridge has an active IPv6 address. |
| **multicast-router** (*yes \| no*) | Shows if a multicast router is detected on the bridge interface. The monitoring value appears only when `igmp-snooping` is enabled. |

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

To monitor the current status of bridge ports, use the `monitor` command.

**Sub-menu:** `/interface/bridge/port`

| Property | Description |
| :-- | :-- |
| **multicast-router** (*yes \| no*) | Shows if a multicast router is detected on the port. Monitoring value appears only when `igmp-snooping` is enabled. |

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find]
              interface: ether2          ether3          ether4
                 status: in-bridge       in-bridge       in-bridge
            port-number: 1               2               3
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

## Configuration examples

---

Below are described the most common configuration examples. Some examples are using a bridge with VLAN filtering, so make sure to understand the filtering principles first - [bridge VLAN filtering](/docs/bridging-and-switching#bridge-vlan-filtering), [bridge VLAN table](/docs/bridging-and-switching/user-guides/bridge-vlan-table).

### Basic IGMP snooping configuration

The first example consists only of a single IGMP snooping bridge, a single multicast source device, and a couple of multicast client devices. See a network scheme below.

![IGMP Basic Setup Diagram](/img/33992ed3c8365049.webp)

First, create a bridge interface with enabled IGMP snooping. In this example, there is no active IGMP querier (no multicast router or proxy), so a local IGMP querier must be enabled on the same bridge. This can be done with a `multicast-querier` setting. If there is no active IGMP querier in the LAN, the unregistered IP multicast will be flooded and multicast entries will always timeout from the multicast database.

```ros
/interface/bridge
add igmp-snooping=yes multicast-querier=yes name=bridge1
```

Then add the necessary interfaces as bridge ports.

```ros
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=ether3
add bridge=bridge1 interface=ether4
add bridge=bridge1 interface=ether5
```

The basic IGMP snooping configuration is finished. Use "`/interface/bridge/mdb/print"` command to monitor the active multicast groups. If necessary, you can configure an IP address and [DHCP server](/docs/network-management/dhcp#configuration-examples) on the same bridge interface.

### IGMP snooping configuration with VLANs

The second example adds some complexity. There are two IGMP snooping bridges and we need to isolate the multicast traffic on a different VLAN. See a network scheme below.

![IGMP VLAN Setup Diagram](/img/106ab87a1a96eb99.webp)

First, create a bridge on both devices and add the needed interfaces as bridge ports. To change the untagged VLAN for a bridge port, use the `pvid` setting. Bridge1 will be acting as an IGMP querier. Below are the configuration commands for Bridge1:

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

And for the Bridge2:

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
Bridge IGMP querier implementation can only send untagged IGMP queries. In case tagged IGMP queries should be sent or IGMP queries should be generated in multiple VLANs, you can configure VLAN interfaces alongside [IGMP Proxy](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy) or [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm). The downstream interfaces of the IGMP Proxy, as well as PIM-SM interfaces, can operate as IGMP queriers.
:::

Make sure to configure [management access](/docs/user-guides#management-access-configuration) for devices. It is essential when configuring a bridge with VLAN filtering. In this example, a VLAN 99 interface with an IP address is added to the bridge. This VLAN will be allowed on the tagged sfp-sfpplus1 port. Below are configuration commands for the Bridge1:

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.1/24 interface=MGMT network=192.168.99.0
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,sfp-sfpplus1 vlan-ids=99
```

And for the Bridge2:

```ros
/interface/vlan
add interface=bridge1 name=MGMT vlan-id=99
/ip/address
add address=192.168.99.2/24 interface=MGMT network=192.168.99.0
/interface/bridge/vlan
add bridge=bridge1 tagged=bridge1,sfp-sfpplus1 vlan-ids=99
```

Add bridge VLAN entries and specify tagged and untagged ports. The VLAN 99 entry was already created when configuring management access; only VLAN 10 and VLAN 20 should be added now. Below are the configuration commands for Bridge1:

```ros
/interface/bridge/vlan
add bridge=bridge1 untagged=ether2,ether3,ether4,sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=ether5 vlan-ids=20
```

And for the Bridge2:

```ros
/interface/bridge/vlan
add bridge=bridge1 untagged=ether3,ether4,sfp-sfpplus1 vlan-ids=10
add bridge=bridge1 tagged=sfp-sfpplus1 untagged=ether5 vlan-ids=20
```

Last, enable VLAN filtering. Below is the configuration command for Bridge1 and Bridge2:

```ros
/interface/bridge/set [find name=bridge1] vlan-filtering=yes
```

At this point, VLANs and IGMP snooping are configured and devices should be able to communicate through ports. However, it is recommended to go even a step further and apply some additional filtering options. Enable `ingress-filtering` and `frame-types` on bridge ports. Below are the configuration commands for Bridge1:

```ros
/interface/bridge/port
set [find interface=ether2] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether3] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether4] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether5] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=sfp-sfpplus1] ingress-filtering=yes
```

And for the Bridge2:

```ros
/interface/bridge/port
set [find interface=ether3] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether4] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=ether5] ingress-filtering=yes frame-types=admit-only-untagged-and-priority-tagged
set [find interface=sfp-sfpplus1] ingress-filtering=yes
```

### Static MDB entries

Since RouterOS version 7.7, it is possible to create static MDB entries for IPv4 and IPv6 multicast groups. For example, to create a static MDB entry for multicast group 229.10.10.10 on ports ether2 and ether3 on VLAN 10, use the command below:

```ros
/interface/bridge/mdb
add bridge=bridge1 group=229.10.10.10 ports=ether2,ether3 vid=10
```

Verify the results with the `print` command:

```ros
[admin@MikroTik] > /interface/bridge/mdb/print where group=229.10.10.10
Columns: GROUP, VID, ON-PORTS, BRIDGE
 # GROUP         VID  ON-PORTS  BRIDGE 
12 229.10.10.10   10  ether2    bridge1
                      ether3   
```

In case a certain IPv6 multicast group does not need to be snooped and it is desired to be flooded on all ports and VLANs, it is possible to create a static MDB entry on all VLANs and ports, including the bridge interface itself. Use the command below to create a static MDB entry for multicast group ff02::2 on all VLANs and ports (modify the `ports` setting for your particular setup):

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
