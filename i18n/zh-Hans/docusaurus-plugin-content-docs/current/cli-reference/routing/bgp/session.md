---
sidebar_key: "cli-reference/routing/bgp/session"
title: "session"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/session
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/bgp/session
**条件：** !smips
**类型：** 目录

BGP 会话：每个会话的只读状态，即已建立、尚未连接或已断开。当对端应答时，RouterOS 会创建条目，并按连接将其命名为 `<connection>-<n>`。会话中断后，该条目仍会保留，但不带 `E` 标志，通过该会话接收的路由也会被移除。禁用连接会移除该条目。大多数值复制该会话当前生效的连接参数。请参阅[对等会话](../../../user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="E" typ="established">会话已建立。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">会话名称：连接名称和一个数字，例如 `toR2-1`。</ArgTableRow>
<ArgTableRow arg="instance" typ="enum">该会话所属的 BGP 实例。</ArgTableRow>
<ArgTableRow arg="remote.address" typ="address (flags=46iv+:)">对端地址。在未编号连接上，为对端的 IPv6 链路本地地址加上接口，例如 `fe80::4054:43ff:fe1c:5ad9%ether3`。</ArgTableRow>
<ArgTableRow arg="remote.port" typ="num"></ArgTableRow>
<ArgTableRow arg="remote.as" typ="super { as: as
, [sub-as] [ /as]
 }">对端的 AS 号，取自其 OPEN 报文。</ArgTableRow>
<ArgTableRow arg="remote.id" typ="ipAddr">对端的 BGP 标识符（router ID）。</ArgTableRow>
<ArgTableRow arg="remote.refused-cap-opt" typ="bool"></ArgTableRow>
<ArgTableRow arg="remote.capabilities" typ="ubit (mp, rr, orf, enhe, em, sec, ml, role, gr, as4, dyn, ms, ap, err, llgr, fqdn)">远程对端通告/支持的能力。</ArgTableRow>
<ArgTableRow arg="remote.afi" typ="ubit (ip, ipv6, l2vpn, l2vpn-cisco, vpnv4, vpnv6, evpn)">远程对端通告/支持的地址族。</ArgTableRow>
<ArgTableRow arg="remote.hold-time" typ="alt { special: enum (infinity) { infinity:0 }
, number: time [3 .. 65535]
 }"></ArgTableRow>
<ArgTableRow arg="remote.messages" typ="num">从远程对端接收的 BGP 消息数。</ArgTableRow>
<ArgTableRow arg="remote.bytes" typ="num">从远程对端接收的总字节数。</ArgTableRow>
<ArgTableRow arg="remote.gr-restart" typ="bool"></ArgTableRow>
<ArgTableRow arg="remote.gr-time" typ="num"></ArgTableRow>
<ArgTableRow arg="remote.gr-afi" typ="ubit (ip, ipv6, l2vpn, l2vpn-cisco, vpnv4, vpnv6)"></ArgTableRow>
<ArgTableRow arg="remote.gr-afi-fwp" typ="ubit (ip, ipv6, l2vpn, l2vpn-cisco, vpnv4, vpnv6)"></ArgTableRow>
<ArgTableRow arg="remote.eor" typ="ubit (ip, ipv6, l2vpn, l2vpn-cisco, vpnv4, vpnv6, evpn)">已从远端对等体收到 end-of-rib 的地址族列表。</ArgTableRow>
<ArgTableRow arg="remote.role" typ="enum (provider | route-server | route-server-client | customer | peer)">Role received from the remote peer in the BGP Role capability: `provider` (RFC 9234 code 0), `route-server` (1), `route-server-client` (2), `customer` (3) or `peer` (4). Empty when the peer sent no role. See [路由泄漏防护](../../../user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention.md).</ArgTableRow>
<ArgTableRow arg="local.role" typ="enum (ibgp | ibgp-rr | ebgp | ebgp-provider | ebgp-rs | ebgp-rs-client | ebgp-customer | ebgp-peer)">Locally configured role. See [路由泄漏防护](../../../user-guides/routing-and-networking-protocols/unicast/bgp/route-leak-prevention.md).</ArgTableRow>
<ArgTableRow arg="local.address" typ="address (flags=46iv:)">会话的本地地址。</ArgTableRow>
<ArgTableRow arg="local.port" typ="num"></ArgTableRow>
<ArgTableRow arg="local.as" typ="super { as: as
, [sub-as] [ /as]
 }">会话的本地 AS 号。</ArgTableRow>
