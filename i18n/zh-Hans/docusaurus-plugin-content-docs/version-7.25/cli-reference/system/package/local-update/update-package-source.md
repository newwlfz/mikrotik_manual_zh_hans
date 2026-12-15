---
title: "update-package-source"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/package/local-update/update-package-source
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T21:45:56.639Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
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
<ArgTableRow arg="user" typ="string" mandatory="1">Username for accessing the local package server.</ArgTableRow>
<ArgTableRow arg="password" typ="string" mandatory="1">Password for accessing the local package server.</ArgTableRow>
</ArgTable>
