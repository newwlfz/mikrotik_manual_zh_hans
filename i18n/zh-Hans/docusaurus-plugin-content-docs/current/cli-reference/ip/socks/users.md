---
sidebar_key: "cli-reference/ip/socks/users"
sidebar_position: 3
title: "users"
source: https://manual.mikrotik.com/docs/cli-reference/ip/socks/users
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/socks/users 
**类型：** 目录

SOCKS5 用户名/密码认证用户，适用于 [`/ip/socks`](/docs/cli-reference/ip/socks/docs/cli-reference/ip/socks) 的 `auth-method=password` 设置。新建用户默认启用。详情请参阅 [SOCKS](../../../network-management.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">禁用。用户无法通过身份验证。新建用户默认启用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">用于 SOCKS5 身份验证的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string" mandatory="1">用于 SOCKS5 身份验证的密码。不在 `print` 输出中显示。</ArgTableRow>
<ArgTableRow arg="only-one" typ="bool"></ArgTableRow>
<ArgTableRow arg="rate-limit" typ="string">应用于该用户代理连接的速率限制，单位为 bit/s，例如 `64000`。</ArgTableRow>
</ArgTable>
