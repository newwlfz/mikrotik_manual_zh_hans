---
title: "key"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/ntp/key
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T21:17:38.691Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## system/ntp/key
**类型：** 目录

用于 NTP 身份验证的对称密钥，通过密钥 ID 在 [`/system/ntp/client/servers`](/docs/cli-reference/system/ntp/client/servers) 和 [`/system/ntp/server`](/docs/cli-reference/system/ntp/server) 中选中。密钥值属于敏感信息：不会在 `print` 输出中显示，也不会保存在 `export` 输出中。详情请参阅 [NTP](/docs/system-information-and-utilities/ntp) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-id" typ="num" mandatory="1">Key identifier, referenced by `auth-key` in the client and server configuration.</ArgTableRow>
<ArgTableRow arg="key-val" typ="string" mandatory="1">The shared secret. Not included in `export` output.</ArgTableRow>
</ArgTable>
