---
sidebar_key: "cli-reference/ip/hotspot/walled-garden"
title: "walled-garden"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/walled-garden
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/walled-garden 
**类型：** 目录

`/ip/hotspot/walled-garden` 菜单列出设备在登录前可以发出的 HTTP 请求。`/ip/hotspot/walled-garden/ip` 的规则在此处显示为动态条目。请参阅 [HotSpot](../../../authentication-authorization-accounting/hotspot-captive-portal.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该规则已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该规则是动态的。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="server" typ="super { !
, server: enum
 }">规则适用的 HotSpot 服务器。</ArgTableRow>
<ArgTableRow arg="src-address" typ="super { !
, range: ipRange
 }">客户端的 IP 地址。</ArgTableRow>
<ArgTableRow arg="method" typ="super { !
, method: enum (GET | HEAD | POST | PUT | CONNECT | OPTIONS | DELETE | TRACE)
 }">请求的 HTTP 方法。</ArgTableRow>
<ArgTableRow arg="dst-host" typ="super { !
, host: string
 }">Web 服务器的主机名。必须与完整名称匹配。`*` 代表任意数量的字符，`?` 代表单个字符。以 `:` 开头的值为正则表达式。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="super { !
, ports: multi { ports: range [ .. 65535]
 }
 }">请求的 TCP 端口。</ArgTableRow>
<ArgTableRow arg="path" typ="super { !
, path: string
 }">请求的路径，即主机名之后的部分。匹配方式与 `dst-host` 相同。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (allow | deny)">`allow` - 请求无需登录即可通过。`deny` - 请求需要登录。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="dst-address" typ="super { !
, range: ipRange
 }">Web 服务器的 IP 地址。</ArgTableRow>
<ArgTableRow arg="hits" typ="num">匹配该规则的请求数。</ArgTableRow>
</ArgTable>
