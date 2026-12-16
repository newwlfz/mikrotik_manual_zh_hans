---
title: "expire-password"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user/expire-password
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T02:11:50.734Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## user/expire-password
**类型：** 命令

使所选用户的密码过期（在 [`/user`](/docs/cli-reference) 中设置 `E` 标志）。用户在下一次交互登录时将被要求设置新密码；通过 `/user/set` 设置新密码也会清除该标志。完整指南请参阅 [用户](/docs/authentication-authorization-accounting/user)。
