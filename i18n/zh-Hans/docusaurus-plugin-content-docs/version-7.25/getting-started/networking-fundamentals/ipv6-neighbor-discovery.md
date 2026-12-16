---
title: "IPv6 Neighbor Discovery"
description: 'RouterOS supports IPv6 Neighbor Discovery and stateless address autoconfiguration by using RADVD, adhering to RFC 4861 and 4862. It enables hosts to automatically configure IPv6 addresses through Router Advertisements, with states including tentative, preferred, deprecated, and invalid. Neighbor Discovery replaces IPv4 ARP and other protocols, facilitating router discovery'
tags:
  - 'ipv6'
  - 'neighbor-discovery'
  - 'radvd'
source: https://manual.mikrotik.com/docs/7.25/getting-started/networking-fundamentals/ipv6-neighbor-discovery
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T06:57:27.900Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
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

The following diagram illustrates the relation between states and lifetimes:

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

## Neighbor discovery

Neighbor Discovery (ND) uses messages and processes to determine relationships between neighboring nodes. Compared to IPv4, ND replaces Address Resolution Protocol (ARP), ICMP Router Discovery, and ICMP Redirect while providing additional functionality.

Hosts use ND to:

- Discover neighboring routers.
- Discover addresses, address prefixes, and other configuration parameters.

Routers use ND to:

- Advertise their presence, host configuration parameters, and on-link prefixes.
- Inform hosts of a better next-hop address for a specific destination.

Nodes use ND to:

- Resolve the link-layer address of a neighboring node to which an IPv6 packet is being forwarded and determine when that address changes.
- Determine whether IPv6 packets can be sent to and received from a neighbor.

RFC 4861 defines five ND message types: Router Solicitation (RS), Router Advertisement (RA), Neighbor Solicitation (NS), Neighbor Advertisement (NA), and Redirect. Adding an interface to [`/ipv6/nd`](/docs/cli-reference/ipv6/nd) activates only the router-side messages:

- Router Solicitation (RS) – The router listens for an RS sent by hosts and replies with a Router Advertisement.
- Router Advertisement (RA) – The router sends periodic unsolicited RAs and also responds to any RS it receives. The content of the RA (prefixes, flag bitmaps, lifetime, MTU, timer values) is taken from the per‑interface [`/ipv6/nd`](/docs/cli-reference/ipv6/nd) settings and any [`/ipv6/nd/prefix`](/docs/cli-reference/ipv6/nd/prefix) entries.
- Neighbor Solicitation (NS) – The router replies with a Neighbor Advertisement when it receives an NS for any of its own addresses on that interface (link‑local, SLAAC, or static). This also covers Duplicate Address Detection (DAD) for the router's own address.
- Neighbor Advertisement (NA) – Sent in response to an NS (as above). Unsolicited NAs are not sent unless explicitly enabled.

Host‑to‑host NS/NA between end devices is handled automatically by the host stack and is not controlled by the [`/ipv6/nd`](/docs/cli-reference/ipv6/nd) menu. Redirect generation is optional and disabled by default (`redirect=no`).

## Examples

#### Stateless autoconfiguration example

```ros
[admin@MikroTik] > ipv6 address print
Flags: X - disabled, I - invalid, D - dynamic, G - global, L - link-local
# ADDRESS INTERFACE ADVERTISE
0 G 2001:db8::1/64 ether1 yes

```

In this example, the [`advertise`](/docs/cli-reference/ipv6/address#advertise_) flag is enabled, which indicates that a dynamic [`/ipv6/nd/prefix`](/docs/cli-reference/ipv6/nd/prefix) entry was added.

```ros
[admin@MikroTik] > /ipv6/nd/prefix/print
Flags: X - disabled, I - invalid, D - dynamic
0 D prefix=2001:db8::/64 interface=ether1 on-link=yes autonomous=yes
 valid-lifetime=4w2d preferred-lifetime=1w
```

On a host that is directly attached to the router, we see that an address was added. The address consists of the prefix part (first 64 bits) that takes the prefix from the prefix advertisement, and the host part (last 64 bits) that is automatically generated from the local MAC address:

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

The host has received the *2001:db8::/64* prefix from the router and configured an address with it.

You can also redistribute [DNS](/docs/network-management/dns) server information by using RADVD:

```ros
[admin@MikroTik] > /ipv6/nd/set [find where interface=all] dns=2001:db8::2 advertise-dns=yes
```

Or you can distribute your own router LL IPv6 address as DNS server and use router itself as DNS cache:

```ros
[admin@MikroTik] > /ipv6/nd/set [find where interface=all] advertise-dns=self
```

If you advertise specific servers, then every RA also includes the router's own LL address as DNS server, but as an already expired server. This is necessary to invalidate this server, if it was used before (if you changed settings between self and yes options). Any client which properly handles RA DNS ignores this server or invalidates the existing server, if it was the router itself.

You need client-side software with Router Advertisement DNS support to use the advertised DNS information.

On Ubuntu/Debian Linux distributions you can install the **rdnssd** package which is capable of receiving the advertised DNS addresses.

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
