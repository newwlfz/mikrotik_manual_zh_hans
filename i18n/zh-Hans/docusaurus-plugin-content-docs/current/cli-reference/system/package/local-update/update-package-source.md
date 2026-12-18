---
sidebar_key: "cli-reference/system/package/local-update/update-package-source"
sidebar_position: 5
title: "update-package-source"
source: https://manual.mikrotik.com/docs/cli-reference/system/package/local-update/update-package-source
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:22:48.478Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/package/local-update/update-package-source
**类型：** 目录

获取软件包的服务器在此列表中定义。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }" mandatory="1">IP address of the local package server.</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">Username for accessing the local package server. On the server, the user's group needs the `read`, `winbox` and `ftp` policies.</ArgTableRow>
<ArgTableRow arg="password" typ="string" mandatory="1">Password for accessing the local package server.</ArgTableRow>
</ArgTable>
