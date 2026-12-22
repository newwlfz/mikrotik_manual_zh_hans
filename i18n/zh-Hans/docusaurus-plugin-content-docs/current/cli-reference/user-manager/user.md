---
sidebar_key: "cli-reference/user-manager/user"
title: "user"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/user
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/user
**软件包：** userman-5
**类型：** 目录

User Manager 的用户。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">已禁用。用户无法登录。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">用户名称。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用户的密码。</ArgTableRow>
<ArgTableRow arg="otp-secret" typ="string">用于基于时间的一次性密码的密钥，采用 Base32 格式。设置后，用户必须在密码后附加当前的六位验证码。每个验证码仅可用于一次登录。</ArgTableRow>
<ArgTableRow arg="group" typ="enum">用户所属的组。默认值：`default`。</ArgTableRow>
<ArgTableRow arg="shared-users" typ="enum (unlimited) { unlimited:0 }">同时会话的数量，或 `unlimited`。达到上限时，将拒绝新的登录并断开最早的会话。默认值：1。</ArgTableRow>
<ArgTableRow arg="caller-id" typ="enum (bind)">仅当请求的 Calling-Station-Id 具有此值时才允许登录。</ArgTableRow>
<ArgTableRow arg="attributes" typ="object { attribute-value: super { attribute: enum
, [value] :string
 }
 }">在 Access-Accept 中为该用户发送的属性，以 `Name:value` 形式表示，并用逗号分隔。</ArgTableRow>
</ArgTable>
