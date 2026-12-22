---
sidebar_key: "cli-reference/interface/wireless/align"
title: "align"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/align
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wireless/align
**软件包：** wireless-rep
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="frame-size" typ="num">监视器所用帧的大小。默认：`300`。</ArgTableRow>
<ArgTableRow arg="active-mode" typ="bool">如果处于活动模式，将发送用于对齐的帧。默认：`yes`。</ArgTableRow>
<ArgTableRow arg="receive-all" typ="bool">如果设置为“yes”，监视器将查找所有可用设备。默认：`no`。</ArgTableRow>
<ArgTableRow arg="audio-monitor" typ="macAddr">用于音频监视的 MAC 地址。默认：`00:00:00:00:00:00`。</ArgTableRow>
<ArgTableRow arg="filter-mac" typ="macAddr">过滤掉不在 monitor 屏幕中显示的 MAC 地址。默认：`00:00:00:00:00:00`。</ArgTableRow>
<ArgTableRow arg="ssid-all" typ="bool">在 monitor 中显示所有 SSID，还是仅显示无线设置中配置的一个 SSID。默认：`no`。</ArgTableRow>
<ArgTableRow arg="frames-per-second" typ="num">帧发送间隔。默认：`25`。</ArgTableRow>
<ArgTableRow arg="audio-min" typ="num">蜂鸣器的最小信号强度。默认：`-100`。</ArgTableRow>
<ArgTableRow arg="audio-max" typ="num">蜂鸣器的最大信号强度。默认：`-20`。</ArgTableRow>
</ArgTable>
