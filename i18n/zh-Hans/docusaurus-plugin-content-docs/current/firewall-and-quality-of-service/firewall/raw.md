---
sidebar_key: "firewall-and-quality-of-service/firewall/raw"
sidebar_position: 7
title: "RAW"
description: "RouterOS 中的 RAW 防火墙表在连接跟踪之前处理数据包。使用该表可提前丢弃不需要的数据包，或通过 action=notrack 将流量排除在连接跟踪之外。"
tags:
  - 'firewall'
  - 'raw'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/raw
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-20T17:53:41.449Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

防火墙 RAW 表在[连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking)之前处理数据包。它有两种用途：

- 在连接跟踪以及 Mangle、NAT 和 filter 规则处理数据包之前，丢弃不需要的数据包。
- 通过 `action=notrack` 将流量排除在连接跟踪之外。

在这两种情况下，路由器都不会为该数据包创建连接跟踪条目。

IPv4 的 RAW 规则位于 `/ip/firewall/raw`，IPv6 的 RAW 规则位于 `/ipv6/firewall/raw`。该表有两个内置链：

- **prerouting** - 进入路由器的每个数据包，既包括发往路由器本身的数据包，也包括经过路由器的数据包。
- **output** - 路由器自身发送的数据包。

:::warning
RAW 规则在连接跟踪之前执行，因此是无状态的：规则单独处理每个数据包，并不知道该数据包属于哪个连接。对于使用 `action=notrack` 跳过连接跟踪的数据包，mangle 和 filter 规则同样是无状态的。请为流量的两个方向都编写规则：仅针对一个方向的规则不会覆盖应答流量。
:::

## 在连接跟踪之前丢弃不需要的流量 {#drop-unwanted-traffic-before-connection-tracking}

丢弃从互联网到达且源地址在该处绝不可能有效的数据包。`WAN` 是默认配置中的接口列表，包含互联网端口：

```ros
/ip/firewall/address-list
add list=bad_src address=0.0.0.0/8 comment="This network"
add list=bad_src address=127.0.0.0/8 comment="Loopback"
add list=bad_src address=224.0.0.0/4 comment="Multicast"
add list=bad_src address=240.0.0.0/4 comment="Reserved"
/ip/firewall/raw
add chain=prerouting action=drop in-interface-list=WAN \
    src-address-list=bad_src comment="Drop invalid source addresses"
```

该规则会在 WAN 上丢弃来自这些地址的所有数据包，且发生在路由器为其创建连接跟踪条目之前。由于该规则是无状态的，因此它也会丢弃你自己的主机向这些地址发起连接时收到的回复。只将绝对不能访问你的地址放入列表中。有关如何维护列表，请参阅 [地址列表](/docs/firewall-and-quality-of-service/firewall/address-lists)。

要检查该规则是否生效，请查看其计数器：

```ros
[admin@MikroTik] > /ip/firewall/raw/print stats where comment~"Drop invalid"
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION  BYTES  PACKETS
;;; Drop invalid source addresses
0 prerouting  drop      168        3
```

要将计数器重置为零，请使用 `/ip/firewall/raw/reset-counters-all`。

要检测并丢弃针对单个目标的泛洪攻击，请参阅 [DDoS 防护](/docs/firewall-and-quality-of-service/user-guides/ddos-protection)。

## 将流量排除在连接跟踪之外 {#exclude-traffic-from-connection-tracking}

在两个本地网络之间进行路由的路由器不需要对该流量进行连接跟踪，只要该流量不涉及 NAT 且不应用有状态过滤即可。在本示例中，网络为 192.168.88.0/24 和 192.168.99.0/24。

本示例适用于不对该流量执行 FastTrack 的路由器，例如，你为了对其使用队列而删除了 FastTrack 规则。默认配置中有一条针对已建立连接的 FastTrack 规则，而 FastTrack 规则不匹配未跟踪的数据包，因此以下规则会在这种路由器上将流量排除在 FastTrack 之外。

一条连接的两个方向上都存在数据包，因此请为每个方向各添加一条规则：

```ros
/ip/firewall/raw
add chain=prerouting action=notrack src-address=192.168.88.0/24 \
    dst-address=192.168.99.0/24 comment="Do not track LAN to LAN"
add chain=prerouting action=notrack src-address=192.168.99.0/24 \
    dst-address=192.168.88.0/24 comment="Do not track LAN to LAN"
```

匹配 `action=notrack` 的数据包会继续经过剩余的 RAW 规则以及 mangle 和 filter 规则，但路由器不会在 `/ip/firewall/connection` 中为它们创建条目。在 mangle 和 filter 中，它们的连接状态为 `untracked`。

过滤规则必须接受未跟踪的数据包。默认配置正是如此：input 和 forward 链中接受 established 和 related 连接的规则同时也列出了 `untracked`。请检查防火墙：

```ros
[admin@MikroTik] > /ip/firewall/filter/print where connection-state~"untracked"
0  ;;; defconf: accept established,related,untracked
   chain=input action=accept connection-state=established,related,untracked

1  ;;; defconf: accept established,related, untracked
   chain=forward action=accept connection-state=established,related,untracked
```

