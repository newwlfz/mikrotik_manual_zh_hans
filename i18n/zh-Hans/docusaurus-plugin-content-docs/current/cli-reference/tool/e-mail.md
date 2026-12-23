---
sidebar_key: "cli-reference/tool/e-mail"
title: "e-mail"
source: https://manual.mikrotik.com/docs/cli-reference/tool/e-mail
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/e-mail 
**类型：** Settings Directory

路由器通过 SMTP 服务器发送电子邮件时使用的设置，包括服务器和端口、TLS 模式、证书验证、发件人地址和登录用户名。除非命令中覆盖了这些设置，否则 `/tool/e-mail/send` 会在每封邮件中使用这些设置。参阅 [电子邮件](/docs/cli-reference/tool/e-mail)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="server" typ="alt { ipv6: ip6Addr
, ip: ipAddr
, fqdn: string
 }">SMTP 服务器 IP 地址、IPv6 地址或 FQDN。使用名称时，`last-address` 显示路由器连接的地址。默认：0.0.0.0。</ArgTableRow>
<ArgTableRow arg="port" typ="num">SMTP 服务器端口。默认：25。</ArgTableRow>
<ArgTableRow arg="tls" typ="enum (no | yes | starttls)">
TLS 加密模式：
- `no`（默认）：不使用 TLS。路由器不发送 STARTTLS，即使服务器提供该功能。
- `yes`：从连接开始即使用 TLS（隐式 TLS，通常为端口 465）。
- `starttls`：使用 STARTTLS 升级连接（通常为端口 587）。当服务器不提供 STARTTLS 时，发送会失败并显示 `TLS not supported by server`；不会回退到未加密连接。
</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">服务在其上创建出站连接的 VRF。默认：main。</ArgTableRow>
<ArgTableRow arg="from" typ="string">将显示为发件人的名称或电子邮件地址。为空时，路由器会使用空发件人（`<>`）发送邮件，许多服务器会拒绝此类邮件。默认值：&lt;&gt;。</ArgTableRow>
<ArgTableRow arg="user" typ="string">用于向 SMTP 服务器进行身份验证的用户名。路由器使用 AUTH PLAIN 登录；未启用 TLS 时，用户名和密码将以未加密方式通过网络传输。默认值：""。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用于向 SMTP 服务器进行身份验证的密码。默认值：""。</ArgTableRow>
<ArgTableRow arg="certificate-verification" typ="enum (no | yes | yes-without-crl)">
TLS 证书验证：
- `no`（默认） - 路由器会加密连接，但不检查服务器证书。
- `yes` - 根据本地证书存储验证证书链，包括服务器名称。内置信任存储默认涵盖电子邮件。
- `yes-without-crl` - 验证证书，但不执行 CRL 检查。
</ArgTableRow>
<ArgTableRow arg="tls-version" typ="enum (any | only-1.2 | only-1.3 | min-1.2 | min-1.3)">最低 TLS 版本，默认 min-1.2</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="last-status" typ="enum (none | resolving-dns | in-progress | failed | succeeded)">上次电子邮件发送尝试的状态：结束时为 `succeeded` 或 `failed`。</ArgTableRow>
<ArgTableRow arg="last-address" typ="alt { ip: ipAddr
, ipv6: ip6Addr
 }">上次使用的 SMTP 服务器的 IP 地址。</ArgTableRow>
</ArgTable>
