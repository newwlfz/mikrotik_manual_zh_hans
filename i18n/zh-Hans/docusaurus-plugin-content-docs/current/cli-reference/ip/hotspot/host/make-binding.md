---
sidebar_key: "cli-reference/ip/hotspot/host/make-binding"
sidebar_position: 1
title: "make-binding"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/host/make-binding
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/host/make-binding
**类型：** 命令

`/ip/hotspot/host/make-binding` 命令会从主机在 `/ip/hotspot/ip-binding` 中创建一条条目。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="comment" typ="string">新绑定的注释。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (regular | bypassed | blocked) { regular:0, bypassed:1, blocked:2 }">新绑定的类型，请参阅 `/ip/hotspot/ip-binding`。</ArgTableRow>
</ArgTable>
