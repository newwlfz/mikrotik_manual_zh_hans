---
sidebar_key: "cli-reference/caps-man/aaa"
sidebar_position: 1
title: "aaa"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/aaa
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## caps-man/aaa 
**软件包：** wireless-rep
**类型：** 设置目录

CAPsMAN 的 RADIUS 设置，用于 MAC 认证和计费。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="mac-format" typ="string">客户端 MAC 地址在 MAC 认证和 MAC 计费请求的 User-Name 中的写法。默认：XX:XX:XX:XX:XX:XX。</ArgTableRow>
<ArgTableRow arg="mac-mode" typ="enum (as-username | as-username-and-password) { as-username:0, as-username-and-password:1 }">
MAC 认证请求的密码。
- `as-username`（默认）- 空密码。
- `as-username-and-password` - 与 User-Name 的值相同。
</ArgTableRow>
<ArgTableRow arg="mac-caching" typ="alt { mac-caching-disable: enum (disabled) { disabled:0 }
, mac-caching-time: time
 }">RADIUS MAC 认证应答的缓存时长；`disabled` 表示每次都向 RADIUS 服务器询问。默认：disabled。</ArgTableRow>
<ArgTableRow arg="interim-update" typ="alt { interim-update-disable: enum (disabled) { disabled:0 }
, interim-update-time: time
 }">RADIUS 计费更新的默认间隔；RADIUS 服务器可通过 Acct-Interim-Interval 更改该间隔。默认：disabled。</ArgTableRow>
<ArgTableRow arg="called-format" typ="enum (mac:ssid | mac | ssid)">发送到 RADIUS 的 Called-Station-Id 格式：`mac`、`mac:ssid` 或 `ssid`。将其与 RADIUS 客户端条目中的 `called-id` 匹配。默认：mac:ssid。</ArgTableRow>
</ArgTable>
