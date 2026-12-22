---
sidebar_key: "cli-reference/user-manager/profile-limitation"
sidebar_position: 8
title: "profile-limitation"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/profile-limitation
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/profile-limitation
**软件包：** userman-5
**类型：** 目录

为该配置文件在指定的日期和时间段关联限制。如果配置文件中的限制未覆盖某个时间，则其用户无法登录。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="profile" typ="enum" mandatory="1">配置文件的名称。</ArgTableRow>
<ArgTableRow arg="limitation" typ="enum" mandatory="1">限制的名称。</ArgTableRow>
<ArgTableRow arg="from-time" typ="time">限制开始的时间。默认值：`0s`。</ArgTableRow>
<ArgTableRow arg="till-time" typ="time">限制结束的时间。默认值：`23h59m59s`。</ArgTableRow>
<ArgTableRow arg="weekdays" typ="ubit (sunday, monday, tuesday, wednesday, thursday, friday, saturday)">限制生效的星期几。默认：全部。</ArgTableRow>
</ArgTable>
