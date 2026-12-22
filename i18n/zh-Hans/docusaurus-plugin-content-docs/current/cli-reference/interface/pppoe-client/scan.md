---
sidebar_key: "cli-reference/interface/pppoe-client/scan"
sidebar_position: 2
title: "scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pppoe-client/scan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/pppoe-client/scan
**类型：** 命令

PPPoE 扫描器可扫描二层广播域中的所有活跃 PPPoE 服务器。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">用于扫描 PPPoE 服务器的接口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="service" typ="string">服务器上配置的服务名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">检测到的服务器的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="ac-name" typ="string">接入集中器的名称。</ArgTableRow>
</ArgTable>
