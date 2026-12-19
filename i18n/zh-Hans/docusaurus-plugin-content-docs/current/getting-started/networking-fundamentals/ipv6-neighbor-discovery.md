---
sidebar_key: "getting-started/networking-fundamentals/ipv6-neighbor-discovery"
sidebar_position: 2
title: "IPv6 邻居发现"
description: "RouterOS 中的 IPv6 邻居发现与无状态地址自动配置（RFC 4861、RFC 4862）：路由器通告、地址状态与生存时间、来自委派地址池的前缀，以及通告 DNS 服务器。"
tags:
  - 'ipv6'
  - 'neighbor-discovery'
  - 'radvd'
source: https://manual.mikrotik.com/docs/getting-started/networking-fundamentals/ipv6-neighbor-discovery
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "IPv6 邻居发现"
---

RouterOS 支持 IPv6 邻居发现和无状态地址自动配置，并提供路由器通告守护进程（RADVD）。链路中的主机使用路由器通告来配置其 IPv6 地址和默认路由器。

## Standards

- [`RFC 4861`](https://tools.ietf.org/html/rfc4861)：IPv6 邻居发现协议（Neighbor Discovery for IP version 6）。
- [`RFC 4862`](https://tools.ietf.org/html/rfc4862)：IPv6 无状态地址自动配置（IPv6 Stateless Address Autoconfiguration）。

## 节点描述 {#node-description}

节点是实现 IPv6 的设备。RFC 4861 将节点分为两类：

- **路由器**：转发并非明确发往自身的 IPv6 数据包的节点。
- **主机**：所有不是路由器的节点。

单个设备可以同时具有这两种角色：既转发数据包（路由器），也接收发往自身的流量（主机）。

## 无状态地址自动配置 {#stateless-address-autoconfiguration}

自动配置有多种类型：

- *无状态*：主机根据 Router Advertisement（RA）消息中带有自治（A）标志的前缀配置自身地址。
- *有状态*：主机从 DHCPv6 获取地址。RA 设置受管地址配置（M）标志。
- *两者*：RA 既包含带有 A 标志的前缀，又设置 M 标志，或设置其他配置（O）标志，后者告知主机从 DHCPv6 获取其他设置，例如 DNS 服务器。

使用无状态自动配置时，IPv6 主机无需 DHCP 之类的协议即可自行配置。之所以称为无状态，是因为路由器不保留有关主机的任何状态。这是一种简单、稳健且有效的方法。

:::info
RFC 4862 仅为支持组播的接口定义了地址自动配置。
:::

RouterOS 使用 RADVD 定期向链路上的所有节点发送有关该链路的信息。这些信息承载在 ICMPv6 路由器通告数据包中，其中包括：

- IPv6 子网前缀。
- 默认路由器的链路本地地址。
- 可选参数，例如链路 MTU、默认跳数限制和路由器生存时间。

主机使用该通告配置其全局 IPv6 地址和默认路由器。全局地址由通告的[子网前缀](/docs/getting-started/networking-fundamentals/ipv6-addresses)和[接口标识符](/docs/getting-started/networking-fundamentals/ipv6-addresses#interface-identifier)构成，例如 EUI-64 标识符。

主机可以通过发送 ICMPv6 路由器请求数据包立即请求通告。在 Linux 上，**rtsol** 实用程序发送路由器请求。移动节点应定期发送路由器请求。

### 地址状态 {#address-states}

自动配置的地址处于以下状态之一：

- ***`tentative`***：主机通过重复地址检测确认该地址是否唯一。
- ***`preferred`***：该地址唯一，节点可以使用它发送和接收单播流量。RA 消息设置地址保持 preferred 状态的时长（首选生存期）。
- ***`deprecated`***：首选生存期已到期。该地址仍然有效，但不用于新连接。
- ***`invalid`***：有效生存期已到期。节点不能再使用该地址发送或接收单播流量。

下图展示了各状态的先后顺序以及每种状态由哪个生存期结束：

```mermaid
flowchart LR
  T["Tentative"] -- "duplicate address detection passed" --> P["Preferred"]
  P -- "preferred lifetime expired" --> D["Deprecated"]
  D -- "valid lifetime expired" --> I["Invalid"]
```

## 邻居发现 {#neighbor-discovery}

邻居发现（ND）使用消息和处理过程来确定相邻节点之间的关系。在 IPv6 中，ND 取代 IPv4 地址解析协议（ARP）、ICMP 路由器发现和 ICMP 重定向，并增加了更多功能。

主机使用 ND 来：

- 发现相邻的路由器。
- 发现地址、地址前缀和其他配置参数。

路由器使用 ND 来：

- 通告其存在、主机配置参数和链路上前缀。
- 告知主机通向特定目的地的更优下一跳地址。

节点使用 ND 来：

- 解析正在转发 IPv6 数据包的目标邻居节点的链路层地址，并在该地址发生变化时发出通知。
- 确定是否可以向邻居发送 IPv6 数据包以及是否可以从邻居接收 IPv6 数据包。

RFC 4861 定义了五种 ND 消息类型：Router Solicitation（RS）、Router Advertisement（RA）、Neighbor Solicitation（NS）、Neighbor Advertisement（NA）和 Redirect。路由器按如下方式处理这些消息，[`/ipv6/nd`](/docs/cli-reference/ipv6/nd) 菜单控制其 RS 响应和 RA：

- Router Solicitation（RS）：路由器监听来自主机的 RS 消息，并以 Router Advertisement 作为响应。
- Router Advertisement（RA）：路由器按固定间隔（`ra-interval`）发送未经请求的 RA，同时也会响应收到的 RS 消息。RA 的内容（前缀、标志、生命周期、MTU、计时器值）来自接口的 [`/ipv6/nd`](/docs/cli-reference/ipv6/nd) 设置以及 [`/ipv6/nd/prefix`](/docs/cli-reference/ipv6/nd/prefix) 条目。`/ipv6/nd` 列表中有一个针对接口 `all` 的条目。针对特定接口的条目在该接口上优先于 `all` 条目。
- Neighbor Solicitation（NS），不受 `/ipv6/nd` 控制：路由器发送 NS 消息以解析其邻居的链路层地址，并在收到针对接口上自身某个地址（链路本地地址、SLAAC 地址或静态地址）的 NS 时，以 Neighbor Advertisement 作为响应。这包括针对路由器地址的重复地址检测（DAD）。
- Neighbor Advertisement（NA）：如上一条所述，作为对 NS 的响应发送。

主机之间的 NS 和 NA 消息由主机自行处理。

路由器通告携带的内容不止前缀：还有跳数限制、managed address configuration 和 other configuration 标志、路由器生存时间与优先级、可达时间与重传定时器、源链路层地址、MTU、DNS 服务器和 NAT64 前缀。它们都在 [`/ipv6/nd`](/docs/cli-reference/ipv6/nd) 中按接口设置，而通告的前缀在 [`/ipv6/nd/prefix`](/docs/cli-reference/ipv6/nd/prefix) 中设置。

## 示例 {#examples}

### 无状态自动配置示例 {#stateless-autoconfiguration-example}

路由器在 `ether2` 上有一个全局地址，且 `advertise=yes`（这是新建 `/64` 地址的默认设置）：

```ros
[admin@MikroTik] > /ipv6/address/print where interface=ether2 and global
Flags: G - GLOBAL
Columns: ADDRESS, INTERFACE, VRF, ADVERTISE, VALID, PREFERRED
#   ADDRESS         INTERFACE  VRF   ADVERTISE  VALID    PREFERRED
1 G 2001:db8::2/64  ether2     main  yes        forever  forever
```

由于 [`advertise`](/docs/cli-reference/ipv6/address#advertise_) 设置，路由器添加了一条动态 [`/ipv6/nd/prefix`](/docs/cli-reference/ipv6/nd/prefix) 条目，并在 `ether2` 上通告该条目：

```ros
[admin@MikroTik] > /ipv6/nd/prefix/print
Flags: D - DYNAMIC
0 D prefix=2001:db8::/64 6to4-interface=none interface=ether2 on-link=yes
    autonomous=yes dhcp6-pd-preferred=no valid-lifetime=4w2d
    preferred-lifetime=1w
```

在与路由器直连的 Linux 主机上会出现一个地址。其前 64 位为通告的前缀，后 64 位由主机的 MAC 地址生成：

```text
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

主机从路由器收到了 `2001:db8::/64` 前缀，并用它配置了地址。

### 从地址池中获取的地址 {#address-taken-from-a-pool}

当通告接口上的地址取自地址池时，动态 `/ipv6/nd/prefix` 条目会从该地址继承其生存时间，而该地址则从地址池继承生存时间。通告的值取剩余地址生存时间与 `/ipv6/nd/prefix/default` 中生存时间两者中的较小值，因此较短的默认值会缩短通告时间，委派前缀的生存时间较短时也同样如此。随后主机会将该前缀与委派前缀一并弃用，从而不会再继续使用前缀已不存在的地​​址。

本示例中的地址池保存着由 ISP 委派的前缀。路由器从地址池中获取 LAN 前缀，并在承载本地网络的网桥上通告它：

```ros
/ipv6/dhcp-client/add interface=ether1 request=prefix \
    pool-name=isp-pool pool-prefix-length=64
/ipv6/address/add address=::1/64 interface=bridge-lan \
    from-pool=isp-pool advertise=yes
```

```ros
[admin@MikroTik] > /ipv6/address/print where interface=bridge-lan
Flags: D - DYNAMIC; G - GLOBAL, L - LINK-LOCAL
Columns: ADDRESS, FROM-POOL, INTERFACE, VRF, ADVERTISE, VALID
#    ADDRESS                       FROM-POO  INTERFACE   VRF   ADV  VALID
0  G 2001:db8:7500::1/64           isp-pool  bridge-lan  main  yes  2d23h59m53s
1 DL fe80::8038:75ff:fe5d:9227/64            bridge-lan  main  no

[admin@MikroTik] > /ipv6/nd/prefix/print
Flags: D - DYNAMIC
0 D prefix=2001:db8:7500::/64 6to4-interface=none interface=bridge-lan
    on-link=yes autonomous=yes dhcp6-pd-preferred=no valid-lifetime=2d23h59m53s
    preferred-lifetime=2d16h47m53s
```

通告的生命周期会实时递减，各自按剩余时间倒计时。首选生命周期与有效生命周期的关系取决于委派该前缀的 DHCPv6 Server：RouterOS DHCPv6 Server 提供的首选生命周期为租约时间的 90%，其他服务器可能提供不同的值，而通告会原样转发收到的内容。

### 通告 DNS 服务器 {#advertising-dns-servers}

RADVD 还可以向主机发送 [DNS](/docs/network-management/dns) 服务器：

```ros
/ipv6/nd/set [find where interface=all] \
    dns=2001:db8::2 advertise-dns=yes
```

也可以发送路由器自身的链路本地地址作为 DNS 服务器，使主机将路由器用作其 DNS 缓存：

```ros
/ipv6/nd/set [find where interface=all] dns="" advertise-dns=self
```

DNS 服务器列表和 `advertise-dns=self` 不能同时设置，因此该命令会清空列表。要让路由器应答主机的 DNS 查询，请在 [`/ip/dns`](/docs/cli-reference/ip/dns) 中启用 `allow-remote-requests`。

通告特定服务器时，每个 RA 还会携带路由器的链路本地地址作为 DNS 服务器，其生存时间为 0，表示该地址不再有效。如果路由器之前通告了自身（`advertise-dns=self`），这会告知主机停止使用该地址。正确处理 RA DNS 选项的客户端会忽略此服务器，或在它正在使用时将其移除。

主机需要支持路由器通告中 DNS 服务器的软件。在 Ubuntu 和 Debian Linux 上，**rdnssd** 软件包会接收所通告的 DNS 服务器：

```text
mrz@bumba:/$ sudo apt-get install rdnssd
```

```text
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
