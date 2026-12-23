---
sidebar_key: "cli-reference/tool/e-mail/send"
sidebar_position: 1
title: "send"
source: https://manual.mikrotik.com/docs/cli-reference/tool/e-mail/send
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/e-mail/send 
**类型：** Command

通过 [`/tool/e-mail`](/docs/cli-reference/tool/e-mail/docs/cli-reference/tool/e-mail) 中的 SMTP 服务器发送一封电子邮件消息。命令参数会覆盖此邮件的服务器设置。结果显示在 `/tool/e-mail` 的 `last-status` 中。参阅 [电子邮件](/docs/system-information-and-utilities)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="server" typ="alt { ipv6: ip6Addr
, ip: ipAddr
, fqdn: string
 }">SMTP 服务器的 IP 地址、IPv6 地址或 FQDN。如果未指定，则使用服务器配置中的值。</ArgTableRow>
<ArgTableRow arg="port" typ="num">SMTP 服务器端口。如果未指定，则使用服务器配置中的值。</ArgTableRow>
<ArgTableRow arg="to" typ="multi { array-id, to: string
 }">目标电子邮件地址。允许指定多个地址，以逗号分隔；路由器会向这些地址发送同一封邮件。</ArgTableRow>
<ArgTableRow arg="cc" typ="multi { array-id, cc: string
 }">向列出的收件人发送副本。允许指定多个地址，以逗号分隔。</ArgTableRow>
<ArgTableRow arg="from" typ="string">将作为发件人显示的名称或电子邮件地址。如果未指定，则使用服务器配置中的值；如果该值也为空，则发件人为 `<>`，许多服务器会拒绝此类邮件。</ArgTableRow>
<ArgTableRow arg="subject" typ="string">邮件的主题。</ArgTableRow>
<ArgTableRow arg="body" typ="string">电子邮件的正文文本。`\n` 开始新的一行。</ArgTableRow>
<ArgTableRow arg="file" typ="multi { array-id, file: file
 }">要附加到电子邮件的文件名列表，以逗号分隔。每个文件都以 `application/octet-stream` 形式附加。不存在的文件会在发送前被拒绝（`input does not match any value of file`）。</ArgTableRow>
<ArgTableRow arg="user" typ="string">用于向 SMTP 服务器进行身份验证的用户名（AUTH PLAIN；未启用 TLS 时不加密）。如果未指定，则使用服务器配置中的值。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用于向 SMTP 服务器进行身份验证的密码。如果未指定，则使用服务器配置中的值。</ArgTableRow>
<ArgTableRow arg="tls" typ="enum (no | yes | starttls)">
TLS 加密模式。如果未指定，则使用服务器配置中的值：
- `no` - 不使用 TLS。即使服务器提供 STARTTLS，路由器也不会发送 STARTTLS。
- `yes` - 从连接开始即使用 TLS（隐式 TLS，通常为端口 465）。
- `starttls` - 使用 STARTTLS 升级连接（通常为端口 587）。如果服务器不提供 STARTTLS，发送将失败并报错 `TLS not supported by server`；不会回退到未加密连接。
</ArgTableRow>
<ArgTableRow arg="certificate-verification" typ="enum (no | yes | yes-without-crl)">
TLS 证书验证。如果未指定，则使用服务器配置中的值：
- `no` - 路由器加密连接，但不检查服务器证书。
- `yes` - 使用本地证书存储验证证书链，包括服务器名称。内置信任存储默认涵盖电子邮件。
- `yes-without-crl` - 验证证书但不执行 CRL 检查。
</ArgTableRow>
<ArgTableRow arg="tls-version" typ="enum (any | only-1.2 | only-1.3 | min-1.2 | min-1.3)">最低 TLS 版本，默认 min-1.2</ArgTableRow>
</ArgTable>
