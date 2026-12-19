---
sidebar_key: "cli-reference/user-manager"
title: "user-manager"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:18:38.219Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager 
**软件包：** userman-5
**类型：** 设置目录

User Manager 的常规设置，即 RouterOS 的 RADIUS 服务器。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Enables User Manager. Default: `no`.</ArgTableRow>
<ArgTableRow arg="authentication-port" typ="num">UDP port for authentication requests. Default: 1812.</ArgTableRow>
<ArgTableRow arg="accounting-port" typ="num">UDP port for accounting requests. Default: 1813.</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)">Server certificate for the EAP methods that use TLS (EAP-TLS, EAP-TTLS, EAP-PEAP). Default: `none`.</ArgTableRow>
<ArgTableRow arg="radsec-certificate" typ="enum (none)">Server certificate for routers that connect with RadSec. Default: `none`.</ArgTableRow>
<ArgTableRow arg="use-profiles" typ="bool">Uses profiles and limitations. With `yes`, a user without a valid profile is refused. With `no`, a user needs only a name and a password. Default: `no`.</ArgTableRow>
<ArgTableRow arg="require-message-auth" typ="enum (no | yes-access-request)">Whether an Access-Request must have the Message-Authenticator attribute: `yes-access-request` or `no`. Default: `yes-access-request`.</ArgTableRow>
</ArgTable>
