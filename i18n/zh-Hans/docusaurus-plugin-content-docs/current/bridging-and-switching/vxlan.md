---
sidebar_key: "bridging-and-switching/vxlan"
sidebar_position: 6
title: "VXLAN"
description: "配置 VXLAN 接口和静态 VTEP，在 IPv4 或 IPv6 上桥接二层网络与 VLAN，检查转发表，规划 MTU，并了解硬件卸载限制。"
tags:
  - 'vxlan'
source: https://manual.mikrotik.com/docs/bridging-and-switching/vxlan
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T15:43:46.266Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

VXLAN（Virtual eXtensible Local Area Network）通过路由式 IP 网络承载二层帧。它使用 UDP 和 24 位 VXLAN Network Identifier（VNI）来区分覆盖网络。更大的标识符空间解决了 IEEE 802.1Q 的 4096 个 VLAN 限制。[RFC 7348](https://www.rfc-editor.org/rfc/rfc7348) 定义了该协议。

VXLAN Tunnel Endpoint（VTEP）负责封装和解封装帧。一个 VXLAN 接口可以有多个远程 VTEP，因此它形成的是一对多覆盖网络，而不是点对点链路。在 `/interface/vxlan/vteps` 中配置静态远程 VTEP，或使用 [EVPN](/docs/user-guides/routing-and-networking-protocols/unicast/evpn) 发现 VTEP 并通过 BGP 分发 MAC 可达性。

RouterOS 支持 IPv4 和 IPv6 底层网络。一个 VXLAN 接口使用一个底层地址族，而不是双栈 VTEP 列表。底层路由表选择出接口，并在未设置 `local-address` 时选择其源地址。设置 `vtep-vrf` 可使用另一个 VRF 中的底层网络；覆盖网桥可保留在 `main` 中。

## 使用静态 VTEP 连接两个二层网络 {#connect-two-layer-2-networks-with-static-vteps}

本示例在两台路由器之间扩展一个以太网段。每台路由器在 `ether2` 上有一个路由型底层网络，并使用单独的 `bridge1` 承载叠加网络。该配置保留底层网络的第 3 层边界，同时允许连接到叠加网桥的主机在第 2 层通信。VXLAN 会增加封装开销，且不提供加密。

Router1 使用 `192.0.2.2` 和 `10.255.110.2`；Router2 使用 `192.0.2.3` 和 `10.255.110.3`。底层网络地址位于直连子网，因此无需额外的静态路由。在路由型底层网络中，请先添加通往远程 VTEP 地址的路由，再配置隧道。

**Router1:**

```ros
/interface/bridge/add name=bridge1 protocol-mode=none
/ip/address/add address=192.0.2.2/24 interface=ether2
/ip/address/add address=10.255.110.2/24 interface=bridge1
/interface/vxlan/add name=vxlan110 vni=110 \
    local-address=192.0.2.2 bridge=bridge1
/interface/vxlan/vteps/add interface=vxlan110 \
    remote-ip=192.0.2.3
```

**Router2:**

```ros
/interface/bridge/add name=bridge1 protocol-mode=none
/ip/address/add address=192.0.2.3/24 interface=ether2
/ip/address/add address=10.255.110.3/24 interface=bridge1
/interface/vxlan/add name=vxlan110 vni=110 \
    local-address=192.0.2.3 bridge=bridge1
/interface/vxlan/vteps/add interface=vxlan110 \
    remote-ip=192.0.2.2
```

`bridge` 属性将 VXLAN 接口作为动态端口添加到网桥。将面向第 2 层主机的以太网端口添加到同一网桥。不要仅将这些主机桥接到底层以太网端口：两个物理底层端口之间的流量不会进入 VXLAN。

两个端点必须使用相同的 VNI 和 UDP 端口。默认的目标端口和监听端口为 4789。在底层防火墙中允许 VTEP 地址之间的 UDP 流量。

Ping 远程 overlay 地址以检查隧道：

```ros
/ping 10.255.110.3 count=3
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 10.255.110.3                               56  64 870us     
    1 10.255.110.3                               56  64 391us     
    2 10.255.110.3                               56  64 588us     
    sent=3 received=3 packet-loss=0% min-rtt=391us avg-rtt=616us 
   max-rtt=870us 
```

流量通过后，`/interface/vxlan/fdb/print` 会将远端 MAC 地址映射到其 VTEP：

```text
Columns: INTERFACE, REMOTE-IP, MAC-ADDRESS
#  INTERFACE  REMOTE-IP  MAC-ADDRESS      
0  vxlan110   192.0.2.3  56:9E:4C:61:01:68
```

## 在 VXLAN 上承载 VLAN {#carry-vlans-over-vxlan}

VLAN ID 与 VNI 是相互独立的标识符。网桥 VLAN 过滤决定哪些 VLAN 进入 VXLAN 接口。不带标签的服务通常采用 VLAN 到 VNI 的一对一映射。带标签的 VXLAN 网桥端口可通过一个 VNI 承载多个 VLAN。

本示例延续前文的拓扑，在同一个 VNI 中包含未打标签的 VLAN 10 和已打标签的 VLAN 20。Router1 和 Router2 在 `ether2` 上分别保留 underlay 地址 `192.0.2.2/24` 和 `192.0.2.3/24`。添加以下对象，同时不要重新分配 underlay 地址。

**Router1:**

```ros
/interface/bridge/add name=bridge-vlan protocol-mode=none \
    pvid=10 vlan-filtering=yes
/ip/address/add address=10.255.70.1/24 interface=bridge-vlan
/interface/vxlan/add name=vxlan10070 vni=10070 \
    local-address=192.0.2.2 bridge=bridge-vlan bridge-pvid=10
/interface/vxlan/vteps/add interface=vxlan10070 \
    remote-ip=192.0.2.3
/interface/vlan/add name=vlan20 interface=bridge-vlan vlan-id=20
/ip/address/add address=10.255.72.1/24 interface=vlan20
/interface/bridge/vlan/add bridge=bridge-vlan vlan-ids=20 \
    tagged=bridge-vlan,vxlan10070
```

**Router2:**

```ros
/interface/bridge/add name=bridge-vlan protocol-mode=none \
    pvid=10 vlan-filtering=yes
/ip/address/add address=10.255.70.3/24 interface=bridge-vlan
/interface/vxlan/add name=vxlan10070 vni=10070 \
    local-address=192.0.2.3 bridge=bridge-vlan bridge-pvid=10
/interface/vxlan/vteps/add interface=vxlan10070 \
    remote-ip=192.0.2.2
/interface/vlan/add name=vlan20 interface=bridge-vlan vlan-id=20
/ip/address/add address=10.255.72.3/24 interface=vlan20
/interface/bridge/vlan/add bridge=bridge-vlan vlan-ids=20 \
    tagged=bridge-vlan,vxlan10070
```

PVID 会为网桥和 VXLAN 端口创建 VLAN 10 的未打标签成员关系。显式的 VLAN 20 条目会使网桥接口和 VXLAN 端口成为带标签成员，从而允许路由器的本地 `vlan20` 接口与远端 VTEP 交换带标签的帧。有关物理接入端口和 trunk 端口的配置，请参阅[网桥 VLAN 配置](/docs/bridging-and-switching/user-guides/bridge-vlan-table)。

检查两个 overlay 子网：

```ros
/ping 10.255.70.3
/ping 10.255.72.3
```

## 转发单播和 BUM 流量 {#forward-unicast-and-bum-traffic}

VXLAN 转发数据库（FDB）将内部源 MAC 地址与远程 VTEP 地址关联。设置 `learning=yes` 时，收到的数据包会动态创建这些映射。之后，单播帧只能发送到拥有目标 MAC 的 VTEP。设置 `learning=no` 可禁止这种学习。静态 VTEP 表项仍可用于泛洪，并且不是入站访问控制规则。

广播、未知单播和组播（BUM）流量需要复制：

- **单播头端复制** 向每个静态远程 VTEP 发送一份副本。未配置组播 `group` 时，这是默认方式。
- **组播底层网络** 将 BUM 流量发送到配置的组播 `group`。请同时设置 `group` 和 `interface`；仅设置其中一个属性会被拒绝。

`interface` 属性有两个作用。路由器在该接口上加入组，并且 VXLAN 通过该接口发送外层数据包，无论底层路由将该组指向何处。环回接口无法将这些数据包传出路由器，因此即使 `local-address` 是环回地址，也需要一个能到达组播接收方的接口。

例如，该接口在底层接口上使用组播组 `239.255.10.30`：

```ros
/interface/vxlan/add name=vxlan10030 vni=10030 \
    local-address=192.0.2.2 group=239.255.10.30 \
    interface=ether2 bridge=bridge1
```

在其他 VTEP 上配置相同的 VNI、组和 UDP 端口，并使用各自的本地地址。组播泛洪不需要静态 VTEP 条目。路由器通过 IGMP 或 MLD 加入该组。路由式组播底层网络还需要组播路由（例如 PIM）以及足够的 `ttl`。自动 TTL 在组播时为 1，在单播底层数据包中为 64。

VXLAN 接口不会为每个远程 VTEP 维护单独的组播数据库。当启用 IGMP-snooping 的网桥将组转发到具有多个静态 VTEP 的 VXLAN 端口时，VXLAN 可以将其复制到所有这些 VTEP。需要独立的泛洪域时，请使用单独的 VXLAN 接口。

配置的 UDP `port` 是侦听端口，也是目的端口。RouterOS 会根据内层数据包字段改变外层源端口，为负载均衡提供熵。每个 VTEP 都必须能够访问远程侦听端口。VTEP 之间的 NAT 必须为由熵派生的源端口维护返回映射，并将传入流量转发到 NAT 后面的 VTEP；不要假设源端口也是 4789。

## 检查 Overlay 并排查故障 {#check-the-overlay-and-troubleshoot-failures}

发送流量后，检查接口、静态 VTEP 和学习到的映射：

```ros
/interface/vxlan/print detail
/interface/vxlan/vteps/print
/interface/vxlan/fdb/print
/interface/bridge/host/print
```

按顺序沿路径排查：

1. **检查底层路由。** Ping 远程 VTEP 地址，并确认该路由使用预期的接口和路由表。允许已配置的 UDP 端口及其返回流量通过底层防火墙。
2. **比较 VNI、UDP 端口和地址族。** 两个端点需要使用相同的 VNI 和端口。与接口的 `vteps-ip-version` 不一致的远程 VTEP 会被忽略。一个 VNI 只能分配给路由器上的一个 VXLAN 接口。
3. **检查 Overlay 网桥。** Overlay 网桥中应包含 VXLAN 接口，而不是经过路由的底层端口。对于 VLAN 过滤网桥，还应检查 PVID 以及 tagged 或 untagged 成员关系。
4. **检查学习功能。** 在 `learning=no` 时或流量到达之前，FDB 为空是预期现象。当不存在 FDB 映射时，静态 VTEP 条目仍可泛洪流量。
5. **检查数据包大小。** 在设置 DF 的情况下，逐步减小内层数据包大小进行测试。如果大帧消失，请降低 VXLAN MTU 或增大底层 MTU。
6. **抓取底层数据包。** 在两个端点比较 VNI、UDP 端口和内层以太网帧。接口处于运行状态且 VTEP 已配置，并不能证明数据包已到达。

在 underlay 接口上启动 UDP 端口 4789 抓包：

```ros
/tool/sniffer/set filter-interface=ether2 filter-port=4789 \
    file-name=vxlan.pcap
/tool/sniffer/start
```

生成 overlay 流量，然后使用 `/tool/sniffer/stop` 停止抓包。

## 规划 MTU 与分片 {#plan-mtu-and-fragmentation}

外层 IP 数据包大于内层 IP 数据包：

| 底层网络与内部标记 | 增加的字节数 | 1500 字节底层网络上的最大内部数据包 |
| :-- | --: | --: |
| IPv4，未打标签 | 50 字节 | 1450 字节 |
| IPv4，一个 802.1Q 标签 | 54 字节 | 1446 字节 |
| IPv6，未打标签 | 70 字节 | 1430 字节 |
| IPv6，一个 802.1Q 标签 | 74 字节 | 1426 字节 |

因此，若要无分片地承载一个 1500 字节的未打标签内部 IP 数据包，IPv4 的底层 IP MTU 至少需要 1550 字节，IPv6 则至少需要 1570 字节。每个 802.1Q 标签再增加 4 字节。请增大整个底层路径上的 MTU，或减小 VXLAN 接口的 `mtu` 以适配现有路径。

如果没有关联的多播 `interface`，只读的 `l2mtu` 为 65535。当关联接口提供自身的 L2MTU 时，VXLAN 会为 IPv4 底层网络减去 50 字节，为 IPv6 减去 70 字节。如果默认的 1500 字节无法适配关联接口，请减小 VXLAN 的 `mtu`。L2MTU 并不能证明底层网络中的每一跳都支持所需的 MTU。

`dont-fragment` 属性控制外层数据包的分片：

- `disabled` 清除 IPv4 外层数据包上的 DF 并允许分片。它还会允许 IPv6 外层分片。
- `enabled` 在 IPv4 外层数据包上设置 DF 并禁止分片。超长载荷会被丢弃，而不会进行分片。IPv6 外层数据包也不会分片。
- `inherit` 将内层 IPv4 的 DF 决策复制到 IPv4 外层数据包。非 IP 内层流量没有外层 DF 标志。内层 IPv6 流量会设置外层 IPv4 的 DF。在 IPv6 底层网络上，`inherit` 与 `disabled` 一样允许分片。
- `auto` 在支持 VXLAN 硬件卸载的设备上使用 `enabled`，否则使用 `inherit`。

优先选择可避免外层分片的 MTU。分片除了会增加处理开销，还要求每个分片都到达远端 VTEP 后才能解封装内层帧。

## 硬件卸载 {#hardware-offloading}

支持的交换芯片在 `hw=yes` 时可以卸载 VXLAN 封装和解封装。VXLAN 接口和 VTEP 上的 `H` 标志表示硬件卸载条目。在设计卸载方案前，请查阅 [L3HW 设备支持矩阵](/docs/bridging-and-switching/l3-hardware-offloading#l3hw-device-support)；仅一个硬件卸载的网桥端口并不能证明完整的 VXLAN 路径已卸载。

支持的底层网络比软件 VXLAN 受到更多限制：

- 使用独立的路由式以太网底层网络。不支持 ECMP，也不支持 bond、bridge 或 VLAN 底层接口。
- 不支持组播底层网络和 IPv6 VTEP 卸载。
- 在运行 [switch-marvell 软件包](/docs/getting-started/installation-and-upgrade/packages#extra-packages) 的交换机上支持 VXLAN-VRF 卸载。在其他交换芯片上，除非设备支持矩阵明确列出 VXLAN-VRF 支持，否则请将底层网络保留在 `main` 中。软件 `vtep-vrf` 属性并不表示硬件支持。

对于覆盖网络，硬件在 VLAN 过滤网桥内支持静态的一对一、无标记 VLAN 到 VNI 映射，以及带标记的 VLAN 感知映射。存在以下限制：

- 不支持在不同 VNI 之间进行路由。
- VTEP 彼此隔离，之间没有可配置的 horizon。
- VXLAN 端口上的 MDB 表项不会为 IGMP snooping 卸载。启用 snooping 可能会限制以太网与 VXLAN 之间的组播转发。
- MLAG 不支持桥接的 VXLAN 接口。

### 配置静态 VLAN 到 VNI 映射 {#configure-static-vlan-to-vni-mappings}

本示例使用环回 VTEP 地址和路由式底层网络。Router1 具有环回地址 `192.0.2.1/32`、底层地址 `198.51.100.1/30`，以及位于 VLAN 10 和 VLAN 20 的接入端口。Router2 使用 `192.0.2.2/32` 和 `198.51.100.2/30`。两个端点具有匹配的 VNI 和接入端口 VLAN。底层 MTU 需容纳较大的封装帧，并且整条路径都必须支持该 MTU。

```ros
/interface/bridge/add name=bridge1 vlan-filtering=yes
/interface/ethernet/set [find default-name=sfp-sfpplus1] \
    l2mtu=9500 mtu=9500
/interface/vxlan/add name=vxlan-10010 vni=10010 \
    local-address=192.0.2.1 bridge=bridge1 bridge-pvid=10
/interface/vxlan/add name=vxlan-10020 vni=10020 \
    local-address=192.0.2.1 bridge=bridge1 bridge-pvid=20
/interface/bridge/port/add bridge=bridge1 \
    interface=sfp-sfpplus3 pvid=10
/interface/bridge/port/add bridge=bridge1 \
    interface=sfp-sfpplus4 pvid=20
/interface/vxlan/vteps/add interface=vxlan-10010 \
    remote-ip=192.0.2.2
/interface/vxlan/vteps/add interface=vxlan-10020 \
    remote-ip=192.0.2.2
/ip/address/add address=192.0.2.1/32 interface=lo
/ip/address/add address=198.51.100.1/30 \
    interface=sfp-sfpplus1
/ip/route/add dst-address=192.0.2.2/32 gateway=198.51.100.2
/interface/ethernet/switch/set 0 l3-hw-offloading=yes
```

在 Router2 上，使用本地地址 `192.0.2.2` 和 `198.51.100.2/30` 镜像该配置：将远程 VTEP `192.0.2.2` 替换为 `192.0.2.1`，并通过 `198.51.100.1` 添加指向 `192.0.2.1/32` 的路由。

为简洁起见，此处仅显示静态路由。当底层网络满足硬件限制时，OSPF 或 BGP 可以分发环回 VTEP 地址。

有关所有接口、VTEP 和 FDB 属性，请参阅 [VXLAN CLI 参考](/docs/bridging-and-switching/vxlan)。
