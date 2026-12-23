---
sidebar_key: "cli-reference/user"
title: "user"
source: https://manual.mikrotik.com/docs/cli-reference/user
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## user 
**类型：** Directory

路由器管理用户账号。每个用户恰好属于一个 [组](/docs/cli-reference/docs/cli-reference/user/group)，该组授予用户拥有的权限（策略）。完整说明请参阅 [用户](/docs/cli-reference/docs/authentication-authorization-accounting/user)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="E" typ="expired">已通过 [`/user/expire-password`](/docs/cli-reference/user/expire-password) 使密码过期。用户在下一次交互式登录时会被要求设置新密码；设置新密码后将清除该标志。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">用户账户已被禁用，无法登录。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">登录用户名。允许使用字母、数字以及字符 `_` `.` `#` `-` `@`；名称必须以字母或数字结尾，且不能以 `.` 或 `-` 开头。</ArgTableRow>
<ArgTableRow arg="group" typ="enum" mandatory="1">为用户授予权限（策略）的用户组。</ArgTableRow>
<ArgTableRow arg="password" typ="string" mandatory="1">登录密码。可接受任意字符，包括空格、符号和 UTF-8。显式设置为空值（`password=""`）时，允许使用空密码登录。若已设置复杂度策略，则应用 [`/user/settings`](/docs/cli-reference/user/settings) 中的策略。</ArgTableRow>
<ArgTableRow arg="inactivity-timeout" typ="time">空闲超时时间，超过该时间后将对交互式控制台会话应用 `inactivity-policy`。范围为 00:01:00 至 1d00:00:00。默认值：10m。</ArgTableRow>
<ArgTableRow arg="inactivity-policy" typ="enum (none | logout | lockscreen)">
当 `inactivity-timeout` 到期时执行的操作：
- `none`（默认）- 空闲会话继续运行。
- `logout` - 关闭空闲会话，并显示消息“`<name>` was logged out due to inactivity”。
- `lockscreen` - 锁定会话（“Session is locked (Ctrl-D to Quit)”），并要求输入用户密码以恢复会话；密码错误时显示“Sorry, try again.”。
</ArgTableRow>
<ArgTableRow arg="address" typ="object { address: alt { address: ipPrefix
, address: ip6Prefix
 }
 }">IP 地址（带掩码）或 IPv6 前缀。设置后，用户只能从匹配的源地址登录；来自其他地址的登录请求将被拒绝。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="last-logged-in" typ="date">用户上次登录的日期和时间。</ArgTableRow>
</ArgTable>