如果自定义规则只接受 established 和 related 连接，请在这些规则中添加 `untracked`：

```ros
/ip/firewall/filter
set [find action=accept connection-state="established,related"] \
    connection-state=established,related,untracked
```

:::warning
接受 `untracked` 数据包的过滤规则会接受所有被 `notrack` 规则匹配的数据包，其后的过滤规则不会看到这些数据包。在默认配置中，丢弃来自 WAN 的新连接的规则就是其后的规则之一。请让每条 `notrack` 规则的范围尽可能窄，只覆盖需要排除的流量。如果其中部分流量仍需被丢弃，请将丢弃该流量的过滤规则放在接受 `untracked` 的规则之前。
:::

要检查流量是否已不再被跟踪，请从另一网络对 192.168.88.0/24 中的主机执行 Ping 五次。Ping 完成后立即统计两个网络之间的连接条目数：

```ros
/ip/firewall/connection/print count-only \
    where src-address~"^192.168.99\\." and dst-address~"^192.168.88\\."
```

该命令输出 `0`。如果没有 `notrack` 规则，同样的 Ping 会留下一个条目，该条目在最后一个数据包之后 10 秒过期。计数器不依赖于时序，`notrack` 规则会显示每个方向的五个数据包：

```ros
[admin@MikroTik] > /ip/firewall/raw/print stats where comment~"LAN to LAN"
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION   BYTES  PACKETS
;;; Do not track LAN to LAN
1 prerouting  notrack    280        5
;;; Do not track LAN to LAN
2 prerouting  notrack    280        5
```

:::warning
未跟踪的数据包没有连接，因此所有依赖连接的功能都不适用于它们：

- NAT 规则不会处理它们。不要对需要源 NAT 或目标 NAT 的流量使用 `notrack`，例如经过 masquerade 规则出去的流量。
- 读取连接条目的匹配器（如 `connection-mark`）不会匹配它们，`action=mark-connection` 对它们也不起作用。`connection-state=untracked` 可以匹配它们。
:::

添加规则时已经建立的连接会继续工作。此后它们的数据包不再被跟踪，旧条目会保留在连接表中，直到超时。在添加规则期间，防火墙可能会将这些连接的部分数据包作为 invalid 丢弃。

### 排除单个服务 {#exclude-one-service}

当排除单个服务而不是整个网络时，针对回复的规则必须匹配服务器的源地址和源端口。例如，排除服务器 192.168.88.2 使用 UDP 的 DNS 流量：

```ros
/ip/firewall/raw
add chain=prerouting action=notrack protocol=udp dst-port=53 \
    dst-address=192.168.88.2 comment="Do not track DNS queries"
add chain=prerouting action=notrack protocol=udp src-port=53 \
    src-address=192.168.88.2 comment="Do not track DNS replies"
```

要检查规则，请从另一个网络通过该服务器解析名称，然后查看计数器。每条规则计数一个数据包：

```ros
[admin@MikroTik] > /ip/firewall/raw/print stats where comment~"DNS"
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION   BYTES  PACKETS
;;; Do not track DNS queries
2 prerouting  notrack     54        1
;;; Do not track DNS replies
3 prerouting  notrack     70        1
```

如果没有第二条规则，回复仍会被跟踪。连接跟踪没有看到该查询，因此会将 UDP 回复视为来自服务器的新连接，并为其创建条目。对于 TCP 服务，连接跟踪会将回复视为无效，默认防火墙会将其丢弃。

当服务运行在路由器本身上时，回复数据包不会经过 prerouting 链。请将用于回复的规则放在 output 链中。在本示例中，路由器的地址为 192.168.88.1：

```ros
/ip/firewall/raw
add chain=prerouting action=notrack protocol=udp dst-port=53 \
    dst-address=192.168.88.1 comment="Do not track DNS to the router"
add chain=output action=notrack protocol=udp src-port=53 \
    src-address=192.168.88.1 comment="Do not track DNS from the router"
```

## 将规则分组到链中 {#group-rules-in-a-chain}

可以将规则分组到自己创建的链中。添加第一条使用新链名称的规则时，RouterOS 会创建该链。数据包通过带有 `action=jump` 的规则进入链，并在执行 `action=return` 或到达链末尾时，返回到调用链的下一条规则继续处理。没有任何跳转规则指向的链中的规则不会被处理。

将通过互联网到达的 UDP 数据包送入一个链，该链会丢弃常被滥用于放大攻击的服务的回复数据包：Chargen（端口 19）、SSDP（端口 1900）和 Memcached（端口 11211）。来自列表 `trusted` 中地址的数据包跳过检查：

```ros
/ip/firewall/address-list
add list=trusted address=198.51.100.20 comment="Office router"
/ip/firewall/raw
add chain=prerouting action=jump jump-target=udp-check \
    in-interface-list=WAN protocol=udp comment="Check UDP from the WAN"
add chain=udp-check action=return src-address-list=trusted \
    comment="Do not check trusted addresses"
add chain=udp-check action=drop protocol=udp src-port=19,1900,11211 \
    comment="Drop replies of common amplification services"
```

