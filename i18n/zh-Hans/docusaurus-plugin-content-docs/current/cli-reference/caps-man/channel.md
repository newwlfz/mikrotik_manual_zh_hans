---
sidebar_key: "cli-reference/caps-man/channel"
sidebar_position: 4
title: "channel"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/channel
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## caps-man/channel 
**软件包：** wireless-rep
**类型：** 目录

CAP 射频的信道配置文件。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="frequency" typ="multi { array-id, frequency: num
 }" unset="1">控制信道的频率，单位为 MHz。留空时，CAPsMAN 会选择占用最少的频率。</ArgTableRow>
<ArgTableRow arg="secondary-frequency" typ="multi { array-id, secondary-frequency: alt { secondary-frequency-disable: enum (disabled)
, secondary-frequency-num: num
 }
 }" unset="1">80+80 MHz 的第二个频率；`disabled` 会关闭 80+80 MHz。</ArgTableRow>
<ArgTableRow arg="control-channel-width" typ="enum (5mhz | 10mhz | 20mhz | 40mhz-turbo) { 5mhz:5000, 10mhz:10000, 20mhz:20000, 40mhz-turbo:40000 }" unset="1">控制信道的宽度，例如 `20mhz`。</ArgTableRow>
<ArgTableRow arg="band" typ="enum (2ghz-b | 2ghz-onlyg | 2ghz-b/g | 5ghz-a | 5ghz-onlyn | 5ghz-a/n | 2ghz-onlyn | 2ghz-b/g/n | 2ghz-g/n | 5ghz-a/n/ac | 5ghz-n/ac | 5ghz-onlyac)" unset="1">频段和模式，例如 `5ghz-a/n/ac` 或 `2ghz-b/g/n`。</ArgTableRow>
<ArgTableRow arg="extension-channel" typ="enum (disabled | Ce | eC | Ceee | eCee | eeCe | eeeC | XX | XXXX | Ceeeeeee | eCeeeeee | eeCeeeee | eeeCeeee | eeeeCeee | eeeeeCee | eeeeeeCe | eeeeeeeC | XXXXXXXX)" unset="1">扩展信道的位置，例如 `Ce`（控制信道之上）、`eC`（控制信道之下）、`XXXX` 表示自动 80 MHz，或 `disabled`。</ArgTableRow>
<ArgTableRow arg="tx-power" typ="num" unset="1">整个接口的发射功率，单位为 dBm，最高不超过国家和射频模块的限制。默认使用允许的最大值。</ArgTableRow>
<ArgTableRow arg="save-selected" typ="bool" unset="1">CAP 重新连接后，射频模块是否保留所选信道。</ArgTableRow>
<ArgTableRow arg="reselect-interval" typ="super { reselect-interval-min: time [1 .. 60*60*24*300]
, [reselect-interval-max] ..time [1 .. 60*60*24*300]
 }" unset="1">经过该时间间隔后，CAPsMAN 会再次选择占用最少的频率，例如 `30m..60m` 表示随机间隔。仅在 `frequency` 为空时生效。</ArgTableRow>
<ArgTableRow arg="skip-dfs-channels" typ="bool" unset="1">是否自动频率选择跳过 DFS 信道。默认：否。</ArgTableRow>
</ArgTable>
