---
sidebar_key: "cli-reference/routing/igmp-proxy"
title: "igmp-proxy"
source: https://manual.mikrotik.com/docs/cli-reference/routing/igmp-proxy
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/igmp-proxy 
**类型：** 设置目录

全局 IGMP Proxy 查询器设置。[`interface`](./igmp-proxy/interface.md) 中的下游接口会使用这些设置，除非该接口设置了自己的值。请参阅 [IGMP Proxy](./igmp-proxy.md) 页面。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="robustness" typ="num">IGMP Proxy 的健壮性值，用作查询的重传次数和丢包容忍度。未单独设置健壮性值的接口继承此值。默认：2。</ArgTableRow>
<ArgTableRow arg="query-interval" typ="time">向下游接口发送 IGMP Query 消息的频率。未单独设置该值的接口继承此值。默认：2m5s。</ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time">等待 IGMP Query 消息响应的时长。默认：10s。</ArgTableRow>
<ArgTableRow arg="last-member-query-interval" typ="time">用于在 Leave 消息后验证是否已无组成员残留的组特定查询的超时时间。默认：1s。</ArgTableRow>
</ArgTable>
