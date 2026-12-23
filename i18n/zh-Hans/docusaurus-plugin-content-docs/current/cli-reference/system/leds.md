---
sidebar_key: "cli-reference/system/leds"
title: "leds"
source: https://manual.mikrotik.com/docs/cli-reference/system/leds
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/leds 
**类型：** Directory

设备的每个 LED 所表示的含义。每个 LED 最多属于一个条目；设备的默认条目带有 `*` 标志，`reset` 可将条目恢复为默认值。详情请参阅 [LEDs](/docs/cli-reference/system/leds)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
<ArgTableRow arg="*" typ="default">设备的默认条目。`/system/leds/reset` 会将其恢复为默认设置。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="enum (interface-status | interface-receive | interface-transmit | interface-activity | wireless-signal-strength | wireless-status | modem-signal | modem-technology | flash-access | interface-speed | interface-speed-1G | interface-speed-25G | interface-speed-2.5G | interface-speed-100G | poe-out | ap-cap | on | off | fan-fault | poe-fault | gps-valid | align-left | align-right | align-up | align-down)" mandatory="1">
LED 所显示状态的状态类型：
- `interface-status` - 接口状态变化时点亮 LED。
- `interface-receive` - 接口接收到流量时闪烁 LED。
- `interface-transmit` - 接口发送流量时闪烁 LED。
- `interface-activity` - 接口（流量）活动时闪烁 LED。
- `wireless-signal-strength` - 点亮 LED 以显示无线信号强度（需要多个 LED）。
- `wireless-status` - 无线状态变化时点亮 LED。
- `modem-signal` - 3G 调制解调器信号（USB 或 miniPCIe 调制解调器）时闪烁 LED；参阅 `modem-signal-threshold`。
- `modem-technology` - 按调制解调器技术代际顺序点亮 LED：GSM、3G、LTE。仅当 LTE 处于活动状态时点亮单个 LED。
- `flash-access` - 闪存访问时闪烁 LED。
- `interface-speed` - 接口以 10 Gbit/s 工作时点亮 LED。
- `interface-speed-1G` - 接口以 1 Gbit/s 工作时点亮 LED。
- `interface-speed-25G` - 接口以 25 Gbit/s 工作时点亮 LED。
- `interface-speed-2.5G` - 接口以 2.5 Gbit/s 工作时点亮 LED。
- `interface-speed-100G` - 接口以 100 Gbit/s 工作时点亮 LED。
- `poe-out` - 接口上的 PoE 输出开启时点亮 LED。
- `ap-cap` - CAP 与 CAPsMAN 初始化期间闪烁，连接后常亮。
- `on` - 点亮 LED。
- `off` - 关闭 LED。
- `fan-fault` - 设备受控风扇中的任意一个停止工作时点亮 LED。
- `poe-fault` - 当 PoE 输出预算接近支持的最大限制时点亮 LED。
- `gps-valid`
- `align-left` - 如果 60 GHz（W60G）设备需要向左对齐，则点亮 LED。
- `align-right` - 如果 60 GHz 设备需要向右对齐，则点亮 LED。
- `align-up` - 如果 60 GHz 设备需要向上对齐，则点亮 LED。
- `align-down` - 如果 60 GHz 设备需要向下对齐以获得最佳信号质量，则点亮 LED。
设备提供的值取决于其硬件。
</ArgTableRow>
<ArgTableRow arg="leds" typ="object { led: enum
 }" mandatory="1">列出该条目使用的 LED 名称。某些类型（例如无线信号强度）需要多个 LED。一个 LED 只能出现在一个条目中：第二个条目会失败并提示 `One led can't have multiple assigments!`。不同设备上的名称不同（例如 `led1`、`poe-led`、`ether1-led`、`sfp-sfpplus1-led`）。</ArgTableRow>
<ArgTableRow arg="interface" typ="object { iface: iface_enum
 }">显示 LED 状态的接口名称。仅适用于特定接口类型。</ArgTableRow>
<ArgTableRow arg="modem-signal-threshold" typ="num">RSSI 阈值：LED 显示的最弱信号，用于 `modem-signal` 类型。LED 将阈值到 -51 的范围等分。范围：`-113..-51`。</ArgTableRow>
<ArgTableRow arg="color" typ="alt { color-name: enum (none | red | orange | yellow | green-yellow | green | green-cyan | cyan | blue-cyan | blue | blue-magenta | magenta | red-magenta) { none:0, red:0xff0000, orange:0xff7f00, yellow:0xffff00, green-yellow:0x7fff00, green:0x00ff00, green-cyan:0x00ff7f, cyan:0x00ffff, blue-cyan:0x007fff, blue:0x0000ff, blue-magenta:0x7f00ff, magenta:0xff00ff, red-magenta:0xff007f }
, color-number: num [0 .. 0xffffff]
 }">LED 颜色，以颜色名称或数字 `0..0xffffff` 表示。仅彩色 LED 支持该参数；其他 LED 会拒绝该参数并提示 `Color can only be used with color led`。</ArgTableRow>
</ArgTable>
