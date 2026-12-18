---
sidebar_key: "cli-reference/interface/wifi/radio/settings"
sidebar_position: 3
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/radio/settings
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T03:18:34.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wifi/radio/settings 
**类型：** 设置目录

设备上所有无线接口共享的设置。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="external-antenna" typ="bool" unset="1">Whether the device uses its external antenna connector instead of the internal antenna, on devices with both, such as LtAP ax. Default: no.</ArgTableRow>
<ArgTableRow arg="wifi-band" typ="enum (2.4GHz | 5GHz)" unset="1">
Band of multi-band radios.
- `2.4GHz` (default) - 2.4 GHz band.
- `5GHz` - 5 GHz band.
</ArgTableRow>
<ArgTableRow arg="default-country" typ="enum" unset="1">Regulatory domain for radios whose master interface has no country set.</ArgTableRow>
</ArgTable>
