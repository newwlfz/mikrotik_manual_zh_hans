---
sidebar_key: "bridging-and-switching/vlan"
sidebar_position: 8
title: "VLAN"
description: "本页介绍 MikroTik RouterOS 中的 VLAN 功能，说明如何使用 IEEE 802.1Q 标准创建和管理虚拟局域网（VLAN），以实现高效的网络分段，并详细介绍 VLAN 接口、Trunk 链路、Q-in-Q 标记和接口属性。"
tags:
  - 'vlan'
  - 'ieee-802-1q'
  - 'arp'
source: https://manual.mikrotik.com/docs/bridging-and-switching/vlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**Standards:** IEEE 802.1Q, IEEE 802.1ad

虚拟局域网（VLAN）是一种二层方法，可在单个物理接口（以太网、无线等）上承载多个相互独立的 LAN。RouterOS 中的 VLAN 接口会为其在父接口上发送的帧添加 VLAN 标签，并接收携带其 VLAN ID 的帧。每个 VLAN 接口对于地址、路由和防火墙而言都是独立的接口，因此路由器可以在 VLAN 之间进行路由，或在一个 VLAN 中拥有管理地址。

RouterOS 与 Cisco IOS、Linux 及其他路由器系统一样，可以为这些帧添加标签，并接受和路由带标签的帧。VLAN 接口的工作方式与其他网络接口相同。带标签的帧会穿过不过滤 VLAN 的以太网网桥。

