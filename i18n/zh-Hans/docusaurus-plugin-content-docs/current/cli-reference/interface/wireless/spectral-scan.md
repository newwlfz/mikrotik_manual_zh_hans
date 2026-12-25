---
sidebar_key: "cli-reference/interface/wireless/spectral-scan"
sidebar_position: 21
title: "spectral-scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/spectral-scan
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/wireless/spectral-scan
**包：** wireless-rep
**类型：** 命令

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="range" typ="alt { range: range [ .. 7000]
, band: enum (2.4ghz | 5ghz | current-channel) { 2.4ghz:1, 5ghz:2, current-channel:3 }
 }"></ArgTableRow>
<ArgTableRow arg="show-interference" typ="bool"></ArgTableRow>
<ArgTableRow arg="samples" typ="num"></ArgTableRow>
<ArgTableRow arg="buckets" typ="num"></ArgTableRow>
<ArgTableRow arg="peak-hold-time" typ="time"></ArgTableRow>
<ArgTableRow arg="save-file-name" typ="string"></ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="freq" typ="num"></ArgTableRow>
<ArgTableRow arg="interference" typ="composite { type: enum (none | bluetooth-headset | bluetooth-stereo | cordless-phone | microwave-oven | cwa | video-bridge | wifi) { none:0xffffffff, bluetooth-headset:0, bluetooth-stereo:1, cordless-phone:2, microwave-oven:3, cwa:4, video-bridge:5, wifi:6 }
, rssi: num
 }"></ArgTableRow>
<ArgTableRow arg="dbm" typ="num"></ArgTableRow>
<ArgTableRow arg="graph" typ="meter"></ArgTableRow>
</ArgTable>
