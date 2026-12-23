---
sidebar_key: "cli-reference/system/gps"
title: "gps"
source: https://manual.mikrotik.com/docs/cli-reference/system/gps
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/gps
**软件包：** gps
**类型：** 设置目录

GPS 接收器的设置。请参阅 [GPS](./gps.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">是否启用 GPS。默认：no。</ArgTableRow>
<ArgTableRow arg="port" typ="alt { serial: enum (none)
, interface: iface_enum
 }">GPS 接收器所连接的端口（来自 `/port`）或接口。在带内置接收器的设备（如 LtAP）上，该端口名为 `gps`。</ArgTableRow>
<ArgTableRow arg="channel" typ="num">设备使用的端口通道。范围：0..4294967295。默认：0。</ArgTableRow>
<ArgTableRow arg="init-channel" typ="num">发送 `init-string` 的通道。</ArgTableRow>
<ArgTableRow arg="init-string" typ="multi { array-id, string: string
 }">用于 GPS 初始化的 AT 初始化字符串。</ArgTableRow>
<ArgTableRow arg="set-system-time" typ="bool">是否将路由器的日期和时间设置为从 GPS 接收到的值。</ArgTableRow>
<ArgTableRow arg="coordinate-format" typ="enum (dms | dd | ddmm)">
`monitor` 中 `latitude` 和 `longitude` 的格式：
- `dd` - 十进制度。
- `dms` - 度、分、秒。
- `ddmm`（默认）- NMEA 格式 DDDMM.MM[MM]。
</ArgTableRow>
<ArgTableRow arg="gps-antenna-select" typ="enum (internal | external) { internal:0, external:1 }" syscap="rb-gps">在同时具有内置天线和外接天线接口的设备上，应使用哪种 GPS 天线？默认：内置天线。</ArgTableRow>
</ArgTable>
