---
sidebar_key: "cli-reference/routing/bgp/session/refresh"
sidebar_position: 3
title: "refresh"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/session/refresh
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## routing/bgp/session/refresh
**条件：** !smips
**类型：** 命令

向指定的 BGP 会话发送路由刷新。用于触发远端对等体重新发送所有路由。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="afi" typ="enum (ip | ipv6 | l2vpn | vpnv4)">Specifies for which address family to send route refresh.</ArgTableRow>
</ArgTable>
