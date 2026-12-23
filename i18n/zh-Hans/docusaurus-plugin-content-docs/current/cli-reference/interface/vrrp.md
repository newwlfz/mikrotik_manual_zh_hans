---
sidebar_key: "cli-reference/interface/vrrp"
sidebar_position: 38
title: "vrrp"
source: https://manual.mikrotik.com/docs/cli-reference/interface/vrrp
captured_at: '2026-12-21T10:04:37.938Z'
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
<ArgTableRow arg="R" typ="running">VRRP 接口正在运行。`M` 和 `B` 标志表示该接口是主用还是备用。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded">当 VRRP 接口处于主用状态时，会启用硬件卸载。当实例不处于主用状态或禁用 L3 硬件卸载时，该标志会被清除。</ArgTableRow>
<ArgTableRow arg="M" typ="master">VRRP 接口处于 master 状态。</ArgTableRow>
<ArgTableRow arg="B" typ="backup">VRRP 接口处于 backup 状态。</ArgTableRow>
<ArgTableRow arg="F" typ="failure">VRRP 接口处于 failure 状态，例如由于其父接口发生链路断开。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">VRRP 接口名称。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">[Address Resolution Protocol](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together) 模式。默认：`enabled`。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">在未收到来自该 IP 地址的数据包后，ARP 记录在 ARP 表中保留的时长。`auto` 使用 IP/Settings 中的 `arp-timeout` 值，默认值为 30s。默认：`auto`。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">运行 VRRP 实例的接口名称。</ArgTableRow>
<ArgTableRow arg="group-master" typ="iface_enum { :0, none:0, self }">已弃用的 `group-authority` 名称；为兼容性保留。</ArgTableRow>
<ArgTableRow arg="group-authority" typ="iface_enum { :0, none:0, self }">
允许将多个 VRRP 接口分组，使它们共享同一 VRRP 状态。在组内会选择一个组主控接口。它控制其他组成员的状态，并且是唯一发送 VRRP 通告的接口。当组主控 VRRP 接口转换为 backup 状态时，所有组成员也会转换为 backup 状态。如果检测到任何组成员发生故障，例如其父接口发生 link-down，所有组成员都会转换为 failure 状态。默认值：`none`。
- `none` - VRRP 接口不参与分组，独立运行，拥有自己的 VRRP 状态机。
- `self` - VRRP 接口充当组主控。它控制其他已分组 VRRP 接口的状态机，并负责发送和接收 VRRP 通告。
- `vrrp-interface` - VRRP 接口是组成员。其状态机跟随指定 VRRP 接口的状态。
</ArgTableRow>
<ArgTableRow arg="vrid" typ="num">虚拟路由器标识符。每个虚拟路由器在其父接口上必须具有唯一标识符。默认值：`1`。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">主节点选举中使用的 VRRP 节点优先级。数值越大表示优先级越高。优先级 `1` 到 `254` 均可接受；`255` 保留给拥有虚拟 IP 地址的路由器，`0` 保留给释放职责的主节点。默认值：`100`。</ArgTableRow>
<ArgTableRow arg="interval" typ="time">
VRRP 间隔定义 VRRP 主路由器向备份路由器发送 Advertisement 数据包的频率。该间隔直接决定备份路由器接收保活信息的频率，这些信息用于确认主路由器正常运行。默认：`1s`。
较短的间隔会提高 Advertisement 数据包的发送速率，从而更快检测到主路由器故障，但也会增加对数据包丢失、处理延迟和计时器不准确的敏感度。较长的间隔可减少控制流量并提高稳定性，但故障转移检测会更慢。Master Down 间隔由配置的 VRRP 间隔和路由器优先级推导得出，其计算方式允许在触发故障转移前错过多个 Advertisement。
**警告：** 将 VRRP 间隔配置为低于 1 秒可能导致不可预测的行为以及非预期的主路由器角色变更。
</ArgTableRow>
<ArgTableRow arg="preemption-mode" typ="bool">当前 master 是否将 master 角色让给稍后出现且优先级更高的路由器。设为 `yes` 时，master 会让出该角色；设为 `no` 时，即使存在优先级更高的路由器，master 也会保留该角色直至自身故障。backup 上的设置不会改变此决定。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="authentication" typ="enum (none | simple | ah) { none:0, simple:1, ah:2 }">
用于 VRRPv2 通告数据包的身份验证方法。RFC 5798 已弃用 VRRPv3 的身份验证。默认值：`none`。
- `none` - 仅用于低安全性网络，例如 LAN 上的两个 VRRP 节点。
- `ah` - IP 身份验证头。该算法可针对配置错误、重放攻击以及数据包损坏或篡改提供强有力保护。当对 LAN 上节点的管理控制有限时，应使用该算法。使用 HMAC-MD5。
- `simple` - 使用明文密码。可防止本地网络上路由器因误配置而出现问题。
</ArgTableRow>

