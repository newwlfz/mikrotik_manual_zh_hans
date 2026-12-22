---
sidebar_key: "cli-reference/routing/pimsm/static-rp"
sidebar_position: 7
title: "static-rp"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/static-rp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/static-rp 
**条件：** !smips
**类型：** 目录

static-rp 菜单用于手动定义组播组到 RP 的映射关系。该机制不具备故障容错能力，但至少提供了一种基本的互操作机制。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum" mandatory="1">该静态 RP 所属的 PIM 实例名称。</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46/)">属于特定 RP 的组播组。未设置时，RP 为所有组播组提供服务。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">静态 RP 的 IP 地址。</ArgTableRow>
</ArgTable>
