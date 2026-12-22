---
title: "renew"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/license/renew
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/license/renew 
**系统能力：** chr
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="account" typ="string">MikroTik.com 账户用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">MikroTik.com 账户密码。</ArgTableRow>
<ArgTableRow arg="level" typ="enum (p1 | p10 | p-unlimited) { p1:1, p10:2, p-unlimited:3 }">所需的 CHR 许可证级别。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">续订操作的状态。</ArgTableRow>
</ArgTable>
