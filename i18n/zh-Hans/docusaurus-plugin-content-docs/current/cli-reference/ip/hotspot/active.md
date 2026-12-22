---
sidebar_key: "cli-reference/ip/hotspot/active"
title: "active"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/active
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/active 
**类型：** 目录

`/ip/hotspot/active` 菜单列出已登录的用户。删除条目即可将用户注销。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="radius">会话由 RADIUS 服务器进行认证。</ArgTableRow>
<ArgTableRow arg="B" typ="blocked">在广告展示之前，该用户的网络访问被阻止。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="server" typ="enum">用户登录所在的 HotSpot 服务器。</ArgTableRow>
<ArgTableRow arg="user" typ="string">用户名。</ArgTableRow>
<ArgTableRow arg="domain" typ="string">用户的域（当域与用户名分开时）。</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">设备的 IP 地址。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="login-by" typ="string">会话的登录方式，例如 `http-chap`、`mac-cookie` 或 `trial`。`admin` 表示通过 `/ip/hotspot/active/login` 创建该会话。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">自登录以来的时间。</ArgTableRow>
<ArgTableRow arg="session-time-left" typ="time">用户被注销之前的时间，来自 `session-timeout` 或 `limit-uptime`。</ArgTableRow>
<ArgTableRow arg="idle-time" typ="time">自用户最后一次产生流量以来的时间。</ArgTableRow>
<ArgTableRow arg="idle-timeout" typ="time">应用于该会话的空闲超时。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="time">应用于该会话的保活超时。</ArgTableRow>
<ArgTableRow arg="bytes-in" typ="num">此会话中从用户接收的字节数。</ArgTableRow>
<ArgTableRow arg="bytes-out" typ="num">此会话中发送给用户的字节数。</ArgTableRow>
<ArgTableRow arg="packets-in" typ="num">本次会话中从该用户接收的数据包。</ArgTableRow>
<ArgTableRow arg="packets-out" typ="num">本次会话中发送给该用户的数据包。</ArgTableRow>
<ArgTableRow arg="limit-bytes-in" typ="num">该用户仍可发送的字节数。</ArgTableRow>
<ArgTableRow arg="limit-bytes-out" typ="num">该用户仍可接收的字节数。</ArgTableRow>
<ArgTableRow arg="limit-bytes-total" typ="num">用户仍可同时发送和接收的字节数。</ArgTableRow>
<ArgTableRow arg="advertisement" typ="enum (disabled | sleeping | pending | pending,block) { disabled:0, sleeping:1, pending:2, pending,block:3 }">该用户的通告状态。</ArgTableRow>
</ArgTable>
