---
sidebar_key: "cli-reference/interface/pppoe-client/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pppoe-client/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/pppoe-client/monitor 
**类型：** Command

该命令将显示当前 PPPoE 状态。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
当前链路状态。可用值：
- dialing
- verifying password...
- connected
- disconnected
</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">连接时间以天、小时、分钟和秒显示。</ArgTableRow>
<ArgTableRow arg="active-links" typ="num">绑定的 MLPPP 连接数（未使用 MLPPP 时为 1）。</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">此连接所使用的加密和编码（若为非对称，则以“/”分隔）。</ArgTableRow>
<ArgTableRow arg="service-name" typ="string">使用的服务名称。</ArgTableRow>
<ArgTableRow arg="ac-name" typ="string">接入集中器的名称。</ArgTableRow>
<ArgTableRow arg="ac-mac" typ="macAddr">客户端所连接的接入集中器（AC）的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">链路的有效 MTU。</ArgTableRow>
<ArgTableRow arg="mru" typ="num">链路的有效 MRU。</ArgTableRow>
<ArgTableRow arg="local-address" typ="ipAddr">分配给客户端的 IP 地址。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="ipAddr">分配给服务器的远程 IP 地址（即网关地址）。</ArgTableRow>
<ArgTableRow arg="local-ipv6-address" typ="ip6Addr">连接的本地 IPv6 地址。</ArgTableRow>
<ArgTableRow arg="remote-ipv6-address" typ="ip6Addr">连接的远程 IPv6 地址。</ArgTableRow>
</ArgTable>
