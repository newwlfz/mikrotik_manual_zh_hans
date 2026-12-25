---
sidebar_key: "cli-reference/routing/rip/keys"
sidebar_position: 4
title: "keys"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rip/keys
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## routing/rip/keys
**类型：** 目录

MD5 认证密钥链。将密钥链设置为接口模板的 `key-chain`。请参阅 [RIP](../../../user-guides/routing-and-networking-protocols/unicast.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="chain" typ="enum" mandatory="1">密钥链的名称。名称相同的密钥组成一个密钥链。</ArgTableRow>
<ArgTableRow arg="key-id" typ="num" mandatory="1">密钥标识符，范围 0 到 254。该编号包含在经 MD5 认证的 RIP 消息中，用于确定检查特定消息认证时应使用哪个密钥。</ArgTableRow>
<ArgTableRow arg="key" typ="string" mandatory="1">认证密钥，最多 16 个字符。仅在启用 `show-sensitive` 时，`print` 才会显示该密钥。</ArgTableRow>
<ArgTableRow arg="valid-from" typ="date">密钥从该日期和时间起有效。</ArgTableRow>
<ArgTableRow arg="valid-till" typ="date">密钥在该日期和时间之前有效。</ArgTableRow>
</ArgTable>
