---
sidebar_key: "network-management/proxy/web-proxy"
sidebar_position: 1
title: "Web Proxy"
description: "RouterOS Web Proxy 为网络中的客户端获取 Web 内容。它按主机名、路径和方法过滤请求，缓存纯 HTTP 内容，通过上级代理转发请求，并可作为常规代理或透明代理使用。"
tags:
  - 'proxy'
  - 'firewall'
  - 'caching'
source: https://manual.mikrotik.com/docs/network-management/proxy/web-proxy
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**Sub-menu:** `/ip/proxy`

Web Proxy 接受来自你网络中的客户端的 Web 请求，并替客户端从服务器获取内容。可用于：

- 按客户端、主机名、路径或 HTTP 方法允许、拒绝或重定向请求。
- 将纯 HTTP 内容缓存到路由器上的 RAM 或磁盘中。
- 通过另一个代理（父代理）发送请求。

客户端通过以下两种方式之一使用代理。普通代理客户端（例如配置了代理设置的浏览器）会将其所有 Web 请求（HTTP 和 HTTPS）发送到代理。在透明模式下，防火墙规则会将客户端的纯 HTTP 连接重定向到代理，客户端无需任何设置。

HTTPS 内容在客户端与服务器之间加密，因此代理仅对其进行中继。路由器可以按主机名、地址和端口允许或拒绝 HTTPS 连接，但无法查看请求路径或缓存内容，也无法在透明模式下接收 HTTPS 连接。按路径过滤和缓存仅适用于纯 HTTP。

Web Proxy 默认禁用。在 `home` 和 `basic` [Device-mode](/docs/system-information-and-utilities/device-mode) 下不可用。

## 设置常规代理 {#set-up-a-regular-proxy}

启用代理：

```ros
/ip/proxy/set enabled=yes
```

代理在路由器的所有 IPv4 和 IPv6 地址上监听 TCP 端口 8080。如需使用其他端口，请设置 `port`，例如 `port=8080,3128`。

在浏览器或操作系统的代理设置中，输入路由器的地址（例如 `192.168.88.1`）和端口 8080，HTTP 与 HTTPS 均使用该设置。要在计算机上使用 curl 测试代理：

```bash
curl -x http://192.168.88.1:8080 -I http://example.com/
```

### 仅允许你的客户端 {#allow-only-your-clients}

任何人都能访问的代理就是开放代理：其他人可以通过它发送流量，并隐藏流量的来源。默认防火墙配置会丢弃并非来自 LAN 的发往路由器的连接，这也会保护代理。如果你的防火墙接受来自其他网络的连接，请丢弃并非来自 LAN 的代理连接，IPv4 和 IPv6 均需处理：

```ros
/ip/firewall/filter/add chain=input protocol=tcp dst-port=8080 in-interface-list=!LAN action=drop comment="web proxy: LAN only"
/ipv6/firewall/filter/add chain=input protocol=tcp dst-port=8080 in-interface-list=!LAN action=drop comment="web proxy: LAN only"
```

将这些规则移到任何接受这些连接的规则之前。

代理可向任意端口建立 HTTPS 隧道（`CONNECT` 方法）。若仅允许隧道连接到 HTTPS 端口 443：

```ros
/ip/proxy/access/add method=CONNECT dst-port=!443 action=deny
```

## 配置透明代理 {#set-up-a-transparent-proxy}

在透明模式下，目的 NAT 规则会将客户端的 HTTP 连接重定向到代理端口，客户端无需进行代理设置：

```ros
/ip/proxy/set enabled=yes
/ip/firewall/nat/add chain=dstnat protocol=tcp dst-port=80 in-interface-list=LAN action=redirect to-ports=8080 comment="transparent web proxy"
```

代理连接到请求中指定的主机（`Host` 标头），而不是客户端所连接的地址。

透明模式仅适用于纯 HTTP。不要将 HTTPS（端口 443）重定向到代理：代理不接受 TLS 连接，重定向后的 HTTPS 连接会失败。