<ArgTableRow arg="local.id" typ="ipAddr">会话的本地 BGP 标识符（路由器 ID）。</ArgTableRow>
<ArgTableRow arg="local.cluster-id" typ="ipAddr">路由器用于路由反射的集群 ID：实例的 `cluster-id`，未设置时为路由器 ID。</ArgTableRow>
<ArgTableRow arg="local.capabilities" typ="ubit (mp, rr, enhe, role, gr, as4, ap)">路由器在其 OPEN 消息中发送的能力。当连接具有 RFC 9234 角色（`ebgp-provider`、`ebgp-customer`、`ebgp-rs`、`ebgp-rs-client`、`ebgp-peer`）时，`role` 存在。</ArgTableRow>
<ArgTableRow arg="local.afi" typ="ubit (ip, ipv6, l2vpn, l2vpn-cisco, vpnv4, vpnv6, evpn)">路由器为该会话宣告的地址族。</ArgTableRow>
<ArgTableRow arg="local.messages" typ="num">发送给对等体的 BGP 消息数量。</ArgTableRow>
<ArgTableRow arg="local.bytes" typ="num">发送给对等体的总字节数。</ArgTableRow>
<ArgTableRow arg="local.eor" typ="ubit (ip, ipv6, l2vpn, l2vpn-cisco, vpnv4, vpnv6, evpn)"></ArgTableRow>
<ArgTableRow arg="output.affinity" typ="enum (main | alone | remote-as | instance | afi | vrf | input)"></ArgTableRow>
<ArgTableRow arg="output.procid" typ="num"></ArgTableRow>
<ArgTableRow arg="output.filter-select" typ="enum"></ArgTableRow>
<ArgTableRow arg="output.filter-chain" typ="enum"></ArgTableRow>
<ArgTableRow arg="output.network" typ="enum">会话所通告网络的地址列表（连接的 `output.network`）。</ArgTableRow>
<ArgTableRow arg="output.add-path" typ="ubit (ip, ipv6)"></ArgTableRow>
<ArgTableRow arg="output.remove-private-as" typ="bool"></ArgTableRow>
<ArgTableRow arg="output.default-originate" typ="enum (never | if-installed | always)"></ArgTableRow>
<ArgTableRow arg="output.default-prepend" typ="num"></ArgTableRow>
<ArgTableRow arg="output.no-client-to-client-reflection" typ="bool"></ArgTableRow>
<ArgTableRow arg="output.no-early-cut" typ="bool"></ArgTableRow>
<ArgTableRow arg="output.keep-sent-attributes" typ="bool">对于 `dump-saved-advertisements`，表示是否存储已发送的属性。</ArgTableRow>
<ArgTableRow arg="output.last-notification" typ="string">最后发送的 NOTIFICATION 消息内容，以十六进制表示，例如 `FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF0015030601`：错误代码 6（Cease），子代码 1（达到前缀数量上限）。</ArgTableRow>
<ArgTableRow arg="input.affinity" typ="enum (main | alone | remote-as | instance | afi | vrf)"></ArgTableRow>
<ArgTableRow arg="input.procid" typ="num">显示该会话绑定到哪个路由进程。</ArgTableRow>
<ArgTableRow arg="input.filter" typ="enum">会话的输入路由过滤链。</ArgTableRow>
<ArgTableRow arg="input.allow-as" typ="num">连接的 `input.allow-as`。</ArgTableRow>
<ArgTableRow arg="input.as-override" typ="bool"></ArgTableRow>
<ArgTableRow arg="input.ignore-as-path-len" typ="bool"></ArgTableRow>
<ArgTableRow arg="input.limit-process-routes" typ="num">会话接收的前缀限制，来自 `input.limit-process-routes-ipv4` 或 `input.limit-process-routes-ipv6`。</ArgTableRow>
<ArgTableRow arg="input.add-path" typ="ubit (ip, ipv6)"></ArgTableRow>
<ArgTableRow arg="input.last-notification" typ="string">收到的最后一条 NOTIFICATION 消息的内容，十六进制，格式与 `output.last-notification` 相同。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum"></ArgTableRow>
<ArgTableRow arg="ibgp" typ="switch">指示会话是否为 iBGP。</ArgTableRow>
<ArgTableRow arg="ebgp" typ="switch">指示会话是否为 eBGP。</ArgTableRow>
<ArgTableRow arg="limit-exceeded" typ="switch">对端发送的前缀数量超过了 `input.limit-process-routes-ipv4` 和/或 `input.limit-process-routes-ipv6` 所允许的上限。在通过 `/routing/bgp/session/clear <session> flag=limit-exceeded` 清除该标志之前，会话将保持断开状态。</ArgTableRow>
<ArgTableRow arg="stopped" typ="switch">会话已通过 `/routing/bgp/session/stop` 停止，在通过 `/routing/bgp/session/clear <session> flag=stopped` 清除该标志之前，会话将保持断开状态。</ArgTableRow>
<ArgTableRow arg="routing-table" typ="enum"></ArgTableRow>
<ArgTableRow arg="nexthop-choice" typ="enum (default | force-self | propagate)"></ArgTableRow>
<ArgTableRow arg="cisco-vpls-nlri-len-fmt" typ="enum (auto-bits | auto-bytes | bits | bytes)"></ArgTableRow>
<ArgTableRow arg="multihop" typ="bool">会话是否为 multihop。iBGP 会话均为 multihop。</ArgTableRow>
<ArgTableRow arg="hold-time" typ="alt { special: enum (infinity) { infinity:0 }
, number: time [3 .. 65535]
 }">协商的保持时间：OPEN 报文中的两个保持时间中较小的一个。</ArgTableRow>
<ArgTableRow arg="keepalive-time" typ="time">KEEPALIVE 消息之间的间隔：连接的 `keepalive-time`，或保持时间的三分之一。</ArgTableRow>
<ArgTableRow arg="use-bfd" typ="bool"></ArgTableRow>
<ArgTableRow arg="uptime" typ="time">已建立会话的运行时间。</ArgTableRow>
<ArgTableRow arg="last-started" typ="date">上次建立会话的日期和时间。</ArgTableRow>
<ArgTableRow arg="last-stopped" typ="date">上次会话中断的日期和时间。</ArgTableRow>
<ArgTableRow arg="save-to" typ="string"></ArgTableRow>
<ArgTableRow arg="prefix-count" typ="num">从对等体接收的前缀数量。该值会定期更新，因此会话刚开始后可能短暂滞后于路由表。</ArgTableRow>
<ArgTableRow arg="keepalive-timer" typ="time"></ArgTableRow>
<ArgTableRow arg="restart-timer" typ="time"></ArgTableRow>
</ArgTable>
