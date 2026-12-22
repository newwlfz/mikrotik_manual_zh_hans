---
sidebar_key: "cli-reference/user-manager/user/generate-voucher"
sidebar_position: 2
title: "generate-voucher"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/user/generate-voucher
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/user/generate-voucher 
**包：** userman-5
**类型：** 命令

将指定用户的名称和密码，根据模板写入 `um5files/PRIVATE/GENERATED/vouchers` 中的一个文件。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="voucher-template" typ="enum">`um5files/PRIVATE/TEMPLATES/vouchers` 中的模板文件名：`printable_vouchers.html`、`export.csv`、`export.xml` 或自定义名称。</ArgTableRow>
</ArgTable>
