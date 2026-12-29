---
sidebar_key: "cli-reference/interface/ethernet/switch/port"
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/port
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/port 
**系统能力：** musicswitch
**类型：** Directory

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="ingress-customer-tpid-override" typ="num">入方向客户 TPID 覆盖允许接受带有自定义客户标签 TPID 的特定帧。默认值对应 802.1Q 帧的标签。</ArgTableRow>
<ArgTableRow arg="egress-customer-tpid-override" typ="num">出方向客户 TPID 覆盖允许对带有客户标签的出方向帧进行自定义识别。默认值对应 802.1Q 帧的标签。</ArgTableRow>
<ArgTableRow arg="ingress-service-tpid-override" typ="num">入方向服务 TPID 覆盖允许接受带有自定义服务标签 TPID 的特定帧。默认值对应 802.1AD 帧的服务标签。</ArgTableRow>
<ArgTableRow arg="egress-service-tpid-override" typ="num">出方向服务 TPID 覆盖允许对带有服务标签的出方向帧进行自定义识别。默认值对应 802.1AD 帧的服务标签。</ArgTableRow>
<ArgTableRow arg="drop-secure-static-mac-move" typ="bool">当 MAC 已在其他端口上学习到时，在 UFDB 超时之前阻止该静态条目的 MAC 重新学习。</ArgTableRow>
<ArgTableRow arg="drop-dynamic-mac-move" typ="bool">当 MAC 已在其他端口上学习到时，在 UFDB 超时之前阻止 MAC 重新学习。</ArgTableRow>
<ArgTableRow arg="learn-limit" typ="num">启用或禁用端口上的 MAC 地址学习，并设置端口上的 MAC 限制。MAC 学习限制默认禁用。</ArgTableRow>
<ArgTableRow arg="allow-unicast-loopback" typ="bool">端口上的单播环回。启用后，当已知单播数据包的源端口和目标端口相同时，允许将其发回。</ArgTableRow>
<ArgTableRow arg="allow-multicast-loopback" typ="bool">端口上的组播环回。启用后，当已注册的组播或广播数据包的源端口和目的端口相同时，允许回送。</ArgTableRow>
<ArgTableRow arg="action-on-static-station-move" typ="enum (forward | redirect-to-cpu | copy-to-cpu | drop) { forward:0, redirect-to-cpu:1, copy-to-cpu:2, drop:3 }">当 UFDB 已包含具有此类 MAC 但端口不同的静态条目时，对数据包执行的操作。</ArgTableRow>
<ArgTableRow arg="drop-when-ufdb-entry-src-drop" typ="bool">当 UFDB 条目具有 action src-drop 时，启用或禁用丢弃数据包。</ArgTableRow>
<ArgTableRow arg="isolation-leakage-profile-override" typ="num">
用于端口隔离/泄漏配置的自定义端口配置文件。
- 端口级隔离配置文件 0。上行端口——允许该端口与设备中的所有端口通信。
- 端口级隔离配置文件 1。隔离端口——仅允许该端口与上行端口通信。
- 端口级隔离配置文件 2 - 31。团体端口——允许相同团体端口之间以及团体端口与上行端口之间通信。
</ArgTableRow>
<ArgTableRow arg="vlan-type" typ="enum (edge-port | network-port) { edge-port:0, network-port:1 }">端口 VLAN 类型指定 UFDB 学习中是否使用 VLAN ID。网络端口在 UFDB 中学习 VLAN ID，边缘端口不学习 - VLAN 0。该行为仅在 IVL 学习模式下可观察到。</ArgTableRow>
<ArgTableRow arg="allow-fdb-based-vlan-translate" typ="bool">启用或禁用端口上基于 MAC 的 VLAN 转换。</ArgTableRow>
<ArgTableRow arg="allow-mac-based-service-vlan-assignment-for" typ="enum (none | untagged-and-priority-tagged-frame-only | tagged-frame-only | all) { none:0, untagged-and-priority-tagged-frame-only:1, tagged-frame-only:2, all:3 }">基于 MAC 的服务 VLAN 转换适用的帧类型。</ArgTableRow>
<ArgTableRow arg="allow-mac-based-customer-vlan-assignment-for" typ="enum (none | untagged-and-priority-tagged-frame-only | tagged-frame-only | all) { none:0, untagged-and-priority-tagged-frame-only:1, tagged-frame-only:2, all:3 }">基于 MAC 的客户 VLAN 转换适用的帧类型。</ArgTableRow>
<ArgTableRow arg="filter-untagged-frame" typ="bool">是否在端口上过滤未标记帧。</ArgTableRow>
<ArgTableRow arg="filter-priority-tagged-frame" typ="bool">是否在端口上过滤带优先级的已标记帧。</ArgTableRow>
<ArgTableRow arg="filter-tagged-frame" typ="bool">是否在端口上过滤已标记帧。</ArgTableRow>
<ArgTableRow arg="egress-vlan-tag-table-lookup-key" typ="enum (egress-vid | according-to-bridge-type) { egress-vid:0, according-to-bridge-type:1 }">
出口 VLAN 表（VLAN Tagging）查找：
- `egress-vid` - 配置为 Edge port 时，查找的 VLAN ID 为 `CVID`；配置为 Network port 时，为 `SVID`。
- `according-to-bridge-type` - 配置为客户 VLAN 网桥时，查找的 VLAN ID 为 `CVID`；配置为服务 VLAN 网桥时，为 `SVID`。
</ArgTableRow>
<ArgTableRow arg="egress-vlan-mode" typ="enum (untagged | tagged | unmodified) { untagged:0, tagged:1, unmodified:2 }">端口上的出方向 VLAN 标记操作。</ArgTableRow>
<ArgTableRow arg="ingress-mirror-to" typ="enum (none | mirror0 | mirror1) { none:0xffffffff, mirror0:0, mirror1:1 }">用于基于端口的入方向镜像的分析器端口。</ArgTableRow>
<ArgTableRow arg="ingress-mirroring-according-to-vlan" typ="bool"></ArgTableRow>
<ArgTableRow arg="egress-mirror-to" typ="enum (none | mirror0 | mirror1) { none:0xffffffff, mirror0:0, mirror1:1 }">用于基于端口的出方向镜像的分析器端口。</ArgTableRow>
<ArgTableRow arg="qos-scheme-precedence" typ="multi { array-id, qos-type: enum (pcp-based | vlan-based | protocol-based | da-based | sa-based | dscp-based | ingress-acl-based) { pcp-based:0, vlan-based:1, protocol-based:2, da-based:3, sa-based:4, dscp-based:5, ingress-acl-based:6 }
 }">指定应用于端口入方向的 QoS 分配方案。</ArgTableRow>
