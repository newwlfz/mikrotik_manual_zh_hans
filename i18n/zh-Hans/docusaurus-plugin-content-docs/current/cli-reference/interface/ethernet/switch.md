---
sidebar_key: "cli-reference/interface/ethernet/switch"
title: "switch"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch 
**Conditions:** !smips
**系统能力：** musicswitch
**类型：** Settings Directory

CRS1xx 和 2xx 系列交换机的全局参数。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">交换机的名称。</ArgTableRow>
<ArgTableRow arg="bridge-type" typ="enum (customer-vid-used-as-lookup-vid | service-vid-used-as-lookup-vid) { customer-vid-used-as-lookup-vid:0, service-vid-used-as-lookup-vid:1 }">定义将哪个 VLAN 标签用作 Lookup-VID。Lookup-VID 是所有基于 VLAN 的查找所使用的 VLAN 键。</ArgTableRow>
<ArgTableRow arg="drop-if-no-vlan-assignment-on-ports" typ="multi { array-id }">如果未应用基于 MAC 或基于协议的 VLAN 分配，也未应用 Ingress VLAN Translation，则这些端口会丢弃帧。</ArgTableRow>
<ArgTableRow arg="drop-if-invalid-or-src-port-not-member-of-vlan-on-ports" typ="multi { array-id, port: enum
 }">会丢弃无效帧以及其他端口 VLAN ID 帧的端口。</ArgTableRow>
<ArgTableRow arg="unknown-vlan-lookup-mode" typ="enum (ivl | svl)">
带有无效 VLAN 的数据包的查找和学习模式。
 - `ivl` - 使用独立 VLAN 学习，
 - `svl` - 使用共享 VLAN 学习。
</ArgTableRow>
<ArgTableRow arg="forward-unknown-vlan" typ="bool">是否允许转发不属于 VLAN 表的 VLAN。</ArgTableRow>
<ArgTableRow arg="use-svid-in-one2one-vlan-lookup" typ="bool">是否使用服务 VLAN ID 进行 1:1 VLAN 交换查找。</ArgTableRow>
<ArgTableRow arg="use-cvid-in-one2one-vlan-lookup" typ="bool">是否使用客户 VLAN ID 进行 1:1 VLAN 交换查找。</ArgTableRow>
<ArgTableRow arg="mac-level-isolation" typ="bool">全局启用或禁用 MAC 级隔离。启用后，交换机将检查单播转发表中的源和目的 MAC 地址条目及其 `isolation-profile`。默认情况下，交换机会学习 MAC 地址并将其放入 `promiscuous` 隔离配置文件。创建静态单播条目时，可以使用其他隔离配置文件。如果源或目的 MAC 地址属于 `promiscuous` 隔离配置文件，则转发数据包。如果源和目的 MAC 地址都属于同一个 `community1` 或 `community2` 隔离配置文件，则转发数据包。当源和目的 MAC 地址的隔离配置文件为 `isolated`，或者源和目的 MAC 地址的隔离配置文件来自不同社区（例如，源 MAC 地址为 `community1`，目的 MAC 地址为 `community2`）时，丢弃数据包。全局禁用 MAC 级隔离时，将绕过隔离。</ArgTableRow>
<ArgTableRow arg="multicast-lookup-mode" typ="enum (dst-mac-and-vid-always | dst-ip-and-vid-for-ipv4) { dst-mac-and-vid-always:0, dst-ip-and-vid-for-ipv4:1 }">
IPv4 组播桥接的查找模式。
- `dst-mac-and-vid-always` - 对于所有数据包类型，查找键为目的 MAC 和 VLAN ID。
- `dst-ip-and-vid-for-ipv4` - 对于 IPv4 数据包，查找键为目的 IP 和 VLAN ID。
</ArgTableRow>
<ArgTableRow arg="override-existing-when-ufdb-full" typ="bool">当 UFDB 已满时，启用或禁用覆盖老化值最低的现有条目。</ArgTableRow>
<ArgTableRow arg="unicast-fdb-timeout" typ="time">单播 FDB 条目的超时时间。</ArgTableRow>
<ArgTableRow arg="ingress-mirror0" typ="composite { port-or-trunk: alt { port: enum (none) { none:0xffffffff }
, trunk: enum
 }
, packet-format: [ enum (unmodified | analyzer-configured) { unmodified:0, analyzer-configured:1 }]
 }">
