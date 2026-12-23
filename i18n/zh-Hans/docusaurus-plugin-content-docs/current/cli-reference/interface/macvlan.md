---
sidebar_key: "cli-reference/interface/macvlan"
sidebar_position: 20
title: "macvlan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/macvlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/macvlan 
**类型：** Directory

[MACVLAN](/docs/cli-reference/interface/macvlan) 接口在父接口上添加具有独立 MAC 地址的虚拟接口。多个 MACVLAN 接口可以共用同一个父接口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">接口的 MAC 地址。未设置时，RouterOS 会生成一个地址并将其保存在配置中，因此重启后该地址保持不变。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">三层最大传输单元。默认值：`1500`。该值不能高于父接口的 MTU；如果父接口的 MTU 较低，请在创建接口时设置 `mtu`。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">父接口。可使用任何具有 MAC 地址的接口，包括以太网接口、VLAN 接口或 bond 接口。不能使用处于活动状态的网桥端口：此时创建会失败并提示 `failed to create device`，且日志会报告父接口忙。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (private | bridge) { private:1, bridge:4 }">控制同一父接口上的 MACVLAN 接口之间的通信。`bridge`：接口之间可以通信（默认）。`private`：接口之间不能通信；只要任一接口设置为 `private`，它们之间的通信就会停止。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">[地址解析协议](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together)模式。`disabled`：接口不使用 ARP。`enabled`：接口使用 ARP（默认）。`proxy-arp`：路由器代表其他接口应答 ARP 请求。`local-proxy-arp`：路由器在同一接口上应答。`reply-only`：接口仅对 IP/ARP 表中的静态条目进行应答，不学习动态条目。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">在未从该地址收到数据包后，ARP 记录的保留时长。`auto` 使用 `/ip/settings` 中的值，默认为 30s。默认值：`auto`。</ArgTableRow>
<ArgTableRow arg="arp-accept" typ="bool">是否接受来自尚未存在于 ARP 表中的设备的免费 ARP（GARP）帧。`no`：不创建新条目；`yes`：创建新条目。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="loop-protect" typ="enum (default | off | on) { default:0, off:1, on:2 }">启用或禁用接口上的 [Loop Protect](/docs/bridging-and-switching/user-guides/loop-protect)。`default` 等同于 `off`。默认：`default`。</ArgTableRow>
<ArgTableRow arg="loop-protect-send-interval" typ="time">接口上发送 Loop Protect 数据包的频率。默认：`5s`。</ArgTableRow>
<ArgTableRow arg="loop-protect-disable-time" typ="time">检测到环路时接口被禁用的时长。`0` 表示永久禁用接口。默认：`5m`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="l2mtu" typ="num">[二层最大传输单元](/docs/hardware/mtu-in-routeros)。</ArgTableRow>
<ArgTableRow arg="loop-protect-status" typ="enum (off | on | disabled) { off:1, on:2, disabled:3 }">
接口的 Loop Protect 状态。
- `on` - Loop Protect 已启用：接口发送并监听 Loop Protect 数据包。
- `off` - Loop Protect 已禁用。
- `disabled` - Loop Protect 已启用，且接口已收到 Loop Protect 数据包并禁用自身以防止环路。
</ArgTableRow>
</ArgTable>
