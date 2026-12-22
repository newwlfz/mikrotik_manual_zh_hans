---
sidebar_key: "cli-reference/interface/list/member"
sidebar_position: 1
title: "member"
source: https://manual.mikrotik.com/docs/cli-reference/interface/list/member
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/list/member
**类型：** 目录

静态接口成员列表。由 `include` 和 `exclude` 语句动态添加的接口不会在此子菜单中显示。

:::info
操作网桥和列表时需谨慎。将网桥添加为成员不等于添加其全部端口。将全部从端口添加为成员不等于添加网桥本身。这可能会影响 Neighbour Discovery 的功能。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">成员条目已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">动态添加的成员。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">成员所属接口列表的名称。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">作为该列表成员的接口名称。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="dynamic" typ="bool">成员是否为动态添加。</ArgTableRow>
</ArgTable>
