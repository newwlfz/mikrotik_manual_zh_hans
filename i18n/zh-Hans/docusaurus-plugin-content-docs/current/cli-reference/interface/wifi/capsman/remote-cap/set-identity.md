---
sidebar_key: "cli-reference/interface/wifi/capsman/remote-cap/set-identity"
sidebar_position: 2
title: "set-identity"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/capsman/remote-cap/set-identity
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wifi/capsman/remote-cap/set-identity 
**类型：** 命令

设置所选 CAP 的系统标识。CAP 会保持连接；使用 `%I` 生成的接口名称会保留旧标识，直到 CAP 再次完成配置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">新的 CAP 标识。</ArgTableRow>
</ArgTable>
