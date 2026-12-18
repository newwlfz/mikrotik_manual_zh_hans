---
sidebar_key: "cli-reference/interface/wifi/capsman/remote-cap/set-identity"
sidebar_position: 2
title: "set-identity"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/capsman/remote-cap/set-identity
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## interface/wifi/capsman/remote-cap/set-identity 
**类型：** 命令

设置所选 CAP 的系统标识。CAP 会保持连接；使用 `%I` 生成的接口名称会保留旧标识，直到 CAP 再次完成配置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">New identity of the CAP.</ArgTableRow>
</ArgTable>
