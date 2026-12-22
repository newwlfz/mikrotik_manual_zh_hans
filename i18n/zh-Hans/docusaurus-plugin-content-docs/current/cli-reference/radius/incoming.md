---
sidebar_key: "cli-reference/radius/incoming"
title: "incoming"
source: https://manual.mikrotik.com/docs/cli-reference/radius/incoming
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## radius/incoming
**类型：** 设置目录

用于配置 RADIUS 服务器向路由器发送的 Disconnect 和 Change of Authorization（CoA）请求。完整指南请参阅 [RADIUS](../../authentication-authorization-accounting.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="accept" typ="bool">Whether the router accepts Disconnect and CoA requests. The request must be signed with the shared secret of the first `/radius` entry whose address is the source address of the request. Default: no.</ArgTableRow>
<ArgTableRow arg="port" typ="num">UDP port on which the router listens for the requests. Default: 3799.</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">VRF in which the router listens for the requests. Requests that arrive in another VRF are not answered. Default: main.</ArgTableRow>
</ArgTable>
