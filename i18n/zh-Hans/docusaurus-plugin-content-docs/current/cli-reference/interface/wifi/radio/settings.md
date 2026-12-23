---
sidebar_key: "cli-reference/interface/wifi/radio/settings"
sidebar_position: 3
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/radio/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/radio/settings 
**类型：** Settings Directory

设备上所有无线接口共享的设置。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="external-antenna" typ="bool" unset="1">在同时具备内部天线和外部天线连接器的设备（如 LtAP ax）上，设置设备是否使用外部天线连接器而非内部天线。默认：no。</ArgTableRow>
<ArgTableRow arg="wifi-band" typ="enum (2.4GHz | 5GHz)" unset="1">
多频段无线设备的频段。
- `2.4GHz`（默认）- 2.4 GHz 频段。
- `5GHz` - 5 GHz 频段。
</ArgTableRow>
<ArgTableRow arg="default-country" typ="enum" unset="1">为未在主接口上设置国家/地区的无线设备指定法规域。</ArgTableRow>
</ArgTable>
