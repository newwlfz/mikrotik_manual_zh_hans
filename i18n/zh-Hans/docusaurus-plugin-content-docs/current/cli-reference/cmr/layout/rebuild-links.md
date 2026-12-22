---
sidebar_key: "cli-reference/cmr/layout/rebuild-links"
sidebar_position: 4
title: "rebuild-links"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/layout/rebuild-links
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/layout/rebuild-links
**软件包：** cmr
**类型：** 命令

如果拓扑中节点之间的链路已被删除或最初未生成，该命令将根据端口数据自动生成这些链路。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">使用标签选择需要重建链路的设备。支持使用 + 和 - 符号分别作为 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。（默认值：**all**）</ArgTableRow>
<ArgTableRow arg="devices" typ="multi { array-id, device: enum
 }" unset="1">选择需要重建链路的特定设备。</ArgTableRow>
</ArgTable>
