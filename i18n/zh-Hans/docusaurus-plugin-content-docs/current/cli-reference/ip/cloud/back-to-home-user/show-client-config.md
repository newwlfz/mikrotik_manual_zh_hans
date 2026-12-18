---
sidebar_key: "cli-reference/ip/cloud/back-to-home-user/show-client-config"
sidebar_position: 1
title: "show-client-config"
source: https://manual.mikrotik.com/docs/cli-reference/ip/cloud/back-to-home-user/show-client-config
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T07:17:48.443Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/cloud/back-to-home-user/show-client-config 
**系统能力：** cloud-vpn
**类型：** 命令

打印指定用户的 WireGuard 配置，并以二维码形式打印相同配置。在 WireGuard 应用中导入该配置。通过其编号指定用户，或使用 `[find name=<name>]` 指定；仅提供名称会产生语法错误。该配置包含第二个对等端，其密钥为占位符密钥，`AllowedIPs = 0.0.0.0/32`，且不承载流量；客户端通过第一个对等端连接，即使路由器使用中继时也是如此。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="conf" typ="string">WireGuard configuration of the user.</ArgTableRow>
<ArgTableRow arg="qr" typ="pic">The configuration as a QR code.</ArgTableRow>
</ArgTable>
