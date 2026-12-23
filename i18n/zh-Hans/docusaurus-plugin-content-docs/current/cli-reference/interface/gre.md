---
sidebar_key: "cli-reference/interface/gre"
sidebar_position: 10
title: "gre"
source: https://manual.mikrotik.com/docs/cli-reference/interface/gre
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/gre 
**类型：** Directory

[Generic Routing Encapsulation (GRE)](/docs/cli-reference/interface/gre) 是由 Cisco 开发的一种隧道协议，用于在 IP 网络上封装多种网络层协议。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">隧道名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">隧道的三层最大传输单元。默认值：`auto` — 路由器从出接口的 MTU 中减去 24 字节的 GRE/IP 开销（在 1500 字节的接口上，actual-mtu 为 1476）。</ArgTableRow>
<ArgTableRow arg="local-address" typ="ipAddr">用于本地隧道端的 IP 地址。如设置为 0.0.0.0，则使用出接口的 IP 地址。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="address (flags=4Dv)" mandatory="1">远程隧道对端的 IP 地址或 DNS 名称。如果使用 DNS 名称，路由器会解析该名称，并在 `current-remote-address` 中显示解析得到的地址。</ArgTableRow>
<ArgTableRow arg="keepalive" typ="super { keepalive-interval: time [1 .. ]
, [keepalive-retries] [ ,num [1 .. ]]
 }">
keepalive 参数用于设置路由器检查隧道对端的频率：路由器每隔 `KeepaliveInterval` 秒向对端发送一次 GRE echo 探测，最多重复 `KeepaliveRetries` 次。最小间隔为 1 秒，设置为 0 秒会被拒绝。如果配置的时间与重试次数均耗尽（对端不响应探测），隧道会失去 running 标志，时间约为最后一次收到响应的探测之后的 interval × retries —— 使用默认值时约为 100 秒。未设置 keepalive 时，不会发送探测，即使对端停止响应，隧道仍保留 running 标志；此时隧道中的流量会被丢弃，直到对端再次响应。默认情况下，keepalive 设置为 10 秒和 10 次重试。  
参数按以下格式填写：`KeepaliveInterval,KeepaliveRetries`  
其中 KeepaliveInterval 为时间间隔，KeepaliveRetries 为重试次数。
</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">数据包的 DSCP 值。Inherited 表示该 DSCP 值继承自隧道流量。</ArgTableRow>
<ArgTableRow arg="clamp-tcp-mss" typ="bool">控制是否更改接收到的 TCP SYN 数据包的 MSS 大小。启用后，如果当前 MSS 大小超过隧道接口 MTU（考虑 TCP/IP 开销），路由器会更改接收到的 TCP SYN 数据包的 MSS 大小。接收到的封装数据包仍包含原始 MSS，仅在解封装后才更改 MSS。</ArgTableRow>
<ArgTableRow arg="dont-fragment" typ="bool">
是否在相关数据包中包含 DF 位。默认值：`no` — 在 RouterOS 7 上会拒绝 `yes`，只有 `no` 和 `inherit` 有效。
- `no` - 如有需要则进行分片。
- `inherit` - 使用原始数据包的 DF 标志。
</ArgTableRow>
<ArgTableRow arg="ipsec-secret" typ="string" syscap="security">指定密钥时，路由器会向 remote-address 添加一个带预共享密钥和策略的动态 IPsec 对等体（默认情况下，phase2 使用 sha1/aes128cbc）。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">是否允许 FastPath 处理。使用 IPsec 隧道时必须禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num">隧道的实际最大传输单元。</ArgTableRow>
<ArgTableRow arg="current-remote-address" typ="ipAddr">隧道发送到的 IP 地址。当 `remote-address` 为 DNS 名称时，该地址即名称解析所得的结果。</ArgTableRow>
</ArgTable>
