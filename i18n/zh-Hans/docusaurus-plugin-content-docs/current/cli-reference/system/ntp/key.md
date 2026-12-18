---
sidebar_key: "cli-reference/system/ntp/key"
sidebar_position: 2
title: "key"
source: https://manual.mikrotik.com/docs/cli-reference/system/ntp/key
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T20:52:04.474Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/ntp/key
**类型：** 目录

用于 NTP 身份验证的对称密钥，通过密钥 ID 在 [`/system/ntp/client/servers`](/docs/cli-reference/system/ntp/client/servers) 和 [`/system/ntp/server`](/docs/cli-reference/system/ntp/server) 中选中。密钥值属于敏感信息：不会在 `print` 输出中显示，也不会保存在 `export` 输出中。详情请参阅 [NTP](/docs/system-information-and-utilities) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-id" typ="num" mandatory="1">Key identifier, referenced by `auth-key` in the client and server configuration.</ArgTableRow>
<ArgTableRow arg="key-val" typ="string" mandatory="1">The shared secret. Not included in `export` output.</ArgTableRow>
</ArgTable>
