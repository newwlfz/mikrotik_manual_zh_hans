---
sidebar_key: "cli-reference/cmr/layout/add-devices"
sidebar_position: 1
title: "add-devices"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/layout/add-devices
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/layout/add-devices
**软件包：** cmr
**类型：** 命令

该命令用于将多个设备批量添加到拓扑中。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">使用标签选择应添加到拓扑中的设备。支持用 + 和 - 符号分别表示 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。（默认值：**all**）</ArgTableRow>
<ArgTableRow arg="devices" typ="multi { array-id, device: enum
 }" unset="1">选择应添加到拓扑中的特定设备。</ArgTableRow>
</ArgTable>
