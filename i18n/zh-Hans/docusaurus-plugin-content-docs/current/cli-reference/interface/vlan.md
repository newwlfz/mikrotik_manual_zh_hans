---
sidebar_key: "cli-reference/interface/vlan"
sidebar_position: 36
title: "vlan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/vlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/vlan 
**类型：** Directory

VLAN 接口在父接口上发送和接收 IEEE 802.1Q 标记帧（或在使用 `use-service-tag=yes` 时接收 IEEE 802.1ad 帧）。每个 VLAN 接口在地址、路由和防火墙方面都是独立的接口。有关示例和 Q-in-Q，请参阅 [VLAN](/docs/cli-reference/interface/docs/bridging-and-switching/vlan)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">接口已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口正在运行。VLAN 接口仅在其父接口运行时才会运行。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded">hw-offloaded</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">三层最大传输单元，范围为 68 到 VLAN 接口的 `l2mtu`。设置更大的值会失败并提示 `cannot set mtu bigger than l2mtu`。默认值：1500。</ArgTableRow>
<ArgTableRow arg="forced-mac-address" typ="macAddr">VLAN 接口的静态 MAC 地址。未设置时，接口使用其父接口的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" mandatory="1">标签中携带的 VLAN 标识符，1..4094。同一 VLAN 中的所有设备上必须相同。一个父接口不能有两个具有相同 `vlan-id` 和标签类型的 VLAN 接口（`already have such vlan`），但同一父接口上可以存在 ID 相同的客户标签 VLAN 和服务标签（`use-service-tag=yes`）VLAN。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">
VLAN 所基于的父接口。在一个 VLAN 接口上再创建 VLAN 接口会添加第二个标签（Q-in-Q）。
当父接口是启用了 `vlan-filtering=yes` 的网桥时，RouterOS 会通过一条注释为 `added by vlan on bridge` 的动态 `/interface/bridge/vlan` 条目，将该网桥接口添加为此 VLAN ID 的带标签成员，并在删除 VLAN 接口时一并删除该条目。请使用网桥而非网桥端口作为父接口：在网桥端口上创建的 VLAN 接口会被标记为 `VLAN interface can not be set on slave interface`，请参阅 [二层配置错误](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#vlan-interface-on-a-slave-interface)。
</ArgTableRow>
<ArgTableRow arg="use-service-tag" typ="bool">使用 IEEE 802.1ad 服务标签（EtherType `0x88a8`）代替 IEEE 802.1Q 客户标签（EtherType `0x8100`）。默认值：否。</ArgTableRow>
<ArgTableRow arg="mvrp" typ="bool">指定此 VLAN 是否作为申请者通过多 VLAN 注册协议（MVRP）声明其属性。其主要使用场景是：在以太网接口（例如单臂路由设置）上创建 VLAN，且该接口连接到已启用 [MVRP](/docs/bridging-and-switching#mvrp) 的网桥：网桥会在该端口上注册 VLAN，并添加一条注释为 `added by mvrp` 的动态 VLAN 表项。如果 VLAN 接口已属于启用了 MVRP 的网桥，则启用该选项不会产生任何效果，因为此时由网桥管理 MVRP。该选项不能与 `use-service-tag=yes` 同时启用（`mvrp is not supported on service vlans`）。默认值：no。</ArgTableRow>
<ArgTableRow arg="l3-hw-offloading" typ="bool" syscap="crs_prestera">第 3 层硬件卸载。启用或禁用此 VLAN 接口的 [L3HW](/docs/bridging-and-switching/l3-hardware-offloading)，详情请参阅[按 VLAN 卸载](/docs/bridging-and-switching/l3-hardware-offloading#per-vlan-offloading)。仅适用于支持 L3HW 卸载的设备。默认值：yes。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">
地址解析协议模式。
- `enabled`（默认）- 接口使用 ARP。
- `disabled` - 接口不使用 ARP。
- `proxy-arp` - 路由器在接口上代为应答针对其他接口地址的 ARP 请求。
- `local-proxy-arp` - 路由器在接口上代为应答针对同一接口地址的 ARP 请求。
- `reply-only` - 接口仅应答与静态 ARP 条目匹配的请求，不添加动态条目。

</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">在 ARP 表中，某个 IP 地址在未收到数据包后，其 ARP 记录保留的时长。`auto` 使用 `/ip/settings` 中的 `arp-timeout` 值，该值默认为 30s。默认值：`auto`。</ArgTableRow>
<ArgTableRow arg="arp-accept" typ="bool">是否接受尚未加入 ARP 表的设备发送的免费 ARP（GARP）帧。设为 `no` 时，不会创建新的 ARP 条目；设为 `yes` 时，会创建新的 ARP 条目。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="loop-protect" typ="enum (default | off | on) { default:0, off:1, on:2 }">启用或禁用接口上的 [Loop Protect](/docs/bridging-and-switching/user-guides/loop-protect)。`default` 等同于 `off`。默认：`default`。</ArgTableRow>
<ArgTableRow arg="loop-protect-send-interval" typ="time">接口上发送 Loop Protect 数据包的频率。默认：`5s`。</ArgTableRow>
<ArgTableRow arg="loop-protect-disable-time" typ="time">检测到环路时接口被禁用的时长。`0` 表示永久禁用接口。默认：`5m`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="l2mtu" typ="num">VLAN 接口的二层 MTU：父接口的 `l2mtu` 减去 VLAN 标签的 4 字节。详情请参阅 [RouterOS 中的 MTU](/docs/hardware/mtu-in-routeros)。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">接口的 MAC 地址：父接口的 MAC 地址；若已设置 `forced-mac-address`，则使用该值。</ArgTableRow>
<ArgTableRow arg="loop-protect-status" typ="enum (off | on | disabled) { off:1, on:2, disabled:3 }">
接口的 Loop Protect 状态。
- `on` - Loop Protect 已启用：接口发送并监听 Loop Protect 数据包。
- `off` - Loop Protect 已禁用。
- `disabled` - Loop Protect 已启用，且接口已收到 Loop Protect 数据包并禁用自身以防止环路。
</ArgTableRow>
</ArgTable>
