---
title: "advanced"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/cloud/advanced
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T12:36:08.961Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ip/cloud/advanced
**类型：** 设置目录

高级 DDNS 设置。概述请参阅 [DDNS](/docs/network-management/cloud#ddns)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="use-local-address" typ="bool">Whether the DNS name points to the router's local address instead of its public address. With `yes`, `dns-name` resolves to the address the router sends its requests from, for example a private address behind NAT, and `public-address` still shows the public address. Default: no.</ArgTableRow>
</ArgTable>