计数器显示有多少数据包进入了链以及它们的处理结果。此处有 6 个 UDP 数据包进入链。其中 1 个的源端口为 1900 并被丢弃；其余 5 个到达链的末尾并返回：

```ros
[admin@MikroTik] > /ip/firewall/raw/print stats where chain=udp-check or jump-target=udp-check
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION  BYTES  PACKETS
;;; Check UDP from the WAN
3 prerouting  jump      342        6
;;; Do not check trusted addresses
4 udp-check   return      0        0
;;; Drop replies of common amplification services
5 udp-check   drop       57        1
```

## IPv6

IPv6 RAW 表是独立的，具有相同的链和动作。例如，丢弃来自互联网、源地址为文档前缀的数据包：

```ros
/ipv6/firewall/raw
add chain=prerouting action=drop in-interface-list=WAN \
    src-address=2001:db8::/32 comment="Drop the documentation prefix"
```

匹配条件在少数几处有所不同。IPv6 规则具有 `headers` 和 `hop-limit`。它们没有 `fragment`、`hotspot`、`ipv4-options`、`psd` 和 `ttl`。`src-address-type` 和 `dst-address-type` 的地址类型也不同：IPv4 规则具有 `broadcast` 和 `blackhole`，IPv6 规则具有 `anycast` 和 `unreachable`。

## RAW 规则的行为 {#how-raw-rules-behave}

### 在数据包流程中的位置 {#place-in-the-packet-flow}

RAW 规则是数据包遇到的第一批 IP 防火墙规则。完整示意图请参阅 [Packet Flow in RouterOS](/docs/firewall-and-quality-of-service/packet-flow-in-routeros)。该位置具有以下影响：

- 连接跟踪尚未处理该数据包，因此 RAW 规则没有依赖连接跟踪的匹配项。
- NAT 尚未应用。在 prerouting 链中，`dst-address` 是目的 NAT 之前的数据包目的地址。
- 在 RAW 表中丢弃的数据包不会创建连接跟踪条目。

### 规则处理 {#rule-processing}

规则从链的顶部开始依次处理。`accept`、`drop` 和 `notrack` 的区别在于后续处理方式：

- `accept` - 数据包跳过剩余的 RAW 规则，继续进入连接跟踪。
- `drop` - 数据包被丢弃。
- `notrack` - 数据包被标记为绕过连接跟踪，并继续进入下一条 RAW 规则。

其他操作 `log`、`passthrough`、`add-src-to-address-list` 和 `add-dst-to-address-list` 执行各自的操作后，将数据包传递给下一条规则。`jump` 和 `return` 在链之间移动数据包。

未指定 `action` 的规则会接受数据包。未匹配任何规则的数据包同样会被接受。

如果 prerouting 链中的规则带有 `out-interface`，或者 output 链中的规则带有 `in-interface`，路由器会拒绝该规则。

### 与 filter 的区别 {#differences-from-filter}

| | Filter | RAW |
| :-- | :-- | :-- |
| 内置链 | input、forward、output | prerouting、output |
| 位置 | 连接跟踪之后 | 连接跟踪之前 |
| 依赖连接跟踪的匹配项 | 是 | 否 |
| 另一个表缺少的动作 | `fasttrack-connection`、`reject`、`tarpit` | `notrack` |

以下 filter 属性在 RAW 表中不可用：`connection-bytes`、`connection-limit`、`connection-mark`、`connection-nat-state`、`connection-rate`、`connection-state`、`connection-type`、`hw-offload`、`layer7-protocol`、`p2p`、`realm`、`reject-with` 和 `routing-mark`。

### 分片数据包 {#fragmented-packets}

IPv4 和 IPv6 的 RAW 规则对分片数据包的可见方式不同：

- **IPv4** - RAW 规则在数据包组装之前逐个查看每个分片，即使启用了连接跟踪也是如此。`fragment=yes` 匹配除第一个分片之外的所有分片，`packet-size` 匹配的是单个分片的大小，而不是整个数据包的大小。经过 RAW 表之后，连接跟踪会组装数据包，其他防火墙表看到的是一个完整的数据包。
- **IPv6** - RAW 规则看到的是组装后的数据包。

通过 `action=notrack` 绕过连接跟踪的 IPv4 数据包不会被组装。当路由器转发该数据包时，它在 mangle 和 filter 规则中仍保持分片状态，其中只有第一个分片带有端口号。发往路由器自身的数据包会在 input 链之前完成组装。

## 阅读更多 {#read-more}

- [Filter](/docs/firewall-and-quality-of-service/firewall/filter)
- [Address lists](/docs/firewall-and-quality-of-service/firewall/address-lists)
- [Connection tracking](/docs/firewall-and-quality-of-service/connection-tracking)
- [Building advanced firewall](/docs/firewall-and-quality-of-service/user-guides/building-advanced-firewall)

有关所有规则属性，请参阅 [`/ip/firewall/raw`](/docs/firewall-and-quality-of-service/firewall/raw) 和 [`/ipv6/firewall/raw`](/docs/firewall-and-quality-of-service/firewall/raw) 的 CLI 参考。
