---
sidebar_key: "cli-reference/user-manager/user/generate-voucher"
sidebar_position: 2
title: "generate-voucher"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/user/generate-voucher
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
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
<ArgTableRow arg="voucher-template" typ="enum">Name of a template file in `um5files/PRIVATE/TEMPLATES/vouchers`: `printable_vouchers.html`, `export.csv`, `export.xml` or your own.</ArgTableRow>
</ArgTable>
