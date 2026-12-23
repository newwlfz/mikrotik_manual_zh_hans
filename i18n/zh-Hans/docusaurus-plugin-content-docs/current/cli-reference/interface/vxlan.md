---
sidebar_key: "cli-reference/interface/vxlan"
title: "vxlan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/vxlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/vxlan 
**类型：** Directory

创建并配置 Virtual eXtensible Local Area Network (VXLAN) 接口，用于在路由式 IPv4 或 IPv6 底层网络之上构建二层覆盖网络。接口可携带 `comment`。有关转发、配置示例和硬件卸载的信息，请参阅 [VXLAN 指南](/docs/cli-reference/interface/vxlan)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">VXLAN 接口是否已禁用。新接口默认启用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">VXLAN 接口是否正在运行。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded">VXLAN 接口是否在受支持的设备上启用了硬件卸载。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">VXLAN 接口的名称。默认值：`vxlan1`。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">VXLAN 接口的最大传输单元。VXLAN 在 IPv4 上增加 50 字节开销，在 IPv6 上增加 70 字节；每个内部 802.1Q 标签再增加 4 字节。确保封装的以太网帧适合底层 MTU，或减小帧或 VXLAN 的 MTU，以防止分片和数据包丢失。默认：`1500`。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">VXLAN 接口的静态 MAC 地址。如果未设置，RouterOS 会分配一个随机生成的地址，该地址在接口被禁用并重新启用后仍然保留。默认：自动生成。</ArgTableRow>
<ArgTableRow arg="vni" typ="num" mandatory="1">覆盖网段的 VXLAN 网络标识符（VNI）。VNI 值在路由器上的所有 VXLAN 接口中必须唯一。范围：`1..16777215`。</ArgTableRow>
<ArgTableRow arg="group" typ="alt { address: ipAddr
, ipv6-address: ip6Addr
 }">用于在 VTEP 之间转发广播、未知单播和组播（BUM）流量的组播组地址。该属性需要 `interface`。设置 `group` 会将 `vteps-ip-version` 更新为组地址的地址族。底层必须提供 VTEP 之间的组播连接。组播底层会在支持 VXLAN 硬件卸载的设备上禁用硬件卸载。默认：未设置。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">用于组播转发的接口。路由器在该接口上加入组，VXLAN 通过该接口发送外层数据包，无论指向该组的下层路由指向何处。此属性需要配合 `group` 使用。使用组播下层会禁用支持 VXLAN 硬件卸载的设备上的硬件卸载。默认值：未设置。</ArgTableRow>
