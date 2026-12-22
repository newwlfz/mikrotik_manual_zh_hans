---
title: "file"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/file
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## file
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="S" typ="shared"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="file" mandatory="1"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (file | directory)"></ArgTableRow>
<ArgTableRow arg="contents" typ="string"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="size" typ="num"></ArgTableRow>
<ArgTableRow arg="last-modified" typ="date">最后修改日期和时间</ArgTableRow>
<ArgTableRow arg="package-name" typ="string"></ArgTableRow>
<ArgTableRow arg="package-version" typ="string"></ArgTableRow>
<ArgTableRow arg="package-build-time" typ="date"></ArgTableRow>
<ArgTableRow arg="package-architecture" typ="string"></ArgTableRow>
<ArgTableRow arg="url" typ="string" syscap="cloud-vpn"></ArgTableRow>
</ArgTable>
