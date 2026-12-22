---
sidebar_key: "cli-reference/system/ptp/status"
sidebar_position: 3
title: "status"
source: https://manual.mikrotik.com/docs/cli-reference/system/ptp/status
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/ptp/status
**Conditions:** !smips
**系统能力：** ptp
**类型：** Directory
各实例和接口的当前 PTP 端口状态。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">PTP 端口的接口</ArgTableRow>
<ArgTableRow arg="state" typ="string">当前端口状态（例如 `listening`、`master` 或 `slave`）</ArgTableRow>
<ArgTableRow arg="delay" typ="num">在 slave 端口上测得的路径延迟，单位为纳秒</ArgTableRow>
<ArgTableRow arg="port-nr" typ="num">此端口在 PTP 数据集中的端口编号</ArgTableRow>
<ArgTableRow arg="as-capable" typ="bool">端口是否按 IEEE 802.1AS 满足 asCapable 要求</ArgTableRow>
<ArgTableRow arg="neigh-freq-drift" typ="num">测得的邻居时钟频率漂移，单位：十亿分之一（ppb）</ArgTableRow>
</ArgTable>
