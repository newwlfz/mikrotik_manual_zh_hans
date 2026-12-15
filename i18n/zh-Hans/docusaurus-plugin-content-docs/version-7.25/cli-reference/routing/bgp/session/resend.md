---
title: "resend"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/bgp/session/resend
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T19:22:38.834Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## routing/bgp/session/resend 
**条件：** !smips
**类型：** 命令

向指定的 BGP 会话重新发送前缀。该命令接受两个参数：

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="afi" typ="enum (ip | ipv6 | l2vpn | vpnv4)">Specifies for which address families to resend prefixes.</ArgTableRow>
</ArgTable>
