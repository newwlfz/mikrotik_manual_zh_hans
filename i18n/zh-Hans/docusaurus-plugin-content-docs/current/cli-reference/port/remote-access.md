---
sidebar_key: "cli-reference/port/remote-access"
sidebar_position: 1
title: "remote-access"
source: https://manual.mikrotik.com/docs/cli-reference/port/remote-access
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## port/remote-access 
**类型：** Directory

通过网络远程访问串行设备：RouterOS 将 `/port` 列表中的某个端口与网络中的对端连接。该端口必须空闲；请先从串行控制台释放 `serial0`。详情请参阅 [Ports](/docs/hardware/ports#access-a-serial-device-remotely)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">该条目处于非活动状态。</ArgTableRow>
<ArgTableRow arg="A" typ="active">客户端已连接；`active-peer` 和 `active-peer-port` 显示该客户端。</ArgTableRow>
<ArgTableRow arg="B" typ="busy">端口已被占用。</ArgTableRow>
<ArgTableRow arg="L" typ="logging-active">数据正在记录到 `log-file`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="port" typ="enum">来自 `/port` 列表的端口名称。</ArgTableRow>
<ArgTableRow arg="channel" typ="num">要使用的端口通道，`0..4294967295`。如果该端口只有一个通道，则通道号始终为 `0`。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="remote-addresses" typ="object { peer-spec: super { addr0: address (flags=46/)
, [addr1] [ -address (flags=46)]
, [port] [ @num]
 }
 }">使用 `tcp-server` 和 `rfc2217` 时：允许连接的地址。来自其他地址的连接会被拒绝，并记录为 `connection from forbidden IP`。留空（默认）允许任何地址。使用 `tcp-client` 时：路由器连接的目标地址和端口，格式为 `address@port`，例如 `192.168.99.10@7777`。</ArgTableRow>
<ArgTableRow arg="local-address" typ="alt { ipv4: ipAddr
, ipv6: ip6Addr
 }">用作源地址的 IP 地址。</ArgTableRow>
<ArgTableRow arg="ip-port" typ="num">使用 `tcp-server` 和 `rfc2217` 时路由器监听传入连接的端口。范围：`1..65535`。</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum (tcp-server | rfc2217 | tcp-client | udp) { tcp-server:0, rfc2217:1, tcp-client:2, udp:3 }">
串行数据在网络上的传输方式：
- `tcp-server` - 路由器在 `ip-port` 上接受 TCP 连接。
- `rfc2217`（默认）- 路由器在 `ip-port` 上接受 TCP 连接，并使用 RFC 2217（用于通过 TCP 传输串行设备数据的协议）传输数据。
- `tcp-client` - 路由器连接到 `remote-addresses` 中的地址和端口，并在连接失败时重试。
- `udp` - UDP。
</ArgTableRow>
<ArgTableRow arg="log-file" typ="string">记录通信内容的日志文件名称。留空（默认）将禁用日志记录。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="active-peer" typ="ip6Addr">已连接客户端的地址。</ArgTableRow>
<ArgTableRow arg="active-peer-port" typ="num">已连接客户端的源端口。</ArgTableRow>
</ArgTable>
