---
title: "static-rp"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/pimsm/static-rp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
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
<ArgTableRow arg="instance" typ="enum" mandatory="1">此静态 RP 所属的 PIM 实例的名称。</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46/)">属于特定 RP 的组播组。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">静态 RP 的 IP 地址。</ArgTableRow>
</ArgTable>
