---
sidebar_key: "cli-reference/interface/wifi/spectral-scan"
sidebar_position: 26
title: "spectral-scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/spectral-scan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/spectral-scan 
**类型：** Command

在 Wi-Fi 接口的频率上监控频谱，并在控制台中绘制，频谱图的每个区间占一行。第一个参数为接口，另外还接受 `duration`、`interval` 和 `freeze-frame-interval`。它与 `spectral-history` 共用数据源和大部分参数。它需要无线模块的 `hw-caps` 中具备 `spectral` 能力，wifi-qcom 无线模块具备该能力。wifi-qcom-be 无线模块会报告“spectral not supported”，wifi-qcom-ac 和 wifi-mediatek 无线模块也不支持。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="resolution" typ="enum (312khz | 625khz | 1.25mhz | 2.5mhz | 5mhz | 10mhz | 20mhz | 40mhz | 80mhz) { 312khz:312, 625khz:625, 1.25mhz:1250, 2.5mhz:2500, 5mhz:5000, 10mhz:10000, 20mhz:20000, 40mhz:40000, 80mhz:80000 }">扫描的频率步进。</ArgTableRow>
<ArgTableRow arg="data" typ="enum (min | max | avg) { min:0, max:1, avg:2 }">
每个间隔内条形图显示的值。
- `avg`（默认）- 平均值，适用于大多数情况。
- `min` - 最小值，用于查找信号恒定的频率。
- `max` - 该间隔内的最强信号，类似于峰值。
</ArgTableRow>
<ArgTableRow arg="range" typ="composite { start: num [2400000 .. 7000000]
, end: num [2400000 .. 7000000]
 }">要扫描的频率范围。必填。</ArgTableRow>
<ArgTableRow arg="peak-mode" typ="enum (disabled | avg | max) { disabled:0, avg:1, max:2 }">
峰值如何反映 `peak-hold-duration` 期间的最强信号。
- `avg`（默认）- 最大值的平均值。
- `max` - 最高值，保持到下一次更新。
- `disabled` - 不显示峰值。
</ArgTableRow>
<ArgTableRow arg="peak-hold-duration" typ="num">`peak-mode` 使用的峰值保持时间。默认：5 秒。</ArgTableRow>
<ArgTableRow arg="show-interference" typ="bool">输出是否显示已分类的干扰。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="freq" typ="num">频谱图分桶的频率。</ArgTableRow>
<ArgTableRow arg="magn" typ="num">分桶的幅度，单位为 dBm。</ArgTableRow>
<ArgTableRow arg="peak" typ="num">桶的峰值。</ArgTableRow>
<ArgTableRow arg="graph" typ="meter">用 `:` 字符显示功率、用 `.` 字符显示平均峰值保持的条形图。</ArgTableRow>
<ArgTableRow arg="interference" typ="composite { type: enum (mwo | cw | wifi | cordless24 | cordless5 | bluetooth | fhss |  ) { mwo:0, cw:1, wifi:2, cordless24:3, cordless5:4, bluetooth:5, fhss:6,  :7 }
, rssi: num
 }">
分类干扰类型及其信号。
- `mwo` - 微波炉。
- `cw` - 连续波。
- `wifi` - WLAN（宽带）。
- `cordless24` - 无绳电话，2.4 GHz。
- `cordless5` - 无绳电话，5 GHz。
- `bluetooth` - 蓝牙。
- `fhss` - 跳频扩频。
</ArgTableRow>
</ArgTable>
