---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/bridge/monitor
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/monitor 
**类型：** 命令

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (disabled | disabled | enabled | enabled)"></ArgTableRow>
<ArgTableRow arg="current-mac-address" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="bridge-id" typ="composite { prio: num
, mac: macAddr
 }"></ArgTableRow>
<ArgTableRow arg="root-bridge" typ="bool"></ArgTableRow>
<ArgTableRow arg="root-bridge-id" typ="composite { prio: num
, mac: macAddr
 }"></ArgTableRow>
<ArgTableRow arg="regional-root-bridge-id" typ="composite { prio: num
, mac: macAddr
 }"></ArgTableRow>
<ArgTableRow arg="root-path-cost" typ="num"></ArgTableRow>
<ArgTableRow arg="root-port" typ="iface_enum { none:0 }"></ArgTableRow>
<ArgTableRow arg="port-count" typ="num"></ArgTableRow>
<ArgTableRow arg="designated-port-count" typ="num"></ArgTableRow>
<ArgTableRow arg="mst-config-digest" typ="string"></ArgTableRow>
<ArgTableRow arg="fast-forward" typ="bool"></ArgTableRow>
<ArgTableRow arg="multicast-router" typ="bool"></ArgTableRow>
<ArgTableRow arg="igmp-querier" typ="composite { interface: iface_enum { none:0 }
, ip-address: ipAddr
 }"></ArgTableRow>
<ArgTableRow arg="mld-querier" typ="composite { interface: iface_enum { none:0 }
, ipv6-address: ip6Addr
 }"></ArgTableRow>
<ArgTableRow arg="declared-vlan-ids" typ="multi { vlan-range: range
 }"></ArgTableRow>
<ArgTableRow arg="registered-vlan-ids" typ="multi { vlan-range: range
 }"></ArgTableRow>
<ArgTableRow arg="mlag-state" typ="string">显示 MLAG 连接状态：当 ICCP 已建立时为 `connected`，当对等设备正在建立或重新建立连接时为 `connecting`，当配置的对等端口不可用时则显示错误，例如 `peer port not running`。</ArgTableRow>
<ArgTableRow arg="mlag-active-role" typ="enum (primary | secondary)">`priority` 最低的对等设备充当主设备。如果优先级相同，则网桥 MAC 地址最低的对等设备成为主设备。主设备的 `system-id` 用于发送 (R/M)STP BPDU 网桥标识符和 LACP 系统 ID。成功建立 MLAG 连接后显示该角色。</ArgTableRow>
</ArgTable>
