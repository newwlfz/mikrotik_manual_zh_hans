---
sidebar_key: "cli-reference/routing/bfd/session"
sidebar_position: 3
title: "session"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bfd/session
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/bfd/session 
**类型：** Directory

由 BGP（`use-bfd`）、OSPF（`use-bfd`）、RIP（`use-bfd`）和静态路由（`check-gateway=bfd`）启动的 BFD 会话。每个用户都运行自己的会话，即使面向同一邻居也是如此。该列表为只读。请参阅 [BFD](/docs/user-guides/routing-and-networking-protocols/unicast)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="U" typ="up">会话已建立。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">`/routing/bfd/configuration` 不允许该会话。注释说明了原因：`BFD forbidden for interface`（单跳）或 `BFD forbidden for destination address`（多跳）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="multihop" typ="bool">多跳会话为 `yes`（UDP 端口 4784），单跳会话为 `no`（UDP 端口 3784）。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">会话的 VRF。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="address (flags=46i)">邻居的地址，单跳会话需指定接口（`10.0.12.2%ether2`）。</ArgTableRow>
<ArgTableRow arg="local-address" typ="address (flags=46i)">会话的本地地址。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (admin-down | down | init | up)">
会话的 BFD 状态：
- `up` - 两台路由器都能收到对方的数据包。
- `init` - 本路由器能收到数据包，但邻居看不到本路由器发出的数据包。
- `down` - 会话未建立，例如因为未收到邻居发来的数据包。
- `admin-down` - RFC 5880 中的 AdminDown 状态。
</ArgTableRow>
<ArgTableRow arg="state-changes" typ="num">会话状态变化的次数。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">自会话建立以来的时间。</ArgTableRow>
<ArgTableRow arg="desired-tx-interval" typ="time">此路由器的期望发送间隔，取自配置条目的 `min-tx`。</ArgTableRow>
<ArgTableRow arg="actual-tx-interval" typ="time">此路由器发送控制数据包的间隔：会话建立期间为 `desired-tx-interval` 和 `remote-min-rx` 中较大的值，未建立会话时为 1 秒。</ArgTableRow>
<ArgTableRow arg="required-min-rx" typ="time">此路由器要求的最小接收间隔，取自配置条目的 `min-rx`。</ArgTableRow>
<ArgTableRow arg="remote-min-rx" typ="time">邻居要求的最小接收间隔。</ArgTableRow>
<ArgTableRow arg="remote-min-tx" typ="time">邻居期望的发送间隔（其 `min-tx`）。</ArgTableRow>
<ArgTableRow arg="multiplier" typ="num">本路由器的检测倍数，取自配置项。邻居使用该值计算其检测时间。</ArgTableRow>
<ArgTableRow arg="hold-time" typ="time">本路由器的检测时间：邻居的倍数乘以 `required-min-rx` 和 `remote-min-tx` 中的较大者。若在该时间内未收到数据包，会话即断开。</ArgTableRow>
<ArgTableRow arg="packets-rx" typ="num">从邻居接收的控制数据包数量。</ArgTableRow>
<ArgTableRow arg="packets-tx" typ="num">发送到邻居的控制数据包数量。</ArgTableRow>
</ArgTable>