同一个代理可同时为普通客户端和透明客户端提供服务。

## 检查与故障排除 {#check-and-troubleshoot}

`/ip/proxy/monitor` 显示代理是否运行、其已打开的连接，以及从缓存中应答了多少个请求（`hits`）：

```ros
[admin@MikroTik] > /ip/proxy/monitor once
                 status: running
                 uptime: 35s
     client-connections: 0
     server-connections: 5
               requests: 313
                   hits: 69
             cache-used: 0KiB
         total-ram-used: 0KiB
  received-from-servers: 10090KiB
        sent-to-clients: 12126KiB
   hits-sent-to-clients: 1920KiB
```

`/ip/proxy/connections/print` 列出已打开的连接：`C` 表示来自客户端的连接，`S` 表示到服务器的连接。

要记录每个请求，请为 `web-proxy` 主题添加一条日志规则：

```ros
/system/logging/add topics=web-proxy,!debug
```

每个请求的日志包含客户端地址、方法、URL、访问列表的动作，以及代理是否从缓存中应答：

```text
web-proxy,account 192.168.88.10 GET http://example.com/  action=allow cache=MISS
web-proxy,account 192.168.88.10 CONNECT example.com:443  action=allow cache=MISS
```

未启用 `!debug` 时，日志还会显示每个请求和响应的标头。

常见问题：

- 浏览器显示 `ERROR: Forbidden` 和 `Access Denied`：匹配到了 `action=deny` 的访问规则。`/ip/proxy/access/print` 的 `hits` 列会显示是哪条规则。
- HTTPS 站点在透明模式下无法打开：透明模式仅适用于 HTTP。只重定向端口 80。
- `ERROR: Gateway Timeout`：代理无法连接到服务器或父代理。页面会显示原因，例如 `Operation timed out`。
- 没有任何内容从缓存返回：大多数站点使用 HTTPS，代理无法缓存 HTTPS，且许多 HTTP 响应不可缓存。相关条件列在缓存章节中。

## 过滤请求 {#filter-requests}

访问列表 `/ip/proxy/access` 决定代理响应哪些请求。路由器从上到下依次检查规则，第一条匹配的规则即为最终结果。未匹配任何规则的请求会被放行。当规则的所有匹配条件都匹配时，该规则才匹配；没有匹配条件的规则会匹配所有请求。

主机名和路径的匹配规则如下：

- 值必须与完整的主机名或路径匹配。`dst-host=example.com` 不匹配 `www.example.com`。
- `*` 匹配任意数量的字符，`?` 匹配一个字符。`dst-host=*.example.com` 匹配 `example.com` 中的所有主机，但不匹配 `example.com` 本身。
- 主机名匹配不区分大小写。
- `path` 以 `/` 开头，并包含查询字符串。`path=*.mp3` 匹配 `/music/song.mp3`，但不匹配 `/music/song.mp3?id=1`。
- 以 `:` 开头的值是正则表达式，它会匹配值的任意部分：`dst-host=:ads` 匹配所有包含 `ads` 的主机名。使用 `^` 和 `$` 匹配开头和结尾。
- HTTPS 请求有主机名和端口，但没有路径，因此 `path` 规则永远不会匹配它们。

拒绝某个站点及其所有子域：

```ros
/ip/proxy/access
add dst-host=example.com action=deny
add dst-host=*.example.com action=deny
```

拒绝下载某些文件类型：

```ros
/ip/proxy/access
add path=*.exe action=deny
add path=*.zip action=deny
```

仅针对一个网络拒绝某个网站：

```ros
/ip/proxy/access/add src-address=192.168.88.0/24 dst-host=*.example.net action=deny
```

仅允许部分网站，并拒绝所有其他网站：

```ros
/ip/proxy/access
add dst-host=*.example.com action=allow
add action=deny
```

代理可以不拒绝请求，而是将浏览器重定向到另一页面。客户端会收到指向 `action-data` 中 URL 的 HTTP 307 重定向：

```ros
/ip/proxy/access/add dst-host=*.example.net action=redirect action-data=http://intranet.example.com/blocked.html
```

