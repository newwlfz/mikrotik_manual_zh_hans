---
title: "IPv6 邻居发现"
description: "RouterOS 支持 IPv6 Neighbor Discovery 和无状态地址自动配置，采用 RADVD，并遵循 RFC 4861 和 RFC 4862。主机可通过 Router Advertisements 自动配置 IPv6 地址，其状态包括 tentative、preferred、deprecated 和 invalid。Neighbor Discovery 取代 IPv4 ARP 和其他协议，便于进行路由器发现。"
tags:
  - 'ipv6'
  - 'neighbor-discovery'
  - 'radvd'
source: https://manual.mikrotik.com/docs/7.25/getting-started/networking-fundamentals/ipv6-neighbor-discovery
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T07:26:45.393Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
sidebar_label: "IPv6 邻居发现"
---

RouterOS 通过 Router Advertisement Daemon（RADVD）支持 IPv6 邻居发现和无状态地址自动配置。

## Standards

- [`RFC 4861`](https://tools.ietf.org/html/rfc4861) - 用于 IP 版本 6（IPv6）的邻居发现。
- [`RFC 4862`](https://tools.ietf.org/html/rfc4862) - IPv6 无状态地址自动配置

## 节点描述 {#node-description}

节点是实现 IPv6 的设备。在 IPv6 网络中，节点分为两种类型：

- **路由器**：转发并非明确发送给自身的 IPv6 数据包的节点。
- **主机**：所有不是路由器的节点。

路由器和主机是 RFC 4861 中定义的两种不同分类，但同一台设备可以同时承担这两种角色：既转发数据包（路由器），又接收发送给自身的流量（主机）。

## 无状态地址自动配置 {#stateless-address-autoconfiguration}

自动配置有多种类型：

- *stateless*：地址配置通过接收 Router Advertisement 消息完成。这些消息包含无状态地址前缀，并要求主机不使用有状态地址配置协议。
- *stateful*：地址配置通过使用有状态地址配置协议（DHCPv6）完成。如果 RA 消息不包含地址前缀，则使用有状态协议。
- *both*：RA 消息包含无状态地址前缀，并要求主机使用有状态地址配置协议。

IPv6 可以在不使用 DHCP 等有状态配置协议的情况下自动配置自身（[示例](#stateless-autoconfiguration-example)）。

:::info
地址自动配置只能在支持组播的接口上执行。
:::

此过程称为无状态地址自动配置，因为路由器不管理状态。它是一种简单、健壮且有效的方法。

RouterOS 使用 RADVD 定期向同一链路上的所有节点通告该链路的信息。这些信息由 ICMPv6“路由器通告”数据包承载，包含以下字段：

- IPv6 子网前缀。
- 默认路由器的链路本地地址。
- 其他可选参数包括：链路 MTU、默认跳数限制和路由器生存时间。

主机使用通告配置全局 IPv6 地址和默认路由器。全局 IPv6 地址由所通告的[子网前缀](/docs/getting-started/networking-fundamentals/ipv6-addresses)和 EUI-64 [接口标识符](/docs/getting-started/networking-fundamentals/ipv6-addresses#interface-identifier)生成。

可通过发送 ICMPv6 路由器请求数据包来请求通告。在 Linux 上，**rtsol** 工具会发送路由器请求。移动节点应定期发送路由器请求。

### 地址状态 {#address-states}

分配自动配置地址后，该地址可能处于以下状态之一：

- ***`tentative`*** - 在此状态下，主机会验证该地址是否唯一。验证通过重复地址检测完成。
- ***`preferred`*** - 在此状态下，地址已验证为唯一，节点可通过首选地址收发单播流量。首选状态的持续时间包含在 RA 消息中。
- ***`deprecated`*** - 地址仍然有效，但不用于新连接。
- ***`invalid`*** - 节点无法再收发单播流量。地址在有效生存期到期后进入无效状态。

下图显示了状态与生命周期之间的关系：

```mermaid
%%{init: {"sequence": {"mirrorActors": false, "messageAlign": "left"}}}%%
sequenceDiagram
    participant Tentative
    participant Preferred
    participant Deprecated
    participant Invalid

    Tentative->>Preferred: Preferred lifetime
    Tentative->>Deprecated: Valid lifetime
```

## 邻居发现 {#neighbor-discovery}

邻居发现（ND）通过消息和处理过程来确定相邻节点之间的关系。与 IPv4 相比，ND 取代了地址解析协议（ARP）、ICMP Router Discovery 和 ICMP Redirect，同时提供了额外的功能。

主机使用 ND 来：

- 发现相邻路由器。
- 发现地址、地址前缀和其他配置参数。

路由器使用 ND 来：

- 通告自身的存在、主机配置参数以及 on-link 前缀。
- 告知主机某个特定目的地的更优下一跳地址。

节点使用 ND 来：

- 解析正在转发 IPv6 数据包的相邻节点的链路层地址，并确定该地址何时发生变化。
- 确定能否向邻居发送 IPv6 数据包以及能否从邻居接收 IPv6 数据包。

RFC 4861 定义了五种 ND 消息类型：Router Solicitation (RS)、Router Advertisement (RA)、Neighbor Solicitation (NS)、Neighbor Advertisement (NA) 和 Redirect。将接口添加到 [`/ipv6/nd`](/docs/cli-reference/ipv6/nd) 后，仅激活路由器侧消息：

- Router Solicitation (RS) – 路由器监听主机发送的 RS，并回复 Router Advertisement。
- Router Advertisement (RA) – 路由器定期发送非请求 RA，并响应收到的任何 RS。RA 内容（前缀、标志位图、生命周期、MTU、定时器值）取自每个接口的 [`/ipv6/nd`](/docs/cli-reference/ipv6/nd) 设置和任意 [`/ipv6/nd/prefix`](/docs/cli-reference/ipv6/nd/prefix) 条目。
- Neighbor Solicitation (NS) – 当路由器收到指向该接口上其任一自身地址（链路本地、SLAAC 或静态地址）的 NS 时，回复 Neighbor Advertisement。这也涵盖路由器自身地址的 Duplicate Address Detection (DAD)。
- Neighbor Advertisement (NA) – 响应 NS 时发送（如上）。除非显式启用，否则不发送非请求 NA。

终端设备之间的主机到主机 NS/NA 由主机协议栈自动处理，不受 [`/ipv6/nd`](/docs/cli-reference/ipv6/nd) 菜单控制。Redirect 生成为可选项，默认禁用（`redirect=no`）。

## 示例 {#examples}

#### 无状态自动配置示例 {#stateless-autoconfiguration-example}

```ros
[admin@MikroTik] > ipv6 address print
Flags: X - disabled, I - invalid, D - dynamic, G - global, L - link-local
# ADDRESS INTERFACE ADVERTISE
0 G 2001:db8::1/64 ether1 yes

```

在本示例中，已启用 [`advertise`](/docs/cli-reference/ipv6/address#advertise_) 标志，这表示已添加动态 [`/ipv6/nd/prefix`](/docs/cli-reference/ipv6/nd/prefix) 条目。

```ros
[admin@MikroTik] > /ipv6/nd/prefix/print
Flags: X - disabled, I - invalid, D - dynamic
0 D prefix=2001:db8::/64 interface=ether1 on-link=yes autonomous=yes
 valid-lifetime=4w2d preferred-lifetime=1w
```

在直接连接到路由器的宿主机上，可以看到已添加一个地址。该地址由前缀部分（前 64 位，取自前缀通告）和主机部分（后 64 位，由本地 MAC 地址自动生成）组成：

```ros
atis@atis-desktop:~$ ip -6 addr
 1: lo: <LOOPBACK,UP,LOWER_UP> mtu 16436
inet6 ::1/128 scope host
valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qlen 1000
inet6 2001:db8::21a:4dff:fe56:1f4d/64 scope global dynamic
 valid_lft 2588363sec preferred_lft 601163sec
inet6 fe80::21a:4dff:fe56:1f4d/64 scope link
valid_lft forever preferred_lft forever
```

该主机已从路由器收到 *2001:db8::/64* 前缀，并使用该前缀配置了地址。

还可以使用 RADVD 重新分发 [DNS](/docs/network-management/dns) 服务器信息：

```ros
[admin@MikroTik] > /ipv6/nd/set [find where interface=all] dns=2001:db8::2 advertise-dns=yes
```

或者，也可以将路由器自身的 LL IPv6 地址作为 DNS 服务器分发，并使用路由器本身作为 DNS 缓存：

```ros
[admin@MikroTik] > /ipv6/nd/set [find where interface=all] advertise-dns=self
```

若通告特定服务器，则每个 RA 还会将路由器自身的 LL 地址作为 DNS 服务器包含在内，但该服务器已过期。这样做是为了使该服务器失效，前提是此前已使用该服务器（即在 self 和 yes 选项之间更改设置时）。正确处理 RA DNS 的客户端会忽略该服务器；若现有服务器为路由器本身，则使其失效。

要使用通告的 DNS 信息，客户端需要具备支持 Router Advertisement DNS 的客户端软件。

在 Ubuntu/Debian Linux 发行版上，可以安装 **rdnssd** 软件包，它能够接收所通告的 DNS 地址。

```ros
mrz@bumba:/$ sudo apt-get install rdnssd
```

```ros
mrz@bumba:/$ cat /etc/resolv.conf
# Dynamic resolv.conf(5) file for glibc resolver(3) generated by resolvconf(8)
 # DO NOT EDIT THIS FILE BY HAND -- YOUR CHANGES WILL BE OVERWRITTEN
 nameserver 2001:db8::2

mrz@bumba:/$ ping6 www.mikrotik.com
PING www.mikrotik.com(2a02:610:7501:1000::2) 56 data bytes
 64 bytes from 2a02:610:7501:1000::2: icmp_seq=1 ttl=61 time=2.11 ms
 64 bytes from 2a02:610:7501:1000::2: icmp_seq=2 ttl=61 time=1.33 ms
^C
 --- www.mikrotik.com ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 1.334/1.725/2.117/0.393 ms
mrz@bumba:/$
```
