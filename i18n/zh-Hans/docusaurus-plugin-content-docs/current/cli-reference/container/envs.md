---
sidebar_key: "cli-reference/container/envs"
sidebar_position: 3
title: "envs"
source: https://manual.mikrotik.com/docs/cli-reference/container/envs
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## container/envs
**软件包：** container
**类型：** 目录

环境变量列表。Container 通过 `envlists` 使用这些环境变量。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The entry is disabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">Name of the list.</ArgTableRow>
<ArgTableRow arg="key" typ="string" mandatory="1">Name of the variable.</ArgTableRow>
<ArgTableRow arg="value" typ="string" mandatory="1">Value of the variable.</ArgTableRow>
</ArgTable>
