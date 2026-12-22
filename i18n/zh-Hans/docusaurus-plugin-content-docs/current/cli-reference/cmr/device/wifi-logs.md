---
sidebar_key: "cli-reference/cmr/device/wifi-logs"
sidebar_position: 7
title: "wifi-logs"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/wifi-logs
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/device/wifi-logs
**软件包：** cmr
**类型：** 命令

用于所选设备的 WiFi 日志监控。按 `c` 切换到客户端视图，按 `l` 返回日志条目。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">使用标签选择要监控的设备。支持使用 + 和 - 符号分别作为 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。</ArgTableRow>
<ArgTableRow arg="address" typ="macAddr" unset="1">按客户端 MAC 地址筛选。</ArgTableRow>
<ArgTableRow arg="bssid" typ="macAddr" unset="1">按 BSSID 筛选。</ArgTableRow>
<ArgTableRow arg="time" typ="time" unset="1">按时间筛选。</ArgTableRow>
<ArgTableRow arg="time-start" typ="date" unset="1">按此时间筛选日志。</ArgTableRow>
<ArgTableRow arg="time-end" typ="date" unset="1">筛选截至此时间的日志。</ArgTableRow>
<ArgTableRow arg="event" typ="enum (connected | disconnected | failed)" unset="1">按事件筛选：`connected`、`disconnected` 或 `failed`。</ArgTableRow>
</ArgTable>
