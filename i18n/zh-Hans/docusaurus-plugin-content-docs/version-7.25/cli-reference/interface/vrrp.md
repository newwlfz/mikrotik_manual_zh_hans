---
title: "vrrp"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/vrrp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/vrrp 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">VRRP 接口已由用户禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">VRRP 接口处于无效状态，例如由于配置错误。</ArgTableRow>
<ArgTableRow arg="G" typ="grp-authority">VRRP 接口处于 `group-authority` 状态。它控制其他组成员的状态，并且是唯一发送 VRRP 通告的接口。</ArgTableRow>
<ArgTableRow arg="g" typ="grp-member">VRRP 接口是组成员。其状态机跟随指定的 `group-authority` 接口的状态。</ArgTableRow>
<ArgTableRow arg="R" typ="running">running.</ArgTableRow>
<ArgTableRow arg="M" typ="master">VRRP 接口处于 master 状态。</ArgTableRow>
<ArgTableRow arg="B" typ="backup">VRRP 接口处于 backup 状态。</ArgTableRow>
<ArgTableRow arg="F" typ="failure">VRRP 接口处于 failure 状态，例如由于其父接口发生链路断开。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">VRRP 接口名称。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">[地址解析协议](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together)模式。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">在未收到来自 IP 的数据包后，ARP 记录在 ARP 表中保留的时长。值 `auto` 等于 IP/Settings 中 `arp-timeout` 的值，默认为 30s。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">运行 VRRP 实例的接口名称。</ArgTableRow>
<ArgTableRow arg="group-master" typ="iface_enum { :0, none:0, self }">deprecated.</ArgTableRow>
<ArgTableRow arg="group-authority" typ="iface_enum { :0, none:0, self }">
允许将多个 VRRP 接口分组，使它们共享相同的 VRRP 状态。在组内，会选出一个组权威接口。它控制其他组成员的状态，并且是唯一发送 VRRP 通告的接口。当组权威 VRRP 接口转换为备份状态时，所有组成员也会转换为备份状态。如果检测到任何组成员发生故障，例如由于其父接口链路断开，则所有组成员都会转换为故障状态。
- `none` - VRRP 接口未分组，独立运行，拥有自己的 VRRP 状态机。
- `self` - VRRP 接口充当组权威。它控制其他已分组 VRRP 接口的状态机，并负责发送和接收 VRRP 通告。
- `vrrp-interface` - VRRP 接口是组成员。其状态机跟随指定 VRRP 接口的状态。
</ArgTableRow>
<ArgTableRow arg="vrid" typ="num">Virtual Router 标识符。每个 Virtual router 都必须有唯一的 id 编号。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">Master 选举算法中使用的 VRRP 节点优先级。数值越高表示优先级越高。`255` 保留给拥有 VR IP 的路由器，`0` 保留给 Master 路由器，用于表示其正在释放职责。</ArgTableRow>
<ArgTableRow arg="interval" typ="time">
VRRP interval 定义 VRRP 主路由器向备份路由器发送 Advertisement 数据包的频率。该间隔直接决定备份路由器接收 keepalive 信息（用于确认主路由器正常运行）的频率。
较短的间隔会提高 Advertisement 数据包的发送速率，从而更快检测到主路由器故障，但也会增加对数据包丢失、处理延迟和计时器误差的敏感度。较长的间隔可减少控制流量并提高稳定性，代价是故障切换检测速度较慢。Master Down interval 由配置的 VRRP interval 和路由器优先级推导得出，其计算方式允许在触发故障切换之前出现多次遗漏的 Advertisement。
**警告：** 将 VRRP interval 配置为低于 1 秒可能导致不可预测的行为和意外的主路由器角色变更。
</ArgTableRow>
<ArgTableRow arg="preemption-mode" typ="bool">主节点是否始终具有优先级。设置为 `no` 时，即使备份节点具有更高的优先级，在当前主节点发生故障之前，也不会选举备份节点为主节点。</ArgTableRow>
<ArgTableRow arg="authentication" typ="enum (none | simple | ah) { none:0, simple:1, ah:2 }">
VRRP 通告数据包使用的认证方式。
- `none` - 仅用于低安全性网络，例如 LAN 上的两个 VRRP 节点。
- `ah` - IP 认证头。该算法提供针对配置错误、重放攻击以及数据包损坏或篡改的强有力保护。当对 LAN 上节点的管理控制能力有限时，应使用该方式。使用 HMAC-MD5。
- `simple` - 使用明文密码。可防止本地网络上的路由器出现意外错误配置。
</ArgTableRow>
<ArgTableRow arg="password" typ="string">认证所需的密码。如果不使用认证，可忽略。</ArgTableRow>
<ArgTableRow arg="on-backup" typ="alt { script: string
 }">节点切换到 backup 状态时执行的脚本。</ArgTableRow>
