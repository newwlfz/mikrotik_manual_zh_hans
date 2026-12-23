---
sidebar_key: "cli-reference/interface/w60g/station/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/w60g/station/monitor
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/w60g/station/monitor 
**系统能力：** 60ghz
**软件包：** wireless-rep
**类型：** 命令

显示与某个站点之间链路的当前状态。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="connected" typ="bool">链路是否连通。</ArgTableRow>
<ArgTableRow arg="remote" typ="macAddr">站点的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="tx-mode" typ="enum (dmg | edmg-cb1 | edmg-cb2 | edmg-cb1-long-ldpc | edmg-cb2-long-ldpc) { dmg:0, edmg-cb1:1, edmg-cb2:2, edmg-cb1-long-ldpc:3, edmg-cb2-long-ldpc:4 }"></ArgTableRow>
<ArgTableRow arg="tx-mcs" typ="num">传输所使用的调制与编码方案。</ArgTableRow>
<ArgTableRow arg="tx-phy-rate" typ="num">无线电链路的传输数据速率。</ArgTableRow>
<ArgTableRow arg="signal" typ="num">信号质量指数。数值越高越好。</ArgTableRow>
<ArgTableRow arg="rssi" typ="num">接收信号强度，单位为 dBm。</ArgTableRow>
<ArgTableRow arg="tx-sector" typ="num">波束成形所选择的辐射方向图。</ArgTableRow>
<ArgTableRow arg="tx-sector-info" typ="string">有关所选辐射方向图的信息。显示指向中心的方向，即理论输出功率最高的点。</ArgTableRow>
<ArgTableRow arg="distance" typ="num">到另一台设备的实测距离。</ArgTableRow>
</ArgTable>
