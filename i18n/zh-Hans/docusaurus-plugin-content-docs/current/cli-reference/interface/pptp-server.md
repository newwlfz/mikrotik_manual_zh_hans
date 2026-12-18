---
sidebar_key: "cli-reference/interface/pptp-server"
title: "pptp-server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pptp-server
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T01:17:30.633Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/pptp-server 
**类型：** 目录

每个已连接或已配置的客户端都对应一个 [PPTP](/docs/virtual-private-networks/pptp) 服务器接口。动态条目（`D`）为已连接的用户创建；静态条目则保留名称，供防火墙规则使用。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Whether an item is disabled.</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Whether the server interface was created dynamically for a connected user.</ArgTableRow>
<ArgTableRow arg="R" typ="running">Whether the interface is running, which means the client is connected.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Interface name. Static entries use this name; dynamic entries are named `<pptp-<username>>`.</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">User name used for authentication. The user must exist in `/ppp/secret` or RADIUS; the entry only names the interface.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mtu" typ="num">Negotiated MTU of the connection.</ArgTableRow>
<ArgTableRow arg="mru" typ="num">Negotiated MRU of the connection.</ArgTableRow>
<ArgTableRow arg="client-address" typ="string">IPv4 address of the connected client.</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">Connection uptime.</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">Encryption encoding used. Empty when the PPP profile does not encrypt.</ArgTableRow>
</ArgTable>
