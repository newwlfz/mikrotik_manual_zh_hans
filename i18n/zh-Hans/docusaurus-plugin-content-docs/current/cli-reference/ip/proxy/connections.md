---
sidebar_key: "cli-reference/ip/proxy/connections"
sidebar_position: 5
title: "connections"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy/connections
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/proxy/connections 
**类型：** Directory

Web Proxy 已打开的连接。每个来自客户端的连接和每个到服务器的连接各占一行。代理在响应后保持到服务器的连接打开，并将其用于后续请求。概述请参阅 [Web Proxy](/docs/network-management/proxy/web-proxy)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="S" typ="server">服务器。从代理到服务器的连接。</ArgTableRow>
<ArgTableRow arg="C" typ="client">客户端。从客户端到代理的连接。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="alt { ip4: ipAddr
, ip6: ip6Addr
 }">该连接所服务的请求对应的客户端地址。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="alt { ip4: ipAddr
, ip6: ip6Addr
 }">服务器的地址。</ArgTableRow>
<ArgTableRow arg="last-protocol" typ="enum (HTTP/1.0 | HTTP/1.1 | FTP) { HTTP/1.0:1, HTTP/1.1:2, FTP:3 }">连接上最后一个请求的协议：`HTTP/1.0`、`HTTP/1.1` 或 `FTP`。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (rx-header | resolving | connecting | waiting | rx-body | tx-header | tx-body | idle) { rx-header:0, resolving:1, connecting:2, waiting:3, rx-body:4, tx-header:5, tx-body:6, idle:7 }">
连接状态，例如：
- `waiting` - 客户端连接正在等待服务器响应。
- `rx-header` - 服务器连接正在接收响应标头。
- `idle` - 服务器连接已打开且没有请求。
</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="num">路由器在连接上发送的字节数。</ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="num">路由器在连接上接收的字节数。</ArgTableRow>
</ArgTable>
