---
sidebar_key: "cli-reference/system/package/local-update/update-package-source"
sidebar_position: 5
title: "update-package-source"
source: https://manual.mikrotik.com/docs/cli-reference/system/package/local-update/update-package-source
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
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
<ArgTableRow arg="user" typ="string" mandatory="1">本地包服务器的访问用户名。在服务器上，用户所属组需要具备 `read`、`winbox` 和 `ftp` 策略。</ArgTableRow>
<ArgTableRow arg="password" typ="string" mandatory="1">访问本地软件包服务器的密码。</ArgTableRow>
</ArgTable>
