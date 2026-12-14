---
title: "VXLAN"
description: 'This page documents MikroTik RouterOS''s VXLAN implementation, covering its purpose in expanding VLAN IDs, configuration options for VXLAN interfaces and VTEPs, and forwarding table monitoring. It details settings like MTU, VNI, ARP handling, and multicast group management for Layer 2 overlays over UDP.'
tags:
  - 'vxlan'
source: https://manual.mikrotik.com/docs/7.25/bridging-and-switching/vxlan
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T16:02:13.534Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

---

虚拟可扩展局域网（Virtual eXtensible Local Area Network，VXLAN）是一种隧道协议，用于解决 IEEE 802.1Q 中 VLAN ID 数量有限（4096 个）的问题，其定义见 IETF RFC 7348。使用 VXLAN 后，标识符长度扩展到 24 位（16777216）。它在三层网络上构建二层覆盖方案，协议运行于 UDP 之上。RouterOS VXLAN 接口支持 IPv4 或 IPv6（自 7.6 版本起），但不支持双栈。

:::info
VXLAN 在 IPv4 下产生 50 字节开销，在 IPv6 下产生 70 字节开销。配置 VXLAN 时，建议确保封装后的以太网帧大小不超过底层网络的 MTU，可相应配置 MTU 或限制以太网帧的大小。
:::

只有同一 VXLAN 网段内的设备才能相互通信。每个 VXLAN 网段通过 24 位的网段 ID 标识，称为 VXLAN 网络标识符（VNI）。与大多数隧道不同，VXLAN 是一对多网络，而不仅是点对点。用于终止 VXLAN 隧道的 VXLAN 端点称为 VXLAN 隧道端点（VTEP）。RouterOS 仅支持静态配置的远程 VTEP。当需要通过 VXLAN 发送单播流量时，设备可以像学习型网桥那样动态学习对端端点的 IP 地址，并仅将流量转发给必要的 VTEP。对于需要泛洪（广播、未知单播和组播）到同一网段内所有 VTEP 的流量，VXLAN 可以使用组播，也可以使用带首端复制的单播，为每个远程 VTEP 发送一份副本。

## 配置选项 {#configuration-options}

---

本节介绍 VXLAN 接口和 VTEP 配置选项。

**子菜单：** `/interface/vxlan`

