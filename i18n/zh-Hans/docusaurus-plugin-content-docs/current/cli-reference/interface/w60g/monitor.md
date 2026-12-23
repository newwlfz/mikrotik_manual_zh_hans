---
sidebar_key: "cli-reference/interface/w60g/monitor"
sidebar_position: 2
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/w60g/monitor
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/w60g/monitor 
**系统能力：** 60ghz
**软件包：** wireless-rep
**类型：** 命令

显示链路的当前状态。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="connected" typ="bool">链路是否已连通。</ArgTableRow>
<ArgTableRow arg="frequency" typ="num">链路的频率，单位为 MHz。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="multi { array-id, remote-address: macAddr
 }">对端设备的 MAC 地址。接入点会为每个已连接的站点显示一个值。</ArgTableRow>
<ArgTableRow arg="tx-mcs" typ="multi { array-id, tx-mcs: num
 }">用于传输的调制和编码方案。</ArgTableRow>
<ArgTableRow arg="tx-phy-rate" typ="multi { array-id, tx-phy-rate: num
 }">用于传输的无线电链路数据速率。</ArgTableRow>
<ArgTableRow arg="signal" typ="multi { array-id, signal: num
 }">信号质量指标。数值越高越好。</ArgTableRow>
<ArgTableRow arg="rssi" typ="multi { array-id, rssi: num
 }">以 dBm 为单位的接收信号强度。</ArgTableRow>
<ArgTableRow arg="tx-sector" typ="multi { array-id, tx-sector: num
 }">波束成形选中的辐射方向图。</ArgTableRow>
<ArgTableRow arg="tx-sector-info" typ="multi { array-id, tx-sector-info: string
 }">所选辐射方向图的信息。显示指向中心的方向，即理论输出功率最高的点。</ArgTableRow>
<ArgTableRow arg="distance" typ="multi { array-id, distance: num
 }">到另一台设备的测量距离。</ArgTableRow>
<ArgTableRow arg="baseband-temperature" typ="num">基带芯片的温度，单位为摄氏度。</ArgTableRow>
<ArgTableRow arg="rf-temperature" typ="multi { array-id, rf-temperature: num
 }">无线电模块的温度，单位为摄氏度。</ArgTableRow>
<ArgTableRow arg="tx-packet-error-rate" typ="num">已发送数据包中出错的比例。</ArgTableRow>
</ArgTable>
