---
title: "connection"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/bgp/connection
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## routing/bgp/connection
**条件：** !smips
**类型：** 目录

下表列出了所有与连接相关的参数。

除连接相关参数外，此菜单还直接显示模板相关参数，便于在简单场景（无需模板时）中配置。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="instance" typ="enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="remote.address" typ="address (flags=46i/+:)" unset="1">用于连接和/或监听的远程地址。</ArgTableRow>
<ArgTableRow arg="remote.port" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="remote.as" typ="super { as: as
, [sub-as] [ /as]
 }" unset="1">远程 AS 号。未指定时，BGP 将根据 OPEN 消息自动确定远程 AS。</ArgTableRow>
<ArgTableRow arg="remote.ttl" typ="num">可接受的最小 TTL（Time To Live），即此 TCP 连接的跳数限制。来自对端且 TTL 低于该值的数据包将被丢弃，会话无法建立或断开。未设置时，该值默认为 `local.ttl`，因此在默认 `local.ttl=255` 的情况下，只有单跳邻居才能建立连接。对于多跳对端，请将该值设置为低于对端数据包到达时的 TTL，例如 `64`，或不设置 `local.ttl` 以禁用该最小值。此属性仅影响 EBGP 对端。</ArgTableRow>
<ArgTableRow arg="remote.allowed-as" typ="enum" unset="1">包含允许连接的远程 AS 号的 num-list 名称。适用于动态对端配置。</ArgTableRow>
<ArgTableRow arg="local.address" typ="address (flags=46i:)" unset="1"></ArgTableRow>
<ArgTableRow arg="local.port" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="local.ttl" typ="num">发送的 TCP 数据包中记录的 Time To Live（跳数限制）。默认：255。未设置 `remote.ttl` 时，该值也用作接收数据包可接受的最小 TTL。</ArgTableRow>
<ArgTableRow arg="local.role" typ="enum (ibgp | ibgp-rr | ebgp | ebgp-provider | ebgp-rs | ebgp-rs-client | ebgp-customer | ebgp-peer)" mandatory="1">BGP role. In most scenarios, set to iBGP or eBGP. For more information on BGP roles and route leak prevention, see [路由泄漏防范](../../../user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention.md) and the corresponding [RFC 9234](https://tools.ietf.org/html/rfc9234).</ArgTableRow>
<ArgTableRow arg="tcp-md5-key" typ="string" unset="1">用于通过 [RFC 2385](https://tools.ietf.org/html/rfc2385) 中描述的 TCP MD5 签名对连接进行身份验证的密钥。留空以禁用身份验证。</ArgTableRow>
<ArgTableRow arg="connect" typ="bool">是否允许路由器发起连接。</ArgTableRow>
<ArgTableRow arg="listen" typ="bool">启用对传入连接的监听。如果 `remote.address` 是主机地址且已启用监听，则在首次成功接受连接后关闭监听套接字。如果 `remote.address` 是子网且已启用监听，则在首次成功接受连接后监听套接字保持打开，已打开连接数的硬编码上限为 256。</ArgTableRow>
<ArgTableRow arg="routing-table" typ="enum" unset="1">用于安装路由的路由表名称。覆盖实例参数。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1">BGP 连接所使用的 VRF 名称。默认使用“main”路由表。</ArgTableRow>
<ArgTableRow arg="templates" typ="multi { template: enum
 }" unset="1">用于继承参数值的模板名称列表。此功能便于配置具有重叠配置选项的组。</ArgTableRow>
<ArgTableRow arg="as" typ="as" unset="1">32 位 BGP 自治系统号。该值接受 AS-Plain 或 AS-Dot 格式。使用以下格式覆盖实例 ASN 并配置 BGP 联盟：_`confederation_as/as`_。例如，如果 AS 为 34、联盟 AS 为 43，则设置 `as=43/34`。</ArgTableRow>
<ArgTableRow arg="nexthop-choice" typ="enum (default | force-self | propagate)" unset="1">影响出站 **NEXT\_HOP** 属性选择。过滤器中设置的下一跳始终优先，且路由反射时不会更改，除非该下一跳是在过滤器中设置的。   default - 按 [`RFC 4271`](https://tools.ietf.org/html/rfc4271) 所述选择下一跳   force-self - 使用连接到对端的接口的本地地址作为下一跳   propagate - 传播接收到的下一跳；如果路由具有 BGP **NEXT\_HOP** 属性，则将其用作下一跳；否则回退到 default 情况</ArgTableRow>
<ArgTableRow arg="multihop" typ="bool" unset="1">当远端对端超过一跳时启用。该选项按 [`RFC 4271`](https://tools.ietf.org/html/rfc4271) 所述影响出站下一跳选择（仅适用于 eBGP，不包括联盟本地的 iBGP 对端）。此外还会影响：是否接受来自不在同一网络中的对端的连接（此检查使用连接的远端地址）；是否接受 NEXT\_HOP 属性与建立连接所用地址不在同一网络的传入路由；从此对端安装的路由的目标作用域；来自多跳或 iBGP 对端的路由默认通过 IGP 路由解析其下一跳</ArgTableRow>
<ArgTableRow arg="hold-time" typ="alt { special: enum (infinity) { infinity:0 }
, number: time [3 .. 65535]
 }" unset="1">指定与对端协商时要使用的 BGP Hold Time 值。根据 BGP 规范，如果路由器在 **OPEN** 消息的 Hold Time 字段指定的时间段内未收到连续的 **KEEPALIVE** 和/或 **UPDATE** 和/或 **NOTIFICATION** 消息，则关闭到该对端的 BGP 连接。将使用两个对端中较小的 `hold-time` 值（注意，特殊值 0 或 'infinity' 低于任何其他值）*   infinity \- 连接永不过期，且从不发送 keepalive 消息。</ArgTableRow>
<ArgTableRow arg="keepalive-time" typ="time" unset="1">keepalive 消息之间的间隔时间；如果未设置，则默认 keepalive 为 `hold-time` 的 1/3。</ArgTableRow>
<ArgTableRow arg="afi" typ="ubit (ip, ipv6, l2vpn, l2vpn-cisco, vpnv4, vpnv6, evpn)" unset="1">该对等体可交换路由信息的地址族列表。要协商 IP 以外的任何地址族，远端对等体必须支持 BGP capabilities 可选参数（通常都支持）。</ArgTableRow>
<ArgTableRow arg="cisco-vpls-nlri-len-fmt" typ="enum (auto-bits | auto-bytes | bits | bytes)" unset="1">VPLS NLRI 长度格式类型。用于与 Cisco VPLS 兼容。[[阅读更多>>]]</ArgTableRow>
<ArgTableRow arg="output.remove-private-as" typ="bool" unset="1">如果设置该项，则当 BGP **AS-PATH** 属性仅包含私有 AS 号时，会在发出路由更新之前移除该属性。移除过程在应用路由过滤器之前、以及在将本地 AS 号前置到 AS 路径之前进行。</ArgTableRow>
<ArgTableRow arg="output.as-override" typ="bool" unset="1">如果设置，则在向该对等体发送路由更新之前，BGP **AS-PATH** 属性中该远端对等体 AS 号的所有实例都会替换为本地 AS 号。该操作在路由过滤器和 prepend 之前执行。</ArgTableRow>
<ArgTableRow arg="use-bfd" typ="bool" unset="1">是否使用 BFD 协议以更快地检测连接状态。</ArgTableRow>
<ArgTableRow arg="save-to" typ="string" unset="1">用于将 BGP 协议特定的数据包内容（Exported PDU）保存为 pcap 格式的文件名。该方法可简化针对特定对等体的数据包抓取，以用于调试。</ArgTableRow>
<ArgTableRow arg="output.add-path" typ="ubit (ip, ipv6)" unset="1">启用为指定地址族发送附加路径（BGP Addpath）。</ArgTableRow>
<ArgTableRow arg="output.affinity" typ="enum (main | alone | remote-as | instance | afi | vrf | input)" unset="1">Configure output multicore processing. Read more in [路由协议多核支持](../../../user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support.md) article.   **alone** - input and output of each session is processed in its own process, the most likely best option when there are a lot of cores and a lot of peers   **afi, instance, vrf, remote-as** - try to run input/output of new session in process with similar parameters   **main** - run input/output in the main process (could potentially increase performance on single-core even possibly on multicore devices with small amount of cores)   **input** - run output in the same process as input (can be set only for output affinity)</ArgTableRow>
<ArgTableRow arg="output.redistribute" typ="ubit (connected, static, rip, ospf, isis, bgp, vpn, dhcp, fantasy, modem, bgp-mpls-vpn, slaac)" unset="1">启用指定路由类型的重分发。</ArgTableRow>
<ArgTableRow arg="output.filter-select" typ="enum" unset="1">用于前缀选择的路由选择链名称。如果未指定，则使用默认选择。</ArgTableRow>
<ArgTableRow arg="output.filter-chain" typ="enum" unset="1">用于输出前缀的路由过滤链名称。如果未指定该链，则 BGP 默认接受所有内容。</ArgTableRow>
<ArgTableRow arg="output.network" typ="enum" unset="1">用于发送本地网络的地址列表名称。仅当路由表中存在匹配的 IGP 路由，且其 **ORIGIN** 属性设置为 IGP 时，才会发送该网络；其他分发方法的 **ORIGIN** 属性设置为 INCOMPLETE。</ArgTableRow>
<ArgTableRow arg="output.network-blackhole" typ="bool" unset="1"></ArgTableRow>
<ArgTableRow arg="output.default-originate" typ="enum (never | if-installed | always)" unset="1">指定默认路由（0.0.0.0/0）的分发方式。使用 'if-installed' 选项时，仅当路由表中存在对应的 IGP 路由时才分发默认路由。</ArgTableRow>
<ArgTableRow arg="output.default-prepend" typ="num" unset="1">本地 ASN 的 prepend 次数。</ArgTableRow>
<ArgTableRow arg="output.no-client-to-client-reflection" typ="bool" unset="1">在 Route Reflector 部署中禁用客户端到客户端的路由反射。</ArgTableRow>
<ArgTableRow arg="output.no-early-cut" typ="bool" unset="1">Early cut 是一种机制，用于（依据默认 RFC 行为）推测所发送的 NLRI 在被远端对等体接收时会发生什么。如果算法判定该 NLRI 将被丢弃，对等体甚至不会尝试发送它。但在特定场景下可能并不希望如此，此时应使用该选项禁用 early cut 功能。Early cut 适用于 eBGP 会话。</ArgTableRow>
<ArgTableRow arg="output.keep-sent-attributes" typ="bool" unset="1">在内存中存储已发送前缀的属性，`dump-saved-advertisements` 命令需要使用这些属性才能正常工作。默认情况下，为了节省路由器内存，不会存储发出的前缀。仅在进行调试且需要查看当前通告的前缀时才应启用该选项。</ArgTableRow>
<ArgTableRow arg="input.add-path" typ="ubit (ip, ipv6)" unset="1">接受指定地址族收到的附加路径（BGP Addpath）。</ArgTableRow>
<ArgTableRow arg="input.attr-error-handling" typ="enum (default | revised)"></ArgTableRow>
<ArgTableRow arg="input.affinity" typ="enum (main | alone | remote-as | instance | afi | vrf)" unset="1">
Configure input multi-core processing. Read more in [路由协议多核支持](../../../user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support.md) article.
- **alone** - input and output of each session are processed in its own process, most likely the best option when there are a lot of cores and a lot of peers.
- **afi, instance, vrf, remote-as** - try to run input/output of new session in process with similar parameters.
- **main** - run input/output in the main process (could potentially increase performance on single-core even possibly on multi-core devices with a small amount of cores).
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
<ArgTableRow arg="input.limit-process-routes-ipv4" typ="enum (10 | 100 | 1000 | 10000 | 100000 | 1000000 | 10000000) { 10:10, 100:100, 1000:1000, 10000:10000, 100000:100000, 1000000:1000000, 10000000:10000000 }" unset="1">尝试将接收到的 IPv4 路由数量限制为指定数量。该数量并不代表对等体将安装到路由表中的确切路由数。如果达到限制，必须使用 [BGP 会话“clear”](./session/clear.md) 命令重置该标志。</ArgTableRow>
<ArgTableRow arg="input.limit-process-routes-ipv6" typ="enum (10 | 100 | 1000 | 10000 | 100000 | 1000000 | 10000000) { 10:10, 100:100, 1000:1000, 10000:10000, 100000:100000, 1000000:1000000, 10000000:10000000 }" unset="1">尝试将接收到的 IPv6 路由数量限制为指定数量。该数量并不代表对等体将安装到路由表中的确切路由数。如果达到限制，必须使用 BGP 会话“clear”命令重置该标志。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="local.default-address" typ="address (flags=46i:)"></ArgTableRow>
</ArgTable>
