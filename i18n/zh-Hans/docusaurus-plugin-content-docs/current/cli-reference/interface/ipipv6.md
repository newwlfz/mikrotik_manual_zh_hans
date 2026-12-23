---
sidebar_key: "cli-reference/interface/ipipv6"
sidebar_position: 13
title: "ipipv6"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ipipv6
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ipipv6 
**类型：** Directory

[IPIP](/docs/cli-reference/interface/ipip)（IP-in-IP）将 IPv4 数据包封装在外层 IPv6 报头中。外层报头使用 next header 4（IPIP），内层数据包仍为 IPv4。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">隧道三层最大传输单元。默认值：`auto`，会将 `actual-mtu` 设置为底层接口的 MTU 减去外部 IPv6 首部的 40 字节。固定值会覆盖此计算结果。</ArgTableRow>
<ArgTableRow arg="local-address" typ="ip6Addr">隧道使用的路由器上的 IPv6 地址。远端路由器必须将此地址作为其 `remote-address` 并能访问到该地址。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="address (flags=6Dvi)" mandatory="1">隧道远端的 IPv6 地址。路由器必须有一条通往此地址且不使用该隧道本身的路由。</ArgTableRow>
<ArgTableRow arg="keepalive" typ="super { keepalive-interval: time [1 .. ]
, [keepalive-retries] [ ,num [1 .. ]]
 }">
向远端端点发送 keepalive 探测，并仅在对端应答时保留 running 标志。连续 `KeepaliveRetries` 次探测无应答后，接口的 running 标志将被移除。
参数按以下格式填写：`KeepaliveInterval,KeepaliveRetries`
其中 KeepaliveInterval 为探测之间的时间间隔，KeepaliveRetries 为重试次数。
默认值：`10s,10`。间隔至少为 1 秒，重试次数至少为 1。远端必须能够应答 RouterOS 的 keepalive 探测；Linux 的 `ipip` 隧道等对端无法应答，因此对这类对端应取消设置该属性。取消设置 keepalive 会禁用对端失效检测：对端停止应答时，running 标志仍保持设置状态。
</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">隧道数据包外部报头中设置的 DSCP 值。默认值：`inherit`，即复制被隧道封装的数据包中的 DSCP 值。也可以使用数字，将外部数据包标记为该数值。</ArgTableRow>
<ArgTableRow arg="clamp-tcp-mss" typ="bool">控制是否修改接收到的 TCP SYN 数据包的 MSS 大小。启用后，如果当前 MSS 大小超过隧道接口 MTU（考虑 TCP/IP 开销），路由器会修改接收到的 TCP SYN 数据包的 MSS 大小。接收到的封装数据包仍包含原始 MSS，只有在解封装之后才会修改 MSS。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="dont-fragment" typ="bool">
是否在外部报头中设置 DF 位。
- `no` - 清除 DF 位，以便外部数据包可以被分片。默认值。
- `inherit` - 使用被隧道封装的数据包的 DF 标志。
</ArgTableRow>
<ArgTableRow arg="ipsec-secret" typ="string" syscap="security">指定 secret 时，路由器会使用默认 IPsec 提议，向 remote-address 添加带有预共享密钥和针对隧道数据包的传输模式策略的动态 IPsec 对等体。Keepalive 数据包同样受到保护。两端需要相同的 secret。此菜单没有 `allow-fast-path` 属性，因此无需 FastPath 步骤。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num">隧道的实际最大传输单元：隧道可接受的最大内部数据包。`mtu=auto` 时，该值跟随底层接口的 MTU 减去外层报头大小，并在启用 IPsec 时变小。</ArgTableRow>
<ArgTableRow arg="current-remote-address" typ="ip6Addr">当前远端 IPv6 地址。</ArgTableRow>
</ArgTable>