<ArgTableRow arg="default-customer-pcp" typ="num">端口的默认客户 PCP。</ArgTableRow>
<ArgTableRow arg="default-service-pcp" typ="num">端口的默认服务 PCP。</ArgTableRow>
<ArgTableRow arg="pcp-propagation-for-initial-pcp" typ="bool">
启用或禁用入口初始 PCP 分配的 PCP 传播。
- 如果端口 `vlan-type` 为 Edge 端口，则服务 PCP 从客户 PCP 复制。
- 如果端口 `vlan-type` 为 Network 端口，则客户 PCP 从服务 PCP 复制。
</ArgTableRow>
<ArgTableRow arg="egress-pcp-propagation" typ="bool">启用或禁用出口 PCP 传播。如果端口 `vlan-type` 为 Edge 端口，则服务 PCP 从客户 PCP 复制。如果端口 `vlan-type` 为 Network 端口，则客户 PCP 从服务 PCP 复制。</ArgTableRow>
<ArgTableRow arg="dscp-based-qos-dscp-to-dscp-mapping" typ="bool">在端口上启用或禁用 DSCP 到内部 DSCP 的映射。</ArgTableRow>
<ArgTableRow arg="pcp-or-dscp-based-qos-change-dei" typ="bool">在端口上启用或禁用基于 PCP 或 DSCP 的 DEI 更改。</ArgTableRow>
<ArgTableRow arg="pcp-or-dscp-based-qos-change-pcp" typ="bool">在端口上启用或禁用基于 PCP 或 DSCP 的 PCP 更改。</ArgTableRow>
<ArgTableRow arg="pcp-or-dscp-based-qos-change-dscp" typ="bool">在端口上启用或禁用基于 PCP 或 DSCP 的 DSCP 更改。</ArgTableRow>
<ArgTableRow arg="pcp-based-qos-drop-precedence-mapping" typ="object { range-and-drop-precedence: composite { pcp-dei-range: range [ .. 15]
, drop-precedence: enum (green | yellow | red | drop)
 }
 }">PCP/DEI 到丢弃优先级（drop | green | red | yellow）映射的新丢弃优先级值。允许使用逗号分隔多个映射，例如 “0-7:yellow,8-15:red”。</ArgTableRow>
<ArgTableRow arg="pcp-based-qos-dscp-mapping" typ="object { range-and-dscp: composite { pcp-dei-range: range [ .. 15]
, dscp: num [ .. 63]
 }
 }">PCP/DEI 到 DSCP 映射的新 DSCP 值。允许使用逗号分隔多个映射，例如 “0-7:25,8-15:50”。</ArgTableRow>
<ArgTableRow arg="pcp-based-qos-dei-mapping" typ="object { range-and-dei: composite { pcp-dei-range: range [ .. 15]
, dei: num [ .. 1]
 }
 }">PCP/DEI 到 DEI 映射的新 DEI 值。允许使用逗号分隔多个映射，例如 “0-7:0,8-15:1”。</ArgTableRow>
<ArgTableRow arg="pcp-based-qos-pcp-mapping" typ="object { range-and-pcp: composite { pcp-dei-range: range [ .. 15]
, pcp: num [ .. 7]
 }
 }">PCP/DEI 到 PCP 映射的新 PCP 值。允许使用逗号分隔多个映射，例如 “0-7:3,8-15:4”。</ArgTableRow>
<ArgTableRow arg="pcp-based-qos-priority-mapping" typ="object { range-and-priority: composite { pcp-dei-range: range [ .. 15]
, priority: num [ .. 15]
 }
 }">PCP/DEI 到优先级映射的新内部优先级值。允许使用多个映射，以逗号分隔，例如 "0-7:5,8-15:15"。</ArgTableRow>
<ArgTableRow arg="priority-to-queue" typ="object { priority-range-and-queue: composite { priority-range: range [ .. 15]
, queue: num [ .. 7]
 }
 }">每个端口上内部优先级（0..15）到队列（0..7）的映射。</ArgTableRow>
<ArgTableRow arg="per-queue-scheduling" typ="object { scheduling-type-and-weight: composite { scheduling-type: enum (strict-priority | wrr-group0 | wrr-group1) { strict-priority:0, wrr-group0:1, wrr-group1:2 }
, weight: [ num [ .. 255]]
 }
 }">设置端口在每个队列组上使用严格策略或加权轮询策略进行流量整形。</ArgTableRow>
