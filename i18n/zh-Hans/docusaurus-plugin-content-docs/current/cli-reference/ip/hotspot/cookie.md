---
sidebar_key: "cli-reference/ip/hotspot/cookie"
sidebar_position: 2
title: "cookie"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/cookie
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T09:20:21.021Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/hotspot/cookie
**类型：** 目录

`/ip/hotspot/cookie` 菜单列出了 `cookie` 和 `mac-cookie` 登录方式的 Cookie。删除一个条目，使设备重新登录。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="M" typ="mac-cookie">MAC cookie, created by the `mac-cookie` login method.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="string">User name.</ArgTableRow>
<ArgTableRow arg="domain" typ="string">Domain of the user, if it is split from the user name.</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">MAC address of the device.</ArgTableRow>
<ArgTableRow arg="expires-in" typ="time">Time after which the cookie is removed.</ArgTableRow>
</ArgTable>