### 错误页面 {#error-page}

对于被拒绝的请求，代理会返回一个错误页面（HTTP 403），其中将 `cache-administrator` 列为联系人；该页面同样用于其他错误。要更改此页面，请将默认模板写入路由器的文件：

```ros
/ip/proxy/reset-html
```

此操作会创建 `webproxy/error.html`。编辑该文件或将其替换为自己的 HTML，代理会立即使用新页面。模板可以使用以下变量：

- `$(status)` - HTTP 状态，例如 `Forbidden`。
- `$(url)` - 请求的 URL。
- `$(error)` - 原因，例如 `Access Denied`。
- `$(admin)` - `cache-administrator` 的值。
- `$(signature)` - 包含时间和代理地址的一行。

`/ip/proxy/reset-html` 恢复默认页面。

## Cache

代理会存储它抓取的普通 HTTP 内容，并在下一个客户端请求同一 URL 时发送该内容，而无需再次从服务器获取。代理运行时缓存默认开启，且缓存位于 RAM 中。

```mermaid
sequenceDiagram
    participant U as User
    participant P as Web proxy
    participant S as Web server
    Note over P: No cached copy
    U->>P: Request
    P->>S: Request
    S->>P: Response
    P->>U: Response, stored in the cache
    Note over P: Cached copy
    U->>P: Request
    P->>U: Response from the cache
```

当以下所有条件均成立时，代理才会存储响应：

- 请求使用 `GET` 方法，且响应状态为 200（OK）或 301（Moved Permanently）。其他响应（例如 302 重定向和 404 错误）不会被存储。
- 响应包含 `Last-Modified` 或 `ETag` 标头，且不包含 `Expires` 标头。
- 响应未标记为 `Cache-Control: no-store` 或 `Cache-Control: private`。
- 响应不大于 `max-cache-object-size`（默认 2048 KiB）。
- `/ip/proxy/cache` 中没有任何 `deny` 规则匹配该请求。

当存储的对象带有 `Last-Modified` 标头，且其 URL 不包含查询字符串（`?`）时，代理会直接从缓存返回响应，而不向服务器发起请求。对于其他已存储的对象，代理会在每次请求时向服务器询问该对象是否已更改。

大多数 Web 内容通过 HTTPS 发送，其余内容中也有很大一部分是针对每次请求生成的，因此缓存能够应答的流量占比通常很小。

来自缓存的响应带有 `X-Cache: HIT` 标头。路由器还会用 DSCP 4（`cache-hit-dscp`）标记其数据包，因此可以在防火墙和队列规则中匹配这些数据包。代理不会存储 `Set-Cookie` 标头，因此客户端绝不会获取到另一个客户端的 Cookie。

### 缓存大小和存储 {#cache-size-and-storage}

在默认的 `max-cache-size=unlimited` 下，RAM 缓存可以使用路由器的大部分可用内存。对于运行其他服务的路由器，请以 KiB 为单位设置上限，例如 64 MiB：

```ros
/ip/proxy/set max-cache-size=65536
```

要将缓存保存在磁盘上，请设置 `cache-on-disk=yes`，并指定磁盘上的路径，例如在 USB 磁盘 `usb1` 上指定路径：

```ros
/ip/proxy/set cache-on-disk=yes cache-path=usb1/web-proxy
```

缓存以 `web-proxy store` 的形式存储在 `/file` 中。设置缓存路径时，不存在的路径中的目录会自动创建，包括所有中间目录：

```ros
[admin@MikroTik] >  /ip/proxy/set cache-path=usb1/cache-n-db/proxy/
```

```ros
[admin@MikroTik] >  /file/print
 # NAME                                              TYPE                             SIZE CREATION-TIME
 0 skins                                             directory                             2015-03-02 18:56:23
 1 sys-note.txt                                      .txt file                        23   2015-07-03 11:40:48
 2 usb1                                             disk                                  2015-07-03 11:35:05
 3 usb1/lost+found                                  directory                             2015-07-03 11:34:56
 4 usb1/cache-n-db                                  directory                             2015-07-03 11:41:54
 5 usb1/cache-n-db/proxy                            web-proxy store                       2015-07-03 11:42:09
```