<ArgTableRow arg="custom-drop-counter-includes" typ="ubit (device-loopback, fdb-hash-violation, exceeded-port-learn-limitation, dynamic-station-move, static-station-move, ufdb-source-drop, host-source-drop, unknown-host, ingress-vlan-filtered)">自定义 include，用于为交换机端口 custom-drop-packet 计数器统计丢弃的数据包。</ArgTableRow>
<ArgTableRow arg="queue-custom-drop-counter0-includes" typ="ubit (red, yellow, green, queue0, queue1, queue2, queue3, queue4, queue5, queue6, queue7)">用于统计交换机端口 tx-queue-custom0-drop-packet 丢弃的数据包数量和 tx-queue-custom0-drop-byte 计数器字节数的自定义 include。</ArgTableRow>
<ArgTableRow arg="queue-custom-drop-counter1-includes" typ="ubit (red, yellow, green, queue0, queue1, queue2, queue3, queue4, queue5, queue6, queue7)">用于统计交换机端口 tx-queue-custom1-drop-packet 丢弃的数据包数量和 tx-queue-custom1-drop-byte 计数器字节数的自定义 include。</ArgTableRow>
<ArgTableRow arg="policy-drop-counter-includes" typ="ubit (ingress-policing, ingress-acl, egress-policing, egress-acl)">用于统计交换机端口 policy-drop-packet 计数器丢弃的数据包数量的自定义 include。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">交换机端口的名称。</ArgTableRow>
<ArgTableRow arg="ingress-customer-tpid" typ="num"></ArgTableRow>
<ArgTableRow arg="egress-customer-tpid" typ="num"></ArgTableRow>
<ArgTableRow arg="ingress-service-tpid" typ="num"></ArgTableRow>
<ArgTableRow arg="egress-service-tpid" typ="num"></ArgTableRow>
<ArgTableRow arg="learn" typ="bool"></ArgTableRow>
<ArgTableRow arg="isolation-leakage-profile" typ="num"></ArgTableRow>
<ArgTableRow arg="driver-rx-byte" typ="multi { counter: num
 }">设备 CPU 接收的总字节数。</ArgTableRow>
<ArgTableRow arg="driver-rx-packet" typ="multi { counter: num
 }">设备 CPU 接收的总数据包数。</ArgTableRow>
<ArgTableRow arg="driver-tx-byte" typ="multi { counter: num
 }">设备 CPU 发送的总字节数。</ArgTableRow>
<ArgTableRow arg="driver-tx-packet" typ="multi { counter: num
 }">设备 CPU 发送的总数据包数。</ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="multi { counter: num
 }">接收字节总数。</ArgTableRow>
<ArgTableRow arg="rx-packet" typ="multi { counter: num
 }">已接收数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-too-short" typ="multi { counter: num
 }">接收到的短于最小 64 字节的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-64" typ="multi { counter: num
 }">接收到的 64 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-65-127" typ="multi { counter: num
 }">接收到的 65 至 127 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-128-255" typ="multi { counter: num
 }">接收的 128 至 255 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-256-511" typ="multi { counter: num
 }">接收的 256 至 511 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-512-1023" typ="multi { counter: num
 }">接收的 512 至 1023 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-1024-1518" typ="multi { counter: num
 }">接收的 1024 至 1518 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-1519-max" typ="multi { counter: num
 }">接收到的 1519 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-too-long" typ="multi { counter: num
 }">接收到的超过网络设备支持的最大帧大小的帧总数，请参阅 `/interface` 中的 `max-l2mtu`。</ArgTableRow>
<ArgTableRow arg="rx-broadcast" typ="multi { counter: num
 }">接收到的广播帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-pause" typ="multi { counter: num
 }">接收到的暂停帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-multicast" typ="multi { counter: num
 }">接收到的组播帧总数。</ArgTableRow>
<ArgTableRow arg="rx-fcs-error" typ="multi { counter: num
 }">接收到的校验和错误的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-align-error" typ="multi { counter: num
 }">接收到的对齐错误事件总数：位未按八位组边界对齐的帧。</ArgTableRow>
<ArgTableRow arg="rx-fragment" typ="multi { counter: num
 }">接收到的分片帧总数（与 IP 分片无关）。</ArgTableRow>
<ArgTableRow arg="rx-overflow" typ="multi { counter: num
 }">接收到的溢出帧总数，当设备资源不足以接收帧时可能导致该情况。</ArgTableRow>
<ArgTableRow arg="rx-control" typ="multi { counter: num
 }">接收到的控制帧或暂停帧总数。</ArgTableRow>
<ArgTableRow arg="rx-unknown-op" typ="multi { counter: num
 }">接收到的以太网协议未知的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-length-error" typ="multi { counter: num
 }">接收到的帧长度错误的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-code-error" typ="multi { counter: num
 }">接收到的代码错误帧总数。</ArgTableRow>
<ArgTableRow arg="rx-carrier-error" typ="multi { counter: num
 }">接收到的载波侦听错误帧总数。</ArgTableRow>
<ArgTableRow arg="rx-jabber" typ="multi { counter: num
 }">接收到的 jabber 帧总数：即发送长度超过最大帧长的帧。</ArgTableRow>
<ArgTableRow arg="rx-drop" typ="multi { counter: num
 }">被丢弃的接收数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-ip-header-checksum-error" typ="multi { counter: num
 }">接收到的 IP 报头校验和错误帧总数。</ArgTableRow>
<ArgTableRow arg="rx-tcp-checksum-error" typ="multi { counter: num
 }">接收到的带有 TCP 首部校验和错误的数据帧总数。</ArgTableRow>
<ArgTableRow arg="rx-udp-checksum-error" typ="multi { counter: num
 }">接收到的带有 UDP 首部校验和错误的数据帧总数。</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="multi { counter: num
 }">发送的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-packet" typ="multi { counter: num
 }">已传输数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-too-short" typ="multi { counter: num
 }">发送的长度小于最小 64 字节的数据帧总数。</ArgTableRow>
