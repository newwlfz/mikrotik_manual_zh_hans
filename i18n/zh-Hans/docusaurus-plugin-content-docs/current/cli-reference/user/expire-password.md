---
sidebar_key: "cli-reference/user/expire-password"
sidebar_position: 3
title: "expire-password"
source: https://manual.mikrotik.com/docs/cli-reference/user/expire-password
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## user/expire-password
**类型：** 命令

使所选用户的密码过期（在 [`/user`](/docs/cli-reference/user/docs/cli-reference/user) 中设置 `E` 标志）。用户在下一次交互登录时将被要求设置新密码；通过 `/user/set` 设置新密码也会清除该标志。完整指南请参阅 [用户](../../authentication-authorization-accounting.md)。
