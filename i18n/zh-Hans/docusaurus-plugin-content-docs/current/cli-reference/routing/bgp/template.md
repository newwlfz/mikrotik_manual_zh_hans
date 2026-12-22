---
sidebar_key: "cli-reference/routing/bgp/template"
sidebar_position: 6
title: "template"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/template
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/bgp/template 
**条件：** !smips
**类型：** 目录

BGP 模板：连接通过其 `templates` 参数继承的参数集。连接菜单包含相同的参数，因此简单配置无需模板。模板发生更改后，使用该模板的会话将重启。请参阅[对等会话](../../../user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">default</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">模板的名称。连接在其 `templates` 参数中引用该模板。内置模板的名称为 `default`。</ArgTableRow>
<ArgTableRow arg="routing-table" typ="enum" unset="1">用于安装路由的路由表名称。覆盖实例参数。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1">BGP 连接所使用的 VRF 名称。默认使用“main”路由表。</ArgTableRow>
<ArgTableRow arg="templates" typ="multi { template: enum
 }" unset="1">用于为具有相同设置的连接组从模板继承参数值的模板名称列表。更改模板会重启使用该模板的会话。</ArgTableRow>
<ArgTableRow arg="as" typ="as" unset="1">32 位 BGP 自治系统号。该值接受 AS-Plain 或 AS-Dot 格式。使用以下格式覆盖实例 ASN 并配置 BGP 联盟：_`confederation_as/as`_。例如，如果 AS 为 34、联盟 AS 为 43，则设置 `as=43/34`。</ArgTableRow>
<ArgTableRow arg="nexthop-choice" typ="enum (default | force-self | propagate)" unset="1">Affect outgoing **NEXT\_HOP** attribute selection. A next hop set in an output filter (`set gw`) is sent on sessions with `propagate`. On an eBGP session with `default`, the router sends its local address whatever the filter set. See [下一跳选择](../../../user-guides/routing-and-networking-protocols/unicast/bgp/nexthop-selection.md).   default - select the next-hop as described in [`RFC 4271`](https://tools.ietf.org/html/rfc4271)   force-self - use the local address of the session as the next-hop   propagate - propagate received next-hop; if the route has a BGP **NEXT\_HOP** attribute, use it as the next-hop; otherwise, fall back to the default case</ArgTableRow>
<ArgTableRow arg="multihop" typ="bool" unset="1">Enable when the remote peer is more than one hop away.This option affects outgoing next-hop selection as described in [`RFC 4271`](https://tools.ietf.org/html/rfc4271) (for eBGP only, excluding iBGP peers local to the confederation). It also affects:Whether to connect to and accept connections from peers that are not on a connected network. Without it, an eBGP connection to such a peer does not start.How the next hops of received routes are resolved: routes from single-hop eBGP peers have target scope 10 (next hop on a connected network), routes from multihop and iBGP peers target scope 30 (next hop also through IGP and static routes). See [下一跳选择](../../../user-guides/routing-and-networking-protocols/unicast/bgp/nexthop-selection.md).iBGP sessions are multihop without this setting.</ArgTableRow>
<ArgTableRow arg="hold-time" typ="alt { special: enum (infinity) { infinity:0 }
, number: time [3 .. 65535]
 }" unset="1">指定与对端协商时要使用的 BGP Hold Time 值。根据 BGP 规范，如果路由器在 **OPEN** 消息的 Hold Time 字段指定的时间段内未收到连续的 **KEEPALIVE** 和/或 **UPDATE** 和/或 **NOTIFICATION** 消息，则关闭到该对端的 BGP 连接。将使用两个对端中较小的 `hold-time` 值（注意，特殊值 0 或 'infinity' 低于任何其他值）*   infinity \- 连接永不过期，且从不发送 keepalive 消息。</ArgTableRow>
<ArgTableRow arg="keepalive-time" typ="time" unset="1">keepalive 消息之间的间隔时间；如果未设置，则默认 keepalive 为 `hold-time` 的 1/3。</ArgTableRow>
<ArgTableRow arg="afi" typ="ubit (ip, ipv6, l2vpn, l2vpn-cisco, vpnv4, vpnv6, evpn)" unset="1">该对等体可交换路由信息的地址族列表。远端对等体必须支持 BGP capabilities 可选参数（通常都支持），才能协商除 IP 以外的其他地址族。未设置时：连接到 IPv4 地址时为 `ip`，在 unnumbered 连接上为 `ipv6`。</ArgTableRow>
<ArgTableRow arg="cisco-vpls-nlri-len-fmt" typ="enum (auto-bits | auto-bytes | bits | bytes)" unset="1">VPLS NLRI 长度格式类型。用于与 Cisco VPLS 兼容。[[阅读更多>>]]</ArgTableRow>
<ArgTableRow arg="output.remove-private-as" typ="bool" unset="1">如果设置该项，则当 BGP **AS-PATH** 属性仅包含私有 AS 号时，会在发出路由更新之前移除该属性。移除过程在应用路由过滤器之前、以及在将本地 AS 号前置到 AS 路径之前进行。</ArgTableRow>
<ArgTableRow arg="output.as-override" typ="bool" unset="1">如果设置，则在向该对等体发送路由更新之前，BGP **AS-PATH** 属性中该远端对等体 AS 号的所有实例都会替换为本地 AS 号。该操作在路由过滤器和 prepend 之前执行。</ArgTableRow>
<ArgTableRow arg="use-bfd" typ="bool" unset="1">是否使用 BFD 协议以更快地检测连接状态。</ArgTableRow>
<ArgTableRow arg="save-to" typ="string" unset="1">用于将 BGP 协议特定的数据包内容（Exported PDU）保存为 pcap 格式的文件名。该方法可简化针对特定对等体的数据包抓取，以用于调试。</ArgTableRow>
<ArgTableRow arg="output.add-path" typ="ubit (ip, ipv6)" unset="1">启用为指定地址族发送附加路径（BGP Addpath）。</ArgTableRow>
<ArgTableRow arg="output.affinity" typ="enum (main | alone | remote-as | instance | afi | vrf | input)" unset="1">
Which routing process runs the output (sending) of the session. Read more in [路由协议多核支持](../../../user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support.md).
- `input` - Run the output in the same process as the input. This is also the behaviour when the parameter is not set. Only `output.affinity` has this value.
- `alone` - The output of each session runs in a process of its own, separate from its input.
- `afi`, `instance`, `vrf`, `remote-as` - Try to run the output of a new session in a process with sessions that have the same address family, instance, VRF or remote AS.
- `main` - Run the output in the main process.

A change restarts the session.
</ArgTableRow>
<ArgTableRow arg="output.redistribute" typ="ubit (connected, static, rip, ospf, isis, bgp, vpn, dhcp, fantasy, modem, bgp-mpls-vpn, slaac)" unset="1">启用指定路由类型的重分发。这些路由以 ORIGIN `incomplete` 发送。连接自身实例的 BGP 路由无需此设置即可发送，而 `bgp` 会添加其他实例的 BGP 路由。</ArgTableRow>
<ArgTableRow arg="output.filter-select" typ="enum" unset="1">用于前缀选择的路由选择链名称。如果未指定，则使用默认选择。</ArgTableRow>
<ArgTableRow arg="output.filter-chain" typ="enum" unset="1">用于输出前缀的路由过滤链名称。如果未指定该链，则 BGP 默认接受所有内容。</ArgTableRow>
<ArgTableRow arg="output.network" typ="enum" unset="1">包含要发布前缀的地址列表名称。仅当路由表中存在前缀完全相同的活动路由（直连、静态或其他路由）时，才会发送该前缀。仅覆盖该前缀的更短路由不够。这些路由以 ORIGIN `igp` 发送，其他分发方式的路由的 ORIGIN 为 `incomplete`。</ArgTableRow>
<ArgTableRow arg="output.network-blackhole" typ="bool" unset="1">为 `output.network` 地址列表的每个前缀添加一条黑洞路由（distance 255），以便即使不存在这些前缀的其他路由，也会发布这些前缀。默认：否。</ArgTableRow>
<ArgTableRow arg="output.default-originate" typ="enum (never | if-installed | always)" unset="1">指定默认路由（0.0.0.0/0）的分发方式。使用 'if-installed' 选项时，仅当路由表中存在对应的 IGP 路由时才分发默认路由。</ArgTableRow>
<ArgTableRow arg="output.default-prepend" typ="num" unset="1">向 AS 路径前置本地 AS 号的次数。设置为 0 时，发送路由时不带本地 AS 号。未设置时，本地 AS 号添加一次。</ArgTableRow>
<ArgTableRow arg="output.no-client-to-client-reflection" typ="bool" unset="1">在 Route Reflector 部署中禁用客户端到客户端的路由反射。</ArgTableRow>
<ArgTableRow arg="output.no-early-cut" typ="bool" unset="1">Early cut 是一种机制，用于（依据默认 RFC 行为）推测所发送的 NLRI 在被远端对等体接收时会发生什么。如果算法判定该 NLRI 将被丢弃，对等体甚至不会尝试发送它。但在特定场景下可能并不希望如此，此时应使用该选项禁用 early cut 功能。Early cut 适用于 eBGP 会话。</ArgTableRow>
<ArgTableRow arg="output.keep-sent-attributes" typ="bool" unset="1">将已发送前缀的属性保存在内存中，`dump-saved-advertisements` 命令需要这些属性才能工作（未启用该设置时，命令会失败并提示 `output.keep-sent-attributes not enabled`）。`/routing/bgp/advertisements` 无需该设置即可列出已发送的前缀。默认情况下，为节省路由器内存，不会存储已发送的属性。仅在调试时启用。默认值：否。</ArgTableRow>
<ArgTableRow arg="input.add-path" typ="ubit (ip, ipv6)" unset="1">接受指定地址族收到的附加路径（BGP Addpath）。</ArgTableRow>
<ArgTableRow arg="input.attr-error-handling" typ="enum (default | revised)"></ArgTableRow>
<ArgTableRow arg="input.affinity" typ="enum (main | alone | remote-as | instance | afi | vrf)" unset="1">
Which routing process runs the input (receiving) of the session. Read more in [路由协议多核支持](../../../user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support.md).

- `alone` - The input of each session runs in a process of its own. Most likely the best option when there are a lot of cores and a lot of peers.
- `afi`, `instance`, `vrf`, `remote-as` - Try to run the input of a new session in a process with sessions that have the same address family, instance, VRF or remote AS.
- `main` - Run the input in the main process. Could potentially increase performance on single-core devices, and possibly on multi-core devices with a small number of cores.

When not set, each session gets a process of its own. The output follows the input unless `output.affinity` is set. A change restarts the session.
</ArgTableRow>
<ArgTableRow arg="input.filter" typ="enum" unset="1">用于输入前缀的路由过滤链名称。此操作在 NLRIs 处理完成后执行。如果未指定链，则 BGP 默认接受所有内容。</ArgTableRow>
<ArgTableRow arg="input.filter-nlri" typ="enum" unset="1">会在传入的 IPv4/IPv6 NLRIs 存入内存之前直接对其进行过滤的过滤链名称，从而显著减少内存占用。常规输入过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 /routing route table 中显示为“not active, filtered”。应用更改需要重启会话。</ArgTableRow>
<ArgTableRow arg="input.allow-as" typ="num" unset="1">表示在丢弃前缀之前，允许自身 AS 号在 AS-PATH 中出现的次数。</ArgTableRow>
<ArgTableRow arg="input.accept-nlri" typ="enum" unset="1">ipv4/6 address-list 的名称。快速过滤带有特定 NLRI 的传入更新。它允许在传入消息被解析并存入内存之前直接进行过滤，从而显著降低内存占用。常规 input 过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 /routing route table 中显示为“not active, filtered”。应用更改需要重启会话。</ArgTableRow>
<ArgTableRow arg="input.filter-communities" typ="enum" unset="1">一种使用特定大型团体快速过滤传入更新的方法。它允许在传入消息被解析并存入内存之前直接对其进行过滤，从而显著降低内存占用。常规输入过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 /routing route table 中显示为“not active, filtered”。应用更改需要刷新会话。</ArgTableRow>
<ArgTableRow arg="input.filter-ext-communities" typ="enum" unset="1">一种使用特定扩展团体快速过滤传入更新的方法。它允许在传入消息被解析并存入内存之前直接对其进行过滤，从而显著降低内存占用。常规输入过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 /routing route table 中显示为“not active, filtered”。应用更改需要刷新会话。</ArgTableRow>
<ArgTableRow arg="input.filter-large-communities" typ="enum" unset="1">一种使用特定大型团体快速过滤传入更新的方法。它允许在传入消息被解析并存入内存之前直接对其进行过滤，从而显著降低内存占用。常规输入过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 /routing route table 中显示为“not active, filtered”。应用更改需要刷新会话。</ArgTableRow>
<ArgTableRow arg="input.accept-communities" typ="enum" unset="1">一种使用特定大型团体快速过滤传入更新的方法。它允许在传入消息被解析并存入内存之前直接对其进行过滤，从而显著降低内存占用。常规输入过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 /routing route table 中显示为“not active, filtered”。应用更改需要刷新会话。</ArgTableRow>
<ArgTableRow arg="input.accept-ext-communities" typ="enum" unset="1">一种使用特定扩展团体快速过滤传入更新的方法。它允许在传入消息被解析并存入内存之前直接对其进行过滤，从而显著降低内存占用。常规输入过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 /routing route table 中显示为“not active, filtered”。应用更改需要刷新会话。</ArgTableRow>
<ArgTableRow arg="input.accept-large-communities" typ="enum" unset="1">一种使用特定大型团体快速过滤传入更新的方法。它允许在传入消息被解析并存入内存之前直接对其进行过滤，从而显著降低内存占用。常规输入过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 /routing route table 中显示为“not active, filtered”。应用更改需要刷新会话。</ArgTableRow>
<ArgTableRow arg="input.filter-unknown" typ="enum" unset="1">一种使用特定“unknown”属性快速过滤入站更新的方法。它允许在入站消息被解析并存入内存之前直接进行过滤，从而显著降低内存占用。常规输入过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 /routing route table 中显示为“not active, filtered”。应用更改需要刷新会话。</ArgTableRow>
<ArgTableRow arg="input.limit-process-routes-ipv4" typ="enum (10 | 100 | 1000 | 10000 | 100000 | 1000000 | 10000000) { 10:10, 100:100, 1000:1000, 10000:10000, 100000:100000, 1000000:1000000, 10000000:10000000 }" unset="1">尝试将接收到的 IPv4 路由数量限制为指定数值。该数值并不代表对端将要安装到路由表中的确切路由数量。当对端发送的路由数量超过该限制时，路由器会发送 Cease NOTIFICATION（子代码 1，达到最大前缀数量）并关闭会话，同时会话会被标记为 `limit-exceeded`。即使随后提高该限制，会话仍会保持关闭状态，直到使用 [BGP 会话“清除”](./session/clear.md) 命令重置该标记。</ArgTableRow>
<ArgTableRow arg="input.limit-process-routes-ipv6" typ="enum (10 | 100 | 1000 | 10000 | 100000 | 1000000 | 10000000) { 10:10, 100:100, 1000:1000, 10000:10000, 100000:100000, 1000000:1000000, 10000000:10000000 }" unset="1">尝试将接收到的 IPv6 路由数量限制为指定数量。该数量并不代表对等体将安装到路由表中的确切路由数。如果达到限制，必须使用 BGP 会话“clear”命令重置该标志。</ArgTableRow>
</ArgTable>
