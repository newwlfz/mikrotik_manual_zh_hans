---
sidebar_key: "cli-reference/port/remote-access"
sidebar_position: 1
title: "remote-access"
source: https://manual.mikrotik.com/docs/cli-reference/port/remote-access
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## port/remote-access
**类型：** 目录

通过网络远程访问串行设备：RouterOS 将 `/port` 列表中的某个端口与网络中的对端连接。该端口必须空闲；请先从串行控制台释放 `serial0`。请参阅[端口](../../hardware/ports.md#access-a-serial-device-remotely)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The entry is disabled.</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">The entry is inactive.</ArgTableRow>
<ArgTableRow arg="A" typ="active">A client is connected; `active-peer` and `active-peer-port` show it.</ArgTableRow>
<ArgTableRow arg="B" typ="busy">The port is busy.</ArgTableRow>
<ArgTableRow arg="L" typ="logging-active">Data is being logged to `log-file`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="port" typ="enum">Name of the port from the `/port` list.</ArgTableRow>
<ArgTableRow arg="channel" typ="num">Port channel to use, `0..4294967295`. If the port has only one channel, the channel number is always `0`. Default: `0`.</ArgTableRow>
<ArgTableRow arg="remote-addresses" typ="object { peer-spec: super { addr0: address (flags=46/)
, [addr1] [ -address (flags=46)]
, [port] [ @num]
 }
 }">With `tcp-server` and `rfc2217`: the addresses allowed to connect. A connection from another address is refused and logged as `connection from forbidden IP`. Empty (the default) allows any address. With `tcp-client`: the address and port the router connects to, written as `address@port`, for example `192.168.99.10@7777`.</ArgTableRow>
<ArgTableRow arg="local-address" typ="alt { ipv4: ipAddr
, ipv6: ip6Addr
 }">IP address used as the source address.</ArgTableRow>
<ArgTableRow arg="ip-port" typ="num">Port on which the router listens for incoming connections with `tcp-server` and `rfc2217`. Range: `1..65535`.</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum (tcp-server | rfc2217 | tcp-client | udp) { tcp-server:0, rfc2217:1, tcp-client:2, udp:3 }">
How the serial data is carried over the network:
- `tcp-server` - The router accepts TCP connections on `ip-port`.
- `rfc2217` (default) - The router accepts TCP connections on `ip-port` and transfers the data with RFC 2217, the protocol for serial devices over TCP.
- `tcp-client` - The router connects to the address and port in `remote-addresses`, and retries while the connection fails.
- `udp` - UDP.
</ArgTableRow>
<ArgTableRow arg="log-file" typ="string">Name of the file in which the communication is logged. Empty (the default) disables logging.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="active-peer" typ="ip6Addr">Address of the connected client.</ArgTableRow>
<ArgTableRow arg="active-peer-port" typ="num">Source port of the connected client.</ArgTableRow>
</ArgTable>
