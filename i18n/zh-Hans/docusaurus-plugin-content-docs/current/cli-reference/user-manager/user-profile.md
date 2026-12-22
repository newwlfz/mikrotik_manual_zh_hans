---
sidebar_key: "cli-reference/user-manager/user-profile"
title: "user-profile"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/user-profile
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## user-manager/user-profile
**软件包：** userman-5
**类型：** 目录

用户配置文件。一个用户可以有多个配置文件，但一次只使用其中一个。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum" mandatory="1">Name of the user.</ArgTableRow>
<ArgTableRow arg="profile" typ="enum" mandatory="1">Name of the profile.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (waiting | running | running-active | used)">
- `waiting` - the profile has `starts-when=first-auth` and the user has not logged in yet.
- `running-active` - the profile that the user has now.
- `running` - a valid profile that is not in use.
- `used` - the validity time is over.
</ArgTableRow>
<ArgTableRow arg="end-time" typ="alt { constant: enum (not-yet-running | unlimited)
, date: date
 }">Date and time when the validity of the profile ends, `unlimited`, or `not-yet-running`.</ArgTableRow>
</ArgTable>
