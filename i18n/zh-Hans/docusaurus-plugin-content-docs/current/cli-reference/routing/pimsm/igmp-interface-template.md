---
sidebar_key: "cli-reference/routing/pimsm/igmp-interface-template"
sidebar_position: 2
title: "igmp-interface-template"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/igmp-interface-template
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## routing/pimsm/igmp-interface-template 
**条件：** !smips
**类型：** 目录

IGMP 接口模板菜单用于定义哪些接口运行 IGMP/MLD 查询器以及将使用哪些查询器参数。它与 PIM 的 [`interface-template`](./interface-template.md) 分开配置，因此一个接口可以运行 PIM、IGMP/MLD，或同时运行两者。查询器在 IPv4 实例中发送 IGMPv3 查询，在 IPv6 实例中发送 MLDv2 查询，其学习到的组会显示在 [`uib-g`](./uib-g.md) 和 [`uib-sg`](./uib-sg.md) 中。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">模板已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="instance" typ="enum" mandatory="1">该模板所属的 PIM 实例。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">遵循该模板并运行 IGMP/MLD 的接口。</ArgTableRow>
<ArgTableRow arg="robustness" typ="num">该模板所对应接口上 IGMP/MLD 查询器的稳健性值。默认值：2。</ArgTableRow>
<ArgTableRow arg="query-interval" typ="time">在此模板的接口上发送 IGMP/MLD 通用查询的频率。默认值：2m5s。</ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time">在此模板的接口上，IGMP/MLD 通用查询中通告的最大响应时间。默认值：10s。</ArgTableRow>
<ArgTableRow arg="last-member-query-interval" typ="time">在此模板的接口上，IGMP/MLD 特定组查询中通告的响应时间。默认值：1s。</ArgTableRow>
</ArgTable>
