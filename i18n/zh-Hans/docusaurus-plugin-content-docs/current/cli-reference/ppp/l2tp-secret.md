---
sidebar_key: "cli-reference/ppp/l2tp-secret"
sidebar_position: 3
title: "l2tp-secret"
source: https://manual.mikrotik.com/docs/cli-reference/ppp/l2tp-secret
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## ppp/l2tp-secret 
**类型：** 目录

L2TP 隧道密钥，按客户端地址。完整指南请参阅 [PPP AAA](../../authentication-authorization-accounting/ppp-aaa.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { address: ipPrefix
, ipv6-address: ip6Prefix
 }">Address or network of the L2TP clients that must use the secret.</ArgTableRow>
<ArgTableRow arg="secret" typ="string">Secret of the L2TP tunnel. A client from `address` that does not use it cannot connect.</ArgTableRow>
</ArgTable>
