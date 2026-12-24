---
sidebar_key: "cli-reference/ip/hotspot/service-port"
sidebar_position: 7
title: "service-port"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/service-port
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## ip/hotspot/service-port 
**类型：** 目录

`/ip/hotspot/service-port` 菜单列出了 HotSpot 提供 helper 的协议及其端口。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">该 helper 已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="ports" typ="multi { port: num [1 .. 65535]
 }">helper 用于处理连接的端口。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">协议名称，例如 `ftp`。</ArgTableRow>
</ArgTable>
