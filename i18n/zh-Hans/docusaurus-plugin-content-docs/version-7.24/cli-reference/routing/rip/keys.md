---
title: "keys"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/rip/keys
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/rip/keys
**类型：** 目录

MD5 认证密钥链。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="chain" typ="enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="key-id" typ="num" mandatory="1">密钥标识符。该编号包含在经 MD5 认证的 RIP 消息中，用于确定对特定消息进行认证校验时使用哪个密钥。</ArgTableRow>
<ArgTableRow arg="key" typ="string" mandatory="1">认证密钥。最大长度为 16 个字符</ArgTableRow>
<ArgTableRow arg="valid-from" typ="date">密钥从该日期和时间起有效。</ArgTableRow>
<ArgTableRow arg="valid-till" typ="date">密钥在该日期和时间之前有效。</ArgTableRow>
</ArgTable>
