---
sidebar_key: "cli-reference/interface/bridge/msti/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/msti/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/msti/monitor 
**类型：** 命令

显示 MST 实例的状态：该实例的区域根网桥，以及此网桥上该实例的根端口。请参阅 [Spanning Tree Protocol](../../../../bridging-and-switching/user-guides/spanning-tree-protocol.md#check-the-mstp-status)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (disabled | disabled | enabled | enabled)">Shows whether the bridge interface is enabled or disabled.</ArgTableRow>
<ArgTableRow arg="identifier" typ="num">MST instance identifier.</ArgTableRow>
<ArgTableRow arg="current-mac-address" typ="macAddr">The current MAC address of the bridge.</ArgTableRow>
<ArgTableRow arg="bridge-id" typ="composite { prio: num
, mac: macAddr
 }">Bridge ID of this bridge for the instance: the instance priority and the bridge MAC address.</ArgTableRow>
<ArgTableRow arg="root-bridge" typ="bool">Whether this bridge is the regional root bridge of the instance.</ArgTableRow>
<ArgTableRow arg="regional-root-bridge-id" typ="composite { prio: num
, mac: macAddr
 }">Bridge ID of the regional root bridge of the instance: its instance priority with the instance identifier added, and its MAC address.</ArgTableRow>
<ArgTableRow arg="root-path-cost" typ="num"></ArgTableRow>
<ArgTableRow arg="root-port" typ="iface_enum { none:0 }">Port towards the regional root bridge for this instance. `none` on the regional root bridge.</ArgTableRow>
<ArgTableRow arg="port-count" typ="num">The number of bridge ports.</ArgTableRow>
<ArgTableRow arg="designated-port-count" typ="num">The number of designated ports for this instance.</ArgTableRow>
<ArgTableRow arg="topology-changes" typ="num">Topology change counter for the instance.</ArgTableRow>
<ArgTableRow arg="last-topology-change" typ="time">Time since the last topology change of the instance.</ArgTableRow>
</ArgTable>
