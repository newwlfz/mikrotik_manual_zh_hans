---
sidebar_key: "cli-reference/tool/fetch"
sidebar_position: 7
title: "fetch"
source: https://manual.mikrotik.com/docs/cli-reference/tool/fetch
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/fetch 
**类型：** Command

从控制台或脚本中下载和上传文件，并发起 HTTP 请求。详情请参阅 [Fetch](/docs/cli-reference/tool/fetch) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="url" typ="string">资源的完整 URL，例如 https://download.mikrotik.com/routeros/7.19/CHANGELOG 或 ftp://user:password@192.168.88.2/conf.rsc。URL 的 scheme 决定模式，ftp/sftp URL 可以携带凭据。可替代单独的 address 和 src-path 参数。无法在 URL 内指定 VRF：在 http://192.168.88.2@vrf1/ 中，@ 之后的部分会被当作主机名。VRF 请使用 address 参数指定。</ArgTableRow>
<ArgTableRow arg="output" typ="enum (none | file | user | user-with-headers)">
决定获取的数据的存储位置。
- `none` - 不存储下载的数据。
- `file`（默认）- 将下载的数据存储到文件中（`dst-path`；使用 `url` 且未指定 `dst-path` 时，文件以 URL 路径的最后一部分命名）。
- `user` - 将下载的数据存储在 `as-value` 的 `data` 值中，最多 64512 字节（63 KiB）；更长的正文会被截断且不会报错。
- `user-with-headers` - 将下载的数据存储在 `data` 中（最多 20480 字节，20 KiB），并将响应头存储在 `http-headers` 中（最多 44 KB）。
</ArgTableRow>
<ArgTableRow arg="http-method" typ="enum (get | post | put | delete | head | patch)">
请求的 HTTP 方法。不带 `http-data` 的 PUT 和 PATCH 会发送空正文。
- `get`（默认）- 请求资源。
- `post` - 向资源发送 `http-data`。
- `put` - 将 `http-data` 作为资源的新内容发送。
- `delete` - 删除资源。
- `head` - 仅请求响应头。
- `patch` - 将 `http-data` 作为资源的局部更改发送。
</ArgTableRow>
<ArgTableRow arg="http-auth-scheme" typ="enum (basic | digest)">用于 `user` 和 `password` 的 HTTP 认证方案。使用 `basic` 时，凭据随第一个请求发送，无需等待质询。默认：basic。</ArgTableRow>
<ArgTableRow arg="http-data" typ="string">POST、PUT 和 PATCH 的请求体。最大数据限制为 64 KB。如果 `http-header-field` 中未包含 `Content-Type`，则请求体以 `application/x-www-form-urlencoded` 发送。</ArgTableRow>
<ArgTableRow arg="http-header-field" typ="multi { array-id, header-field: string
 }">HTTP 头字段和值，格式为“h1:fff,h2:yyy”：逗号用于分隔下一个头字段。如需在单个头字段值中保留逗号，请使用两个反斜杠进行转义，例如“h:fff\\,yyy”会发送 `h: fff,yyy`。Fetch 始终发送 `User-Agent: RouterOS <version>` 和 `Accept-Encoding: deflate, gzip`。</ArgTableRow>
<ArgTableRow arg="check-certificate" typ="enum (no | yes | yes-without-crl)">
HTTPS 的 TLS 证书验证。
- `no`（默认）：不验证；即使服务器证书已过期或为自签名证书，fetch 仍会连接。
- `yes`：根据本地证书存储验证信任链，该存储包含带有公共根证书的内置信任存储。证书无效会导致 fetch 失败，例如出现 `failure: SSL: ssl: cert not valid (after: ... < now: ...)`。
- `yes-without-crl`：验证证书，但不进行 CRL 检查。
</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum">证书存储中用于 HTTPS 模式下服务器验证的证书。仅当启用 `check-certificate` 时适用。</ArgTableRow>
<ArgTableRow arg="tls-version" typ="enum (any | only-1.2 | only-1.3 | min-1.2 | min-1.3)">HTTPS 的最小 TLS 版本，默认 min-1.2</ArgTableRow>
<ArgTableRow arg="address" typ="alt { address: address (flags=46vi)
, address: ipAddr
 }">目标设备的 IP 地址或主机名。追加 @vrf_name 以在特定 VRF 内执行 Fetch 操作，或仅设置 address=@vrf_name 并由 url 参数提供地址。</ArgTableRow>
<ArgTableRow arg="src-address" typ="alt { ip: ipAddr
, ip6: ip6Addr
 }">用于建立连接的源 IP 地址。仅适用于 HTTP、HTTPS 和 SFTP 模式。</ArgTableRow>
