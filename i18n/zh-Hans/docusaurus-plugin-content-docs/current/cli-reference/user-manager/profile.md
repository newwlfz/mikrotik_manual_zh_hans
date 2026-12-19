---
sidebar_key: "cli-reference/user-manager/profile"
sidebar_position: 9
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/profile
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/profile 
**包：** userman-5
**类型：** 目录

为用户规划。在 `/user-manager` 中配合 `use-profiles=yes` 使用。在 `/user-manager/user-profile` 中为用户分配配置文件。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the profile.</ArgTableRow>
<ArgTableRow arg="validity" typ="alt { validity: enum (unlimited) { unlimited:0 }
, validity: time
 }" mandatory="1">How long a user can use the profile, or `unlimited`.</ArgTableRow>
<ArgTableRow arg="name-for-users" typ="string">Name of the profile that users see on the web page.</ArgTableRow>
<ArgTableRow arg="starts-when" typ="enum (first-auth | assigned)">
When the validity time starts. Default: `assigned`.
- `assigned` - when the profile is given to the user.
- `first-auth` - at the first login of the user.
</ArgTableRow>
<ArgTableRow arg="price" typ="num">Price of the profile on the web page. Default: 0.</ArgTableRow>
<ArgTableRow arg="override-shared-users" typ="enum (off | unlimited) { off:-1, unlimited:0 }">Number of simultaneous sessions for users with this profile, or `unlimited`. It replaces `shared-users` of the user. Default: `off` (the value of the user applies).</ArgTableRow>
</ArgTable>
