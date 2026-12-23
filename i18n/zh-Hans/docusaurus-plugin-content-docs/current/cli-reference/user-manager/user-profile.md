---
sidebar_key: "cli-reference/user-manager/user-profile"
title: "user-profile"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/user-profile
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## user-manager/user-profile 
**软件包：** userman-5
**类型：** Directory

用户配置文件。一个用户可以有多个配置文件，但一次只使用其中一个。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum" mandatory="1">用户名称。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum" mandatory="1">配置文件名称。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (waiting | running | running-active | used)">
- `waiting` - 配置文件已设置 `starts-when=first-auth`，但用户尚未登录。
- `running-active` - 用户当前正在使用的配置文件。
- `running` - 有效但未使用的配置文件。
- `used` - 有效期已结束。
</ArgTableRow>
<ArgTableRow arg="end-time" typ="alt { constant: enum (not-yet-running | unlimited)
, date: date
 }">配置文件有效期结束的日期和时间，或 `unlimited`，或 `not-yet-running`。</ArgTableRow>
</ArgTable>
