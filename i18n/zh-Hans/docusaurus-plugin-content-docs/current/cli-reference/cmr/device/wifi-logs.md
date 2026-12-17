---
sidebar_key: "cli-reference/cmr/device/wifi-logs"
sidebar_position: 7
title: "wifi-logs"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/wifi-logs
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T17:41:13.860Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## cmr/device/wifi-logs
**软件包：** cmr
**类型：** 命令

用于所选设备的 WiFi 日志监控。按 `c` 切换到客户端视图，按 `l` 返回日志条目。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">Select the devices to monitor using labels. Supports + and - signs as AND and AND NOT operators, respectively; if no sign is provided, the OR operator is used.</ArgTableRow>
<ArgTableRow arg="address" typ="macAddr" unset="1">Filter by client MAC address.</ArgTableRow>
<ArgTableRow arg="bssid" typ="macAddr" unset="1">Filter by BSSID.</ArgTableRow>
<ArgTableRow arg="time" typ="time" unset="1">Filter by time.</ArgTableRow>
<ArgTableRow arg="time-start" typ="date" unset="1">Filter logs from this time.</ArgTableRow>
<ArgTableRow arg="time-end" typ="date" unset="1">Filter logs up to this time.</ArgTableRow>
<ArgTableRow arg="event" typ="enum (connected | disconnected | failed)" unset="1">Filter by event: `connected`, `disconnected`, or `failed`.</ArgTableRow>
</ArgTable>
