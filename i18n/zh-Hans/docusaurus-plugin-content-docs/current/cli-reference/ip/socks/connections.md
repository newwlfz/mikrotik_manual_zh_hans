---
sidebar_key: "cli-reference/ip/socks/connections"
sidebar_position: 2
title: "connections"
source: https://manual.mikrotik.com/docs/cli-reference/ip/socks/connections
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/socks/connections 
**类型：** Directory

活动代理连接的只读列表。代理连接打开期间，条目持续存在。详情请参阅 [SOCKS](/docs/network-management)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="composite { address: alt { addr-ipv4: ipAddr
, addr-ipv6: ip6Addr
 }
, port: num
 }">SOCKS 客户端的地址和端口。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="composite { address: alt { addr-ipv4: ipAddr
, addr-ipv6: ip6Addr
, addr-domain: string
 }
, port: num
 }">请求的目标地址和端口。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (unknown | out | in) { unknown:0, out:1, in:2 }">
连接类型。
- `unknown` - 连接刚刚发起。
- `out` - 连接正在中继到请求的目标。
- `in` - 连接为传入连接。
</ArgTableRow>
<ArgTableRow arg="tx" typ="num">此连接上中继到目标的数据字节数。</ArgTableRow>
<ArgTableRow arg="rx" typ="num">此连接上从目标接收到的字节数。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">客户端用于认证的 [`users`](/docs/cli-reference/ip/socks/users) 中的用户名。当 `auth-method=none` 时为空。</ArgTableRow>
</ArgTable>
