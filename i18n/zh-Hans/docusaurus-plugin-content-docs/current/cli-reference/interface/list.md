---
sidebar_key: "cli-reference/interface/list"
title: "list"
source: https://manual.mikrotik.com/docs/cli-reference/interface/list
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T00:04:46.611Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/list
**类型：** 目录

接口列表便于在基于接口的不同配置部分（如 Neighbour Discovery、防火墙、网桥和 Internet Detect）中定义一组接口并进行管理。

系统预定义了四个列表：`all`（包含所有接口）、`none`（不包含任何接口）、`dynamic`（包含动态接口）和 `static`（包含静态接口）。也可以创建其他接口列表。

:::info
动态接口是指带有 “dynamic” 标志的接口。未带有动态标志的任何接口都属于 `static` 接口列表。
:::

成员按以下顺序加入接口列表：

1. 将 include 的成员添加到接口列表。
2. 将 exclude 的成员从列表中移除。
3. 将静态配置的成员添加到列表。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="builtin">Built-in system list.</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Dynamically created list.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the interface list. Predefined lists include "all", "none", "dynamic", and "static".</ArgTableRow>
<ArgTableRow arg="include" typ="multi { include-list: enum
 }">Interface list whose members are included in this list. Multiple lists can be specified, separated by commas.</ArgTableRow>
<ArgTableRow arg="exclude" typ="multi { exclude-list: enum
 }">Interface list whose members are excluded from this list. Multiple lists can be specified, separated by commas.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="dynamic" typ="bool">Whether the interface list was created dynamically.</ArgTableRow>
</ArgTable>
