---
sidebar_key: "cli-reference/cmr/device/dashboard"
sidebar_position: 2
title: "dashboard"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/dashboard
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/device/dashboard
**软件包：** cmr
**类型：** 命令

打开所选设备的实时视图：设备、资源、接口、曲线以及 AP/station 数据。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">使用标签选择要在仪表板中显示的设备。支持 + 和 - 符号分别作为 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。</ArgTableRow>
</ArgTable>
