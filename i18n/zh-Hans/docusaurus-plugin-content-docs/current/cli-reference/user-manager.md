---
sidebar_key: "cli-reference/user-manager"
title: "user-manager"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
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
<ArgTableRow arg="enabled" typ="bool">启用 User Manager。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="authentication-port" typ="num">用于认证请求的 UDP 端口。默认值：1812。</ArgTableRow>
<ArgTableRow arg="accounting-port" typ="num">用于计费请求的 UDP 端口。默认值：1813。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)">用于使用 TLS 的 EAP 方法（EAP-TLS、EAP-TTLS、EAP-PEAP）的服务器证书。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="radsec-certificate" typ="enum (none)">使用 RadSec 连接的路由器所用的服务器证书。默认：`none`。</ArgTableRow>
<ArgTableRow arg="use-profiles" typ="bool">使用配置文件和限制。设为 `yes` 时，没有有效配置文件的用户会被拒绝。设为 `no` 时，用户只需要名称和密码。默认：`no`。</ArgTableRow>
<ArgTableRow arg="require-message-auth" typ="enum (no | yes-access-request)">Access-Request 是否必须包含 Message-Authenticator 属性：`yes-access-request` 或 `no`。默认：`yes-access-request`。</ArgTableRow>
</ArgTable>