<ArgTableRow arg="port" typ="num">VTEP 侦听的 UDP 端口，也是发往远程 VTEP 的数据包的目标端口。该属性不固定外层 UDP 源端口。共享同一 UDP 端口的 VXLAN 接口必须使用相同的 `checksum` 设置和 `vtep-vrf`。取值范围：`1..65535`。默认值：`4789`。</ArgTableRow>
<ArgTableRow arg="local-address" typ="address (flags=46)">外层 VXLAN 数据包的本地源地址。若未设置，RouterOS 从下层出口接口中选择地址。设置此属性会将 `vteps-ip-version` 更新为本地地址族。默认值：未设置。</ArgTableRow>
<ArgTableRow arg="dont-fragment" typ="enum (disabled | enabled | auto | inherit) { disabled:0, enabled:1, auto:2, inherit:2 }">
控制外层数据包的分片和“不分片”（DF）标志。
- `disabled` - 清除外层 IPv4 首部中的 DF 标志，并在封装后的数据包超出出接口 MTU 时允许分片。同时允许通过 IPv6 下层进行分片。在支持 VXLAN 硬件卸载的设备上禁用硬件卸载。
- `enabled` - 在外层 IPv4 首部中设置 DF 标志，并丢弃超出出接口 MTU 的数据包。同时阻止通过 IPv6 下层进行分片。
- `auto`（默认）- 在支持硬件卸载的设备上对硬件卸载的 VXLAN 按 `enabled` 方式工作，在无硬件卸载时按 `inherit` 方式工作。
- `inherit` - 将内层 IPv4 DF 标志复制到外层 IPv4 首部。对于内层非 IP 数据包，保持外层 DF 清除并允许分片。对于内层 IPv6 数据包，设置外层 DF 标志。当 DF 生效时丢弃超大数据包。使用 IPv6 下层时，按 `disabled` 方式工作。
默认值：`auto`。
</ArgTableRow>
<ArgTableRow arg="vtep-vrf" typ="enum">本地 VTEP 侦听并发起 underlay 连接所使用的路由表。多播 `group` 和 `interface` 设置不支持 VRF underlay。同一个 UDP `port` 不能用于多个路由表。VXLAN-VRF 卸载仅在运行 switch-marvell 软件包的交换机上受支持；不要根据此软件属性推断其他芯片支持硬件卸载。默认：`main`。</ArgTableRow>
<ArgTableRow arg="vteps-ip-version" typ="enum (ipv4 | ipv6) { ipv4:1, ipv6:2 }">
本地和远程 VTEP 的地址族：
- `ipv4`（默认）- 使用 IPv4 underlay。
- `ipv6` - 使用 IPv6 underlay。IPv6 会在支持 VXLAN 卸载的设备上禁用硬件卸载。
一个 VXLAN 接口一次只使用一个地址族；已配置的、地址族相反的远程 VTEP 条目将被忽略。设置 `local-address` 或多播 `group` 会将该属性更新为对应的地址族。
默认：`ipv4`。
</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">是否允许 Fast Path 处理。分片和泛洪的 VXLAN 数据包会被重定向到慢速路径处理。使用 VRF 的 VXLAN 接口将禁用 Fast Path。默认：`yes`。</ArgTableRow>
<ArgTableRow arg="max-fdb-size" typ="num">VXLAN 转发数据库（FDB）可存储的最大 MAC 地址数。范围：`1..65535`。默认：`4096`。</ArgTableRow>
<ArgTableRow arg="ttl" typ="num">传出外部 IPv4 数据包的生存时间，以及外部 IPv6 数据包的跳数限制。`auto` 对单播底层网络使用 64，对组播底层网络使用 1。当组播底层网络跨越路由器时，请增大该值。取值范围：`0..255`。默认值：`auto`。</ArgTableRow>
<ArgTableRow arg="learning" typ="bool">
是否从接收到的数据包中学习内部源 MAC 地址和远端 VTEP 地址：
- `yes`（默认）- 动态填充 VXLAN 转发数据库。
- `no` - 禁止 VXLAN FDB 学习。设置 `bridge` 时，动态网桥端口也会获得 `learn=no`。
默认值：`yes`。
</ArgTableRow>
<ArgTableRow arg="checksum" typ="bool">
传出外部 VXLAN 数据包的 UDP 校验和处理：
- `no`（默认）- 将外部 UDP 校验和设置为零。同时接受 UDP 校验和为零的 IPv6 VXLAN 数据包。
- `yes` - 为传出的外部数据包计算有效的 UDP 校验和。
共享同一 UDP 端口的 VXLAN 接口必须使用相同的校验和设置。在支持 VXLAN 硬件卸载的设备上，无论此设置如何，卸载的数据包都使用零 UDP 校验和。
默认值：`no`。
</ArgTableRow>
<ArgTableRow arg="rem-csum" typ="enum (none | rx | tx | both) { none:0, rx:1, tx:2, both:3 }">
远程校验和卸载（RCO）模式。RCO 会省略封装数据包的内部校验和，以便外部校验和可由网络驱动程序卸载。RCO 会改变封装协议，因此接收方也必须支持。
- `none`（默认）- 禁用 RCO。
- `rx` - 对接收的数据包启用 RCO。
- `tx` - 对发送的数据包启用 RCO。
- `both` - 对接收和发送的数据包启用 RCO。
RCO 在 Internet-Draft `draft-herbert-vxlan-rco-00` 和 `draft-herbert-remotecsumoffload-00` 中描述。在支持 VXLAN 硬件卸载的设备上，此设置对卸载的数据包无效，并且 RCO 被禁用。
默认值：`none`。
</ArgTableRow>
<ArgTableRow arg="hw" typ="bool">是否允许在支持 VXLAN 卸载的设备上启用硬件卸载。设置为 `no` 可禁用此接口的卸载。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum">RouterOS 将 VXLAN 接口作为动态端口添加到的网桥名称。网桥 VLAN 条目配置带标签和未带标签的 VLAN 成员关系。默认值：未设置。</ArgTableRow>
<ArgTableRow arg="bridge-pvid" typ="num">分配给由 `bridge` 创建的动态网桥端口的端口 VLAN ID。仅当网桥设置 `vlan-filtering=yes` 时此属性才生效；网桥 VLAN 条目控制带标签和未带标签的成员关系。范围：`1..4094`。默认值：`1`。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">
地址解析协议（ARP）模式：
- `disabled` - 不在接口上使用 ARP。
- `enabled`（默认）- 在接口上使用 ARP。
- `proxy-arp` - 代表其他接口应答 ARP 请求。
- `reply-only` - 仅应答与 `/ip/arp` 中静态条目匹配的请求，不创建动态 ARP 条目。通信需要匹配的静态条目。
- `local-proxy-arp` - 在同一接口上代表其他地址应答 ARP 请求。
默认值：`enabled`。
</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">在未收到来自该地址的数据包后，ARP 条目的保留时长。`auto` 使用 `/ip/settings` 中的 `arp-timeout` 值，该值默认为 30s。默认值：`auto`。</ArgTableRow>
<ArgTableRow arg="arp-accept" typ="bool">是否接受免费 ARP 应答，并为 `/ip/arp` 中尚不存在的地址创建新的 ARP 条目。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="loop-protect" typ="enum (default | off | on) { default:0, off:1, on:2 }">启用或禁用接口上的 [Loop Protect](/docs/bridging-and-switching/user-guides/loop-protect)。`default` 等同于 `off`。默认：`default`。</ArgTableRow>
<ArgTableRow arg="loop-protect-send-interval" typ="time">接口上发送 Loop Protect 数据包的频率。默认：`5s`。</ArgTableRow>
<ArgTableRow arg="loop-protect-disable-time" typ="time">检测到环路时接口被禁用的时长。`0` 表示永久禁用接口。默认：`5m`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="l2mtu" typ="num">只读的第 2 层最大传输单元。如果没有关联的多播 `interface`，则该值为 `65535`。当关联接口提供自身的 L2MTU 时，VXLAN 会针对 IPv4 底层网络减去 50 字节，或针对 IPv6 减去 70 字节。如果 `mtu` 不适合关联接口，请减小 `mtu`。</ArgTableRow>
<ArgTableRow arg="loop-protect-status" typ="enum (off | on | disabled) { off:1, on:2, disabled:3 }">
接口的 Loop Protect 状态。
- `on` - Loop Protect 已启用：接口发送并监听 Loop Protect 数据包。
- `off` - Loop Protect 已禁用。
- `disabled` - Loop Protect 已启用，且接口已收到 Loop Protect 数据包并禁用自身以防止环路。
</ArgTableRow>
</ArgTable>
