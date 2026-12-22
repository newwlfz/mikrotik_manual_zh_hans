---
title: "update-package-source"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/package/local-update/update-package-source
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/package/local-update/update-package-source
**类型：** 目录

获取软件包的服务器在此列表中定义。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }" mandatory="1">本地软件包服务器的 IP 地址。</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">用于访问本地软件包服务器的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string" mandatory="1">用于访问本地软件包服务器的密码。</ArgTableRow>
</ArgTable>