<ArgTableRow arg="tx-64" typ="multi { counter: num
 }">发送的 64 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-65-127" typ="multi { counter: num
 }">发送的 65 到 127 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-128-255" typ="multi { counter: num
 }">发送的 128 到 255 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-256-511" typ="multi { counter: num
 }">发送的 256 到 511 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-512-1023" typ="multi { counter: num
 }">发送的 512 至 1023 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-1024-1518" typ="multi { counter: num
 }">发送的 1024 至 1518 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-1519-max" typ="multi { counter: num
 }">发送的 1519 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-too-long" typ="multi { counter: num
 }">发送的超过最大帧大小的帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-broadcast" typ="multi { counter: num
 }">传输的广播帧总数。</ArgTableRow>
<ArgTableRow arg="tx-pause" typ="multi { counter: num
 }">传输的暂停帧总数。</ArgTableRow>
<ArgTableRow arg="tx-multicast" typ="multi { counter: num
 }">传输的多播帧总数。</ArgTableRow>
<ArgTableRow arg="tx-underrun" typ="multi { counter: num
 }">欠载帧总数，当设备资源不足以传输帧时可能出现。</ArgTableRow>
<ArgTableRow arg="tx-collision" typ="multi { counter: num
 }">发生冲突的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-excessive-collision" typ="multi { counter: num
 }">发生多次冲突且始终未能成功传输的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-multiple-collision" typ="multi { counter: num
 }">发生多次冲突后成功发送的帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-single-collision" typ="multi { counter: num
 }">仅发生一次冲突、随后成功发送的已发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-excessive-deferred" typ="multi { counter: num
 }">因介质繁忙而被延迟过长时间的发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-deferred" typ="multi { counter: num
 }">因介质繁忙而在首次传输尝试时被延迟的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-late-collision" typ="multi { counter: num
 }">在传输已进行一半后发生冲突的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-total-collision" typ="multi { counter: num
 }">碰撞总数。</ArgTableRow>
<ArgTableRow arg="tx-pause-honored" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop" typ="multi { counter: num
 }">因输出队列已满而被丢弃的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-jabber" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-fcs-error" typ="multi { counter: num
 }">校验和错误的已发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-control" typ="multi { counter: num
 }">已发送的控制帧或暂停帧总数。</ArgTableRow>
<ArgTableRow arg="tx-fragment" typ="multi { counter: num
 }">已发送的分片帧总数（与 IP 分片无关）。</ArgTableRow>
<ArgTableRow arg="tx-carrier-sense-error" typ="multi { counter: num
 }">载波侦听错误的已发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-64" typ="multi { counter: num
 }">发送和接收的 64 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-65-127" typ="multi { counter: num
 }">发送和接收的 65 至 127 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-128-255" typ="multi { counter: num
 }">发送和接收的 128 至 255 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-256-511" typ="multi { counter: num
 }">发送和接收的 256 至 511 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-512-1023" typ="multi { counter: num
 }">发送和接收的 512 至 1023 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-1024-1518" typ="multi { counter: num
 }">发送和接收的 1024 至 1518 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-1519-max" typ="multi { counter: num
 }">发送和接收的 1519 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom0-drop-packet" typ="multi { counter: num
 }">由 `queue-custom-drop-counter0-includes` 选择的丢弃数据包计数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom0-drop-byte" typ="multi { counter: num
 }">由 `queue-custom-drop-counter0-includes` 选择的丢弃字节计数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom1-drop-packet" typ="multi { counter: num
 }">由 `queue-custom-drop-counter1-includes` 选择的丢弃数据包计数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom1-drop-byte" typ="multi { counter: num
 }">由 `queue-custom-drop-counter1-includes` 选择的丢弃字节计数。</ArgTableRow>
<ArgTableRow arg="policy-drop-packet" typ="multi { counter: num
 }">丢弃数据包计数，由 `policy-drop-counter-includes` 选定。</ArgTableRow>
<ArgTableRow arg="custom-drop-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="current-learned" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="not-learned" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-unicast" typ="multi { counter: num
 }">接收的单播帧总数。</ArgTableRow>
<ArgTableRow arg="tx-unicast" typ="multi { counter: num
 }">发送的单播帧总数。</ArgTableRow>
<ArgTableRow arg="rx-error-events" typ="multi { counter: num
 }">接收到的带有活动错误事件的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-1024-max" typ="multi { counter: num
 }">发送和接收的 1024 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-1024-max" typ="multi { counter: num
 }">接收到的 1024 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-1024-max" typ="multi { counter: num
 }">传输的 1024 字节及以上帧的总数。</ArgTableRow>
<ArgTableRow arg="rs-fec-codewords" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rs-fec-corrected" typ="multi { counter: num
 }">RS-FEC 已纠正码字的总数。仅在使用 `fec91` 时可用。</ArgTableRow>
<ArgTableRow arg="rs-fec-uncorrected" typ="multi { counter: num
 }">RS-FEC 未纠正码字的总数。仅在使用 `fec91` 时可用。</ArgTableRow>
<ArgTableRow arg="rs-fec-symbol-error" typ="multi { counter: num
 }">RS-FEC 符号错误的总数。仅在使用 `fec91` 时可用。</ArgTableRow>
<ArgTableRow arg="fc-fec-rx-block" typ="multi { counter: num
 }">FC-FEC 接收块总数。仅适用于 `fec74`。</ArgTableRow>
