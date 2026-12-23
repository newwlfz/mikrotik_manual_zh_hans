---
sidebar_key: "cli-reference/interface/wifi/steering"
title: "steering"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/steering
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/steering 
**类型：** Directory

Steering 配置文件：AP 如何借助 802.11k 邻居报告和 802.11v BSS 转换管理请求，向其客户端推荐更优的 AP。在接口或配置模板上使用 `steering=` 指定配置文件，或通过 `steering.<parameter>` 内联设置其参数。请参阅 [WiFi](/docs/cli-reference/interface/wireless) 和[在接入点之间引导客户端](/docs/wireless/wifi/configuring-steering)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该配置文件已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="neighbor-group" typ="multi { array-id, neighbor-group: string
 }" unset="1">邻居组：该 AP 在邻居报告和 BSS 转换管理请求中，将该组中的其他 AP 列为漫游候选。默认情况下，RouterOS 会为具有相同 SSID 和认证设置的 AP 创建动态组，并将 5 GHz AP 列为优先于 2.4 GHz AP。使用 EAP 时不会创建动态组：请自行定义该组。</ArgTableRow>
<ArgTableRow arg="rrm" typ="bool" unset="1">AP 是否发送 802.11k 邻居报告。客户端会请求该报告以映射其周围的 AP，并可用于立即或稍后漫游。默认：是。</ArgTableRow>
<ArgTableRow arg="wnm" typ="bool" unset="1">AP 是否以包含邻居列表的 802.11v BSS 转换管理请求来响应客户端请求。客户端自行决定是否漫游。默认：是。</ArgTableRow>
<ArgTableRow arg="2g-probe-delay" typ="bool" unset="1">如果邻居组中至少有一个 5 GHz AP，2.4 GHz AP 是否忽略每个客户端在 60 s 间隔内信噪比高于 35 dB 的前 3 个探测请求。默认：否。</ArgTableRow>
<ArgTableRow arg="transition-threshold" typ="num" unset="1">信号强度（dBm）低于此值时，客户端在经过 `transition-threshold-time` 后成为过渡候选。AP 会向过渡候选发送未经请求的 802.11v BSS 过渡管理请求。客户端信号升至阈值以上后，不再作为候选。默认：-80。</ArgTableRow>
<ArgTableRow arg="transition-threshold-time" typ="time" unset="1">客户端低于 `transition-threshold` 持续多长时间后成为过渡候选。默认：10s。</ArgTableRow>
<ArgTableRow arg="transition-request-period" typ="time" unset="1">向过渡候选发送未经请求的 BSS 过渡管理请求的间隔。默认：30s。</ArgTableRow>
<ArgTableRow arg="transition-request-count" typ="num" unset="1">向过渡候选发送未经请求的 BSS 过渡管理请求的次数。客户端成为候选时发送第一个请求，之后每隔 `transition-request-period` 发送一次。`unlimited` 表示不限制请求次数。默认：3。</ArgTableRow>
<ArgTableRow arg="transition-time" typ="alt { value: enum (unlimited | immediate) { unlimited:-1, immediate:0 }
, time: time
 }" unset="1">
客户端在 AP 断开其连接之前可以作为转换候选状态保持多长时间。
- `unlimited`（默认）- 从不断开，仅发送请求。
- `immediate` - 客户端一旦成为候选即断开连接。此时 `transition-request-period` 和 `transition-request-count` 不起作用。
- 一个时间值 - 自客户端成为候选起经过该时间后断开连接。
客户端可以忽略 BSS 转换管理请求：它们只是建议。
</ArgTableRow>
</ArgTable>
