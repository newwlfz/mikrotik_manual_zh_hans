---
sidebar_key: "cli-reference/ppp/l2tp-secret"
sidebar_position: 3
title: "l2tp-secret"
source: https://manual.mikrotik.com/docs/cli-reference/ppp/l2tp-secret
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T14:47:24.858Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ppp/l2tp-secret 
**类型：** 目录

L2TP 隧道密钥，按客户端地址。完整指南请参阅 [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { address: ipPrefix
, ipv6-address: ip6Prefix
 }">Address or network of the L2TP clients that must use the secret.</ArgTableRow>
<ArgTableRow arg="secret" typ="string">Secret of the L2TP tunnel. A client from `address` that does not use it cannot connect.</ArgTableRow>
</ArgTable>
