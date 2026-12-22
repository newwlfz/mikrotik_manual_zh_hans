---
sidebar_key: "cli-reference/tool/mac-server/ping"
sidebar_position: 2
title: "ping"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-server/ping
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## tool/mac-server/ping
**类型：** 设置目录

MAC Ping 服务器设置。启用该服务器后，路由器会响应发送到其 MAC 地址的 Ping 请求（`/ping <MAC address>`）。示例请参阅 [MAC server](../../../management-tools.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">路由器是否响应 MAC Ping。路由器自身发起的 MAC Ping 也需要此设置：禁用服务器后，这些 Ping 会失败，状态为 `unknown interface`。ARP Ping 不依赖此设置。默认值：yes。</ArgTableRow>
</ArgTable>