<ArgTableRow arg="fc-fec-block-corrected" typ="multi { counter: num
 }">FC-FEC 已纠正块总数。仅适用于 `fec74`。</ArgTableRow>
<ArgTableRow arg="fc-fec-block-uncorrected" typ="multi { counter: num
 }">FC-FEC 未纠正块总数。仅适用于 `fec74`。</ArgTableRow>
<ArgTableRow arg="tx-queue0-packet" typ="multi { counter: num
 }">队列 0 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue0-byte" typ="multi { counter: num
 }">队列 0 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue1-packet" typ="multi { counter: num
 }">队列 1 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue1-byte" typ="multi { counter: num
 }">队列 1 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue2-packet" typ="multi { counter: num
 }">队列 2 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue2-byte" typ="multi { counter: num
 }">队列 2 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue3-packet" typ="multi { counter: num
 }">队列 3 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue3-byte" typ="multi { counter: num
 }">队列 3 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue4-packet" typ="multi { counter: num
 }">队列 4 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue4-byte" typ="multi { counter: num
 }">队列 4 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue5-packet" typ="multi { counter: num
 }">队列 5 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue5-byte" typ="multi { counter: num
 }">队列 5 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue6-packet" typ="multi { counter: num
 }">队列 6 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue6-byte" typ="multi { counter: num
 }">队列 6 上传输的总字节数。</ArgTableRow>
<ArgTableRow arg="tx-queue7-packet" typ="multi { counter: num
 }">队列 7 上传输的总帧数。</ArgTableRow>
<ArgTableRow arg="tx-queue7-byte" typ="multi { counter: num
 }">队列 7 上传输的总字节数。</ArgTableRow>
<ArgTableRow arg="tx-drop-packet" typ="multi { counter: num
 }">传输过程中丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-byte" typ="multi { counter: num
 }">传输过程中丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-packet" typ="multi { counter: num
 }">发送队列 0 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-byte" typ="multi { counter: num
 }">发送队列 0 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-packet" typ="multi { counter: num
 }">发送队列 1 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-byte" typ="multi { counter: num
 }">发送队列 1 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-packet" typ="multi { counter: num
 }">发送队列 2 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-byte" typ="multi { counter: num
 }">发送队列 2 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-packet" typ="multi { counter: num
 }">传输队列 3 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-byte" typ="multi { counter: num
 }">传输队列 3 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-packet" typ="multi { counter: num
 }">传输队列 4 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-byte" typ="multi { counter: num
 }">传输队列 4 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-packet" typ="multi { counter: num
 }">发送队列 5 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-byte" typ="multi { counter: num
 }">发送队列 5 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-packet" typ="multi { counter: num
 }">发送队列 6 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-byte" typ="multi { counter: num
 }">发送队列 6 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-packet" typ="multi { counter: num
 }">发送队列 7 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-byte" typ="multi { counter: num
 }">发送队列 7 上丢弃的字节总数。</ArgTableRow>
</ArgTable>

## interface/ethernet/switch/port 
**系统能力：** rbswitch
**类型：** Directory

