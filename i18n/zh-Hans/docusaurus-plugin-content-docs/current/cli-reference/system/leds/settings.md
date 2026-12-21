---
sidebar_key: "cli-reference/system/leds/settings"
sidebar_position: 1
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/system/leds/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/leds/settings 
**类型：** 设置目录

全局 LED 设置。详情请参阅 [LED 深色模式](../resource/hardware.md#turn-off-all-leds-led-dark-mode)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="all-leds-off" typ="enum (never | immediate | after-1min | after-1h) { never:0, immediate:1, after-1min:60, after-1h:3600 }">
Whether and when all LEDs of the device are turned off (LED dark mode). Devices that do not support it refuse a change with `This feature is not supported on this board!`; some devices keep certain LEDs on, see [the device list](../resource/hardware.md#indoor-devices):
- `never` (default) - The LEDs stay on.
- `immediate` - Turn the LEDs off immediately.
- `after-1min` - Turn the LEDs off after 1 minute.
- `after-1h` - Turn the LEDs off after 1 hour.
</ArgTableRow>
</ArgTable>
