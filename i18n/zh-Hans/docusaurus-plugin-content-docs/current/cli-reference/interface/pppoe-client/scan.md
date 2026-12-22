---
sidebar_key: "cli-reference/interface/pppoe-client/scan"
sidebar_position: 2
title: "scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pppoe-client/scan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## interface/pppoe-client/scan
**类型：** 命令

PPPoE 扫描器可扫描二层广播域中的所有活跃 PPPoE 服务器。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Interface to scan for PPPoE servers on.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="service" typ="string">Service name configured on the server.</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">MAC address of the detected server.</ArgTableRow>
<ArgTableRow arg="ac-name" typ="string">Name of the Access Concentrator.</ArgTableRow>
</ArgTable>
