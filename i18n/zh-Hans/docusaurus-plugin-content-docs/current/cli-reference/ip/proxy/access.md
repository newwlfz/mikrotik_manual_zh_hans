---
sidebar_key: "cli-reference/ip/proxy/access"
title: "access"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy/access
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/proxy/access 
**类型：** Directory

允许、拒绝、重定向或更改代理客户端请求的规则，适用于 HTTP 和 HTTPS（`CONNECT`）请求。代理按从上到下的顺序检查规则，第一条匹配的规则决定处理结果。未匹配任何规则的请求将被允许。未设置匹配条件的规则匹配所有请求。在匹配器值前加上 `!` 前缀可对其取反，例如 `src-address=!192.168.88.0/24`。示例请参阅 [Web Proxy](/docs/network-management/proxy/web-proxy)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled。该规则不被使用。新建规则默认启用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="super { !
, range: alt { ip4: ipRange
, ip6: ip6Prefix
 }
 }">客户端的地址：IPv4 地址、地址范围或前缀，或 IPv6 前缀。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="super { !
, range: alt { ip4: ipRange
, ip6: ip6Prefix
 }
 }">代理所连接服务器的地址，即请求中主机名解析后的地址。格式与 `src-address` 相同。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="super { !
, ports: multi { ports: range [ .. 65535]
 }
 }">服务器的端口，对于 HTTPS 请求则为 `CONNECT` 隧道的端口。可为单个端口、端口范围或以逗号分隔的列表，例如 `dst-port=!443`。</ArgTableRow>
<ArgTableRow arg="local-port" typ="super { !
, port: num [0 .. 65535]
 }">请求到达的代理端口。当 [`/ip/proxy`](/docs/cli-reference/ip/proxy/docs/cli-reference/ip/proxy) 中的 `port` 列出多个端口时使用。</ArgTableRow>
<ArgTableRow arg="dst-host" typ="super { !
, host: string
 }">
请求的主机名；对于 HTTPS 请求，为 `CONNECT` 隧道的主机。该值必须与完整名称匹配，且不区分大小写，因此 `example.com` 不匹配 `www.example.com`。
- 通配符：`*` 匹配任意字符，`?` 匹配单个字符，例如 `*.example.com`。
- 以 `:` 开头的值为正则表达式，可匹配名称的任意部分：`:mail` 匹配 `mail.example.com`。使用 `^` 和 `$` 将其锚定，例如 `:^www`。
</ArgTableRow>
<ArgTableRow arg="path" typ="super { !
, path: string
 }">
所请求 URL 的路径，包括查询字符串，例如 `/music/a.mp3?x=1`。通配符和正则表达式的工作方式与 `dst-host` 中相同。
- 通配符必须匹配包括查询字符串在内的整个路径，因此 `*.mp3` 匹配 `/music/a.mp3`，但不匹配 `/music/a.mp3?x=1`。
- 路径始终以 `/` 开头，因此路由器会拒绝 `music/*` 这样的值，因为它永远无法匹配。
- HTTPS 请求没有路径，因此包含 `path` 的规则永远不会匹配它们。
</ArgTableRow>
<ArgTableRow arg="method" typ="super { !
, method: enum (GET | HEAD | POST | PUT | CONNECT | OPTIONS | DELETE | TRACE)
 }">请求的 HTTP 方法：`GET`、`HEAD`、`POST`、`PUT`、`CONNECT`、`OPTIONS`、`DELETE` 或 `TRACE`。代理客户端使用 `CONNECT` 请求 HTTPS 页面。这些方法定义在 [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110#name-methods) 中。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (allow | deny | redirect | url-append)">
代理对匹配请求的处理方式。
- `allow`（默认）：放行请求。
- `deny`：返回 HTTP 403 错误页面。
- `redirect`：返回 HTTP 307，并将 `action-data` 中的 URL 作为新位置。
- `url-append`：将 `action-data` 中的文本追加到所请求 URL 的末尾（位于路径和查询字符串之后），然后放行请求。
</ArgTableRow>
<ArgTableRow arg="action-data" typ="string">重定向 URL 或追加 URL。当 `action=redirect` 时，表示将客户端重定向到的 URL，例如 `http://intranet.example.com/blocked.html`。当 `action=url-append` 时，表示原样追加到所请求 URL 末尾的文本，不加分隔符。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hits" typ="num">该规则匹配的请求数。可使用 [`reset-counters`](/docs/cli-reference/ip/proxy/access/reset-counters) 或 [`reset-counters-all`](/docs/cli-reference/ip/proxy/access/reset-counters-all) 重置该计数。</ArgTableRow>
</ArgTable>
