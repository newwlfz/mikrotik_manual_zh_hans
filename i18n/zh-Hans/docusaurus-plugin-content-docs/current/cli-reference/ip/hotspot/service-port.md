---
sidebar_key: "cli-reference/ip/hotspot/service-port"
sidebar_position: 7
title: "service-port"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/service-port
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/hotspot/service-port 
**类型：** 目录

`/ip/hotspot/service-port` 菜单列出了 HotSpot 提供 helper 的协议及其端口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The helper is disabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ports" typ="multi { port: num [1 .. 65535]
 }">Ports on which the helper handles connections.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Name of the protocol, for example `ftp`.</ArgTableRow>
</ArgTable>