| 属性 | 说明 |
| :-- | :-- |
| **allow-fast-path** (*yes \| no*；默认：**yes**) | 是否允许 [Fast Path](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path) 处理。VXLAN 中分片和泛洪的数据包将通过慢速路径转发。对于使用 VRF 的 VXLAN 接口，Fast Path 将被禁用。该设置自 RouterOS 7.8 起可用。 |
| **arp** (*disabled \| enabled \| local-proxy-arp \| proxy-arp \| reply-only*；默认：**enabled**) | 地址解析协议设置<ul><li><span className="ros-icon-success"><code>disabled</code></span> - 接口不会使用 ARP</li><li><span className="ros-icon-success"><code>enabled</code></span> - 接口会使用 ARP</li><li><span className="ros-icon-success"><code>local-proxy-arp</code></span> - 路由器在该接口上执行代理 ARP，并向同一接口发送回复</li><li><span className="ros-icon-success"><code>proxy-arp</code></span> - 路由器在该接口上执行代理 ARP，并向其他接口发送回复</li><li><span className="ros-icon-success"><code>reply-only</code></span> - 接口仅回复源自 IP/ARP 表中作为静态条目输入的匹配 IP 地址/MAC 地址组合的请求。不会自动将动态条目存储到 IP/ARP 表中。因此，为保证通信成功，必须已存在有效的静态条目。</li></ul> |
| **arp-timeout** (*auto \| integer*；默认：**auto**) | ARP 记录在未收到 IP 数据包后在 ARP 表中保留的时长。`auto` 的值等于 IP/Settings 中 `arp-timeout` 的值，默认为 30s。 |
| **arp-accept** (*yes \| no*；默认：**no**) | 定义是否接受来自尚未出现在 ARP 表中的设备的免费 ARP（GARP）帧：<ul><li><span className="ros-icon-success"><code>no</code></span> - 不在 ARP 表中创建新条目</li><li><span className="ros-icon-success"><code>yes</code></span> - 在 ARP 表中创建新条目</li></ul> 该设置自 RouterOS 7.25.1 起可用。 |
| **bridge** (*name*；默认： ) | 将 VXLAN 接口添加为从属端口的 [网桥](/docs/user-guides/routing-and-networking-protocols/unicast/bgp) 接口名称。 |
| **bridge-pvid** (*integer 1..4094；* 默认：**1**) | 用于为动态网桥端口分配 PVID 参数。该属性仅在将 bridge vlan-filtering 设置为 yes 时生效。 |
| **checksum**(*yes \| no*；默认：**no**) | 该设置控制发送的外层 VXLAN 数据包是否计算 UDP 校验和： <br/><ul><li><span className="ros-icon-success"><code>no</code></span> – 发送的外层数据包中将 UDP 校验和设置为零。还可通过 IPv6 接收 UDP 校验和为零的 VXLAN 数据包。</li><li><span className="ros-icon-success"><code>yes</code></span> - 发送的外层数据包中计算 UDP 校验和。</li></ul> 若使用硬件卸载进行数据包传输，该设置将被忽略，行为默认为发送 UDP 校验和为零的数据包。 |
| **comment** (*string*；默认： ) | 接口的简要说明。 |
| **disabled** (*yes \| no*；默认：**no**) | 控制接口是否禁用。 |
| **dont-fragment**(*auto \| disabled \| enabled \| inherit*；默认：**auto**) | Don't Fragment（DF）标志控制数据包在通过网络发送前是否可拆分为更小的数据包（称为分片）。配置 VXLAN 时，该设置决定外层 IPv4 头中是否设置 DF 标志，并可在封装后的数据包超过出站接口 MTU 时控制数据包分片。该设置有以下选项： <br/><ul><li><span className="ros-icon-success"><code>auto</code></span> - 若设备支持 VXLAN 硬件卸载，dont-fragment 模式将按 <span className="ros-icon-success"><code>enabled</code></span> 方式运行。若不支持 VXLAN 硬件卸载，将使用 <span className="ros-background-accent-green-bolder"><code>inherit</code></span> 模式。</li><li><span className="ros-icon-success"><code>disabled</code></span> - 外层 IPv4 头中不设置 DF 标志，即数据包过大无法通过出站接口发送时可对其分片。VXLAN 使用 IPv6 底层网络时也允许数据包分片。在兼容设备上禁用硬件卸载。</li><li><span className="ros-icon-success"><code>enabled</code></span> - 外层 IPv4 头中始终设置 DF 标志，即数据包不会分片，超过出站接口 MTU 时将被丢弃。VXLAN 使用 IPv6 底层网络时也可避免数据包分片。</li><li><span className="ros-background-accent-green-bolder"><code>inherit</code></span> - 外层 IPv4 头的 DF 标志基于内层 IPv4 头的 DF 标志。若内层 IPv4 头设置了 DF 标志，外层 IPv4 头也将设置该标志。若数据包超过出站接口的 MTU 且设置了 DF 标志，数据包将被丢弃。若内层数据包不是 IP 数据包，外层 IPv4 头不设置 DF 标志，数据包可被分片。若内层数据包为 IPv6 数据包，外层 IPv4 头始终设置 DF 标志，数据包不能分片。请注意，VXLAN 使用 IPv6 底层网络时，该设置不起作用，处理方式与 <span className="ros-icon-success"><code>disabled</code></span> 相同。</li></ul> 该设置自 RouterOS 7.8 起可用。 |
| **group** (*IPv4 \| IPv6*；默认： ) | 指定后，可使用组播组地址在 VTEP 之间转发广播流量、未知单播流量和组播流量。该属性要求指定 `interface` 设置。接口将使用 IGMP 或 MLD 加入指定的组播组，并确保添加必要的 PIM 和 IGMP/MLD 配置。设置该属性后，`vteps-ip-version` 将自动更新为所用的组播 IP 版本。在兼容设备上禁用硬件卸载。 |
| **hw** (*yes \| no*；默认：**yes**) | 可禁用硬件卸载，仅适用于支持 VXLAN 硬件卸载的设备。 |
| **interface** (*name*；默认： ) | 用于组播转发的接口名称。该属性要求指定 `group` 设置。在兼容设备上禁用硬件卸载。 |
| **learning**(*yes \| no*；默认：**yes**) | 该设置控制是否从接收的数据包中动态学习内层源 MAC 地址和远程 VTEP 的 IP/IPv6 地址。 |
| **local-address** (*IPv4 \| IPv6*；默认： ) | 指定 VXLAN 接口的本地源地址。若未设置，将选择出站接口的一个 IP 地址作为 VXLAN 数据包的源地址。设置该属性后，`vteps-ip-version` 将自动更新为所用的本地 IP 版本。该设置自 RouterOS 7.7 起可用。 |
| **mac-address** (*MAC*；默认： ) | 接口的静态 MAC 地址。若未指定，将分配随机生成的 MAC 地址。 |
| **max-fdb-size** (*integer: 1*..65535**；默认：**4096**) | 限制 VXLAN 转发数据库（FDB）中可存储的 MAC 地址最大数量。 |
| **mtu** (*integer*；默认：**1500**) | 对于最大传输单元，VXLAN 接口默认将 MTU 设置为 1500。`l2mtu` 将根据关联的 `interface` 自动设置（减去与 VXLAN 头对应的 50 字节）。若未指定接口，将使用值为 65535 的 `l2mtu`。无法更改 `l2mtu`。 |
| **name** (*text*；默认：**vxlan1**) | 接口名称。 |
| **port** (*integer: 1*..65535**；默认：**4789**) | 用于监听并向远程 VTEP 发送数据包的 UDP 端口号。 |
| **rem-csum** (*both \| none \| rx \| tx*；默认：**none**) | 更改 VXLAN 接口的远程校验和卸载（RCO）设置。RCO 是一种可省略封装数据报内层校验和的技术，可由网络驱动程序卸载外层校验和的计算。但该技术需要更改封装协议，接收方也必须支持该技术。因此，该功能默认禁用，并提供该设置以确保与依赖该功能的系统兼容。 <br/> RCO 的详细说明见以下 Internet-Drafts： <br/> Remote checksum offload for VXLAN，draft-herbert-vxlan-rco-00。Remote checksum offload for encapsulation，draft-herbert-remotecsumoffload-00。 <br/> 若使用 <a href="/docs/bridging-and-switching/vxlan#hardware-offloaded-vxlan">硬件卸载</a>，该设置将被忽略，行为默认为 none。 |
| **ttl** (*auto \| integer: 0*..255**；默认：**auto**) | 指定出站数据包使用的 TTL 值。使用 `auto` 选项时，TTL 默认设置为 64。但 VXLAN 使用组播底层网络时，默认 TTL 设置为 1。若组播网络涉及路由，需将 TTL 提高到更高值。 |
| **vni** (*integer: 1..16777215*；默认： ) | VXLAN 网络标识符（VNI）。 |
| **vtep-vrf** (*name*；默认：**main**) | 为 VXLAN 接口设置 VRF，VTEP 将在该 VRF 上监听并建立连接。使用 `interface` 和组播 `group` 设置时不支持 VRF。同一 UDP `port` 不能在多个路由表同时使用。使用未设置为“main”的 VRF 时，将在兼容设备上禁用硬件卸载。该设置自 RouterOS 7.7 起可用。 |
| **vteps-ip-version** (*ipv4 \| ipv6*；默认：**ipv4**) | 静态配置的 VTEP 使用的 IP 协议版本。RouterOS VXLAN 接口不支持双栈，任何配置为相反 IP 版本的远程 VTEP 都将被忽略。设置组播 `group` 或 `local-address` 属性后，`vteps-ip-version` 将自动更新为所用的 IP 版本。使用 IPv6 将在兼容设备上禁用硬件卸载。该设置自 RouterOS 7.6 起可用。 |

