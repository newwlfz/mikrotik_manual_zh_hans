---
sidebar_key: "cli-reference/ip/proxy/connections"
sidebar_position: 5
title: "connections"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy/connections
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T10:49:45.496Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/proxy/connections {#ipproxyconnections}
**类型：** 目录

Web Proxy 已打开的连接。每个来自客户端的连接和每个到服务器的连接各占一行。代理在响应后保持到服务器的连接打开，并将其用于后续请求。概述请参阅 [Web Proxy](/docs/network-management/proxy/web-proxy)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="S" typ="server">server. A connection from the proxy to a server.</ArgTableRow>
<ArgTableRow arg="C" typ="client">client. A connection from a client to the proxy.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="alt { ip4: ipAddr
, ip6: ip6Addr
 }">Address of the client whose request the connection serves.</ArgTableRow>
<ArgTableRow arg="dst-address" typ="alt { ip4: ipAddr
, ip6: ip6Addr
 }">Address of the server.</ArgTableRow>
<ArgTableRow arg="last-protocol" typ="enum (HTTP/1.0 | HTTP/1.1 | FTP) { HTTP/1.0:1, HTTP/1.1:2, FTP:3 }">Protocol of the last request on the connection: `HTTP/1.0`, `HTTP/1.1` or `FTP`.</ArgTableRow>
<ArgTableRow arg="state" typ="enum (rx-header | resolving | connecting | waiting | rx-body | tx-header | tx-body | idle) { rx-header:0, resolving:1, connecting:2, waiting:3, rx-body:4, tx-header:5, tx-body:6, idle:7 }">
State of the connection, for example:
- `waiting` - A client connection waits for the response from the server.
- `rx-header` - A server connection receives the header of the response.
- `idle` - A server connection is open and has no request.
</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="num">Bytes the router sent on the connection.</ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="num">Bytes the router received on the connection.</ArgTableRow>
</ArgTable>
