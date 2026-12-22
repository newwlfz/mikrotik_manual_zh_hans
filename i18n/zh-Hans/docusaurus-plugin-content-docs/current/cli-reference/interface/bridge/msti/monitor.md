---
sidebar_key: "cli-reference/interface/bridge/msti/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/msti/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/msti/monitor 
**类型：** 命令

显示 MST 实例的状态：该实例的区域根网桥，以及此网桥上该实例的根端口。请参阅 [Spanning Tree Protocol](../../../../bridging-and-switching/user-guides/spanning-tree-protocol.md#check-the-mstp-status)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (disabled | disabled | enabled | enabled)">显示网桥接口处于启用还是禁用状态。</ArgTableRow>
<ArgTableRow arg="identifier" typ="num">MST 实例标识符。</ArgTableRow>
<ArgTableRow arg="current-mac-address" typ="macAddr">网桥的当前 MAC 地址。</ArgTableRow>
<ArgTableRow arg="bridge-id" typ="composite { prio: num
, mac: macAddr
 }">该网桥在实例中的 Bridge ID：实例优先级和网桥 MAC 地址。</ArgTableRow>
<ArgTableRow arg="root-bridge" typ="bool">该网桥是否为实例的区域根网桥。</ArgTableRow>
<ArgTableRow arg="regional-root-bridge-id" typ="composite { prio: num
, mac: macAddr
 }">实例的区域根网桥的 Bridge ID：其实例优先级加上实例标识符，以及其 MAC 地址。</ArgTableRow>
<ArgTableRow arg="root-path-cost" typ="num"></ArgTableRow>
<ArgTableRow arg="root-port" typ="iface_enum { none:0 }">通向该实例区域根网桥的端口。在区域根网桥上为 `none`。</ArgTableRow>
<ArgTableRow arg="port-count" typ="num">网桥端口的数量。</ArgTableRow>
<ArgTableRow arg="designated-port-count" typ="num">该实例的指定端口数量。</ArgTableRow>
<ArgTableRow arg="topology-changes" typ="num">该实例的拓扑变更计数器。</ArgTableRow>
<ArgTableRow arg="last-topology-change" typ="time">自该实例上次拓扑变更以来经过的时间。</ArgTableRow>
</ArgTable>
