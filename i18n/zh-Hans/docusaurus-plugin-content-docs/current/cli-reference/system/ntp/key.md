---
sidebar_key: "cli-reference/system/ntp/key"
sidebar_position: 2
title: "key"
source: https://manual.mikrotik.com/docs/cli-reference/system/ntp/key
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## system/ntp/key
**类型：** 目录

用于 NTP 身份验证的对称密钥，通过密钥 ID 在 [`/system/ntp/client/servers`](./client/servers.md) 和 [`/system/ntp/server`](./server.md) 中选中。密钥值属于敏感信息：不会在 `print` 输出中显示，也不会保存在 `export` 输出中。详情请参阅 [NTP](../../../system-information-and-utilities.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-id" typ="num" mandatory="1">Key identifier, referenced by `auth-key` in the client and server configuration.</ArgTableRow>
<ArgTableRow arg="key-val" typ="string" mandatory="1">The shared secret. Not included in `export` output.</ArgTableRow>
</ArgTable>
