---
sidebar_key: "cli-reference/container/mounts"
sidebar_position: 7
title: "mounts"
source: https://manual.mikrotik.com/docs/cli-reference/container/mounts
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T18:40:02.084Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## container/mounts
**软件包：** container
**类型：** 目录

挂载列表：路由器上挂载到 Container 的目录。Container 通过 `mountlists` 使用这些目录。如果源目录不存在，则会创建该目录，并用镜像中目标目录的内容填充。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The entry is disabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">Name of the list.</ArgTableRow>
<ArgTableRow arg="src" typ="file">Directory on the router, for example `disk1/volumes/pihole/pihole`.</ArgTableRow>
<ArgTableRow arg="dst" typ="string" mandatory="1">Directory in the container, for example `/etc/pihole`.</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (rw | ro | rw,noexec | ro,noexec)"></ArgTableRow>
</ArgTable>