第一个入口镜像分析端口或 trunk 以及镜像格式。
 - `analyzer-configured` - 数据包与发往目的地的数据包相同，VLAN 格式根据分析端口的 VLAN 配置进行修改。
 - `unmodified` - 在不改变原始入站数据包格式的情况下对流量进行镜像，但服务 VLAN 标签会在边缘端口处被剥离。
</ArgTableRow>
<ArgTableRow arg="ingress-mirror1" typ="composite { port-or-trunk: alt { port: enum (none) { none:0xffffffff }
, trunk: enum
 }
, packet-format: [ enum (unmodified | analyzer-configured) { unmodified:0, analyzer-configured:1 }]
 }">
第二个入口镜像分析端口或 trunk 以及镜像格式。
 - `analyzer-configured` - 数据包与发往目的地的数据包相同，VLAN 格式根据分析端口的 VLAN 配置进行修改。
 - `unmodified` - 在不改变原始入站数据包格式的情况下对流量进行镜像，但服务 VLAN 标签会在边缘端口处被剥离。
</ArgTableRow>
<ArgTableRow arg="ingress-mirror-ratio" typ="enum (1/1 | 1/2 | 1/4 | 1/8 | 1/16 | 1/32 | 1/64 | 1/128 | 1/256 | 1/512 | 1/1024 | 1/2048 | 1/4096 | 1/8192 | 1/16384 | 1/32768)">入口镜像数据包占所有数据包的比例。</ArgTableRow>
<ArgTableRow arg="egress-mirror0" typ="composite { port-or-trunk: alt { port: enum (none) { none:0xffffffff }
, trunk: enum
 }
, packet-format: [ enum (modified | analyzer-configured | original) { modified:0, analyzer-configured:1, original:2 }]
 }">
第一个出口镜像分析端口或 trunk 以及镜像格式。
 - `analyzer-configured` - 数据包与发往目的地的数据包相同，VLAN 格式根据分析端口的 VLAN 配置进行修改。
 - `modified` - 数据包与发往目的地的数据包相同，VLAN 格式根据出口端口的 VLAN 配置进行修改。
 - `original` - 在不改变原始入站数据包格式的情况下对流量进行镜像，但服务 VLAN 标签会在边缘端口处被剥离。
</ArgTableRow>
<ArgTableRow arg="egress-mirror1" typ="composite { port-or-trunk: alt { port: enum (none) { none:0xffffffff }
, trunk: enum
 }
, packet-format: [ enum (modified | analyzer-configured | original) { modified:0, analyzer-configured:1, original:2 }]
 }">
第二个出口镜像分析器端口或中继，以及镜像格式。
 - `analyzer-configured` - 数据包与发往目的地的数据包相同，VLAN 格式根据分析器端口的 VLAN 配置进行修改。
 - `modified` - 数据包与发往目的地的数据包相同，VLAN 格式根据出口端口的 VLAN 配置进行修改。
 - `original` - 流量按原始入站数据包格式镜像，不对其做任何更改，但在边缘端口剥离服务 VLAN 标签。