若仅将代理用于过滤，请通过 `max-cache-size=none` 关闭缓存。

更改任何代理设置都会清除缓存。要自行清除缓存，请运行 `/ip/proxy/clear-cache`。

### 从缓存中排除站点 {#exclude-sites-from-the-cache}

缓存列表 `/ip/proxy/cache` 的工作方式与访问列表相同：由第一条匹配的规则决定，`action=deny` 会阻止代理存储响应。不匹配任何规则的请求会被缓存。例如，若要始终不缓存某个站点的页面：

```ros
/ip/proxy/cache/add dst-host=*.example.com action=deny
```

### 查看缓存中的内容 {#see-what-is-in-the-cache}

`/ip/proxy/cache-contents/print` 列出已存储的对象及其 URL 和大小。删除某个条目可让代理重新获取它。`/ip/proxy/lookups` 和 `/ip/proxy/inserts` 中的计数器显示缓存应答了多少请求以及存储了多少对象。

## 父代理 {#parent-proxy}

要通过另一个代理发送请求，请设置其地址和端口：

```ros
/ip/proxy/set parent-proxy=192.0.2.10 parent-proxy-port=3128
```

之后所有请求（HTTP 和 HTTPS）都通过父代理。当无法访问父代理时，客户端会收到错误页面：代理不会自行连接服务器。

直接列表 `/ip/proxy/direct` 指定了不经过父代理、直接发往服务器的请求。由首条匹配规则决定：`action=allow` 将请求直接发送到服务器，而 `action=deny` 则通过父代理发送。未匹配任何规则的请求将经过父代理。例如，要直接访问某个域的服务器：

```ros
/ip/proxy/direct/add dst-host=*.example.com action=allow
```

## 技术细节 {#technical-details}

### Headers

代理会在其发往服务器的请求中添加以下标头：

- `Via`：代理，例如 `1.1 ::ffff:192.168.88.1 (Mikrotik HttpProxy)`。
- `X-Forwarded-For`：客户端的地址。途经的每个代理都会将其客户端加入该列表。
- `X-Proxy-ID`：代理的标识符。

当 `anonymous=yes` 时，代理不会添加其中任何一个标头，因此服务器无法获知客户端的地址。

来自缓存的响应会带有 `X-Cache: HIT` 标头。代理已向服务器核实过的已存储对象会带有 `X-Cache-Lookup: HIT`。

### HTTP 方法 {#http-methods}

access、cache 和 direct 列表的 `method` 匹配器接受 [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110#name-methods) 中的 HTTP 方法：

| 方法 | 用途 | 在代理中 |
| :-- | :-- | :-- |
| `GET` | 获取页面或文件。 | 代理仅缓存该方法的响应。 |
| `HEAD` | 仅获取页面或文件的头部。 | 始终发送到服务器。 |
| `POST` | 向服务器发送数据，例如表单。 | 始终发送到服务器。 |
| `PUT`、`DELETE` | 在服务器上存储或删除文件。 | 发送到服务器。 |
| `OPTIONS`、`TRACE` | 询问服务器支持哪些方法，或回显请求。 | 发送到服务器。 |
| `CONNECT` | 通过代理打开隧道，用于 HTTPS。 | 代理中继该隧道。规则可以匹配其主机名、地址和端口，但无法匹配路径。 |

### FTP

普通代理客户端也可以请求 `ftp://` URL。代理从 FTP 服务器 Fetch 这些 URL，并将目录列表作为 HTML 页面返回。

### 连接限制 {#connection-limits}

`max-client-connections` 限制客户端连接数，默认值为 600。达到该上限后，新请求会等待，直到有空闲连接。

所有属性均在 [`/ip/proxy`](/docs/network-management/proxy/docs/cli-reference/ip/proxy) CLI 参考中说明。
