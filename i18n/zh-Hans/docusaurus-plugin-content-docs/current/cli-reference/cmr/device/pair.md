---
sidebar_key: "cli-reference/cmr/device/pair"
sidebar_position: 3
title: "pair"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/device/pair
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/device/pair 
**包：** cmr
**类型：** 命令

开始与所选设备配对。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">使用标签选择要配对的设备。支持使用 + 和 - 符号分别作为 AND 和 AND NOT 运算符；未提供符号时，使用 OR 运算符。</ArgTableRow>
<ArgTableRow arg="username" typ="string" unset="1">设备需要时用于配对的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string" unset="1">设备需要时用于配对的密码。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="device" typ="enum">正在配对的设备。</ArgTableRow>
<ArgTableRow arg="status" typ="string">配对状态。</ArgTableRow>
</ArgTable>