</ArgTableRow>
<ArgTableRow arg="egress-mirror-ratio" typ="enum (1/1 | 1/2 | 1/4 | 1/8 | 1/16 | 1/32 | 1/64 | 1/128 | 1/256 | 1/512 | 1/1024 | 1/2048 | 1/4096 | 1/8192 | 1/16384 | 1/32768)">出口镜像数据包占所有数据包的比例。</ArgTableRow>
<ArgTableRow arg="fdb-uses" typ="enum (mirror0 | mirror1) { mirror0:0, mirror1:1 }">用于基于 FDB 的镜像的分析器端口。</ArgTableRow>
<ArgTableRow arg="vlan-uses" typ="enum (mirror0 | mirror1) { mirror0:0, mirror1:1 }">用于基于 VLAN 的镜像的分析器端口。</ArgTableRow>
<ArgTableRow arg="mirror-egress-if-ingress-mirrored" typ="bool">当数据包同时应用入口和出口镜像时，如果禁用此设置，则仅对该数据包执行入口镜像。如果启用，则应用两种镜像类型。</ArgTableRow>
<ArgTableRow arg="mirror-tx-on-mirror-port" typ="bool"></ArgTableRow>
<ArgTableRow arg="mirrored-packet-qos-priority" typ="num">镜像数据包中重新标记的优先级。</ArgTableRow>
<ArgTableRow arg="mirrored-packet-drop-precedence" typ="enum (green | yellow | red | drop)">镜像数据包中重新标记的丢弃优先级。此 QoS 属性用于镜像数据包的入队或丢弃。</ArgTableRow>
<ArgTableRow arg="bypass-vlan-ingress-filter-for" typ="ubit (eapol, ripv1, dhcpv4, dhcpv6, igmp, mld, arp, nd, pppoe-discovery)">从入口 VLAN 过滤中排除的协议。如果这些协议具有无效的 VLAN，则不会被丢弃。（arp、dhcpv4、dhcpv6、eapol、igmp、mld、nd、pppoe-discovery、ripv1）。</ArgTableRow>
<ArgTableRow arg="bypass-ingress-port-policing-for" typ="ubit (eapol, ripv1, dhcpv4, dhcpv6, igmp, mld, arp, nd, pppoe-discovery)">从入口端口监管中排除的协议（arp、dhcpv4、dhcpv6、eapol、igmp、mld、nd、pppoe-discovery、ripv1）。</ArgTableRow>
<ArgTableRow arg="bypass-l2-security-check-filter-for" typ="ubit (eapol, ripv1, dhcpv4, dhcpv6, igmp, mld, arp, nd, pppoe-discovery)">从策略规则安全检查中排除的协议（arp、dhcpv4、dhcpv6、eapol、igmp、mld、nd、pppoe-discovery、ripv1）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="enum"></ArgTableRow>
</ArgTable>

## interface/ethernet/switch 
**系统能力：** rbswitch
**类型：** Directory

