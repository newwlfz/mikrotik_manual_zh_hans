---
sidebar_key: "cli-reference/system/gps/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/system/gps/monitor
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/gps/monitor
**软件包：** gps
**类型：** 命令

显示从 GPS 接收器收到的数据。参见 [GPS](../../../mobile-networking.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="date-and-time" typ="date">从 GPS 收到的日期和时间。</ArgTableRow>
<ArgTableRow arg="latitude" typ="string">纬度，格式由 `coordinate-format` 设定；无定位结果时为 `none`。</ArgTableRow>
<ArgTableRow arg="longitude" typ="string">经度，格式由 `coordinate-format` 设定；无定位结果时为 `none`。</ArgTableRow>
<ArgTableRow arg="altitude" typ="string">基于 GPS 数据的海拔高度。</ArgTableRow>
<ArgTableRow arg="speed" typ="string">GPS 设备的当前移动速度。</ArgTableRow>
<ArgTableRow arg="destination-bearing" typ="string">从当前位置指向已配置的目标航点的方位角。</ArgTableRow>
<ArgTableRow arg="true-bearing" typ="string">相对于真北的当前航向。</ArgTableRow>
<ArgTableRow arg="magnetic-bearing" typ="string">当前相对磁北的航向。</ArgTableRow>
<ArgTableRow arg="valid" typ="bool">接收机是否已获得有效定位。</ArgTableRow>
<ArgTableRow arg="satellites" typ="num">设备可见的卫星数量。</ArgTableRow>
<ArgTableRow arg="fix-quality" typ="num">信号质量。</ArgTableRow>
<ArgTableRow arg="horizontal-dilution" typ="num">水平精度因子（HDOP）。</ArgTableRow>
<ArgTableRow arg="data-age" typ="alt { never: enum (never) { never:0 }
, time: time
 }">自设备收到最后一条 NMEA 消息以来经过的时间。</ArgTableRow>
</ArgTable>
