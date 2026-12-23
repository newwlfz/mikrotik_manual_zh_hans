---
sidebar_key: "cli-reference/system/leds/settings"
sidebar_position: 1
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/system/leds/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/leds/settings 
**类型：** Settings Directory

全局 LED 设置。详情请参阅 [LED 深色模式](/docs/cli-reference/system/resource/hardware#turn-off-all-leds-led-dark-mode)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="all-leds-off" typ="enum (never | immediate | after-1min | after-1h) { never:0, immediate:1, after-1min:60, after-1h:3600 }">
是否以及何时关闭设备的所有 LED（LED 暗色模式）。不支持该功能的设备会拒绝更改，并返回 `This feature is not supported on this board!`；部分设备会保持某些 LED 常亮，详情请参阅[设备列表](/docs/cli-reference/system/resource/hardware#indoor-devices)：
- `never`（默认）- LED 保持点亮。
- `immediate` - 立即关闭 LED。
- `after-1min` - 1 分钟后关闭 LED。
- `after-1h` - 1 小时后关闭 LED。
</ArgTableRow>
</ArgTable>
