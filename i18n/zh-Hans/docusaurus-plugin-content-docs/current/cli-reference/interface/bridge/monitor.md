---
sidebar_key: "cli-reference/interface/bridge/monitor"
sidebar_position: 5
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/monitor 
**类型：** 命令

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (disabled | disabled | enabled | enabled)">显示网桥接口是启用还是禁用。</ArgTableRow>
<ArgTableRow arg="current-mac-address" typ="macAddr">网桥当前的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="bridge-id" typ="composite { prio: num
, mac: macAddr
 }">本地网桥标识符，格式为 bridge-priority.bridge-MAC-address。在 MLAG 对等节点上，显示主 MLAG 节点的网桥标识符。</ArgTableRow>
<ArgTableRow arg="root-bridge" typ="bool">显示该网桥是否为生成树的根网桥。</ArgTableRow>
<ArgTableRow arg="root-bridge-id" typ="composite { prio: num
, mac: macAddr
 }">根网桥标识符，格式为 bridge-priority.bridge-MAC-address。</ArgTableRow>
<ArgTableRow arg="regional-root-bridge-id" typ="composite { prio: num
, mac: macAddr
 }">MSTP 区域内 CIST（MSTI0）的区域根网桥标识符，格式为 bridge-priority.bridge-MAC-address。仅在启用 MSTP 时适用。</ArgTableRow>
<ArgTableRow arg="root-path-cost" typ="num">到根网桥的路径总开销。使用 MSTP 时，为到 CIST 根网桥的外部路径开销；当 CIST 根网桥位于同一区域时，该值为 0。</ArgTableRow>
<ArgTableRow arg="root-port" typ="iface_enum { none:0 }">根网桥所连接的端口。</ArgTableRow>
<ArgTableRow arg="port-count" typ="num">网桥端口数量。</ArgTableRow>
<ArgTableRow arg="designated-port-count" typ="num">指定网桥端口数量。</ArgTableRow>
<ArgTableRow arg="topology-changes" typ="num">CIST 的拓扑变更计数器。</ArgTableRow>
<ArgTableRow arg="last-topology-change" typ="time">自上次拓扑变更以来经过的时间。</ArgTableRow>
<ArgTableRow arg="max-age" typ="num">当前使用的 Max Age 定时器，从根桥学习得到；当网桥为根桥时，则使用本地配置的 `max-message-age`。</ArgTableRow>
<ArgTableRow arg="hello-time" typ="num">当前使用的 Hello 定时器。</ArgTableRow>
<ArgTableRow arg="forward-delay" typ="num">当前使用的 Forward Delay 定时器，从根桥学习得到；当网桥为根桥时，则使用本地配置的 `forward-delay`。</ArgTableRow>
<ArgTableRow arg="mst-config-digest" typ="string">VLAN 到 MST 实例 ID 映射的计算哈希值。</ArgTableRow>
<ArgTableRow arg="fast-forward" typ="bool">显示网桥快速转发是否处于活动状态。</ArgTableRow>
<ArgTableRow arg="multicast-router" typ="bool">显示在网桥接口上是否检测到组播路由器。仅当启用 `igmp-snooping` 时才显示该值。</ArgTableRow>
<ArgTableRow arg="igmp-querier" typ="composite { interface: iface_enum { none:0 }
, ip-address: ipAddr
 }">显示检测到的 IGMP 查询器所在的网桥端口和源 IPv4 地址。仅显示外部 IGMP 查询器，本地网桥 IGMP 查询器（包括 IGMP Proxy 和 PIM）不显示。仅当启用 `igmp-snooping` 时才显示该值。</ArgTableRow>
<ArgTableRow arg="mld-querier" typ="composite { interface: iface_enum { none:0 }
, ipv6-address: ip6Addr
 }">显示检测到的 MLD 查询器所在的网桥端口和源 IPv6 地址。仅显示外部 MLD 查询器，本地网桥 MLD 查询器不显示。仅当启用 `igmp-snooping` 且网桥具有活动的 IPv6 地址时才显示该值。</ArgTableRow>
<ArgTableRow arg="declared-vlan-ids" typ="multi { vlan-range: range
 }">通过多 VLAN 注册协议（MVRP）在网桥接口上声明的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="registered-vlan-ids" typ="multi { vlan-range: range
 }">通过多 VLAN 注册协议（MVRP）在网桥接口上注册的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="mlag-state" typ="string">显示 MLAG 连接状态：当 ICCP 已建立时为 `connected`，当对等设备正在建立或重新建立连接时为 `connecting`，当配置的对等端口不可用时则显示错误，例如 `peer port not running`。</ArgTableRow>
<ArgTableRow arg="mlag-active-role" typ="enum (primary | secondary)">`mlag-priority` 最低的对等设备充当主设备。如果优先级相同，则网桥 MAC 地址最低的对等设备成为主设备。两个对等设备在 (R/M)STP BPDU 中都使用主设备的网桥标识符，双连接的 bond 使用主设备的 LACP 系统 ID。成功建立 MLAG 连接后会显示该角色。</ArgTableRow>
</ArgTable>
