---
sidebar_key: "cli-reference/radius/incoming"
title: "incoming"
source: https://manual.mikrotik.com/docs/cli-reference/radius/incoming
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## radius/incoming
**类型：** 设置目录

用于配置 RADIUS 服务器向路由器发送的 Disconnect 和 Change of Authorization（CoA）请求。完整指南请参阅 [RADIUS](../../authentication-authorization-accounting.md)。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="accept" typ="bool">路由器是否接受 Disconnect 和 CoA 请求。请求必须使用第一条 `/radius` 条目的共享密钥签名，该条目的地址应为请求的源地址。默认：否。</ArgTableRow>
<ArgTableRow arg="port" typ="num">路由器侦听这些请求的 UDP 端口。默认：3799。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">路由器侦听这些请求的 VRF。到达其他 VRF 的请求不会得到应答。默认：main。</ArgTableRow>
</ArgTable>