<ArgTableRow arg="on-master" typ="alt { script: string
 }">节点切换到 master 状态时执行的脚本。</ArgTableRow>
<ArgTableRow arg="on-fail" typ="alt { script: string
 }">节点故障时执行的脚本。</ArgTableRow>
<ArgTableRow arg="version" typ="enum (2 | 3) { 2:2, 3:3 }">应使用哪个 VRRP 版本。</ArgTableRow>
<ArgTableRow arg="v3-protocol" typ="enum (ipv4 | ipv6) { ipv4:1, ipv6:2 }">VRRPv3 使用的协议。仅当 `version` 为 3 时有效。</ArgTableRow>
<ArgTableRow arg="v3-checksum-as-v2" typ="bool">
控制 VRRPv3 IPv4 校验和的计算是包含还是排除 IPv4 伪首部。
不同厂商对 RFC 5798 第 5.2.8 节中 IPv4 校验和计算是否包含伪首部的理解存在差异。基于 Linux 的实现（包括 FRR）在 IPv4 和 IPv6 中都会包含伪首部，而 Cisco 仅在 IPv6 中包含伪首部。
- `no`（默认）：校验和计算中包含 IPv4 伪首部。与其他基于 Linux 的 VRRPv3 实现兼容。
- `yes`：校验和计算中排除 IPv4 伪首部。需要与 Cisco 及其他在 IPv4 中不包含伪首部的厂商兼容时，使用此设置。
该设置仅适用于使用 IPv4 的 VRRPv3，对 VRRPv3 IPv6 或 VRRPv2 无效。
同一 Virtual Router 中的所有 VRRP 路由器必须为此设置使用相同的值。值不匹配会导致 “bad checksum” 错误，并且 VRRP 通告数据包会被丢弃。
</ArgTableRow>
<ArgTableRow arg="sync-connection-tracking" typ="bool">从 Master 设备同步连接跟踪条目到 Backup 设备。VRRP 连接跟踪同步要求 RouterOS 连接跟踪正在运行。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="ipAddr">
指定用于连接跟踪同步的另一台 VRRP 路由器的远程地址。如果未设置，系统通过 VRRP 自动检测远程地址。仅当启用 `sync-connection-tracking` 时才使用该远程地址。显式设置远程地址有以下好处：
- 连接跟踪同步启动更快，因为无需等待 VRRP 的初始消息交换来检测远程地址。
- VRRP Master 选举更快。
- 连接跟踪数据可以通过其他网络接口发送，例如两台路由器之间的专用安全线路。
同步连接跟踪使用 UDP 端口 8275。
</ArgTableRow>
<ArgTableRow arg="connection-tracking-mode" typ="enum (passive-active | active-active) { passive-active:0, active-active:1 }">
指定连接跟踪同步的模式。仅当启用 `sync-connection-tracking` 时，此设置才相关。
- `passive-active` - 将此模式用于传统的 VRRP 部署，即使用一台主路由器和一台或多台备份路由器。在此模式下，仅主设备执行连接跟踪同步，向备份设备发送更新。备份设备不发送连接跟踪数据。
- `active-active` - 将此模式用于包含多个 VRRP 组的部署以实现负载均衡。每个 VRRP 组都有各自的主设备，这些主设备可位于不同的物理设备上。在 active-active 模式下，所有活动主设备可相互同步连接跟踪数据。active-active 模式下的每个 VRRP 组必须使用唯一的 connection-tracking-port 值。在多个组中重复使用同一端口可能导致连接跟踪表不同步。
将多个 VRRP 组与 **passive-active** 模式搭配使用可能导致连接跟踪表不同步，因为只有一台主设备负责同步，其他主设备不交换跟踪数据。
</ArgTableRow>
<ArgTableRow arg="connection-tracking-port" typ="num">指定用于连接跟踪同步的 UDP 端口。该设置仅在启用 `sync-connection-tracking` 时相关。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mtu" typ="num">Layer3 MTU 大小。VRRP 接口始终使用从接口的 MTU。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">VRRP 接口的 MAC 地址。</ArgTableRow>
</ArgTable>
