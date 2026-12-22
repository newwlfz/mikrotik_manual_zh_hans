---
sidebar_key: "cli-reference/ip/hotspot/service-port"
sidebar_position: 7
title: "service-port"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/service-port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/service-port 
**类型：** 目录

`/ip/hotspot/service-port` 菜单列出了 HotSpot 提供 helper 的协议及其端口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该 helper 已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ports" typ="multi { port: num [1 .. 65535]
 }">helper 用于处理连接的端口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">协议名称，例如 `ftp`。</ArgTableRow>
</ArgTable>
