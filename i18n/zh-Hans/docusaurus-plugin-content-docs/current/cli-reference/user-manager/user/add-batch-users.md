---
sidebar_key: "cli-reference/user-manager/user/add-batch-users"
sidebar_position: 1
title: "add-batch-users"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/user/add-batch-users
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/user/add-batch-users 
**软件包：** userman-5
**类型：** 命令

创建使用随机用户名和密码的用户。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="username-length" typ="num">名称中随机字符的数量。</ArgTableRow>
<ArgTableRow arg="number-of-users" typ="num">要创建的用户数量。</ArgTableRow>
<ArgTableRow arg="username-prefix" typ="string">每个名称开头的文本。</ArgTableRow>
<ArgTableRow arg="password-length" typ="enum (empty | same-as-username)">密码中的字符数量。</ArgTableRow>
<ArgTableRow arg="username-characters" typ="ubit (uppercase, lowercase, numbers)">名称的字符：`lowercase`、`uppercase`、`numbers`。</ArgTableRow>
<ArgTableRow arg="password-characters" typ="ubit (uppercase, lowercase, numbers)">密码的字符：`lowercase`、`uppercase`、`numbers`。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">分配给新用户的配置文件。</ArgTableRow>
<ArgTableRow arg="group" typ="enum">新用户所属的组。</ArgTableRow>
<ArgTableRow arg="caller-id" typ="enum (bind)">新用户的 `caller-id`。</ArgTableRow>
<ArgTableRow arg="shared-users" typ="enum (unlimited) { unlimited:0x0 }">新用户的 `shared-users`。</ArgTableRow>
<ArgTableRow arg="disabled" typ="bool">创建用户时将其设为禁用状态。</ArgTableRow>
<ArgTableRow arg="comment" typ="string">新用户的备注。</ArgTableRow>
</ArgTable>
