---
sidebar_key: "cli-reference/cmr/client/pair"
sidebar_position: 2
title: "pair"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/client/pair
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/client/pair
**适用条件：** !smips
**类型：** 命令

启动与 CMR 服务器的配对过程。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="username" typ="string" unset="1">CMR 服务器用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string" unset="1">CMR 服务器密码。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="address (flags=46v)">CMR 服务器 IP 地址。</ArgTableRow>
<ArgTableRow arg="status" typ="string">配对状态。</ArgTableRow>
</ArgTable>
