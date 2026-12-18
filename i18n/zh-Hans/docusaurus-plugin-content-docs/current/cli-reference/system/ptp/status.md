---
sidebar_key: "cli-reference/system/ptp/status"
sidebar_position: 3
title: "status"
source: https://manual.mikrotik.com/docs/cli-reference/system/ptp/status
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:51:58.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/ptp/status
**Conditions:** !smips
**系统能力：** ptp
**类型：** Directory
各实例和接口的当前 PTP 端口状态。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Interface of the PTP port</ArgTableRow>
<ArgTableRow arg="state" typ="string">Current port state (for example `listening`, `master` or `slave`)</ArgTableRow>
<ArgTableRow arg="delay" typ="num">Measured path delay on slave ports, in nanoseconds</ArgTableRow>
<ArgTableRow arg="port-nr" typ="num">Port number of this port within the PTP data set</ArgTableRow>
<ArgTableRow arg="as-capable" typ="bool">Whether the port is asCapable per IEEE 802.1AS</ArgTableRow>
<ArgTableRow arg="neigh-freq-drift" typ="num">Measured frequency drift of the neighbour clock, in parts per billion</ArgTableRow>
</ArgTable>
