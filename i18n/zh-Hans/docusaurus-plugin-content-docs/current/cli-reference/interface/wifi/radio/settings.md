---
sidebar_key: "cli-reference/interface/wifi/radio/settings"
sidebar_position: 3
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/radio/settings
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/wifi/radio/settings 
**类型：** 设置目录

设备上所有无线接口共享的设置。请参阅 [WiFi](../../wireless.md)。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="external-antenna" typ="bool" unset="1">在同时具备内部天线和外部天线连接器的设备（如 LtAP ax）上，设置设备是否使用外部天线连接器而非内部天线。默认：no。</ArgTableRow>
<ArgTableRow arg="wifi-band" typ="enum (2.4GHz | 5GHz)" unset="1">
多频段无线设备的频段。
- `2.4GHz`（默认）- 2.4 GHz 频段。
- `5GHz` - 5 GHz 频段。
</ArgTableRow>
<ArgTableRow arg="default-country" typ="enum" unset="1">为未在主接口上设置国家/地区的无线设备指定法规域。</ArgTableRow>
</ArgTable>
