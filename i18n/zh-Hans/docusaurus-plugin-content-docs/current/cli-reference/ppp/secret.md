---
sidebar_key: "cli-reference/ppp/secret"
sidebar_position: 5
title: "secret"
source: https://manual.mikrotik.com/docs/cli-reference/ppp/secret
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ppp/secret
**类型：** 目录

路由器的 PPP 用户。所有 PPP 服务器都使用此列表。完整指南请参阅 [PPP AAA](../../authentication-authorization-accounting/ppp-aaa.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该 secret 已禁用，无法用于登录。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">用户名称。</ArgTableRow>
<ArgTableRow arg="service" typ="enum (any | async | pptp | pppoe | l2tp | ovpn | sstp) { any:0, async:1, pptp:2, pppoe:3, l2tp:5, ovpn:6, sstp:7 }">用户可登录的 PPP 服务器：`async`、`pptp`、`pppoe`、`l2tp`、`ovpn` 或 `sstp`。登录到其他服务器将被拒绝。默认：任意。</ArgTableRow>
<ArgTableRow arg="caller-id" typ="string">用户必须从其连接的地址。对于 L2TP 和 PPTP，为客户端 IP 地址；对于 PPPoE，为大写形式的 MAC 地址。从其他地址登录将被拒绝。默认：空，任意地址。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用户密码。这是[敏感](../../getting-started/configuration-management/list-of-menus-with-sensitive-parameters.md)参数。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">用户的[配置文件](./profile.md)。默认：default。</ArgTableRow>
<ArgTableRow arg="local-address" typ="super { address: ipAddr
 }">该用户隧道内的路由器地址。优先于配置文件中的设置。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="super { remote-address: ipAddr
 }">该用户隧道内的地址。优先于配置文件中的地址或地址池。</ArgTableRow>
<ArgTableRow arg="routes" typ="string">用户连接期间路由器添加的路由，格式为 `dst-address gateway metric`，例如 `192.168.50.0/24 10.0.0.5 1`。不接受其他格式。多条路由以逗号分隔。对 OpenVPN 忽略此项。</ArgTableRow>
<ArgTableRow arg="ipv6-routes" typ="string">用户连接期间路由器路由到该用户接口的 IPv6 网络，例如 `2001:db8:99::/64`。</ArgTableRow>
<ArgTableRow arg="remote-ipv6-prefix" typ="super { remote-prefix: ip6Prefix
 }">用户的 IPv6 前缀。路由器会将该前缀添加到用户接口的 [ND 前缀列表](../ipv6/nd/prefix.md) 中，使客户端能够通过无状态地址自动配置来配置地址。</ArgTableRow>
<ArgTableRow arg="limit-bytes-in" typ="num">用户在单个会话中可上传的字节数。达到该值时，路由器会断开用户连接。默认值：0，无限制。</ArgTableRow>
<ArgTableRow arg="limit-bytes-out" typ="num">用户在单个会话中可下载的字节数。达到该值时，路由器会断开用户连接。默认值：0，无限制。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="last-logged-out" typ="date">用户上次断开连接的时间。</ArgTableRow>
<ArgTableRow arg="last-caller-id" typ="string">用户上次连接时使用的地址。</ArgTableRow>
<ArgTableRow arg="last-disconnect-reason" typ="enum (peer-request | hung-up | idle-timeout | session-timeout | reset | reboot | port-error | nas-error | nas-request) { peer-request:1, hung-up:2, idle-timeout:4, session-timeout:5, reset:6, reboot:7, port-error:8, nas-error:9, nas-request:10 }">上次断开连接的原因，例如 `peer-request`（客户端断开连接）、`session-timeout`，或 `nas-request`（会话已在路由器上移除）。</ArgTableRow>
</ArgTable>