交换机芯片的端口。端口具有哪些属性取决于交换机芯片型号，请参阅 [交换机芯片功能](../../../../bridging-and-switching/switch-chip-features.md) 和 [Marvell Prestera 交换机芯片功能](../../../../bridging-and-switching/marvell-prestera-switch-chip-features.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="R" typ="running">Running：端口已建立链路。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="vlan-mode" typ="enum (disabled | fallback | check | secure) { disabled:0, fallback:1, check:2, secure:3 }" syscap="oldswitch">
更改入站流量针对 VLAN 表（`/interface/ethernet/switch/vlan`）的 VLAN 查找机制。仅适用于此菜单中带有 VLAN 表的交换芯片（QCA8337、Atheros8327、Atheros8316、Atheros8227、Atheros7240）。
- `disabled`（默认）：完全禁用入站流量对 VLAN 表的检查。在入站端口上设置时不会丢弃任何流量。
- `fallback`：对入站流量中的带标签流量按 VLAN 表进行检查，并转发所有不带标签的流量。如果入站流量带标签，且 VLAN 表中没有相应 VLAN ID 的出站端口，则丢弃该流量。如果在 VLAN 表中找不到某个 VLAN ID，则转发该流量。用于仅允许特定端口使用已知 VLAN。
- `check`：对入站流量中的带标签流量按 VLAN 表进行检查，并丢弃所有不带标签的流量。如果入站流量带标签，且 VLAN 表中没有相应 VLAN ID 的出站端口，则丢弃该流量。
- `secure`：对入站流量中的带标签流量按 VLAN 表进行检查，并丢弃所有不带标签的流量。对于相应 VLAN ID，入站端口和出站端口都必须存在于 VLAN 表中，否则丢弃该流量。
</ArgTableRow>
<ArgTableRow arg="vlan-header" typ="enum (leave-as-is | always-strip | add-if-missing) { leave-as-is:0, always-strip:1, add-if-missing:2 }" syscap="oldswitch">
设置端口对出站流量执行的操作。仅适用于此菜单中带有 VLAN 表的交换芯片。
- `leave-as-is`（默认）：不对出站流量添加或移除 VLAN 标签。用于混合端口。
- `always-strip`：移除出站流量的 VLAN 标签。用于接入端口。
- `add-if-missing`：为出站流量添加 VLAN 标签，并使用入站端口的 `default-vlan-id`。用于 Trunk 端口。
</ArgTableRow>
<ArgTableRow arg="default-vlan-id" typ="num" syscap="oldswitch">为端口上所有不带标签的入站流量添加带有指定 VLAN ID 的 VLAN 标签。与 `vlan-header=always-strip` 配合使用，可将端口配置为接入端口。对于混合端口，`default-vlan-id` 用于为不带标签的流量添加标签。如果两个端口具有相同的 `default-vlan-id`，则不会添加 VLAN 标签，因为交换芯片假定流量在接入端口之间转发。取值：`auto` 或 0..4095。默认值：`auto`。</ArgTableRow>
<ArgTableRow arg="mirror-ingress" typ="bool" syscap="switch-mirror-prestera">是否将入口数据包的副本发送到镜像目标：在 `/interface/ethernet/switch` 中为 `mirror-target`，或在 88E6393X、88E6191X 和 88E6190 交换芯片上为 `mirror-ingress-target`。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="mirror-egress" typ="bool" syscap="switch-mirror-prestera">是否将出口数据包的副本发送到镜像目标：在 `/interface/ethernet/switch` 中为 `mirror-target`，或在 88E6393X、88E6191X 和 88E6190 交换芯片上为 `mirror-egress-target`。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="mirror-ingress-target" typ="enum (none) { none:0 }" syscap="switch-mv88e6xxx">选择单个镜像入口目标端口。来自 `mirror-ingress` 的镜像数据包将发送到所选端口。仅适用于 88E6393X、88E6191X 和 88E6190 交换芯片。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="ingress-rate" typ="num" syscap="oldswitch">限制端口上接收的（入口）流量，单位为比特每秒（例如 `10M`）。超出限制的流量会被丢弃，这可能导致 TCP 无法达到设定的速率。在 QCA8337、Atheros8327、Atheros8316、Atheros8227 和 Atheros7240 交换芯片上，请改用 `/interface/ethernet` 中的 `bandwidth` 属性。</ArgTableRow>
<ArgTableRow arg="egress-rate" typ="num" syscap="oldswitch">限制端口上传输的（出方向）流量，单位为比特每秒（例如 `5M`）。整形器会将超出限制的数据包排队而不是丢弃，并在队列满时丢弃数据包。在 98DX224S、98DX226S、98DX2528 和 98DX3236 交换芯片上，该限制在速率为 10 Gbps 但实际链路速率为 10 Mbps、100 Mbps、1 Gbps、2.5 Gbps 或 5 Gbps 的端口上无法正常工作。在 QCA8337、Atheros8327、Atheros8316、Atheros8227 和 Atheros7240 交换芯片上，请改用 `/interface/ethernet` 中的 `bandwidth` 属性。</ArgTableRow>
<ArgTableRow arg="storm-rate" typ="num" syscap="crs_prestera">流量风暴控制：将通过 `limit-broadcasts`、`limit-unknown-multicasts` 和 `limit-unknown-unicasts` 选定的入方向流量类型限制为链路速率的此百分比。例如，在 1 Gbps 链路上设置 `storm-rate=10` 可允许 100 Mbps 的该类流量。在 98DX224S、98DX226S、98DX2528 和 98DX3236 交换芯片上，该限制在速率为 10 Gbps 但实际链路速率为 10 Mbps、100 Mbps、1 Gbps、2.5 Gbps 或 5 Gbps 的端口上无法正常工作。范围：0..100。默认值：`100`。</ArgTableRow>
<ArgTableRow arg="limit-unknown-unicasts" typ="bool" syscap="crs_prestera">`storm-rate` 是否限制端口上的未知单播流量：即目的 MAC 地址在交换机中无主机表项的帧。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="limit-unknown-multicasts" typ="bool" syscap="crs_prestera">`storm-rate` 是否限制端口上的未知组播流量：即组在 `/interface/bridge/mdb` 中无表项的组播帧。98DX224S、98DX226S、98DX2528 和 98DX3236 交换芯片无法区分未知组播与其他组播流量，会限制所有组播流量。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="limit-broadcasts" typ="bool" syscap="crs_prestera">`storm-rate` 是否限制端口上的广播流量。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="l3-hw-offloading" typ="bool" syscap="crs_prestera">此端口的第 3 层硬件卸载。设为 `no` 时，仅禁用与该端口之间的硬件路由；该端口仍可参与 FastTrack 连接卸载。需同时在入口端口和出口端口上设置：若仅入口端口设为 `no`，硬件仍可路由这些数据包。详情请参阅 [L3 硬件卸载](../../../../bridging-and-switching/l3-hardware-offloading.md)。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">交换机端口的名称。</ArgTableRow>
<ArgTableRow arg="switch" typ="enum">端口所属的交换机芯片。</ArgTableRow>
<ArgTableRow arg="driver-rx-byte" typ="multi { counter: num
 }">设备 CPU 接收的总字节数。</ArgTableRow>
<ArgTableRow arg="driver-rx-packet" typ="multi { counter: num
 }">设备 CPU 接收的总数据包数。</ArgTableRow>
<ArgTableRow arg="driver-tx-byte" typ="multi { counter: num
 }">设备 CPU 发送的总字节数。</ArgTableRow>
<ArgTableRow arg="driver-tx-packet" typ="multi { counter: num
 }">设备 CPU 发送的总数据包数。</ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="multi { counter: num
 }">接收字节总数。</ArgTableRow>
<ArgTableRow arg="rx-packet" typ="multi { counter: num
 }">接收数据包的总数。</ArgTableRow>
