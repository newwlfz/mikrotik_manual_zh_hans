---
sidebar_key: "cli-reference/user/settings"
sidebar_position: 5
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/user/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## user/settings
**类型：** 设置目录

在 [`/user`](/docs/cli-reference/user/docs/cli-reference/user) 中添加用户或使用 `/password` 更改密码时，将强制执行密码复杂度策略。完整指南请参阅 [用户](../../authentication-authorization-accounting.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="minimum-password-length" typ="num">密码最短可接受长度，以字符为单位。较短的密码会被拒绝，并提示 "password is too short - must be at least N characters"。取值范围 0 到 4294967295。默认值：0。</ArgTableRow>
<ArgTableRow arg="minimum-categories" typ="num">密码必须使用的字符类别数量，共四类：数字、小写字母、大写字母和符号。较弱的密码会被拒绝，并提示 "password is too weak - it must contain characters from at least N categories (digits, lower and upper case letters, symbols)"。取值范围 0 到 4。默认值：0。</ArgTableRow>
</ArgTable>
