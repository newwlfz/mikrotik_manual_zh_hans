---
sidebar_key: "getting-started/networking-fundamentals/ipv6-addresses"
sidebar_position: 1
title: "IPv6 地址"
description: "RouterOS 中的 IPv6 寻址：为什么使用 IPv6、地址表示法与零压缩、前缀、单播地址、链路本地地址、唯一本地地址、特殊用途地址、组播地址和任播地址、接口标识符与 EUI-64，以及如何添加静态地址和 SLAAC 地址。"
tags:
  - 'fundamentals'
  - 'ip'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/getting-started/networking-fundamentals/ipv6-addresses
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "IPv6 地址"
---

互联网协议第 6 版（IPv6）是互联网协议（IP）的较新版本。人们原本期望它能迅速取代 IPv4，但这两个版本在互联网上共存，并且将长期共存。随着未分配的 IPv4 地址池耗尽，IPv6 变得更加重要。

与 IPv4 相比，IPv6 有四项主要优势：

- 大得多的地址空间。
- 无状态和有状态的地址自动配置。
- 从一开始就内建于协议中的 IPsec。
- 更简单的报头格式，可加快转发速度。

IPv6 地址长度为 16 字节，而 IPv4 为 4 字节。地址语法和类型在 [RFC 4291](https://tools.ietf.org/html/rfc4291) 中描述。

IPv6 地址有几种类型，可通过其前缀识别：

- 组播：前缀 `ff00::/8`。
- 链路本地：前缀 `fe80::/10`。
- 唯一本地：前缀 `fc00::/7`（[RFC 4193](https://tools.ietf.org/html/rfc4193)）。
- 环回：地址 `::1/128`。
- 未指定：地址 `::/128`。
- 全局单播：所有其他地址。

在 `/ipv6/address` 中，RouterOS 使用 `L` 标志标记链路本地地址，使用 `G`（全局）标志标记其他单播地址。唯一本地地址和已弃用的站点本地地址（`fec0::/10`）也会带有 `G` 标志。

与 IPv4 不同，IPv6 会在每个支持 IPv6 的活动接口上自动创建 **链路本地** 地址。

## 地址表示法 {#address-notation}

IPv6 地址为 128 位，写成 8 个 16 位块，每个块为 4 位十六进制数，各块之间用冒号分隔。这种表示法称为冒号十六进制表示法。

例如，以下二进制地址：

```text
0010000000000001 0000010001110000 0001111100001001 0000000100110001
0000000000000000 0000000000000000 0000000000000000 0000000000001001
```

用冒号十六进制表示法写为：

```text
2001:0470:1f09:0131:0000:0000:0000:0009
```

每个块的前导零可以省略：

```text
2001:470:1f09:131:0:0:0:9
```

IPv6 地址通常包含较长的连续零序列。一个连续的零块序列可以用 `::` 替代：

```text
2001:470:1f09:131::9
```

:::note
`::` 在一个地址中只能使用一次，否则无法确定每个 `::` 代表多少个零位。
:::

IPv6 前缀写为 **address/prefix-length**。与 IPv4 不同，不能使用点分十进制子网掩码。前缀示例：

```text
2001:470:1f09:131::/64
2001:db8:1234::/48
2607:f580::/32
2000::/3
```

IPv6 没有**广播地址**。组播完全取代广播。

### 单播地址 {#unicast-addresses}

发送到单播地址的数据包仅会传送到一个接口。单播地址包括：

- 全局单播地址，可到达任意位置的目的地。
- 链路本地地址。
- 唯一本地地址（ULA，RFC 4193）。
- 站点本地地址（`fec0::/10`），已弃用。
- 特殊用途地址。
- 兼容性地址。

节点可通过**无状态地址自动配置**（SLAAC）自动获取全局单播地址，具体请参阅 [IPv6 邻居发现](/docs/getting-started/networking-fundamentals/ipv6-neighbor-discovery)。

### Link-local Address

每个启用 IPv6 的接口都需要一个链路本地地址。即使没有 IPv6 路由，应用程序也可以依赖该地址，因此 RouterOS 会为每个活动接口自动创建一个链路本地地址。该地址使用 `fe80::/64` 前缀和接口标识符；当接口具有 MAC 地址时，接口标识符会通过 EUI-64 根据 MAC 地址计算得出。路由器绝不会将链路本地流量转发到链路之外。

链路本地地址类似于 IPv4 自动配置范围 `169.254.0.0/16`。IPv6 邻居发现也依赖链路本地地址。

当接口成为网桥端口时，该接口自身的链路本地地址会被移除，只保留网桥的链路本地地址。

#### 手动链路本地地址 {#manual-link-local-address}

要将接口的自动链路本地地址替换为固定地址，请添加手动 `fe80::/64` 地址并设置 `auto-link-local=no`。在默认的 `auto-link-local=yes` 下，手动地址会与自动地址同时存在。

例如，两台路由器在 `vlan10` 上通过链路本地地址运行 IPv6 路由协议。为每台路由器分配固定地址，如 `fe80::1/64` 和 `fe80::2/64`，以便更换硬件时对等配置保持不变。在第一台路由器上：

```ros
/ipv6/address/add address=fe80::1/64 interface=vlan10 auto-link-local=no
```

随后，`/ipv6/address/print` 的输出会显示带 `L` 标志的手动地址，并且 `vlan10` 没有动态 `DL` 条目。

更新所有引用旧自动地址的配置。移除手动地址以恢复自动地址。

要在所有非 VPN 接口上禁用自动链路本地地址，请在 `/ipv6/settings` 中设置 [`disable-link-local-address`](/docs/getting-started/networking-fundamentals/docs/cli-reference/ipv6/settings#ipv6-settings)。为每个接口分配手动链路本地地址时使用此设置。

### 唯一本地地址 {#unique-local-address}

唯一本地地址（ULA）用于家庭和企业内部，不会在互联网上路由，与私有 IPv4 地址范围类似。保留范围为 `fc00::/7`。实际使用的地址来自 `fd00::/8`，其中包含随机选择的 40 位全局 ID，使前缀保持唯一。

### 特殊用途地址 {#special-purpose-address}

| 地址 | 说明 |
| :-- | :-- |
| **未指定地址（`::/128`）** | 从不分配给接口，也不用作目标地址。仅表示地址缺失。相当于 IPv4 地址 `0.0.0.0`。 |
| **环回地址（`::1/128`）** | 标识环回接口，使节点能够向自身发送数据包。相当于 IPv4 环回地址 `127.0.0.1`。 |
| **`2002::/16`** | 6to4 地址，已弃用（RFC 7526）。6to4 中继的 IPv4 任播前缀 `192.88.99.0/24` 也已弃用。 |
| **`2001:db8::/32`** | 保留用于文档。不会作为源地址或目标地址出现。 |
| **`2001:10::/28`** | ORCHID，已结束的期限性实验。不会作为源地址或目标地址出现。 |
| **`2001:2::/48`** | 基准测试。不会作为源地址或目标地址出现。 |
| **`2001::/32`** | Teredo。 |

#### 兼容地址 {#compatibility-address}

| Address | Description |
| :-- | :-- |
| **IPv4-compatible address** | Deprecated. It was used by dual-stack nodes that communicate with IPv6 over an IPv4 infrastructure: IPv6 traffic to such a destination is encapsulated in an IPv4 header and sent over the IPv4 network. The format is `::w.x.y.z`, where `w.x.y.z` is a public IPv4 address in dotted-decimal notation. |
| **IPv4-mapped address** | Represents an IPv4-only node to an IPv6 node, for internal use only. It is never used as the source or destination address of an IPv6 packet. The format is `::ffff:w.x.y.z`, where `w.x.y.z` is an IPv4 address in dotted-decimal notation. |

### 组播地址 {#multicast-address}

组播的主要特性：

- 流量发送到单个地址，但由多台主机处理。
- 组成员关系是动态的：主机可随时加入和离开组。
- 在 IPv6 中，Multicast Listener Discovery（MLD）消息用于查明网络段（也称为链路或子网）上有哪些组存在成员。
- 主机可以向组地址发送流量，而无需成为该组的成员。

每个组播组由一个 IPv6 组播地址标识。该组的所有成员都监听此地址，并接收发送到该地址的消息。

组播地址包含以下部分：

- 前 8 位始终为 `1111 1111`（十六进制为 `ff`）。
- 标志位（第 9 至 12 位）表示该地址是否为预定义（well-known）地址。对于 well-known 地址，所有标志位均为 0。
- 范围 ID 表示地址的范围，例如范围 ID 2 为链路本地。
- 组 ID 用于标识组。部分组 ID 是预定义的，例如组 ID 1 为所有节点。因此，地址 `ff02::1` 的范围 ID 为 2、组 ID 为 1：即链路上的所有节点。这相当于 IPv4 广播的 IPv6 对应形式。

下表列出了在 Internet Assigned Numbers Authority（IANA）注册的部分保留 IPv6 组播地址。完整列表请参阅 [IANA registry](https://www.iana.org/assignments/ipv6-multicast-addresses/ipv6-multicast-addresses.xhtml)。

| 地址 | 描述 |
| :-- | :-- |
| **`ff02::1`** | 链路上的所有节点。 |
| **`ff02::2`** | 链路上的所有路由器。 |
| **`ff02::5`** | 链路上的所有 OSPF 路由器。 |
| **`ff02::6`** | 链路上的所有 OSPF 指定路由器。 |
| **`ff02::1:ffxx:xxxx`** | 请求节点地址，用于地址解析以查找节点的链路层地址。最后 24 位（`xx:xxxx`）是该节点单播地址的最后 24 位。 |

组播地址可用于查找网络中的节点。例如，在 Linux 主机上 Ping 链路上的所有节点：

```text
mrz@bumba:/media/aaa/ver$ ping6 ff02::1%eth0
PING ff02::1%eth0(ff02::1) 56 data bytes
64 bytes from fe80::21a:4dff:fe5d:8e56: icmp_seq=1 ttl=64 time=0.037 ms
64 bytes from fe80::20c:42ff:fe0d:2c38: icmp_seq=1 ttl=64 time=4.03 ms (DUP!)
64 bytes from fe80::20c:42ff:fe28:7945: icmp_seq=1 ttl=64 time=5.59 ms (DUP!)
64 bytes from fe80::20c:42ff:fe49:fce5: icmp_seq=1 ttl=64 time=5.60 ms (DUP!)
64 bytes from fe80::20c:42ff:fe21:f1ec: icmp_seq=1 ttl=64 time=5.88 ms (DUP!)
64 bytes from fe80::20c:42ff:fe72:a1b0: icmp_seq=1 ttl=64 time=6.70 ms (DUP!)
```

Ping 链路上的所有路由器：

```text
mrz@bumba:/media/aaa/ver$ ping6 ff02::2%eth0
PING ff02::2%eth0(ff02::2) 56 data bytes
64 bytes from fe80::20c:42ff:fe28:7945: icmp_seq=1 ttl=64 time=0.672 ms
64 bytes from fe80::20c:42ff:fe0d:2c38: icmp_seq=1 ttl=64 time=1.44 ms (DUP!)
```

### 任播地址 {#anycast-address}

相同的任播地址分配给提供相同服务的多个节点，发往任播地址的数据包会交付给这些节点中的一个。

任播地址没有独立的地址范围：它们取自单播地址范围。

### 接口标识符 {#interface-identifier}

IPv6 地址的最后 64 位是接口标识符，在该地址的 64 位前缀内唯一。接口标识符：

- 使用 EUI-64 计算。
- 为保护隐私而随机生成。
- 手动配置。

### EUI-64

网络适配器传统上使用其 48 位 MAC 地址作为标识符。它由 24 位厂商 ID 和 24 位板卡 ID 组成。

IEEE EUI-64 是较新的网络接口地址标准。公司 ID 仍为 24 位，但扩展 ID 为 40 位，从而创建了更大的地址空间。

从 MAC 地址创建 EUI-64 接口标识符：

- 在厂商 ID 和板卡 ID 之间插入 `FFFE`。
- 将第一个字节的第 7 位取反。

例如，对于 MAC 地址 `00:0C:42:28:79:45`：

![The MAC address 00:0C:42:28:79:45 split into the manufacturer ID 00:0C:42 and the device ID 28:79:45, with FF:FE inserted between them and the seventh bit of the first byte inverted, giving 02:0C:42:FF:FE:28:79:45](/img/f3620667a3db82e8.png)

以冒号分隔的十六进制表示法，其接口标识符为 `20c:42ff:fe28:7945`，该接口的链路本地地址为：

```text
fe80::20c:42ff:fe28:7945/64
```

在 RouterOS 中为地址设置 `eui-64=yes` 时，路由器会用接口标识符填充该地址的最后 64 位，因此请将这些位填为 0：

```ros
/ipv6/address/add address=fc00:3::/64 interface=ether3 eui-64=yes
```

```ros
[admin@MikroTik] > /ipv6/address/print where interface=ether3
Flags: D - DYNAMIC; G - GLOBAL, L - LINK-LOCAL
Columns: ADDRESS, INTERFACE, VRF, ADVERTISE, VALID, PREFERRED
#    ADDRESS                         INTERFACE  VRF   ADV  VALID    PREFERRED
2 DL fe80::8846:1eff:fe21:58a7/64    ether3     main  no
7  G fc00:3::8846:1eff:fe21:58a7/64  ether3     main  yes  forever  forever
```

当接口的 MAC 地址发生变化时，路由器会将该地址更新为新的接口标识符。

### 配置 IPv6 地址 {#configuring-ipv6-address}

本示例在两台路由器之间的链路上设置全局 IPv6 地址。

R1:

```ros
/ipv6/address
add address=2001:db8::1/64 interface=ether2 advertise=no
```

R2:

```ros
/ipv6/address
add address=2001:db8::2/64 interface=ether2 advertise=no
```

`advertise=no` 可阻止路由器向链路上的主机通告该前缀。

在 R1 上检查地址：

```ros
[admin@R1] > /ipv6/address/print where interface=ether2
Flags: D - DYNAMIC; G - GLOBAL, L - LINK-LOCAL
Columns: ADDRESS, INTERFACE, VRF, ADVERTISE, VALID, PREFERRED
#    ADDRESS                       INTERFACE  VRF   AD  VALID    PREFERRED
0 DL fe80::90e8:17ff:fe7b:46cc/64  ether2     main  no
1  G 2001:db8::1/64                ether2     main  no  forever  forever
```

新地址带有 `G` 标志：它是全局地址。链路本地地址已自动创建。

测试连接：

```ros
[admin@R1] > /ping 2001:db8::2 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 2001:db8::2                                56  64 1ms500us   echo reply
    1 2001:db8::2                                56  64 683us      echo reply
    2 2001:db8::2                                56  64 693us      echo reply
    sent=3 received=3 packet-loss=0% min-rtt=683us avg-rtt=958us
   max-rtt=1ms500us
```

### SLAAC IPv6 Address

[`/ipv6/settings`](/docs/getting-started/networking-fundamentals/docs/cli-reference/ipv6/settings) 中的 `accept-router-advertisements` 设置决定路由器是否接受路由器通告。默认情况下，仅当 IPv6 转发被禁用时才接受。接受路由器通告的路由器会在收到带前缀的通告的接口上创建一个 SLAAC 地址。

在此示例中，R2 通告该前缀：其地址 `2001:db8::2/64` 设置了 `advertise=yes`，并且其针对 `ether2` 的 `/ipv6/nd` 条目设置了 `mtu=1400` 和 `hop-limit=10`。R1 在该链路上没有静态地址。R1 转发 IPv6，因此需要设置 `accept-router-advertisements=yes` 才能接受这些通告。

在 R1 上，SLAAC 地址带有 `D`（动态）和 `G`（全局）标志，并显示其有效生存期和首选生存期：

```ros
[admin@R1] > /ipv6/address/print detail where dynamic && global && !deprecated
Flags: D - DYNAMIC; G - GLOBAL
0 DG address=2001:db8::90e8:17ff:fe7b:46cc/64 from-pool="" interface=ether2
     actual-interface=ether2 vrf=main eui-64=no advertise=no no-dad=no
     auto-link-local=yes valid=4w1d23h59m44s preferred=6d23h59m44s
```

路由器还会添加一条经由通告路由器的动态默认路由。该路由会携带通告中的限制参数，例如跳数限制和 MTU：

```ros
[admin@R1] > /routing/route/print detail where slaac
Flags: A - ACTIVE; g - SLAAC
Ag afi=ipv6 contribution=active dst-address=::/0 routing-table=main
   gateway=fe80::60d8:bcff:fecd:96a9%ether2
   immediate-gw=fe80::60d8:bcff:fecd:96a9%ether2 distance=1 scope=30
   target-scope=10 vrf-interface=ether2 belongs-to="slaac" mtu=1400 hoplimit=10
   debug.fwp-ptr=0x20282180
```
