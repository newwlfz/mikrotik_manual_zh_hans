---
sidebar_key: "cli-reference/interface/pptp-server"
title: "pptp-server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pptp-server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/pptp-server 
**类型：** 目录

每个已连接或已配置的客户端都对应一个 [PPTP](../../virtual-private-networks/pptp.md) 服务器接口。动态条目（`D`）为已连接的用户创建；静态条目则保留名称，供防火墙规则使用。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">服务器接口是否为已连接用户动态创建。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行，即客户端是否已连接。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。静态条目使用此名称；动态条目的名称为 `<pptp-<username>>`。</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">用于身份验证的用户名。该用户必须存在于 `/ppp/secret` 或 RADIUS 中；该条目仅用于命名接口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mtu" typ="num">连接的协商 MTU。</ArgTableRow>
<ArgTableRow arg="mru" typ="num">连接的协商 MRU。</ArgTableRow>
<ArgTableRow arg="client-address" typ="string">已连接客户端的 IPv4 地址。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">连接持续时间。</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">使用的加密编码。PPP 配置文件不加密时为空。</ArgTableRow>
</ArgTable>
