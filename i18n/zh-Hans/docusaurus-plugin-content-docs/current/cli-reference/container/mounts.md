---
sidebar_key: "cli-reference/container/mounts"
sidebar_position: 7
title: "mounts"
source: https://manual.mikrotik.com/docs/cli-reference/container/mounts
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## container/mounts
**软件包：** container
**类型：** 目录

挂载列表：路由器上挂载到 Container 的目录。Container 通过 `mountlists` 使用这些目录。如果源目录不存在，则会创建该目录，并用镜像中目标目录的内容填充。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">列表的名称。</ArgTableRow>
<ArgTableRow arg="src" typ="file">路由器上的目录，例如 `disk1/volumes/pihole/pihole`。</ArgTableRow>
<ArgTableRow arg="dst" typ="string" mandatory="1">Container 中的目录，例如 `/etc/pihole`。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (rw | ro | rw,noexec | ro,noexec)"></ArgTableRow>
</ArgTable>
