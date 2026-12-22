---
sidebar_key: "cli-reference/interface/wifi/network/radio"
sidebar_position: 1
title: "radio"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/network/radio
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wifi/network/radio
**类型：** 目录

网络的每射频设置：为匹配 `labels` 的射频配置国家/地区、链、功率和信道设置，并为这些射频添加额外标签。请参阅 [WiFi](../../wireless.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="Y" typ="managed">managed</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">应用这些设置的射频：当射频具有其中一个标签时即匹配。未设置标签时，设置应用于所有射频。</ArgTableRow>
<ArgTableRow arg="extra-labels" typ="multi { array-id, label: string
 }" unset="1">为匹配的射频添加更多标签，供网络的 `labels` 使用。</ArgTableRow>
<ArgTableRow arg="configuration.country" typ="enum" unset="1">直接在匹配的射频上设置[配置配置文件](../configuration.md)的 `country`。</ArgTableRow>
<ArgTableRow arg="configuration.chains" typ="ubit (0, 1, 2, 3, 4, 5, 6, 7)" unset="1">直接在匹配的射频上设置[配置配置文件](../configuration.md)的 `chains`。</ArgTableRow>
<ArgTableRow arg="configuration.tx-chains" typ="ubit ()" unset="1">直接在匹配的 radio 上设置[配置配置文件](../configuration.md)的 `tx-chains`。</ArgTableRow>
<ArgTableRow arg="configuration.tx-power" typ="num" unset="1">直接在匹配的 radio 上设置[配置配置文件](../configuration.md)的 `tx-power`。</ArgTableRow>
<ArgTableRow arg="configuration.antenna-gain" typ="num" unset="1">直接在匹配的 radio 上设置[配置配置文件](../configuration.md)的 `antenna-gain`。</ArgTableRow>
<ArgTableRow arg="configuration.distance" typ="num" unset="1">直接在匹配的 radio 上设置[配置配置文件](../configuration.md)的 `distance`。</ArgTableRow>
<ArgTableRow arg="configuration.installation" typ="enum (outdoor | indoor)" unset="1">直接在匹配的射频上设置[配置配置文件](../configuration.md)的 `installation`。</ArgTableRow>
<ArgTableRow arg="channel.frequency" typ="object" unset="1">直接在匹配的射频上设置[信道配置文件](../channel.md)的 `frequency`。</ArgTableRow>
<ArgTableRow arg="channel.secondary-frequency" typ="multi { array-id, secondary-frequency: alt { secondary-frequency-disable: enum (disabled)
, secondary-frequency-num: num
 }
 }" unset="1">直接在匹配的射频上设置[信道配置文件](../channel.md)的 `secondary-frequency`。</ArgTableRow>
<ArgTableRow arg="channel.band" typ="enum (60ghz-ad | 5ghz-a | 5ghz-n | 5ghz-ac | 5ghz-ax | 5ghz-be | 2ghz-g | 2ghz-n | 2ghz-ax | 2ghz-be | s1ghz-ah | 6ghz-ax | 6ghz-be)" unset="1">直接在匹配的射频上设置[信道配置文件](../channel.md)的 `band`。</ArgTableRow>
<ArgTableRow arg="channel.width" typ="enum (20mhz | 20/40mhz | 20/40mhz-Ce | 20/40mhz-eC | 20/40/80mhz | 20/40/80+80mhz | 20/40/80/160mhz | 20/40/80/160/320mhz | 1mhz | 1/2mhz | 1/2/4mhz | 1/2/4/8mhz | 1080mhz | 2160mhz)" unset="1">直接为匹配的无线电设置[信道配置文件](../channel.md)的 `width`。</ArgTableRow>
<ArgTableRow arg="channel.skip-dfs-channels" typ="enum (disabled | all | 10min-cac)" unset="1">直接为匹配的无线电设置[信道配置文件](../channel.md)的 `skip-dfs-channels`。</ArgTableRow>
<ArgTableRow arg="channel.deprioritize-unii-3-4" typ="bool" unset="1">直接为匹配的无线电设置[信道配置文件](../channel.md)的 `deprioritize-unii-3-4`。</ArgTableRow>
<ArgTableRow arg="channel.reselect-interval" typ="super { reselect-interval-min: time [1 .. 60*60*24*300]
, [reselect-interval-max] ..time [1 .. 60*60*24*300]
 }" unset="1">直接为匹配的无线电设置[信道配置文件](../channel.md)的 `reselect-interval`。</ArgTableRow>
<ArgTableRow arg="channel.reselect-time" typ="super { reselect-time-min: date
, [reselect-time-max] ..date
 }" unset="1">直接在匹配的无线电上设置[信道配置文件](../channel.md)的 `reselect-time`。</ArgTableRow>
<ArgTableRow arg="channel.preamble-puncturing" typ="alt { preamble-puncturing: enum (yes | no) { yes:-1, no:0 }
 }" unset="1">直接在匹配的无线电上设置[信道配置文件](../channel.md)的 `preamble-puncturing`。</ArgTableRow>
<ArgTableRow arg="channel.afc" typ="bool" unset="1">直接在匹配的无线电上设置[信道配置文件](../channel.md)的 `afc`。</ArgTableRow>
<ArgTableRow arg="security.authentication-types" typ="ubit (wpa-psk, wpa2-psk, wpa2-psk-sha2, wpa-eap, wpa2-eap, wpa3-psk, wpa3-psk-gd, owe, wpa3-eap, wpa3-eap-192)" unset="1">直接在匹配的无线电上设置[安全配置文件](../security.md)的 `authentication-types`。</ArgTableRow>
</ArgTable>