要在网桥的端口之间交换 VLAN（trunk 端口和 access 端口），请使用 [bridge VLAN filtering](../bridging-and-switching.md#bridge-vlan-filtering)，而不是在端口上使用 VLAN 接口，详情请参阅 [基础 VLAN 交换](./user-guides/basic-vlan-switching.md)。

还可以通过无线链路传输 VLAN，并在单个无线接口上配置多个 VLAN 接口。VLAN 不是完整的隧道协议：它没有额外字段来携带发送方和接收方的 MAC 地址。因此，通过 VLAN 进行网桥连接与通过普通无线接口进行网桥连接存在相同的限制：无线客户端可以参与无线接口上的 VLAN，但处于 station 模式的无线接口上的 VLAN 无法与另一个接口进行网桥连接。

## 802.1Q

IEEE 802.1Q 是最常用的 VLAN 协议。它是一种标准封装，在以太网头部插入 4 字节的 VLAN 标签。

每个 VLAN 都是独立的广播域，通常也是独立的子网。一个 VLAN 中的主机无法访问另一个 VLAN 中的主机，即使两者连接到同一台交换机也是如此：VLAN 之间的流量需要路由器。RouterOS 接受 1 到 4094 的 VLAN ID，每个 VLAN ID 在每个父接口和标签类型下只能使用一次，因此一个父接口在每种标签类型下最多可承载 4094 个 VLAN 接口。VLAN 标签的优先级字段也可以设置和使用，请参阅 [WMM 和 VLAN 优先级](./user-guides/wmm-and-vlan-priority.md)。

当 VLAN 跨越一台以上的交换机时，交换机之间的链路就成为 trunk：它承载多个 VLAN 的流量，每个帧都带有其所属 VLAN 的标签。trunk 是点对点链路，在交换机之间或交换机与路由器之间传输带标签的帧。

:::info
IEEE 802.1Q 保留 VLAN ID 0 和 4095，RouterOS 不接受将其用于 VLAN 接口。在通用 VLAN 配置中也不要使用 VLAN ID 1：它是网桥端口和网桥接口的默认 `pvid`。
:::

## Q-in-Q

原始 802.1Q 只允许一个 VLAN 标签，Q-in-Q 允许两个或更多标签。在 RouterOS 中，在另一个 VLAN 接口之上添加 VLAN 接口：

```ros
/interface/vlan
add name=vlan11 vlan-id=11 interface=ether1
add name=vlan11-12 vlan-id=12 interface=vlan11
```

通过 `vlan11-12` 发送的帧携带两个 IEEE 802.1Q 标签：外层标签的 VLAN ID 为 11，内层标签的 VLAN ID 为 12。

如需使用 IEEE 802.1ad 外层标签（服务标签，EtherType 为 `0x88a8`），请在外层 VLAN 接口上设置 `use-service-tag=yes`。内层标签仍为 IEEE 802.1Q 标签：

```ros
/interface/vlan
add name=svlan11 vlan-id=11 interface=ether1 use-service-tag=yes
add name=svlan11-12 vlan-id=12 interface=svlan11
```

网桥也可以在其端口上添加和移除外层标签，详情请参阅网桥 VLAN 表指南中的 [VLAN 隧道](./user-guides/bridge-vlan-table.md#vlan-tunnelling-setup)。

## 在 VLAN 中连接路由器 {#connect-routers-in-a-vlan}

多台路由器通过 `ether1` 连接到同一台交换机或集线器。R2 和 R4 在 `ether1` 上使用 VLAN 2 相互通信。R1 位于同一线路上，其 `ether1` 接口本身配置了地址 10.10.10.2/24，未使用 VLAN。

在 R2 上：

```ros
/interface/vlan
add name=VLAN2 vlan-id=2 interface=ether1
/ip/address
add address=10.10.10.3/24 interface=VLAN2
```

在 R4 上：

```ros
/interface/vlan
add name=VLAN2 vlan-id=2 interface=ether1
/ip/address
add address=10.10.10.5/24 interface=VLAN2
```

VLAN 接口运行在 R2 上：

```ros
[admin@MikroTik] > /interface/vlan/print
Flags: R - RUNNING
Columns: NAME, MTU, ARP, VLAN-ID, INTERFACE, MAC-ADDRESS
#   NAME    MTU  ARP      VLAN-ID  INTERFACE  MAC-ADDRESS
0 R VLAN2  1500  enabled        2  ether1     F6:D0:BA:63:57:BC
```

R2 和 R4 在 VLAN 2 中相互通信。在 R2 上：

```ros
[admin@MikroTik] > /ping 10.10.10.5 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 10.10.10.5                                 56  64 788us
    1 10.10.10.5                                 56  64 457us
    2 10.10.10.5                                 56  64 484us
    sent=3 received=3 packet-loss=0% min-rtt=457us avg-rtt=576us
   max-rtt=788us
```

从 R4：

```ros
[admin@MikroTik] > /ping 10.10.10.3 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 10.10.10.3                                 56  64 411us
    1 10.10.10.3                                 56  64 436us
    2 10.10.10.3                                 56  64 439us
    sent=3 received=3 packet-loss=0% min-rtt=411us avg-rtt=428us
   max-rtt=439us
```

要检查 VLAN 是否已隔离，从 R4 ping R1。R1 未使用 VLAN 2，因此 ping 会超时：

```ros
[admin@MikroTik] > /ping 10.10.10.2 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 10.10.10.2                                                   timeout
    1 10.10.10.2                                                   timeout
    2 10.10.10.2                                                   timeout
    sent=3 received=0 packet-loss=100%
```

## VLAN 间路由 {#route-between-vlans}

交换机工作在二层：它根据以太网帧头转发帧，而不检查 IP 头。因此，位于不同 VLAN 中的主机需要将路由器作为网关才能相互通信。这种 VLAN 之间的路由称为 VLAN 间路由。

在本示例中，RouterOS 路由器与受管交换机之间的单条链路承载三个 VLAN，每个 VLAN 使用独立子网：

- VLAN 2 - 10.10.20.0/24.
- VLAN 3 - 10.10.30.0/24.
- VLAN 4 - 10.10.40.0/24.

在交换机上，将朝向路由器的端口设为 trunk 端口，以带标签方式承载 VLAN 2、3 和 4，并将各 VLAN 的端口加入该端口。对于 RouterOS 交换机，请参阅 [基础 VLAN 交换](./user-guides/basic-vlan-switching.md)。

在路由器上，在朝向交换机的端口上为每个 VLAN 创建 VLAN 接口，并添加网关地址：

```ros
/interface/vlan
add name=VLAN2 vlan-id=2 interface=ether1
add name=VLAN3 vlan-id=3 interface=ether1
add name=VLAN4 vlan-id=4 interface=ether1
/ip/address
add address=10.10.20.1/24 interface=VLAN2
add address=10.10.30.1/24 interface=VLAN3
add address=10.10.40.1/24 interface=VLAN4
```

每个 VLAN 中的主机使用其所在 VLAN 的路由器地址作为网关。如果没有防火墙规则，路由器会在全部三个 VLAN 之间进行路由。

## 通过 VLAN 使用 /32 地址连接路由器 {#connect-routers-with-32-addresses-over-a-vlan}

在 RouterOS 中，点对点链路可以使用网络掩码为 /32 的地址，并将 `network` 属性设置为对端地址。这与某些其他厂商路由器上的无编号 IP 地址效果相同。

RouterA 在 `ether1` 上使用网络 10.22.0.0/24，RouterB 使用 10.23.0.0/24。两者通过 `ether2` 上的 VLAN 10 连接，并在该 VLAN 上使用各自的 LAN 地址。

在 RouterA 上：

```ros
/ip/address
add address=10.22.0.1/24 interface=ether1
/interface/vlan
add interface=ether2 vlan-id=10 name=vlan10
/ip/address
add address=10.22.0.1/32 interface=vlan10 network=10.23.0.1
/ip/route
add dst-address=10.23.0.0/24 gateway=10.23.0.1
```

在 RouterB 上：

```ros
/ip/address
add address=10.23.0.1/24 interface=ether1
/interface/vlan
add interface=ether2 vlan-id=10 name=vlan10
/ip/address
add address=10.23.0.1/32 interface=vlan10 network=10.22.0.1
/ip/route
add dst-address=10.22.0.0/24 gateway=10.22.0.1
```

在 RouterA 上，通往 RouterB 网络的路由处于活动状态，RouterB 通过其 LAN 地址进行应答：

```ros
[admin@MikroTik] > /ip/route/print where dst-address=10.23.0.0/24
Flags: A - ACTIVE; s - STATIC
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#    DST-ADDRESS   GATEWAY    ROUTING-TABLE  DISTANCE
0 As 10.23.0.0/24  10.23.0.1  main                  1
[admin@MikroTik] > /ping 10.23.0.1 src-address=10.22.0.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 10.23.0.1                                  56  64 454us
    1 10.23.0.1                                  56  64 488us
    2 10.23.0.1                                  56  64 499us
    sent=3 received=3 packet-loss=0% min-rtt=454us avg-rtt=480us
   max-rtt=499us
```

## 二层 VLAN 交换 {#layer-2-vlan-switching}

有多种配置方法可以在端口之间交换 VLAN，每种方法适用于不同的设备类型：部分方法使用内置交换芯片，能够获得更高的吞吐量。[基础 VLAN 交换](./user-guides/basic-vlan-switching.md)指南说明了在每种设备类型上，针对基本 trunk 和 access 端口设置应使用哪种配置。

推荐的方法是[网桥 VLAN 过滤](../bridging-and-switching.md#bridge-vlan-filtering)。[网桥 VLAN 表](./user-guides/bridge-vlan-table.md)指南对此做了深入说明。避免[已知的 Layer 2 错误配置](./user-guides/layer2-misconfiguration.md)，例如在网桥端口上配置 VLAN 接口。

在启用了 `vlan-filtering=yes` 的网桥上配置 VLAN 接口（例如管理 VLAN）会使网桥接口成为该 VLAN 的带标签成员：RouterOS 会向 `/interface/bridge/vlan` 添加一条注释为 `added by vlan on bridge` 的动态条目。

## 技术细节 {#technical-details}

### MTU

VLAN 接口的 `l2mtu` 等于其父接口的 `l2mtu` 减去 4 字节（VLAN 标签）。VLAN 的 `mtu` 不能设置得高于该值：设置更大的值会失败，并提示 `cannot set mtu bigger than l2mtu`。

:::info
将 VLAN 接口的 MTU 设置为 1500 字节，与以太网接口相同。部分以太网卡不支持接收或发送带有 VLAN 头的全尺寸以太网帧（1500 字节数据、4 字节 VLAN 头和 14 字节以太网头）。使用此类网卡时，请使用 MTU 1496，但这会对通过该接口发送的较大数据包进行分片，并且当源与目的之间的路径 MTU 发现无法正常工作时，MTU 1496 可能导致问题。
:::

## 视频 {#videos}

[VLANs part 1](https://youtube.com/watch?v=US2EU6cgHQU), [VLANs part 2](https://youtube.com/watch?v=YMwOrc0LDP8), [VLANs part 3](https://youtube.com/watch?v=7a_z1jAdIME).

所有 VLAN 接口属性均在 [CLI 参考](./vlan.md) 中描述。
