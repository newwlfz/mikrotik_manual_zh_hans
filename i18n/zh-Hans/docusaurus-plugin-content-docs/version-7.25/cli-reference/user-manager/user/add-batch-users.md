---
title: "add-batch-users"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user-manager/user/add-batch-users
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T02:40:14.265Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

-----------

## user-manager/user/add-batch-users 
**软件包：** userman-5
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="username-length" typ="num"></ArgTableRow>
<ArgTableRow arg="number-of-users" typ="num"></ArgTableRow>
<ArgTableRow arg="username-prefix" typ="string"></ArgTableRow>
<ArgTableRow arg="password-length" typ="enum (empty | same-as-username)"></ArgTableRow>
<ArgTableRow arg="username-characters" typ="ubit (uppercase, lowercase, numbers)"></ArgTableRow>
<ArgTableRow arg="password-characters" typ="ubit (uppercase, lowercase, numbers)"></ArgTableRow>
<ArgTableRow arg="profile" typ="enum"></ArgTableRow>
<ArgTableRow arg="group" typ="enum"></ArgTableRow>
<ArgTableRow arg="caller-id" typ="enum (bind)"></ArgTableRow>
<ArgTableRow arg="shared-users" typ="enum (unlimited) { unlimited:0x0 }"></ArgTableRow>
<ArgTableRow arg="disabled" typ="bool"></ArgTableRow>
<ArgTableRow arg="comment" typ="string"></ArgTableRow>
</ArgTable>
