---
sidebar_key: "cli-reference/routing/pimsm/igmp-interface-template"
sidebar_position: 2
title: "igmp-interface-template"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/igmp-interface-template
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T17:15:38.839Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/pimsm/igmp-interface-template 
**条件：** !smips
**类型：** 目录

IGMP 接口模板菜单用于定义哪些接口运行 IGMP/MLD 查询器以及将使用哪些查询器参数。它与 PIM 的 [`interface-template`](/docs/cli-reference/routing/pimsm/interface-template) 分开配置，因此一个接口可以运行 PIM、IGMP/MLD，或同时运行两者。查询器在 IPv4 实例中发送 IGMPv3 查询，在 IPv6 实例中发送 MLDv2 查询，其学习到的组会显示在 [`uib-g`](/docs/cli-reference/routing/pimsm/uib-g) 和 [`uib-sg`](/docs/cli-reference/routing/pimsm/uib-sg) 中。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The template is disabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum" mandatory="1">The PIM instance the template belongs to.</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">The interfaces that follow this template and run IGMP/MLD.</ArgTableRow>
<ArgTableRow arg="robustness" typ="num">The robustness value of the IGMP/MLD querier on the interfaces of this template. Default: 2.</ArgTableRow>
<ArgTableRow arg="query-interval" typ="time">How often to send out IGMP/MLD General Queries on the interfaces of this template. Default: 2m5s.</ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time">The maximum response time advertised in IGMP/MLD General Queries on the interfaces of this template. Default: 10s.</ArgTableRow>
<ArgTableRow arg="last-member-query-interval" typ="time">The response time advertised in IGMP/MLD group-specific queries on the interfaces of this template. Default: 1s.</ArgTableRow>
</ArgTable>
