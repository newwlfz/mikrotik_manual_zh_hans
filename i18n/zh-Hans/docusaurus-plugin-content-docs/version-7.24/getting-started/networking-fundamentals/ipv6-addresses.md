---
title: "IPv6 Addresses"
description: 'This page introduces IPv6 addressing in MikroTik RouterOS, covering its benefits over IPv4, address types and syntax, simplified representation with zero compression, prefix notation, and the absence of broadcast addresses replaced by multicast.'
tags:
  - 'fundamentals'
  - 'ip'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/7.24/getting-started/networking-fundamentals/ipv6-addresses
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T10:10:09.430Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

互联网协议第 6 版（IPv6）是互联网协议（IP）的更新版本。最初预计它能在足够短的时间内取代 IPv4，但就目前来看，这两个版本似乎将在可预见的未来于互联网上共存。尽管如此，随着未分配的 IPv4 地址池耗尽之日临近，IPv6 正变得愈发重要。

- 主要有四项优势：

- 大得多的地址空间；
- 支持无状态和有状态地址自动配置；
- 内置安全性；
- 新的报头格式（转发更快）。

与 IPv4 的 4 字节地址相比，IPv6 使用 16 字节地址。IPv6 地址的语法和类型在 [RFC 4291](https://tools.ietf.org/html/rfc4291) 中描述。

IPv6 地址有多种类型，可通过其前缀识别。RouterOS 区分以下几种：

- 多播（前缀为 ff00::/8）
- 链路本地（前缀为 fe80::/10）
- 唯一本地地址（前缀为 fc00::/7）
- 环回（地址 ::1/128）
- 未指定（地址 ::/128）
- 其他（所有其他地址，包括已废弃的站点本地地址，以及 [RFC 4193](https://tools.ietf.org/html/rfc4193) 唯一本地地址；它们均被视为全球单播）。

IPv6 与 IPv4 地址的一个区别在于，IPv6 会为每个支持 IPv6 的活动接口自动生成一个 **链路本地** IPv6 地址。

IPv6 地址的表示方式与 IPv4 地址略有不同。对于 IPv6，128 位地址被划分为八个 16 位块，每个 16 位块转换为 4 位十六进制数，并用冒号分隔。所得的表示形式称为冒号十六进制。

在以下示例中，将二进制格式的 IPv6 地址转换为冒号十六进制表示。

```
0010000000000001 0000010001110000 0001111100001001 0000000100110001
0000000000000000 0000000000000000 0000000000000000 0000000000001001
```

```
2001:0470:1f09:0131:0000:0000:0000:0009
```

还可以删除每个块中的前导零，进一步简化 IPv6 地址：

```
2001:470:1f09:131:0:0:0:9
```

如您所见，IPv6 地址可能包含很长的连续零序列。该连续序列可压缩为 **::**。

```
2001:470:1f09:131::9
```

:::note
零压缩只能使用一次。否则，无法确定每个双冒号实例所代表的 0 位数。
:::

IPv6 前缀采用 **address/prefix-length** 格式书写。与 IPv4 不同，网络掩码不能使用十进制表示法。前缀示例如下：

```
2001:470:1f09:131::/64
2001:db8:1234::/48
2607:f580::/32
2000::/3
```

IPv6 网络中没有 **广播地址**，广播功能已被组播完全取代。

### 单播地址 {#unicast-addresses}

发往单播地址的数据包仅投递到单个接口。属于该组的有：

- 全球唯一地址，可用于连接到任意位置具有全局范围的地址；
- 链路本地地址；
- 唯一本地地址（ULA RFC4193）
- 站点本地地址（FEC0::/10）— 已弃用；
- 特殊用途地址；
- 兼容性地址；

A global unicast address can be automatically assigned to the node by **Stateless Address auto-configuration.**

### 链路本地地址 {#link-local-address}

每个启用 IPv6 的接口都必须具有链路本地地址；即使没有 IPv6 路由，应用程序也可能依赖链路本地地址的存在，因此每个活动接口都会使用其接口标识符（如果存在 MAC 地址，则根据该地址计算 EUI-64）自动生成链路本地地址。地址前缀始终为 **FE80::/64**，并且 IPv6 路由器绝不会将链路本地流量转发到链路之外。

这些地址与 IPv4 的自动配置地址 169.254.0.0/16 类似。

IPv6 Neighbor Discovery 进程也需要链路本地地址。

:::info
如果将接口设置为网桥端口，则会删除该接口专用的链路本地地址，仅保留网桥的链路本地地址。
:::

### 唯一本地地址 {#unique-local-address}

唯一本地地址（Unique Local Address，ULA）保留供家庭和企业环境本地使用，不会在公共地址空间中路由，等效于 IPv4 私有地址范围。

保留的地址范围为 **fc00::/7**

### 特殊用途地址 {#special-purpose-address}

| 地址 | 描述 |
|:--|:--|
| **未指定地址（::/128）** | 从不分配给接口，也不用作目标地址，仅用于表示地址缺失。等效于 IPv4 的 0.0.0.0 地址。 |
| **环回地址（::1/128）** | 用于标识环回接口，使节点能够向自身发送数据包。等效于 IPv4 的环回地址 127.0.0.1。 |
| **2002::/16** | 该前缀用于 6to4 寻址。此处还会使用 IPv4 网络 192.88.99.0/24 中的地址。 |
| **2001:db8::/32** | 保留用于文档的地址范围。这些地址永远不应作为源地址或目标地址出现。 |
| **2001:0010::/28** | Orchid 固定期限实验。不应作为源地址或目标地址出现 |
| **2001:0002::/48** | 用于基准测试，不应作为源地址或目标地址出现 |
| **2001:0000::/32** | Teredo |

#### 兼容地址 {#compatibility-address}

| 地址 | 描述 |
|:--|:--|
| **IPv4 兼容地址** | 供通过 IPv4 基础设施进行 IPv6 通信的双栈节点使用。当 IPv4 兼容地址用作 IPv6 目的地址时，IPv6 流量会自动使用 IPv4 报头封装，并通过 IPv4 基础设施发送至目的地。该地址按以下格式书写：`::w.x.y.z`，其中 w.x.y.z 是公网 IPv4 地址的点分十进制表示。 |
| **IPv4 映射地址** | 用于向 IPv6 节点表示仅支持 IPv4 的节点。它仅用于内部表示。IPv4 映射地址绝不会用作 IPv6 数据包的源地址或目的地址。IPv6 协议不支持使用 IPv4 映射地址。该地址按以下格式书写：`::ffff:w.x.y.z`，其中 `w.x.y.z` 是公网 IPv4 地址的点分十进制表示。 |

### 组播地址 {#multicast-address}

组播最重要的方面如下：

- 流量发送到单个地址，但由多台主机处理；
- 组成员关系是动态的，主机可以随时加入或离开组；
- 在 IPv6 中，使用 Multicast Listener Discovery (MLD) 消息来确定网段（也称为链路或子网）上的组成员关系；
- 主机可以向组的地址发送流量，而无需属于相应的组。

单个 IPv6 组播地址标识每个组播组。每个组保留的 IPv6 地址由该组的所有主机成员共享，这些成员监听并接收发送到该组地址的任何 IPv6 消息。

组播地址由以下部分组成：

- 组播地址中的前 8 位始终为 1111 1111（十六进制格式为 FF）。
- flag 使用第 9 至第 12 位，表示该组播地址是否为预定义（well-known）地址。如果是 well-known 地址，则所有位均为 0。
- Scope ID 表示组播地址所属的作用域，例如，Scope ID=2 为 link-local 作用域。
- Group ID 用于指定组播组。存在预定义的组 ID，例如 Group ID=1 - all nodes。因此，如果组播地址为 ff02::1，则表示 Scope ID=2 且 Group ID=1，指示 link-local 作用域中的所有节点。这类似于 IPv4 中的广播。

以下是用于组播的保留 IPv6 地址表：

| 地址 | 描述 |
|:--|:--|
| **FF02::1** | 全节点地址用于到达同一链路上的所有节点。 |
| **FF02::2** | 全路由器地址用于到达同一链路上的所有路由器。 |
| **FF02::5** | 全 Open Shortest Path First（OSPF）路由器地址用于到达同一链路上的所有 OSPF 路由器。 |
| **FF02::6** | 全 OSPF 指定路由器地址用于到达同一链路上的所有 OSPF 指定路由器。 |
| **FF02::1:FFXX:XXXX** | 被请求节点地址用于地址解析过程，将链路本地节点的 IPv6 地址解析为其链路层地址。被请求节点地址的最后 24 位（XX:XXXX）是 IPv6 单播地址的最后 24 位。 |

下表是保留用于 IPv6 组播并在 Internet Assigned Numbers Authority（IANA）注册的 IPv6 组播地址的部分列表。有关已分配地址的完整列表，请阅读 [IANA 文档。](https://www.iana.org/assignments/ipv6-multicast-addresses/ipv6-multicast-addresses.xhtml)

组播地址可用于发现网络中的节点。例如，发现所有节点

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

发现所有路由器

```text
mrz@bumba:/media/aaa/ver$ ping6 ff02::2%eth0
PING ff02::2%eth0(ff02::2) 56 data bytes
64 bytes from fe80::20c:42ff:fe28:7945: icmp_seq=1 ttl=64 time=0.672 ms
64 bytes from fe80::20c:42ff:fe0d:2c38: icmp_seq=1 ttl=64 time=1.44 ms (DUP!)
```

### 任播地址 {#anycast-address}

任播地址是 IPv6 中引入的一种新型地址。

任播是一种新的网络范式，用于支持面向服务的地址：同一地址可分配给提供特定服务的多个节点。任播数据包（即目的地址为任播地址的数据包）会被投递到具有同一任播地址的其中一个节点。

任播地址不分配特定的地址范围，而是从单播地址范围中分配。

### 接口标识符 {#interface-identifier}

IPv6 地址的最后 64 位是接口标识符，它在 IPv6 地址的 64 位前缀内唯一。确定接口标识符有多种方式：

- EUI-64；
- 随机生成，以提供一定程度的匿名性；
- 手动配置。

### EUI-64

网络适配器的传统接口标识符是 48 位 MAC 地址。该地址由 24 位制造商 ID 和 24 位板卡 ID 组成。

IEEE EUI-64 是网络接口地址的新标准。公司 ID 的长度仍为 24 位，但扩展 ID 为 40 位，从而为网络适配器提供了更大的地址空间。

要从接口 MAC 地址生成 EUI-64 地址：

- 将 0xFFFE 插入 MAC 地址中制造商 ID 与板卡 ID 之间。
- 将第一个字节的第 7 位取反。

以下面的 MAC 地址 00:0C:42:28:79:45 为例。

![](/img/f3620667a3db82e8.png)

上图展示了转换过程。将结果转换为冒号十六进制表示法后，可得到接口标识符 `20C:42FF:FE28:7945`。因此，对应的链路本地地址为

```
FE80::20C:42FF:FE28:7945/64
```

在 RouterOS 中，如果配置了地址的 EUI-64 参数，则该地址的最后 64 位将使用接口标识符自动生成并更新。在这种情况下，最后几位必须配置为零。示例：

```ros
[admin@MikroTik] > ipv6 address add address=fc00:3::/64 interface=ether3 eui-64=yes
[admin@MikroTik] > ipv6 address print
Flags: X - disabled, I - invalid, D - dynamic, G - global, L - link-local
#    ADDRESS                                     INTERFACE                  ADVERTISE
...
5  G fc00:3::20c:42ff:fe1d:3d4/64                ether3                     yes
[admin@MikroTik] > interface ethernet set ether3 mac-address=10:00:00:00:00:01
[admin@MikroTik] > ipv6 address print
Flags: X - disabled, I - invalid, D - dynamic, G - global, L - link-local
#    ADDRESS                                     INTERFACE                  ADVERTISE
...
5  G fc00:3::1200:ff:fe00:1/64                   ether3                     yes
```

### 配置 IPv6 地址 {#configuring-ipv6-address}

This example shows how to set up simple addressing with global IPv6 addresses between two routers.

R1 configuration:

```ros
/ipv6 address
add address=2001:DB8::1/64 interface=ether1 advertise=no
```

R2 configuration:

```ros
/ipv6 address
add address=2001:DB8::2/64 interface=ether1 advertise=no
```

Check the address list:

```text
[admin@R1] /ipv6 address> print
Flags: X - disabled, I - invalid, D - dynamic, G - global, L - link-local
#    ADDRESS                                     FROM-POOL INTERFACE     ADVERTISE
0  G 2001:db8::1/64                                        ether1        no
3 DL fe80::219:d1ff:fe39:3535/64                           ether1        no
```

Notice that our added address has a G flag indicating that this address can be globally routed. We also have a link-local address on the interface which is created automatically for every IPv6-capable interface.

Test connectivity:

```text
[admin@R1] /ipv6 address> /ping 2001:DB8::2
HOST                                     SIZE TTL TIME  STATUS
2001:db8::2                 56  64 12ms  echo reply
2001:db8::2                 56  64 0ms   echo reply
    sent=2 received=2 packet-loss=0% min-rtt=0ms avg-rtt=6ms max-rtt=12ms
```

### SLAAC IPv6 Address

If under IPv6/Settings menu "accept-router-advertisements" option is enabled and the router receives a Router Advertisement packet, then the SLAAC IPv6 address will be automatically assigned to the interface on which the advertisements were received. This address will have DG flags meaning that the address is dynamic and global. Such addresses will show valid and lifetime parameters.

```text
[admin@R1] /ipv6/address/print detail where dynamic && global 
Flags: X - disabled, I - invalid, D - dynamic; G - global, L - link-local 
 0 DG address=2001:db8::ba69:f4ff:fe84:545/64 from-pool="" interface=ether1 
      actual-interface=test_fp eui-64=no advertise=no no-dad=no valid=4w2d 
      preferred=1w 
```

If SLAAC addresses are accepted, then also dynamic route toward the Internet will be generated. It will also contain a few limitations if specified on the advertisement packet. For example, hop-limit and MTU. If multiple addresses are received on the same interface, then the lowest of the MTU values per interface will be used.

```text
[admin@R1] /routing/route/print detail where slaac 
Flags: X - disabled, F - filtered, U - unreachable, A - active; 
c - connect, s - static, r - rip, b - bgp, o - ospf, d - dhcp, v - vpn, m - modem, a - ldp-address, l - ldp-mapping, g - slaac, y - bgp-mpls-vpn; 
H - hw-offloaded; + - ecmp, B - blackhole 
 Ag + afi=ip6 contribution=active dst-address=::/0 routing-table=main 
       pref-src="" gateway=fe80::ba69:f4ff:fe84:7b2%ether1
       immediate-gw=fe80::ba69:f4ff:fe84:7b2%ether1 distance=1 scope=30 
       target-scope=10 belongs-to="slaac" mtu=1400 hoplimit=10 
       debug.fwp-ptr=0x201C2C00 
```
