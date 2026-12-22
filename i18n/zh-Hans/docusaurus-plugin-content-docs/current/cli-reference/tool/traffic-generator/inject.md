---
sidebar_key: "cli-reference/tool/traffic-generator/inject"
sidebar_position: 2
title: "inject"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/inject
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/traffic-generator/inject
**类型：** Command
将原始数据注入接口。

数据必须符合接口 L2MTU 加上 14 字节以太网帧头的限制，因此 L2MTU 为 1500 时最多发送 1514 字节。不符合限制的数据不会发送，命令将失败并返回 `inject failed, length <len>`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">注入原始数据的接口。</ArgTableRow>
<ArgTableRow arg="data" typ="string">要注入的原始数据，以十六进制字符串形式提供。</ArgTableRow>
<ArgTableRow arg="priority" typ="num" unset="1">注入数据包的优先级。</ArgTableRow>
</ArgTable>