<ArgTableRow arg="password" typ="string">认证所需的密码。如果不使用认证，可忽略。</ArgTableRow>
<ArgTableRow arg="on-backup" typ="alt { script: string
 }">节点切换到 backup 状态时执行的脚本。</ArgTableRow>
<ArgTableRow arg="on-master" typ="alt { script: string
 }">节点切换到 master 状态时执行的脚本。</ArgTableRow>
<ArgTableRow arg="on-fail" typ="alt { script: string
 }">节点故障时执行的脚本。</ArgTableRow>
<ArgTableRow arg="version" typ="enum (2 | 3) { 2:2, 3:3 }">使用哪个 VRRP 版本。默认值：`3`。</ArgTableRow>
<ArgTableRow arg="v3-protocol" typ="enum (ipv4 | ipv6) { ipv4:1, ipv6:2 }">VRRPv3 使用的协议。仅在 `version` 为 3 时有效。默认值：`ipv4`。</ArgTableRow>
<ArgTableRow arg="v3-checksum-as-v2" typ="bool">
控制 VRRPv3 IPv4 校验和的计算是包含还是排除 IPv4 伪首部。
不同厂商对 RFC 5798 第 5.2.8 节中 IPv4 校验和计算是否包含伪首部的理解存在差异。基于 Linux 的实现（包括 FRR）在 IPv4 和 IPv6 中都会包含伪首部，而 Cisco 仅在 IPv6 中包含伪首部。
- `no`（默认）：校验和计算中包含 IPv4 伪首部。与其他基于 Linux 的 VRRPv3 实现兼容。
- `yes`：校验和计算中排除 IPv4 伪首部。需要与 Cisco 及其他在 IPv4 中不包含伪首部的厂商兼容时，使用此设置。
该设置仅适用于使用 IPv4 的 VRRPv3，对 VRRPv3 IPv6 或 VRRPv2 无效。
同一 Virtual Router 中的所有 VRRP 路由器必须为此设置使用相同的值。值不匹配会导致 “bad checksum” 错误，并且 VRRP 通告数据包会被丢弃。
</ArgTableRow>
<ArgTableRow arg="sync-connection-tracking" typ="bool">从主路由器向备用路由器同步连接跟踪条目。VRRP 连接跟踪同步要求 RouterOS 连接跟踪已启用并正在运行。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="ipAddr">
指定用于连接跟踪同步的另一台 VRRP 路由器的远程地址。如果未设置，系统会通过 VRRP 自动检测远程地址。仅当启用 `sync-connection-tracking` 时才会使用远程地址。默认值：`0.0.0.0`。
显式设置远程地址有以下好处：
- 连接跟踪同步启动更快，因为无需等待 VRRP 的初始报文交换来检测远程地址。
- VRRP 主路由器选举更快。
- 连接跟踪数据可以通过其他网络接口发送，例如两台路由器之间的专用安全线路。
同步连接跟踪默认使用 UDP 端口 8275。
</ArgTableRow>

<ArgTableRow arg="connection-tracking-mode" typ="enum (passive-active | active-active) { passive-active:0, active-active:1 }">
指定连接跟踪同步的模式。该设置仅在启用 `sync-connection-tracking` 时有效。默认值：`passive-active`。
- `passive-active` - 用于传统的 VRRP 部署，即一台主路由器和一台或多台备用路由器。在此模式下，只有主设备执行连接跟踪同步，向备用设备发送更新。备用设备不发送连接跟踪数据。
- `active-active` - 用于包含多个 VRRP 组以实现负载均衡的部署。每个 VRRP 组都有自己的主设备，这些主设备可以位于不同的物理设备上。在 active-active 模式下，所有活动主设备可以相互同步连接跟踪数据。active-active 模式下的每个 VRRP 组必须使用唯一的 connection-tracking-port 值。多个组复用同一端口可能导致连接跟踪表不同步。
在 **passive-active** 模式下使用多个 VRRP 组可能导致连接跟踪表不同步，因为只有一台主设备负责同步，其他主设备不交换跟踪数据。
</ArgTableRow>
<ArgTableRow arg="connection-tracking-port" typ="num">指定用于连接跟踪同步的 UDP 端口。该设置仅在启用 `sync-connection-tracking` 时相关。默认值：`8275`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mtu" typ="num">Layer3 MTU 大小。VRRP 接口使用其父接口的 MTU。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">VRRP 接口的 MAC 地址。</ArgTableRow>
</ArgTable>
