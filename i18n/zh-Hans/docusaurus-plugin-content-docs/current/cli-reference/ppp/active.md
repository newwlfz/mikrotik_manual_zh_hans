---
sidebar_key: "cli-reference/ppp/active"
sidebar_position: 2
title: "active"
source: https://manual.mikrotik.com/docs/cli-reference/ppp/active
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ppp/active
**类型：** 目录

已连接的 PPP 用户。删除条目即可断开该用户的连接。完整指南请参阅 [PPP AAA](../../authentication-authorization-accounting/ppp-aaa.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="radius">由 RADIUS 服务器对用户进行身份验证。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">登录时提供的用户名。</ArgTableRow>
<ArgTableRow arg="service" typ="enum (any | async | pptp | pppoe | l2tp | ovpn | sstp) { any:0, async:1, pptp:2, pppoe:3, l2tp:5, ovpn:6, sstp:7 }">用户所连接的 PPP 服务器。</ArgTableRow>
<ArgTableRow arg="caller-id" typ="string">用户连接所用的地址：L2TP 和 PPTP 为 IP 地址，PPPoE 为 MAC 地址。</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">用户从路由器获取的地址。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">自用户连接以来经过的时间。</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">链路的加密和压缩，例如 `MPPE128 stateless`。</ArgTableRow>
<ArgTableRow arg="session-id" typ="num">会话 ID。</ArgTableRow>
<ArgTableRow arg="limit-bytes-in" typ="num">用户在此会话中可上传的字节数。0 表示无限制。</ArgTableRow>
<ArgTableRow arg="limit-bytes-out" typ="num">用户在此会话中可下载的字节数。0 表示无限制。</ArgTableRow>
</ArgTable>
