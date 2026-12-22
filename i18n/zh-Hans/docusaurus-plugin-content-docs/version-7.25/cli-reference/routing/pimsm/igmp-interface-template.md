---
title: "igmp-interface-template"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/pimsm/igmp-interface-template
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/igmp-interface-template 
**条件：** !smips
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">模板已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum" mandatory="1">该模板所属的 PIM 实例。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">遵循该模板并运行 IGMP/MLD 的接口。</ArgTableRow>
<ArgTableRow arg="robustness" typ="num">该模板接口上 IGMP/MLD 查询器的稳健性值。</ArgTableRow>
<ArgTableRow arg="query-interval" typ="time">在此模板的接口上发送 IGMP/MLD 通用查询的频率。</ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time">在此模板的接口上发送的 IGMP/MLD 通用查询中通告的最大响应时间。</ArgTableRow>
<ArgTableRow arg="last-member-query-interval" typ="time">在此模板的接口上发送的 IGMP/MLD 组特定查询中通告的响应时间。</ArgTableRow>
</ArgTable>
