---
title: "resend"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/bgp/session/resend
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T01:53:18.099Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/bgp/session/resend 
**Conditions:** !smips
**类型：** Command

向指定的 BGP 会话重新发送前缀。该命令接受两个参数：

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="afi" typ="enum (ip | ipv6 | l2vpn | vpnv4)">Specifies for which address families to resend prefixes.</ArgTableRow>
</ArgTable>
