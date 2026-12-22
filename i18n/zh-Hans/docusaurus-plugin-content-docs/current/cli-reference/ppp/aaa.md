---
sidebar_key: "cli-reference/ppp/aaa"
sidebar_position: 1
title: "aaa"
source: https://manual.mikrotik.com/docs/cli-reference/ppp/aaa
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ppp/aaa 
**类型：** 设置目录

针对 PPP 用户的 RADIUS 认证与计费。完整指南请参阅 [PPP AAA](../../authentication-authorization-accounting/ppp-aaa.md) 和 [RADIUS](../radius.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="use-radius" typ="bool">路由器是否向 RADIUS 服务器查询在路由器上没有密钥的用户。必须存在一个带有 `service=ppp` 的 [`/radius`](../radius.md) 条目。默认：否。</ArgTableRow>
<ArgTableRow arg="accounting" typ="bool">路由器是否为 PPP 会话发送 RADIUS 计费请求。默认：是。</ArgTableRow>
<ArgTableRow arg="use-circuit-id-in-nas-port-id" typ="bool"></ArgTableRow>
<ArgTableRow arg="interim-update" typ="time">Interim-Update 计费请求的间隔。默认：0s，除非服务器为该会话设置间隔，否则不发送。</ArgTableRow>
<ArgTableRow arg="enable-ipv6-accounting" typ="bool">是否在计费请求中单独报告 IPv6 流量。默认情况下，计数器会将二层、IPv4 和 IPv6 流量统计在一起。用户需要由 PPP 服务提供前缀，并设置速率限制，因为系统使用的是动态队列的计数器。对于动态 DHCPv6 服务器委派的（`dhcpv6-pd-pool`）前缀，此功能不起作用，因为这些前缀由 DHCP 分配，而不是 PPP。默认：否。</ArgTableRow>
</ArgTable>