<ArgTableRow arg="rx-too-short" typ="multi { counter: num
 }">接收到的短于最小 64 字节的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-64" typ="multi { counter: num
 }">接收到的 64 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-65-127" typ="multi { counter: num
 }">接收到的 65 至 127 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-128-255" typ="multi { counter: num
 }">接收的 128 至 255 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-256-511" typ="multi { counter: num
 }">接收的 256 至 511 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-512-1023" typ="multi { counter: num
 }">接收的 512 至 1023 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-1024-1518" typ="multi { counter: num
 }">接收的 1024 至 1518 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-1519-max" typ="multi { counter: num
 }">接收到的 1519 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-too-long" typ="multi { counter: num
 }">接收到的超过网络设备支持的最大帧大小的帧总数，请参阅 `/interface` 中的 `max-l2mtu`。</ArgTableRow>
<ArgTableRow arg="rx-broadcast" typ="multi { counter: num
 }">接收到的广播帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-pause" typ="multi { counter: num
 }">接收到的暂停帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-multicast" typ="multi { counter: num
 }">接收到的组播帧总数。</ArgTableRow>
<ArgTableRow arg="rx-fcs-error" typ="multi { counter: num
 }">接收到的校验和错误的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-align-error" typ="multi { counter: num
 }">接收到的对齐错误事件总数：位未按八位组边界对齐的帧。</ArgTableRow>
<ArgTableRow arg="rx-fragment" typ="multi { counter: num
 }">接收到的分片帧总数（与 IP 分片无关）。</ArgTableRow>
<ArgTableRow arg="rx-overflow" typ="multi { counter: num
 }">接收到的溢出帧总数，当设备资源不足以接收帧时可能导致该情况。</ArgTableRow>
<ArgTableRow arg="rx-control" typ="multi { counter: num
 }">接收到的控制帧或暂停帧总数。</ArgTableRow>
<ArgTableRow arg="rx-unknown-op" typ="multi { counter: num
 }">接收到的以太网协议未知的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-length-error" typ="multi { counter: num
 }">接收到的帧长度错误的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-code-error" typ="multi { counter: num
 }">接收到的代码错误帧总数。</ArgTableRow>
<ArgTableRow arg="rx-carrier-error" typ="multi { counter: num
 }">接收到的载波侦听错误帧总数。</ArgTableRow>
<ArgTableRow arg="rx-jabber" typ="multi { counter: num
 }">接收到的 jabber 帧总数：即发送长度超过最大帧长的帧。</ArgTableRow>
<ArgTableRow arg="rx-drop" typ="multi { counter: num
 }">被丢弃的接收数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-ip-header-checksum-error" typ="multi { counter: num
 }">接收到的 IP 报头校验和错误帧总数。</ArgTableRow>
<ArgTableRow arg="rx-tcp-checksum-error" typ="multi { counter: num
 }">接收到的带有 TCP 首部校验和错误的数据帧总数。</ArgTableRow>
<ArgTableRow arg="rx-udp-checksum-error" typ="multi { counter: num
 }">接收到的带有 UDP 首部校验和错误的数据帧总数。</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="multi { counter: num
 }">发送的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-packet" typ="multi { counter: num
 }">已传输数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-too-short" typ="multi { counter: num
 }">发送的长度小于最小 64 字节的数据帧总数。</ArgTableRow>
<ArgTableRow arg="tx-64" typ="multi { counter: num
 }">发送的 64 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-65-127" typ="multi { counter: num
 }">发送的 65 到 127 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-128-255" typ="multi { counter: num
 }">发送的 128 到 255 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-256-511" typ="multi { counter: num
 }">发送的 256 到 511 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-512-1023" typ="multi { counter: num
 }">发送的 512 至 1023 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-1024-1518" typ="multi { counter: num
 }">发送的 1024 至 1518 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-1519-max" typ="multi { counter: num
 }">发送的 1519 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-too-long" typ="multi { counter: num
 }">发送的超过最大帧大小的帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-broadcast" typ="multi { counter: num
 }">传输的广播帧总数。</ArgTableRow>
<ArgTableRow arg="tx-pause" typ="multi { counter: num
 }">传输的暂停帧总数。</ArgTableRow>
<ArgTableRow arg="tx-multicast" typ="multi { counter: num
 }">传输的多播帧总数。</ArgTableRow>
<ArgTableRow arg="tx-underrun" typ="multi { counter: num
 }">欠载帧总数，当设备资源不足以传输帧时可能出现。</ArgTableRow>
<ArgTableRow arg="tx-collision" typ="multi { counter: num
 }">发生冲突的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-excessive-collision" typ="multi { counter: num
 }">发生多次冲突且始终未能成功传输的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-multiple-collision" typ="multi { counter: num
 }">发生多次冲突后成功发送的帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-single-collision" typ="multi { counter: num
 }">仅发生一次冲突、随后成功发送的已发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-excessive-deferred" typ="multi { counter: num
 }">因介质繁忙而被延迟过长时间的发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-deferred" typ="multi { counter: num
 }">因介质繁忙而在首次传输尝试时被延迟的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-late-collision" typ="multi { counter: num
 }">在传输已进行一半后发生冲突的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-total-collision" typ="multi { counter: num
 }">碰撞总数。</ArgTableRow>
<ArgTableRow arg="tx-pause-honored" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop" typ="multi { counter: num
 }">因输出队列已满而被丢弃的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-jabber" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-fcs-error" typ="multi { counter: num
 }">校验和错误的已发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-control" typ="multi { counter: num
 }">已发送的控制帧或暂停帧总数。</ArgTableRow>
<ArgTableRow arg="tx-fragment" typ="multi { counter: num
 }">已发送的分片帧总数（与 IP 分片无关）。</ArgTableRow>
