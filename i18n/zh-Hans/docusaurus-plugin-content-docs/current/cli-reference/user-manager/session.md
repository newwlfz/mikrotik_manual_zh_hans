---
sidebar_key: "cli-reference/user-manager/session"
title: "session"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/session
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/session
**软件包：** userman-5
**类型：** 目录

用户的活动会话和已结束会话。仅当路由器发送计费信息时，才会列出会话。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="A" typ="active">请提供需要翻译的文档内容。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">用户名称。</ArgTableRow>
<ArgTableRow arg="acct-session-id" typ="string">来自路由器的会话 ID。</ArgTableRow>
<ArgTableRow arg="acct-multi-session-id" typ="string"></ArgTableRow>
<ArgTableRow arg="nas-port-type" typ="enum (async | sync | isdn-sync | isdn-sync-v120 | isdn-sync-v110 | virtual | piafs | hdlc | x25 | x75 | g3-fax | sdsl | adsl-cap | adsl-dmt | idsl | ethernet | dsl | cable | wireless | wireless-802.11) { async:0, sync:1, isdn-sync:2, isdn-sync-v120:3, isdn-sync-v110:4, virtual:5, piafs:6, hdlc:7, x25:8, x75:9, g3-fax:10, sdsl:11, adsl-cap:12, adsl-dmt:13, idsl:14, ethernet:15, dsl:16, cable:17, wireless:18, wireless-802.11:19 }">来自路由器的端口类型，例如 PPP 隧道使用 `virtual`。</ArgTableRow>
<ArgTableRow arg="nas-port-id" typ="string">来自路由器的端口名称。</ArgTableRow>
<ArgTableRow arg="nas-ip-address" typ="alt { ip-address: ipAddr
, ipv6-address: ip6Addr
 }">路由器的地址。</ArgTableRow>
<ArgTableRow arg="nas-identifier" typ="string">路由器的标识。</ArgTableRow>
<ArgTableRow arg="calling-station-id" typ="string">用户的 Calling-Station-Id：用户连接所用的地址或 MAC 地址。</ArgTableRow>
<ArgTableRow arg="user-address" typ="ipAddr">用户在会话中的 IP 地址。</ArgTableRow>
<ArgTableRow arg="status" typ="ubit (start, stop, interim, close-acked, expired)">会话收到的计费消息（`start`、`interim`、`stop`），以及已关闭会话的 `close-acked`。已关闭的会话也可能带有 `expired`。</ArgTableRow>
<ArgTableRow arg="started" typ="date">会话开始时的日期和时间。</ArgTableRow>
<ArgTableRow arg="ended" typ="date">会话结束时的日期和时间。</ArgTableRow>
<ArgTableRow arg="terminate-cause" typ="enum (user-request | lost-carrier | lost-service | idle-timeout | session-timeout | admin-reset | admin-reboot | port-error | nas-error | nas-request | nas-reboot | port-unneeded | port-preempted | port-suspended | service-unavailable | callback | user-error | host-request | supplicant-restart | reauthentication-failure | port-reinitialized | port-administratively-disabled | um-user-deleted | um-user-disabled | um-admin-request | um-nas-rebooted | um-simultaneous-sessions | um-limits-reached | um-limits-changed | um-unknown) { user-request:1, lost-carrier:2, lost-service:3, idle-timeout:4, session-timeout:5, admin-reset:6, admin-reboot:7, port-error:8, nas-error:9, nas-request:10, nas-reboot:11, port-unneeded:12, port-preempted:13, port-suspended:14, service-unavailable:15, callback:16, user-error:17, host-request:18, supplicant-restart:19, reauthentication-failure:20, port-reinitialized:21, port-administratively-disabled:22 }">会话结束的原因，例如 `user-request` 或 `um-limits-reached`。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">会话的持续时间。</ArgTableRow>
<ArgTableRow arg="download" typ="num">发送给用户的字节数。</ArgTableRow>
<ArgTableRow arg="upload" typ="num">从用户接收的字节数。</ArgTableRow>
<ArgTableRow arg="last-accounting-packet" typ="date">最后一条计费消息的日期和时间。</ArgTableRow>
</ArgTable>
