---
sidebar_key: "cli-reference/ip/firewall/layer7-protocol"
sidebar_position: 5
title: "layer7-protocol"
source: https://manual.mikrotik.com/docs/cli-reference/ip/firewall/layer7-protocol
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/firewall/layer7-protocol
**类型：** 目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">防火墙规则所用 Layer7 模式的描述性名称。</ArgTableRow>
<ArgTableRow arg="regexp" typ="string">与连接有效负载匹配的正则表达式。在命令中写入十六进制转义时使用双反斜杠（`\\x2f`）；`[0-9]` 等字符范围可用；POSIX 字符类和八进制转义不可用。</ArgTableRow>
</ArgTable>