**子菜单：** `/interface/vxlan/vteps`

| 属性 | 描述 |
| :-- | :-- |
| **comment**（*string*；默认值：） | 已配置 VTEP 的简要描述。 |
| **interface**（*name*；默认值：） | VXLAN 接口的名称。 |
| **remote-ip**（*IPv4 \| IPv6*；默认值：） | 定义 VTEP 端点的 IPv4 或 IPv6 地址，当 VXLAN 接口需要发送 BUM（广播、未知单播、组播）流量时使用该地址。该地址不用于访问控制。 |

## 转发表 {#forwarding-table}

---

自 RouterOS 7.9 起，可以监控从远程 VTEP 学习到的 MAC 地址。

**子菜单：** `/interface/vxlan/fdb`

| 属性 | 说明 |
| :-- | :-- |
| **interface**（*只读：*name**） | VXLAN 接口的名称。 |
| **mac-address**（*只读：MAC 地址*） | MAC 地址。 |
| **remote-ip**（*只读：IPv4 \| IPv6 地址*） | 远程 VTEP 的 IPv4 或 IPv6 目的地址。 |

```ros
[admin@MikroTik] > /interface/vxlan/fdb/print          
 0 remote-ip=2001::2 mac-address=56:FF:AA:1A:72:33 interface=vxlan1 

 1 remote-ip=2002::2 mac-address=AE:EC:C4:12:8B:B9 interface=vxlan1 

 2 remote-ip=192.168.10.20 mac-address=FE:AF:58:31:A7:B6 interface=vxlan2
```

