---
sidebar_key: "cli-reference/system/identity"
sidebar_position: 12
title: "identity"
source: https://manual.mikrotik.com/docs/cli-reference/system/identity
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/identity 
**类型：** 设置目录

路由器的名称。显示位置和示例请参阅 [Identity](./identity.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">路由器名称，最长 64 个字符；允许使用空格和其他字符，名称过长会失败并提示 `could not change identity: too long`。该名称会显示在 CLI 提示符和 WinBox 中，用于邻居发现，作为 SNMP 的 `sysName`，作为 DHCP 客户端发送的主机名，以及作为传统无线接口的默认 SSID。具有写权限的 SNMP 团体可通过 SNMP 设置该名称。默认：MikroTik。</ArgTableRow>
</ArgTable>
