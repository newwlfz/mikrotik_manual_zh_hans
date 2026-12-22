---
title: "resend"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/bgp/session/resend
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/bgp/session/resend 
**条件：** !smips
**类型：** 命令

向指定的 BGP 会话重新发送前缀。该命令接受两个参数：

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="afi" typ="enum (ip | ipv6 | l2vpn | vpnv4)">指定重新发送前缀所针对的地址族。</ArgTableRow>
</ArgTable>