## 配置示例 {#configuration-example}

---

本配置示例在两个静态配置的 VTEP 端点之间创建一条 VXLAN 隧道。

首先，在两台路由器上创建 VXLAN 接口。

```ros
/interface/vxlan
add name=vxlan1 port=4789 vni=10
```

接下来，在两台路由器上分别使用各自的 IPv4 目的地址配置 VTEP。两台设备均应具有通往该目的地址的有效路由。

```ros
# Router1
/interface/vxlan/vteps
add interface=vxlan1 remote-ip=192.168.10.10

# Router2
/interface/vxlan/vteps
add interface=vxlan1 remote-ip=192.168.20.20
```

配置完成。可以将 VXLAN 接口与其他以太网接口一起加入网桥。

## VXLAN 硬件卸载 {#hardware-offloaded-vxlan}

---

Starting from RouterOS version 7.18, initial support for hardware-offloaded VXLAN was introduced. This makes the offloaded VXLAN data plane possible, supporting encapsulation and decapsulation, and allowing for static one-to-one VLAN-to-VXLAN mappings within a vlan-filtering bridge. Refer to the [L3HW Device Support](/docs/bridging-and-switching/l3-hardware-offloading#l3hw-device-support) documentation for a list of compatible devices.

At this point, some known features are not yet implemented.

### Underlay (routing encapsulated VXLAN packets)

1. VTEPs are not supported over ECMP.

2. VTEPs are not supported over bond, bridge, VLAN interfaces (only stand-alone routed Ethernet interfaces are supported).

3. VTEPs are not supported over multicast.

4. VTEPs cannot operate within VRFs.

5. VTEPs are not supported with IPv6.

### Overlay (forwarding between Ethernet and VXLAN)

1. Routing between different VXLAN VNIs is not supported.

2. VTEPs are isolated, and there is no mechanism to control "horizon" between them.

3. Bridged VXLAN interfaces do not support IGMP snooping. When snooping is enabled, MDB entries on VXLAN are not offloaded, and multicast traffic gets restricted between Ethernet and VXLAN.

4. Bridged VXLAN interfaces are not supported by MLAG.

### Basic configuration example

In this example, static routing is used to reach remote VTEPs, but dynamic routing protocols like OSPF or BGP could also be used. The upstream interface has a higher MTU to support large packets and VXLAN encapsulation. Below is a network topology overview:

**sfp-sfpplus1** - upstream (underlay) interface  
**sfp-sfpplus3** - bridged port for untagged VLAN 10  
**sfp-sfpplus4** - bridged port for untagged VLAN 20  
**vxlan-10010** - overlay port for untagged VLAN 10  
**vxlan-10020** - overlay port for untagged VLAN 20

```routeros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/ethernet
set [ find default-name=sfp-sfpplus1 ] l2mtu=9500 mtu=9500
/interface/vxlan
add bridge=bridge1 bridge-pvid=10 local-address=192.168.1.1 name=vxlan-10010 vni=10010
add bridge=bridge1 bridge-pvid=20 local-address=192.168.1.1 name=vxlan-10020 vni=10020
/interface/bridge/port
add bridge=bridge1 interface=sfp-sfpplus3 pvid=10
add bridge=bridge1 interface=sfp-sfpplus4 pvid=20
/interface/vxlan/vteps
add interface=vxlan-10010 remote-ip=192.168.1.2
add interface=vxlan-10020 remote-ip=192.168.1.2
/ip/address
add address=192.168.1.1 interface=lo network=192.168.1.1
add address=192.168.10.10/24 interface=sfp-sfpplus1 network=192.168.10.0
/ip/route
add dst-address=192.168.1.2 gateway=192.168.10.20
/interface/ethernet/switch
set 0 l3-hw-offloading=yes
```
