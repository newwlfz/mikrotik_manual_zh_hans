---
title: "ipip"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ipip
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ipip 
**类型：** Directory

[IPIP](/docs/virtual-private-networks/ipip)（IP-in-IP）是 RFC 2003 定义的简单隧道协议，通过在另一个 IP 标头中封装 IP 数据包，在两个端点之间传输流量。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">接口是否为动态创建。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">第 3 层最大传输单元。</ArgTableRow>
<ArgTableRow arg="local-address" typ="ipAddr">路由器上供 IPIP 隧道使用的 IP 地址。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="address (flags=4Dv)" mandatory="1">IPIP 隧道远端的 IP 地址。</ArgTableRow>
<ArgTableRow arg="keepalive" typ="super { keepalive-interval: time [1 .. ]
, [keepalive-retries] [ ,num [1 .. ]]
 }">
keepalive 参数设置隧道运行标志的保持时间间隔，即使隧道远端已失效，该标志仍会保留。如果配置的时间与重试次数内仍未成功，则移除接口运行标志。  
参数按以下格式填写：`KeepaliveInterval,KeepaliveRetries`  
其中 KeepaliveInterval 为时间间隔，KeepaliveRetries 为重试次数。  
默认情况下，keepalive 设置为 10 秒和 10 次重试。
</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">数据包的 DSCP 值。Inherited 表示该 DSCP 值继承自隧道流量。</ArgTableRow>
<ArgTableRow arg="clamp-tcp-mss" typ="bool">控制是否更改接收到的 TCP SYN 数据包的 MSS 大小。启用后，如果当前 MSS 大小超过隧道接口 MTU（考虑 TCP/IP 开销），路由器会更改接收到的 TCP SYN 数据包的 MSS 大小。接收到的封装数据包仍包含原始 MSS，仅在解封装后才更改 MSS。</ArgTableRow>
<ArgTableRow arg="dont-fragment" typ="bool">
是否在相关数据包中包含 DF 位。
- `no` - 如有需要则进行分片。
- `inherit` - 使用原始数据包的 DF 标志。
</ArgTableRow>
<ArgTableRow arg="ipsec-secret" typ="string" syscap="security">指定密钥时，路由器会向 remote-address 添加一个带预共享密钥和策略的动态 IPsec 对等体（默认情况下，phase2 使用 sha1/aes128cbc）。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">是否允许 FastPath 处理。使用 IPsec 隧道时必须禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num">隧道的实际最大传输单元。</ArgTableRow>
<ArgTableRow arg="current-remote-address" typ="ipAddr">远端的当前 IP 地址。</ArgTableRow>
</ArgTable>
