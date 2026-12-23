---
sidebar_key: "cli-reference/interface/eoip"
sidebar_position: 7
title: "eoip"
source: https://manual.mikrotik.com/docs/cli-reference/interface/eoip
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/eoip 
**类型：** Directory

[Ethernet over IP (EoIP)](/docs/cli-reference/interface/eoip) 隧道是一种 MikroTik RouterOS 协议，用于通过 IP 网络在两台路由器之间创建以太网隧道。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">三层最大传输单元。默认值：`auto`，路由器从路径 MTU 中减去 42 字节的 EoIP/IPv4 开销（在 1500 字节的路径上，actual-mtu 为 1458）。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">接口的媒体访问控制编号。可接受任意值；自动生成的地址为本地管理地址。IANA 允许自由使用从 00:00:5E:80:00:00 到 00:00:5E:FF:FF:FF 的范围（私有单播）。</ArgTableRow>
<ArgTableRow arg="local-address" typ="ipAddr">隧道数据包的源地址，位于路由器本地。默认值 `0.0.0.0`，表示用于到达远端的接口地址。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="address (flags=4Dv)" mandatory="1">EoIP 隧道远端的 IP 地址或 DNS 名称。使用 DNS 名称时，路由器会解析该名称，并在 `current-remote-address` 中显示地址。</ArgTableRow>
<ArgTableRow arg="tunnel-id" typ="num" mandatory="1">唯一的隧道标识符，必须与隧道另一端保持一致。</ArgTableRow>
<ArgTableRow arg="keepalive" typ="super { keepalive-interval: time [1 .. ]
, [keepalive-retries] [ ,num [1 .. ]]
 }">
当远端在 `KeepaliveInterval × KeepaliveRetries` 时间内无应答时，路由器会移除接口的 running 标志。  
参数按以下格式书写：`KeepaliveInterval,KeepaliveRetries`  
其中 KeepaliveInterval 为时间间隔，KeepaliveRetries 为重试次数。  
Keepalive 默认启用（`10s,10`）。设置为禁用值（`0,0`、`off`、`none`）会被拒绝；取消设置 `keepalive` 会完全关闭该功能——此后当远端停止应答时，不再移除 running 标志。
</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">数据包的 DSCP 值。`Inherited` 表示 DSCP 值继承自待封装的数据包。</ArgTableRow>
<ArgTableRow arg="clamp-tcp-mss" typ="bool">控制是否更改接收到的 TCP SYN 数据包的 MSS 大小。启用后，如果当前 MSS 大小超过隧道接口 MTU（计入 TCP/IP 开销），路由器会更改接收到的 TCP SYN 数据包的 MSS 大小。收到的封装数据包中仍包含原始 MSS，只有在解封装后才会更改 MSS。</ArgTableRow>
<ArgTableRow arg="dont-fragment" typ="bool">
是否在相关数据包中包含 DF 位。默认值：`no`。
- `no` - 如有需要则进行分片。
- `inherit` - 使用原始数据包的 DF 标志。
</ArgTableRow>
<ArgTableRow arg="ipsec-secret" typ="string" syscap="security">指定 secret 时，路由器会向 remote-address 添加一个动态 IPsec 对等体，并附带预共享密钥和策略（默认情况下 phase2 使用 sha1/aes128cbc）。IPsec 和 fast path 互斥——必须将 `allow-fast-path` 设置为 `no`。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">是否允许 FastPath 处理。使用 IPsec 隧道时必须禁用。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">[地址解析协议](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together)模式。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">ARP 条目超时的时间间隔。</ArgTableRow>
<ArgTableRow arg="arp-accept" typ="bool">是否接受免费 ARP 应答。</ArgTableRow>
<ArgTableRow arg="loop-protect" typ="enum (default | off | on) { default:0, off:1, on:2 }">启用或禁用接口上的 [Loop Protect](/docs/bridging-and-switching/user-guides/loop-protect)。`default` 等同于 `off`。默认：`default`。</ArgTableRow>
<ArgTableRow arg="loop-protect-send-interval" typ="time">接口上发送 Loop Protect 数据包的频率。默认：`5s`。</ArgTableRow>
<ArgTableRow arg="loop-protect-disable-time" typ="time">检测到环路时接口被禁用的时长。`0` 表示永久禁用接口。默认：`5m`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num">隧道的实际最大传输单元。</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num">[Layer2 最大传输单元](/docs/hardware/mtu-in-routeros)。EoIP 不可配置；显示为 65535。</ArgTableRow>
<ArgTableRow arg="current-remote-address" typ="ipAddr">隧道发送到的 IPv4 地址。当 `remote-address` 为 DNS 名称时，此处为该名称解析得到的地址。</ArgTableRow>
<ArgTableRow arg="loop-protect-status" typ="enum (off | on | disabled) { off:1, on:2, disabled:3 }">
接口的 Loop Protect 状态。
- `on` - Loop Protect 已启用：接口发送并监听 Loop Protect 数据包。
- `off` - Loop Protect 已禁用。
- `disabled` - Loop Protect 已启用，且接口已收到 Loop Protect 数据包并禁用自身以防止环路。
</ArgTableRow>
</ArgTable>
