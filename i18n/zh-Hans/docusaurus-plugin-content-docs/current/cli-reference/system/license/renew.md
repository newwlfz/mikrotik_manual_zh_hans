---
sidebar_key: "cli-reference/system/license/renew"
sidebar_position: 3
title: "renew"
source: https://manual.mikrotik.com/docs/cli-reference/system/license/renew
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## system/license/renew 
**系统能力：** chr
**类型：** 命令

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="account" typ="string">MikroTik.com 账户用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">MikroTik.com 账户密码。</ArgTableRow>
<ArgTableRow arg="level" typ="enum (p1 | p10 | p-unlimited) { p1:1, p10:2, p-unlimited:3 }">所需的 CHR 许可证级别。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="status" typ="string">续订操作的状态。</ArgTableRow>
</ArgTable>
