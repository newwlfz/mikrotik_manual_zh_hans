---
sidebar_key: "cli-reference/ip/cloud/advanced"
sidebar_position: 1
title: "advanced"
source: https://manual.mikrotik.com/docs/cli-reference/ip/cloud/advanced
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/cloud/advanced
**类型：** 设置目录

高级 DDNS 设置。概述请参阅 [DDNS](../../../network-management.md#ddns)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="use-local-address" typ="bool">DNS 名称是否指向路由器的本地地址而非公网地址。设置为 `yes` 时，`dns-name` 解析为路由器发送请求所用的地址，例如 NAT 后的私有地址，而 `public-address` 仍显示公网地址。默认值：no。</ArgTableRow>
</ArgTable>
