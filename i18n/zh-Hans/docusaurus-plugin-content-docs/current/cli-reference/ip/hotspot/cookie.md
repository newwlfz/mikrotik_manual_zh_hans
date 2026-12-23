---
sidebar_key: "cli-reference/ip/hotspot/cookie"
sidebar_position: 2
title: "cookie"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/cookie
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## ip/hotspot/cookie
**类型：** 目录

`/ip/hotspot/cookie` 菜单列出了 `cookie` 和 `mac-cookie` 登录方式的 Cookie。删除一个条目，使设备重新登录。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="M" typ="mac-cookie">MAC cookie，由 `mac-cookie` 登录方法创建。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="string">用户名。</ArgTableRow>
<ArgTableRow arg="domain" typ="string">用户的域（当域与用户名分开时）。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="expires-in" typ="time">在此时间之后，cookie 将被移除。</ArgTableRow>
</ArgTable>
