---
sidebar_key: "cli-reference/user-manager/user/generate-voucher"
sidebar_position: 2
title: "generate-voucher"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/user/generate-voucher
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## user-manager/user/generate-voucher 
**包：** userman-5
**类型：** 命令

将指定用户的名称和密码，根据模板写入 `um5files/PRIVATE/GENERATED/vouchers` 中的一个文件。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="voucher-template" typ="enum">`um5files/PRIVATE/TEMPLATES/vouchers` 中的模板文件名：`printable_vouchers.html`、`export.csv`、`export.xml` 或自定义名称。</ArgTableRow>
</ArgTable>
