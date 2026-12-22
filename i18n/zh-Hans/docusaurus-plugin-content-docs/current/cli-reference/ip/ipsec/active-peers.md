---
sidebar_key: "cli-reference/ip/ipsec/active-peers"
title: "active-peers"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/active-peers
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/ipsec/active-peers 
**类型：** 目录

此菜单提供有关当前已建立第 1 阶段连接的远程对等体的各种统计信息。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="responder">对端是否为响应方。</ArgTableRow>
<ArgTableRow arg="N" typ="natt-peer">对端是否使用 NAT 穿透。</ArgTableRow>
<ArgTableRow arg="P" typ="ppk">是否使用后量子预共享密钥。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="id" typ="string">对端标识符。</ArgTableRow>
<ArgTableRow arg="local-address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">本地 IP 地址。</ArgTableRow>
<ArgTableRow arg="port" typ="num">远程端口。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">远程 IP 地址。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (spawning | starting | message-1-received | message-1-sent | message-2-received | message-2-sent | message-3-received | message-3-sent | message-4-received | established | expired | no-phase1 | eap | crypto | qkd) { spawning:0, starting:1, message-1-received:2, message-1-sent:3, message-2-received:4, message-2-sent:5, message-3-received:6, message-3-sent:7, message-4-received:8, established:9, expired:10, no-phase1:11 }">当前 IKE 阶段 1 状态。</ArgTableRow>
<ArgTableRow arg="side" typ="enum (initiator | responder)">对端是否充当响应方。</ArgTableRow>
<ArgTableRow arg="dynamic-address" typ="alt { ip: ipAddr
 }">动态分配的地址。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">连接持续时间。</ArgTableRow>
<ArgTableRow arg="last-seen" typ="time">自上次收到数据包以来经过的时间。</ArgTableRow>
<ArgTableRow arg="ph2-total" typ="num">阶段 2 交换总数。</ArgTableRow>
<ArgTableRow arg="spii" typ="string">发起方 SPI 值。</ArgTableRow>
<ArgTableRow arg="spir" typ="string">响应方 SPI 值。</ArgTableRow>
<ArgTableRow arg="rx-packets" typ="num">接收的数据包数量。</ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="num">接收的字节数。</ArgTableRow>
<ArgTableRow arg="tx-packets" typ="num">发送的数据包数。</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="num">发送的字节数。</ArgTableRow>
</ArgTable>
