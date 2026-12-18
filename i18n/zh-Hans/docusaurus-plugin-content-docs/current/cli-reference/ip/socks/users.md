---
sidebar_key: "cli-reference/ip/socks/users"
sidebar_position: 3
title: "users"
source: https://manual.mikrotik.com/docs/cli-reference/ip/socks/users
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T11:48:06.082Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/socks/users 
**类型：** 目录

SOCKS5 用户名/密码认证用户，适用于 [`/ip/socks`](/docs/cli-reference/ip/socks/docs/cli-reference/ip/socks) 的 `auth-method=password` 设置。新建用户默认启用。详情请参阅 [SOCKS](/docs/network-management)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled. The user cannot authenticate. New users are created enabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Username for SOCKS5 authentication.</ArgTableRow>
<ArgTableRow arg="password" typ="string" mandatory="1">Password for SOCKS5 authentication. Not shown in `print` output.</ArgTableRow>
<ArgTableRow arg="only-one" typ="bool"></ArgTableRow>
<ArgTableRow arg="rate-limit" typ="string">Rate limit applied to the user's proxied connections, in bits per second, for example `64000`.</ArgTableRow>
</ArgTable>
