---
sidebar_key: "cli-reference/cmr/device/dashboard"
sidebar_position: 2
title: "dashboard"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/dashboard
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## cmr/device/dashboard
**软件包：** cmr
**类型：** 命令

打开所选设备的实时视图：设备、资源、接口、曲线以及 AP/station 数据。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">Select the devices to show in the dashboard using labels. Supports + and - signs as AND and AND NOT operators, respectively; if no sign is provided, the OR operator is used.</ArgTableRow>
</ArgTable>
