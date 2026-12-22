---
sidebar_key: "cli-reference/cmr/layout/node"
sidebar_position: 3
title: "node"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/layout/node
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/layout/node
**软件包：** cmr
**类型：** 目录

拓扑中特定节点的配置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">节点名称。</ArgTableRow>
<ArgTableRow arg="layout" typ="enum" mandatory="1">节点将显示所在的布局名称。</ArgTableRow>
<ArgTableRow arg="device" typ="enum" unset="1">节点在拓扑中将代表的设备名称。与 `target-layout` 参数互斥。</ArgTableRow>
<ArgTableRow arg="target-layout" typ="enum" unset="1">节点在拓扑中将代表的布局名称。与 `device` 参数互斥。</ArgTableRow>
<ArgTableRow arg="x" typ="num" unset="1">拓扑中节点的 X 坐标。每次添加新节点时，默认 X 值递增 200，以防在未指定坐标时发生重叠。（默认值：**0+200*n**）</ArgTableRow>
<ArgTableRow arg="y" typ="num" unset="1">拓扑中节点的 Y 坐标。（默认值：**0**）</ArgTableRow>
</ArgTable>
