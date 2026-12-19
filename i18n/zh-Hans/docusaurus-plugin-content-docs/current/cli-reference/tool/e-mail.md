---
sidebar_key: "cli-reference/tool/e-mail"
title: "e-mail"
source: https://manual.mikrotik.com/docs/cli-reference/tool/e-mail
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T00:22:12.669Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/e-mail 
**类型：** 设置目录

路由器通过 SMTP 服务器发送电子邮件时使用的设置，包括服务器和端口、TLS 模式、证书验证、发件人地址和登录用户名。除非命令中覆盖了这些设置，否则 `/tool/e-mail/send` 会在每封邮件中使用这些设置。参阅 [电子邮件](/docs/cli-reference/tool/e-mail)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="server" typ="alt { ipv6: ip6Addr
, ip: ipAddr
, fqdn: string
 }">SMTP server IP address, IPv6 address, or FQDN. With a name, `last-address` shows the address the router connected to. Default: 0.0.0.0.</ArgTableRow>
<ArgTableRow arg="port" typ="num">SMTP server port. Default: 25.</ArgTableRow>
<ArgTableRow arg="tls" typ="enum (no | yes | starttls)">
TLS encryption mode:
- `no` (default) - No TLS. The router does not send STARTTLS, also when the server offers it.
- `yes` - TLS from the start of the connection (implicit TLS, usually port 465).
- `starttls` - Upgrade the connection with STARTTLS (usually port 587). When the server does not offer STARTTLS, the send fails with `TLS not supported by server`; there is no fallback to an unencrypted connection.
</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">VRF on which the service creates outgoing connections. Default: main.</ArgTableRow>
<ArgTableRow arg="from" typ="string">Name or email address that will be shown as the sender. When it is empty, the router sends the message with an empty sender (`<>`), which many servers refuse. Default: &lt;&gt;.</ArgTableRow>
<ArgTableRow arg="user" typ="string">Username used for authenticating to an SMTP server. The router logs in with AUTH PLAIN; without TLS, the user name and password cross the network unencrypted. Default: "".</ArgTableRow>
<ArgTableRow arg="password" typ="string">Password used for authenticating to an SMTP server. Default: "".</ArgTableRow>
<ArgTableRow arg="certificate-verification" typ="enum (no | yes | yes-without-crl)">
TLS certificate validation:
- `no` (default) - The router encrypts the connection but does not check the server's certificate.
- `yes` - Validates the certificate chain against the local certificate store, including the server name. The built-in trust store covers email by default.
- `yes-without-crl` - Validates the certificate without performing a CRL check.
</ArgTableRow>
<ArgTableRow arg="tls-version" typ="enum (any | only-1.2 | only-1.3 | min-1.2 | min-1.3)">minimum TLS version, default min-1.2</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="last-status" typ="enum (none | resolving-dns | in-progress | failed | succeeded)">Status of the last email send attempt: `succeeded` or `failed` when it has ended.</ArgTableRow>
<ArgTableRow arg="last-address" typ="alt { ip: ipAddr
, ipv6: ip6Addr
 }">IP address of the last used SMTP server.</ArgTableRow>
</ArgTable>
