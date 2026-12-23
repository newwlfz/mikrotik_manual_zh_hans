---
sidebar_key: "cli-reference/interface/w60g/scan"
sidebar_position: 4
title: "scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/w60g/scan
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/w60g/scan
**系统能力：** 60ghz
**软件包：** wireless-rep
**类型：** 命令

在接口支持的频率上搜索接入点。扫描期间接口链路处于断开状态。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="routeros">接入点运行 RouterOS。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="macAddr">接入点的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="ssid" typ="string">无线网络的名称。</ArgTableRow>
<ArgTableRow arg="frequency" typ="string">接入点的频率，单位为 MHz。</ArgTableRow>
<ArgTableRow arg="signal" typ="num">信号质量指标。数值越大越好。</ArgTableRow>
<ArgTableRow arg="rssi" typ="num">接收信号强度，单位为 dBm。</ArgTableRow>
</ArgTable>