<ArgTableRow arg="tx-carrier-sense-error" typ="multi { counter: num
 }">载波侦听错误的已发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-64" typ="multi { counter: num
 }">发送和接收的 64 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-65-127" typ="multi { counter: num
 }">发送和接收的 65 至 127 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-128-255" typ="multi { counter: num
 }">发送和接收的 128 至 255 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-256-511" typ="multi { counter: num
 }">发送和接收的 256 至 511 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-512-1023" typ="multi { counter: num
 }">发送和接收的 512 至 1023 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-1024-1518" typ="multi { counter: num
 }">发送和接收的 1024 至 1518 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-1519-max" typ="multi { counter: num
 }">发送和接收的 1519 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom0-drop-packet" typ="multi { counter: num
 }">由 `queue-custom-drop-counter0-includes` 选定的丢弃数据包计数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom0-drop-byte" typ="multi { counter: num
 }">由 `queue-custom-drop-counter0-includes` 选定的丢弃字节计数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom1-drop-packet" typ="multi { counter: num
 }">由 `queue-custom-drop-counter1-includes` 选定的丢弃数据包计数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom1-drop-byte" typ="multi { counter: num
 }">由 `queue-custom-drop-counter1-includes` 选定的丢弃字节计数。</ArgTableRow>
<ArgTableRow arg="policy-drop-packet" typ="multi { counter: num
 }">丢弃数据包的数量，通过 `policy-drop-counter-includes` 选择。</ArgTableRow>
<ArgTableRow arg="custom-drop-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="current-learned" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="not-learned" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-unicast" typ="multi { counter: num
 }">接收的单播帧总数。</ArgTableRow>
<ArgTableRow arg="tx-unicast" typ="multi { counter: num
 }">发送的单播帧总数。</ArgTableRow>
<ArgTableRow arg="rx-error-events" typ="multi { counter: num
 }">接收到的带有活动错误事件的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-1024-max" typ="multi { counter: num
 }">发送和接收的 1024 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-1024-max" typ="multi { counter: num
 }">接收到的 1024 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-1024-max" typ="multi { counter: num
 }">传输的 1024 字节及以上帧的总数。</ArgTableRow>
<ArgTableRow arg="rs-fec-codewords" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rs-fec-corrected" typ="multi { counter: num
 }">RS-FEC 已纠正码字的总数。仅在使用 `fec91` 时可用。</ArgTableRow>
<ArgTableRow arg="rs-fec-uncorrected" typ="multi { counter: num
 }">RS-FEC 未纠正码字的总数。仅在使用 `fec91` 时可用。</ArgTableRow>
<ArgTableRow arg="rs-fec-symbol-error" typ="multi { counter: num
 }">RS-FEC 符号错误的总数。仅在使用 `fec91` 时可用。</ArgTableRow>
<ArgTableRow arg="fc-fec-rx-block" typ="multi { counter: num
 }">FC-FEC 接收块总数。仅适用于 `fec74`。</ArgTableRow>
<ArgTableRow arg="fc-fec-block-corrected" typ="multi { counter: num
 }">FC-FEC 已纠正块总数。仅适用于 `fec74`。</ArgTableRow>
<ArgTableRow arg="fc-fec-block-uncorrected" typ="multi { counter: num
 }">FC-FEC 未纠正块总数。仅适用于 `fec74`。</ArgTableRow>
<ArgTableRow arg="tx-queue0-packet" typ="multi { counter: num
 }">队列 0 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue0-byte" typ="multi { counter: num
 }">队列 0 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue1-packet" typ="multi { counter: num
 }">队列 1 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue1-byte" typ="multi { counter: num
 }">队列 1 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue2-packet" typ="multi { counter: num
 }">队列 2 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue2-byte" typ="multi { counter: num
 }">队列 2 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue3-packet" typ="multi { counter: num
 }">队列 3 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue3-byte" typ="multi { counter: num
 }">队列 3 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue4-packet" typ="multi { counter: num
 }">队列 4 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue4-byte" typ="multi { counter: num
 }">队列 4 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue5-packet" typ="multi { counter: num
 }">队列 5 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue5-byte" typ="multi { counter: num
 }">队列 5 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue6-packet" typ="multi { counter: num
 }">队列 6 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue6-byte" typ="multi { counter: num
 }">队列 6 上传输的总字节数。</ArgTableRow>
<ArgTableRow arg="tx-queue7-packet" typ="multi { counter: num
 }">队列 7 上传输的总帧数。</ArgTableRow>
<ArgTableRow arg="tx-queue7-byte" typ="multi { counter: num
 }">队列 7 上传输的总字节数。</ArgTableRow>
<ArgTableRow arg="tx-drop-packet" typ="multi { counter: num
 }">传输过程中丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-byte" typ="multi { counter: num
 }">传输过程中丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-packet" typ="multi { counter: num
 }">发送队列 0 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-byte" typ="multi { counter: num
 }">发送队列 0 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-packet" typ="multi { counter: num
 }">发送队列 1 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-byte" typ="multi { counter: num
 }">发送队列 1 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-packet" typ="multi { counter: num
 }">发送队列 2 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-byte" typ="multi { counter: num
 }">发送队列 2 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-packet" typ="multi { counter: num
 }">发送队列 3 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-byte" typ="multi { counter: num
 }">发送队列 3 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-packet" typ="multi { counter: num
 }">发送队列 4 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-byte" typ="multi { counter: num
 }">发送队列 4 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-packet" typ="multi { counter: num
 }">发送队列 5 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-byte" typ="multi { counter: num
 }">发送队列 5 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-packet" typ="multi { counter: num
 }">发送队列 6 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-byte" typ="multi { counter: num
 }">发送队列 6 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-packet" typ="multi { counter: num
 }">发送队列 7 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-byte" typ="multi { counter: num
 }">发送队列 7 上丢弃的字节总数。</ArgTableRow>
</ArgTable>
