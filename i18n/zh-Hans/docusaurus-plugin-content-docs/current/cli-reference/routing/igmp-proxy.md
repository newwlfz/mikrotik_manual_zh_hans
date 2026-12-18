---
sidebar_key: "cli-reference/routing/igmp-proxy"
title: "igmp-proxy"
source: https://manual.mikrotik.com/docs/cli-reference/routing/igmp-proxy
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:45:06.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/igmp-proxy 
**类型：** 设置目录

全局 IGMP Proxy 查询器设置。[`interface`](/docs/cli-reference/routing/igmp-proxy/interface) 中的下游接口会使用这些设置，除非该接口设置了自己的值。请参阅 [IGMP Proxy](/docs/cli-reference/routing/igmp-proxy) 页面。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="robustness" typ="num">The robustness value of the IGMP proxy, used as the retransmission count for queries and the tolerance for lost packets. Interfaces without their own robustness setting inherit this value. Default: 2.</ArgTableRow>
<ArgTableRow arg="query-interval" typ="time">How often to send out IGMP Query messages over downstream interfaces. Interfaces without their own setting inherit this value. Default: 2m5s.</ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time">How long to wait for responses to an IGMP Query message. Default: 10s.</ArgTableRow>
<ArgTableRow arg="last-member-query-interval" typ="time">The timeout for group-specific queries sent to verify that no group members remain after a Leave message. Default: 1s.</ArgTableRow>
</ArgTable>
