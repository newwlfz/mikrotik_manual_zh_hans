---
title: "ipip"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ipip
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ipip
**类型：** 目录

[IPIP](../../virtual-private-networks/ipip.md)（IP-in-IP）是一种在 RFC 2003 中定义的简单隧道协议，该协议将 IP 数据包封装在另一个 IP 报头中，在两个端点之间传输流量。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">接口是否为动态创建。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">Layer3 最大传输单元。</ArgTableRow>
<ArgTableRow arg="local-address" typ="ipAddr">路由器上供 IPIP 隧道使用的 IP 地址。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="address (flags=4Dv)" mandatory="1">IPIP 隧道远端的 IP 地址。</ArgTableRow>
<ArgTableRow arg="keepalive" typ="super { keepalive-interval: time [1 .. ]
, [keepalive-retries] [ ,num [1 .. ]]
 }">keepalive 参数用于设置时间间隔，在此期间即使隧道远端发生故障，隧道 running 标志仍会保留。若达到配置的时间间隔和重试次数后仍未成功，则移除接口的 running 标志。  
参数按以下格式编写：`KeepaliveInterval,KeepaliveRetries`  
其中，KeepaliveInterval 为时间间隔，KeepaliveRetries 为重试尝试次数。  
默认情况下，keepalive 设置为 10 秒和 10 次重试。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">数据包的 DSCP 值。Inherited 表示该 DSCP 值继承自隧道流量。</ArgTableRow>
<ArgTableRow arg="clamp-tcp-mss" typ="bool">控制是否更改接收到的 TCP SYN 数据包的 MSS 大小。启用后，如果当前 MSS 大小超过隧道接口 MTU（考虑 TCP/IP 开销），路由器会更改接收到的 TCP SYN 数据包的 MSS 大小。接收到的封装数据包仍包含原始 MSS，仅在解封装后才更改 MSS。</ArgTableRow>
<ArgTableRow arg="dont-fragment" typ="bool">
Whether to include the DF bit in related packets.
- `no` - fragment if needed.
- `inherit` - use the DF flag of the original packet.
</ArgTableRow>
<ArgTableRow arg="ipsec-secret" typ="string" syscap="security">When a secret is specified, the router adds a dynamic IPsec peer to remote-address with a pre-shared key and policy (by default phase2 uses sha1/aes128cbc).</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">是否允许 FastPath 处理。使用 IPsec 隧道时必须禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num">隧道的实际最大传输单元。</ArgTableRow>
<ArgTableRow arg="current-remote-address" typ="ipAddr">远端的当前 IP 地址。</ArgTableRow>
</ArgTable>
