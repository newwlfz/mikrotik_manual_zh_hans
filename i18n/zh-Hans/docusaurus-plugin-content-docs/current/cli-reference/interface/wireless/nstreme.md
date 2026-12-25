---
sidebar_key: "cli-reference/interface/wireless/nstreme"
sidebar_position: 12
title: "nstreme"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/nstreme
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/wireless/nstreme 
**软件包：** wireless-rep
**类型：** 目录

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="enable-nstreme" typ="bool">是否将网卡切换到 nstreme 模式。默认：`no`。</ArgTableRow>
<ArgTableRow arg="enable-polling" typ="bool">是否对客户端使用轮询。默认：`yes`。</ArgTableRow>
<ArgTableRow arg="disable-csma" typ="bool">使用轮询时禁用 CSMA/CA（性能更佳）。默认：`no`。</ArgTableRow>
<ArgTableRow arg="framer-policy" typ="enum (none | best-fit | exact-size | dynamic-size) { none:0, best-fit:2, exact-size:3, dynamic-size:4 }">
帧合并方法。可将多个帧合并为一个更大的帧，以减少协议开销（从而提高速度）。网卡不会等待帧，但如果多个数据包已排队等待发送，则可以将它们合并。有以下几种成帧方法：
- `none`（默认）- 不进行特殊处理，不合并数据包（成帧已禁用）
- `best-fit` - 在一个帧中放入尽可能多的数据包，直到达到 framer-limit 限制，但不对数据包进行分片。
- `exact-size` - 在一个帧中放入尽可能多的数据包，直到达到 framer-limit 限制，即使需要进行分片（性能最佳）
- `dynamic-size` - 动态选择最佳帧大小。
</ArgTableRow>
<ArgTableRow arg="framer-limit" typ="num">最大帧大小。默认值：`3200`。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">将应用该设置的接口名称。只读。</ArgTableRow>
</ArgTable>
