---
sidebar_key: "cli-reference/ipv6/nd"
title: "nd"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/nd
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/nd 
**类型：** Directory

IPv6 邻居发现（ND）协议已配置。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
<ArgTableRow arg="*" typ="default">default</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum { all:0 }">
运行邻居发现的接口。
-all - 在所有运行中的接口上运行 ND。
默认值：`all`。
</ArgTableRow>
<ArgTableRow arg="ra-interval" typ="super { min: time [3 .. 1250]
, [max] -time [4 .. 1800]
 }">该接口发送的未经请求的多播路由器通告之间允许的最小和最大间隔。默认值：`3m20s-10m`。</ArgTableRow>
<ArgTableRow arg="ra-delay" typ="time">该接口发送的多播路由器通告之间的最小时间间隔。默认值：3s。</ArgTableRow>
<ArgTableRow arg="mtu" typ="alt { special: enum (unspecified) { unspecified:0 }
, value: num
 }">
路由器通告中的 MTU 选项可确保当链路 MTU 不明确时，链路上的所有节点使用相同的 MTU 值。
- **unspecified** - 不发送 MTU 选项。
</ArgTableRow>
<ArgTableRow arg="reachable-time" typ="alt { special: enum (unspecified) { unspecified:0 }
, value: time [ .. 3600]
 }">RouterOS 在收到可达性确认后，假定邻居可达的时间。由邻居不可达检测使用（见 [RFC 4861](https://tools.ietf.org/html/rfc4861) 第 7.3 节）。</ArgTableRow>
<ArgTableRow arg="retransmit-interval" typ="alt { special: enum (unspecified) { unspecified:0 }
, value: time
 }">重传邻居请求消息之间的时间间隔。用于地址解析和邻居不可达检测（见 [RFC 4861](https://tools.ietf.org/html/rfc4861) 第 7.2 和 7.3 节）。</ArgTableRow>
<ArgTableRow arg="ra-lifetime" typ="alt { special: enum (none) { none:0 }
, value: time [ .. 9000]
 }">设置 RA 生存时间。生存时间为 0 表示此路由器不是默认路由器。请参阅 [RFC 4861](https://tools.ietf.org/html/rfc4861) 第 6.2.1 节。默认值：30m。</ArgTableRow>
<ArgTableRow arg="ra-preference" typ="enum (low | medium | high)">指定在路由器通告中向 IPv6 主机传达的路由器优先级。`ra-preference` 值可帮助主机选择用于到达远程目的地的默认路由器。默认值：`medium`。</ArgTableRow>
<ArgTableRow arg="hop-limit" typ="alt { special: enum (unspecified) { unspecified:0 }
, value: num [ .. 255]
 }">用于出站单播数据包的 IPv6 首部中 Hop Count 字段的默认值。</ArgTableRow>
<ArgTableRow arg="advertise-mac-address" typ="bool">启用后，在路由器通告中包含传出接口的链路层地址。默认值：yes。</ArgTableRow>
<ArgTableRow arg="advertise-dns" typ="enum (no | yes | self)">
使用 RADVD 重新分发 DNS 服务器信息。
- `no` - 不通告 DNS 服务器。
- `yes` - 通告路由器上安装的 DNS 服务器。
- `self` - 将接口的链路本地地址通告为 DNS 服务提供方。
默认值：`no`。
</ArgTableRow>

<ArgTableRow arg="managed-address-configuration" typ="bool">指示主机是否应使用有状态自动配置（DHCPv6）获取地址。详情请参阅 [RFC 3315](https://tools.ietf.org/html/rfc3315)。默认：no。</ArgTableRow>
<ArgTableRow arg="other-configuration" typ="bool">指示主机是否应使用有状态自动配置来获取除地址之外的附加信息。请参阅 [RFC 3315](https://tools.ietf.org/html/rfc3315)。默认值：no。</ArgTableRow>
<ArgTableRow arg="dns" typ="multi { address: address (flags=6)
 }">指定主机接收的一个或多个 IPv6 地址，用于 DNS 服务器配置。</ArgTableRow>
<ArgTableRow arg="pref64" typ="object { pref64: ip6Prefix
 }">指定一个或多个位于 /32、/40、/48、/56、/64 或 /96 子网内的 IPv6 前缀，主机将这些前缀作为 NAT64 前缀接收。</ArgTableRow>
</ArgTable>
