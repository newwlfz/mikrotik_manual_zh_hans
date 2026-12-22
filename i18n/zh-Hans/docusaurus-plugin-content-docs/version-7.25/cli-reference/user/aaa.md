---
title: "aaa"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user/aaa
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user/aaa
**类型：** 设置目录

管理登录的 AAA 设置：向 RADIUS 服务器进行身份验证，并对管理会话进行 RADIUS 记账。完整指南请参阅 [用户](../../authentication-authorization-accounting/user.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="use-radius" typ="bool">通过 RADIUS 服务器对管理登录进行认证；必须存在一个 `service=login` 的 [`/radius`](../radius.md) 条目。优先查询本地用户数据库——RADIUS 仅用于本地未找到的用户名。Access-Accept 中的 `Mikrotik-Group` 属性用于选择本地组。通过 RADIUS 对 SSH 登录进行密码认证时使用 MS-CHAPv2。默认值：no。</ArgTableRow>
<ArgTableRow arg="accounting" typ="bool">当管理会话登录和注销时，发送 RADIUS 计费 Start 和 Stop 消息。管理会话计费不携带带宽计数器。默认值：yes。</ArgTableRow>
<ArgTableRow arg="interim-update" typ="time">活动会话的 Interim-Update 计费消息之间的时间间隔。默认值：0s。</ArgTableRow>
<ArgTableRow arg="default-group" typ="enum">当服务器未发送组，或发送的组列在 `exclude-groups` 中时，分配给 RADIUS 认证用户的组。默认值：read。</ArgTableRow>
<ArgTableRow arg="exclude-groups" typ="multi { group: enum
 }">从未接受来自 RADIUS 服务器的组。如果服务器发送其中任一组，该用户将获得 `default-group`；这可防止恶意 RADIUS 服务器授予完全权限。默认：无。</ArgTableRow>
</ArgTable>
