---
sidebar_key: "cli-reference/ppp/l2tp-secret"
sidebar_position: 3
title: "l2tp-secret"
source: https://manual.mikrotik.com/docs/cli-reference/ppp/l2tp-secret
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ppp/l2tp-secret 
**类型：** 目录

L2TP 隧道密钥，按客户端地址。完整指南请参阅 [PPP AAA](../../authentication-authorization-accounting/ppp-aaa.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { address: ipPrefix
, ipv6-address: ip6Prefix
 }">L2TP 客户端的地址或网络，这些客户端必须使用该密钥。</ArgTableRow>
<ArgTableRow arg="secret" typ="string">L2TP 隧道的密钥。来自 `address` 但未使用该密钥的客户端无法连接。</ArgTableRow>
</ArgTable>
