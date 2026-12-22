---
sidebar_key: "cli-reference/interface/list"
title: "list"
source: https://manual.mikrotik.com/docs/cli-reference/interface/list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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
<ArgTableRow arg="*" typ="builtin">内置系统列表。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">动态创建的列表。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">接口列表名称。预定义列表包括 “all”、“none”、“dynamic” 和 “static”。</ArgTableRow>
<ArgTableRow arg="include" typ="multi { include-list: enum
 }">成员包含在此列表中的接口列表。可以指定多个列表，用逗号分隔。</ArgTableRow>
<ArgTableRow arg="exclude" typ="multi { exclude-list: enum
 }">成员被排除在此列表之外的接口列表。可指定多个列表，用逗号分隔。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="dynamic" typ="bool">接口列表是否为动态创建。</ArgTableRow>
</ArgTable>
