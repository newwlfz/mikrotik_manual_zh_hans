---
sidebar_key: "cli-reference/user/expire-password"
sidebar_position: 3
title: "expire-password"
source: https://manual.mikrotik.com/docs/cli-reference/user/expire-password
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:52:23.961Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## user/expire-password
**类型：** 命令

使所选用户的密码过期（在 [`/user`](/docs/cli-reference/user/docs/cli-reference/user) 中设置 `E` 标志）。用户在下一次交互登录时将被要求设置新密码；通过 `/user/set` 设置新密码也会清除该标志。完整指南请参阅 [用户](/docs/authentication-authorization-accounting)。
