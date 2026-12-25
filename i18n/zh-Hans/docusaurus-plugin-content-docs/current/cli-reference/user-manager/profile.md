---
sidebar_key: "cli-reference/user-manager/profile"
sidebar_position: 9
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/profile
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## user-manager/profile 
**包：** userman-5
**类型：** 目录

为用户规划。在 `/user-manager` 中配合 `use-profiles=yes` 使用。在 `/user-manager/user-profile` 中为用户分配配置文件。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="validity" typ="alt { validity: enum (unlimited) { unlimited:0 }
, validity: time
 }" mandatory="1">用户可以使用该配置文件的时长，或 `unlimited`。</ArgTableRow>
<ArgTableRow arg="name-for-users" typ="string">用户在网页上看到的配置文件名称。</ArgTableRow>
<ArgTableRow arg="starts-when" typ="enum (first-auth | assigned)">
有效期开始的时间。默认值：`assigned`。
- `assigned` - 将配置文件分配给用户时。
- `first-auth` - 用户首次登录时。
</ArgTableRow>
<ArgTableRow arg="price" typ="num">网页上显示的套餐价格。默认值：0。</ArgTableRow>
<ArgTableRow arg="override-shared-users" typ="enum (off | unlimited) { off:-1, unlimited:0 }">使用此配置文件的用户的同时会话数，或 `unlimited`。该参数会替换用户的 `shared-users`。默认值：`off`（使用用户的值）。</ArgTableRow>
</ArgTable>