<ArgTableRow arg="port" typ="num">用于连接的端口。默认值：该模式的端口（`http` 为 80，`https` 为 443，`ftp` 为 21，`sftp` 为 22，`tftp` 为 69），或 `url` 中指定的端口。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (http | https | ftp | tftp | sftp)">
用于连接的方式。使用 `url` 时，方式取自 URL 方案。
- `http`（默认）- HTTP。
- `https` - 基于 TLS 的 HTTP。
- `ftp` - FTP；可下载和上传。
- `tftp` - TFTP；从 TFTP 服务器下载，例如另一台路由器上的 `/ip/tftp`。
- `sftp` - 基于 SSH 的 SFTP；可下载和上传。
</ArgTableRow>
<ArgTableRow arg="http-content-encoding" typ="enum (deflate | gzip)">使用 gzip 或 deflate 压缩 `http-data`，并添加匹配的 `Content-Encoding` 标头。仅适用于 POST 和 PUT 方法。</ArgTableRow>
<ArgTableRow arg="ip-type" typ="enum (any | ipv4 | ipv6)">
解析域名时的 IP 协议族偏好。
- `any`（默认）：使用 IPv4 或 IPv6。
- `ipv4`：仅使用 IPv4。
- `ipv6`：仅使用 IPv6。
</ArgTableRow>
<ArgTableRow arg="src-path" typ="file">远程文件的路径；当 `upload=yes` 时，为要上传的本地文件。</ArgTableRow>
<ArgTableRow arg="dst-path" typ="file">获取的文件保存到的目标路径；当 `upload=yes` 时，为远程设备上的文件名。未指定 `dst-path` 时，下载文件以 URL 路径的最后一部分命名。</ArgTableRow>
<ArgTableRow arg="user" typ="string">连接远程设备时用于身份验证的用户名。如果未指定 `user`，FTP 会以 `anonymous` 身份登录，HTTP 则不会发送任何凭据。</ArgTableRow>
<ArgTableRow arg="password" typ="string">`user` 的密码。如果指定了 `user` 但未指定 `password`，HTTP 会发送空密码。</ArgTableRow>
<ArgTableRow arg="host" typ="string">远程 Web 服务器的主机名或虚拟主机名。当同一 IP 承载多个虚拟主机时很有用。例如：`address=manual.mikrotik.com host=forum.mikrotik.com`。</ArgTableRow>
<ArgTableRow arg="ascii" typ="bool">为 FTP/TFTP 传输启用 ASCII 模式。默认值：否。</ArgTableRow>
<ArgTableRow arg="upload" typ="bool">为 FTP 和 SFTP 传输启用上传模式：`src-path` 为本地文件，`dst-path`（或 `url` 中的路径）为远程设备上的名称。不支持 HTTP 上传；请配合 `http-data` 使用 `http-method=put`。默认：否。</ArgTableRow>
<ArgTableRow arg="sftp-known-hosts-ignore" typ="bool">跳过此 SFTP 传输的 SSH 主机密钥验证。当 /ip/ssh 中的 known-hosts-validation 启用时生效；未启用验证时，接受任何主机密钥。默认：否。</ArgTableRow>
<ArgTableRow arg="keep-result" typ="bool">已弃用，请改用 output 参数。</ArgTableRow>
<ArgTableRow arg="idle-timeout" typ="alt { idle-timeout: time [1 .. 604800]
, idle-timeout: enum (none) { none:0 }
 }">上次读/写操作后的空闲超时。默认：10s。</ArgTableRow>
<ArgTableRow arg="http-max-redirect-count" typ="num">fetch 遵循的 HTTP 重定向最大数量。默认值为 2 时，将遵循包含两次重定向的链，第三次重定向会导致 fetch 失败，并返回收到的 3xx 状态。默认值：2。</ArgTableRow>
<ArgTableRow arg="http-percent-encoding" typ="bool">对请求路径中除字母数字字符和 `-._~/?^=:` 以外的每个字符进行百分号编码。默认值：否。</ArgTableRow>
<ArgTableRow arg="http-version" typ="enum (http1_1 | http2 | http2-forced)">HTTP 协议版本。HTTP2 仅在 ARM64 和 x86/CHR 设备上受支持。默认值：http1_1。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="enum (none | connecting | requesting | downloading | uploading | finished | failed)">fetch 操作的当前状态。</ArgTableRow>
<ArgTableRow arg="code" typ="num">服务器返回的 HTTP 状态码。</ArgTableRow>
<ArgTableRow arg="downloaded" typ="num">下载量，单位为 KiB，向下取整；有数据到达时至少为 1（7 字节和 2047 字节均显示为 1）。使用 `output=user` 时，该数量存储在 `data` 中；将 `[:len ($r->"data")]` 与限制值比较，以检测响应体是否被截断。</ArgTableRow>
<ArgTableRow arg="uploaded" typ="num">上传量，单位为 KiB，向下取整。</ArgTableRow>
<ArgTableRow arg="total" typ="num">传输的总大小，单位为 KiB，向下取整。</ArgTableRow>
<ArgTableRow arg="duration" typ="time">Fetch 操作的总持续时间。</ArgTableRow>
<ArgTableRow arg="data" typ="string">当 `output` 为 `user`（最多 64512 字节）或 `user-with-headers`（最多 20480 字节）时获取的数据。更长的正文会被截断，且不会报错。</ArgTableRow>
<ArgTableRow arg="http-headers" typ="object { http-header: super { key: string
, [value] : string
 }
 }">服务器返回的 HTTP 标头。</ArgTableRow>
</ArgTable>
