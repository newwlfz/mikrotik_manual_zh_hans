---
sidebar_key: "cli-reference/ip/hotspot/host/make-binding"
sidebar_position: 1
title: "make-binding"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/host/make-binding
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## ip/hotspot/host/make-binding
**类型：** 命令

`/ip/hotspot/host/make-binding` 命令会从主机在 `/ip/hotspot/ip-binding` 中创建一条条目。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="comment" typ="string">Comment of the new binding.</ArgTableRow>
<ArgTableRow arg="type" typ="enum (regular | bypassed | blocked) { regular:0, bypassed:1, blocked:2 }">Type of the new binding, see `/ip/hotspot/ip-binding`.</ArgTableRow>
</ArgTable>