设备的交换芯片，每个芯片一个条目，包含镜像和三层硬件卸载设置。芯片具有哪些属性取决于其型号，请参阅 [交换芯片功能](/docs/bridging-and-switching/switch-chip-features) 和 [Marvell Prestera 交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">交换芯片的名称，例如 `switch1`。其他交换菜单通过该名称引用芯片（`switch=switch1`）。</ArgTableRow>
<ArgTableRow arg="mirror-source" typ="iface_enum { none:0 }" syscap="switch-mirror1">选择单个镜像源端口。入站和出站流量将发送到 `mirror-target` 端口。`mirror-target` 端口必须属于同一交换机。Marvell Prestera 交换芯片没有此属性：请在 `/interface/ethernet/switch/port` 中使用 `mirror-ingress` 和 `mirror-egress` 选择源端口。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="mirror-target" typ="iface_enum { none:0, cpu:0xffffffff }" syscap="switch-mirror-prestera">
选择单个镜像目标端口。来自 [`mirror-egress`](/docs/cli-reference/interface/ethernet/docs/cli-reference/interface/ethernet/switch/port#mirror-egress)、[`mirror-ingress`](/docs/cli-reference/interface/ethernet/docs/cli-reference/interface/ethernet/switch/port#mirror-ingress)、`mirror-source` 和 [`mirror`](/docs/cli-reference/interface/ethernet/switch/rule#mirror) 的镜像数据包将发送到所选端口。
- `none`（默认）- 不发送镜像数据包。
- `cpu` - 将镜像数据包发送到交换芯片的 CPU 端口。
- 端口名称 - 从此端口发出镜像数据包。该端口必须属于同一交换芯片。它可以是独立端口，也可以是同时承载其他流量的网桥端口。
</ArgTableRow>
<ArgTableRow arg="mirror-egress-target" typ="enum (none) { none:0 }" syscap="switch-mv88e6xxx">选择单个镜像出站目标端口。来自 `mirror-egress`（请参阅端口菜单中的该属性）的镜像数据包将发送到所选端口。仅适用于 88E6393X、88E6191X 和 88E6190 交换芯片。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="rspan" typ="bool" syscap="switch-mirror-prestera">在 `mirror-target` 上启用远程交换机端口分析器（RSPAN）功能。标记为入口或出口镜像的流量通过指定的远程分析器 VLAN 传输 - `rspan-egress-vlan-id` 和 `rspan-ingress-vlan-id`。镜像数据包离开 `mirror-target` 时带有该 VLAN ID 的 VLAN 标签。默认：`no`。</ArgTableRow>
<ArgTableRow arg="rspan-ingress-vlan-id" typ="num" syscap="switch-mirror-prestera">选择标记入口流量的 VLAN ID。仅在启用 `rspan` 时适用。范围：1..4095。默认：`1`。</ArgTableRow>
<ArgTableRow arg="rspan-egress-vlan-id" typ="num" syscap="switch-mirror-prestera">选择标记出口流量的 VLAN ID。仅在启用 `rspan` 时适用。范围：1..4095。默认：`1`。</ArgTableRow>
<ArgTableRow arg="switch-all-ports" typ="bool">
更改 ether1 交换机分组，仅适用于 RB450G、RB435G 和 RB850Gx2 设备。
- `yes`（默认）- ether1 是交换机的一部分，支持交换机分组和所有其他高级 Atheros8316 和 Atheros8327 功能，包括扩展统计信息（`/interface/ethernet/print stats`）。
- `no` - ether1 不是交换机的一部分。它作为独立的以太网端口工作，在网桥和路由模式下到其他端口具有更高的吞吐量，但此端口不支持交换。
</ArgTableRow>
<ArgTableRow arg="cpu-flow-control" typ="bool" syscap="switch-mv88e6xxx">禁用或启用 CPU 流量控制功能。交换机芯片会在链路容量超出时发送 Pause Frames，确保 CPU 端口不发生拥塞。如果没有此功能，对路由或管理至关重要的数据包可能会被丢弃。可在 QCA8337、Atheros8227、Atheros8327、Atheros7240、Atheros8316、88E6191X 和 88E6393X 交换机芯片上禁用；其他交换机芯片始终使用该功能。默认：`yes`。</ArgTableRow>
<ArgTableRow arg="l3-hw-offloading" typ="bool" syscap="crs_prestera">在交换芯片上启用三层硬件卸载（硬件路由）。设为 `no` 时，所有数据包均由 CPU 路由。两个端口之间的硬件路由还需要在两个交换端口上设置 `l3-hw-offloading=yes`。请参阅[三层硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading)。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="qos-hw-offloading" typ="bool" deprecated="1" syscap="crs_prestera">服务质量硬件卸载。已弃用，在受支持的交换机芯片上始终启用。保留该值是为了向后兼容。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="enum">交换机芯片的型号，例如 `Marvell-98DX3236` 或 `Atheros-8327`。</ArgTableRow>
<ArgTableRow arg="driver-rx-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="driver-rx-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="driver-tx-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="driver-tx-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-too-short" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-64" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-65-127" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-128-255" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-256-511" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-512-1023" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-1024-1518" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-1519-max" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-too-long" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-broadcast" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-pause" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-multicast" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-fcs-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-align-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-fragment" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-overflow" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-control" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-unknown-op" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-length-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-code-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-carrier-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-jabber" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-drop" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-ip-header-checksum-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-tcp-checksum-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-udp-checksum-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-too-short" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-64" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-65-127" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-128-255" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-256-511" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-512-1023" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-1024-1518" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-1519-max" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-too-long" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-broadcast" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-pause" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-multicast" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-underrun" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-collision" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-excessive-collision" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-multiple-collision" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-single-collision" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-excessive-deferred" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-deferred" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-late-collision" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-total-collision" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-pause-honored" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-jabber" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-fcs-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-control" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-fragment" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-carrier-sense-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-rx-64" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-rx-65-127" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-rx-128-255" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-rx-256-511" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-rx-512-1023" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-rx-1024-1518" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-rx-1519-max" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue-custom0-drop-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue-custom0-drop-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue-custom1-drop-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue-custom1-drop-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="policy-drop-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="custom-drop-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="current-learned" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="not-learned" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-unicast" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-unicast" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-error-events" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-rx-1024-max" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-1024-max" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-1024-max" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rs-fec-codewords" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rs-fec-corrected" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rs-fec-uncorrected" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rs-fec-symbol-error" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="fc-fec-rx-block" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="fc-fec-block-corrected" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="fc-fec-block-uncorrected" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue0-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue0-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue1-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue1-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue2-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue2-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue3-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue3-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue4-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue4-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue5-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue5-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue6-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue6-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue7-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-queue7-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-byte" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-byte" typ="multi { counter: num
 }"></ArgTableRow>
</ArgTable>
