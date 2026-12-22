---
sidebar_key: "cli-reference/user-manager/router"
title: "router"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/router
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/router
**软件包：** userman-5
**类型：** 目录

可向 User Manager 发送请求的路由器（NAS）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">路由器的名称。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46/)" mandatory="1">路由器请求所来自的 IPv4 或 IPv6 地址。</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum (udp | radsec)">`udp` 或 `radsec`（RADIUS over TLS，TCP 端口 2083）。默认：`udp`。</ArgTableRow>
<ArgTableRow arg="shared-secret" typ="string">共享密钥。路由器的 RADIUS 客户端必须使用相同的共享密钥。</ArgTableRow>
<ArgTableRow arg="coa-port" typ="num">路由器的 UDP 端口，用于断开连接和 Change of Authorization 请求。在路由器的 `/radius/incoming` 中设置 `port`。使用 `protocol=radsec` 时不使用该端口：请求在 TLS 连接内部传输。默认值：3799。</ArgTableRow>
</ArgTable>
