---
title: "refresh"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/bgp/session/refresh
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T01:53:18.099Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/bgp/session/refresh
**条件：** !smips
**类型：** 命令

向指定的 BGP 会话发送路由刷新。用于触发远端对等体重新发送所有路由。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="afi" typ="enum (ip | ipv6 | l2vpn | vpnv4)">Specifies for which address family to send route refresh.</ArgTableRow>
</ArgTable>
