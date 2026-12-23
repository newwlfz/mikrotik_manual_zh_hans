---
sidebar_key: "cli-reference/interface/ipip"
sidebar_position: 12
title: "ipip"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ipip
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ipip 
**类型：** Directory

[IPIP](/docs/cli-reference/interface/ipip)（IP-in-IP）是 RFC 2003 中定义的隧道协议，用于在外层 IPv4 报头中封装 IPv4 数据包。外层报头使用 IP 协议号 4，防火墙通过 `protocol=ipencap` 匹配该协议。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">接口是否为动态创建。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">IPIP 隧道的三层最大传输单元。默认值：`auto`，此时将 `actual-mtu` 设置为底层接口的 MTU 减去 20 字节（用于外部 IPv4 头部）。固定值会覆盖此计算结果。</ArgTableRow>
<ArgTableRow arg="local-address" typ="ipAddr">路由器上供 IPIP 隧道使用的 IP 地址。远端路由器必须能够到达该地址，并将其作为 `remote-address`。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="address (flags=4Dv)" mandatory="1">IPIP 隧道远端的 IP 地址。路由器必须具有到达该地址且不使用该隧道本身的路由。</ArgTableRow>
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
<ArgTableRow arg="ipsec-secret" typ="string" syscap="security">指定 secret 后，路由器会向 remote-address 添加一个动态 IPsec 对等体，为其配置预共享密钥和用于隧道数据包的传输模式策略，并使用默认 IPsec 提议。Keepalive 数据包同样受到保护。两端必须使用相同的 secret。需要设置 `allow-fast-path=no`；在启用 FastPath 时设置 secret 会失败，并提示 `cannot enable fastpath together with ipsec yet`。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">是否允许 FastPath 处理。默认：`yes`。使用 IPsec 隧道时必须禁用。启用 FastPath 后，已建立流的数据包可绕过防火墙，因此规则计数器不会显示每个数据包。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num">隧道的实际最大传输单元：隧道可接受的最大内部数据包。`mtu=auto` 时，该值跟随底层接口的 MTU 减去外层报头大小，并在启用 IPsec 时变小。</ArgTableRow>
<ArgTableRow arg="current-remote-address" typ="ipAddr">远端的当前 IP 地址。</ArgTableRow>
</ArgTable>
