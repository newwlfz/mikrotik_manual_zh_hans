---
sidebar_key: "cli-reference/tool/mac-scan"
sidebar_position: 11
title: "mac-scan"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-scan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## tool/mac-scan 
**条件：** !smips
**类型：** 命令

列出在接口上发送 MikroTik Neighbor Discovery（MNDP）通告的设备，包含其 MAC 地址和 IPv4 地址，用于查找 MAC Telnet 或 MAC WinBox 的 MAC 地址。无论 MAC server 的设置如何，设备都会出现；若设备在该接口上关闭了 neighbor discovery，则不会出现。未指定 `duration` 时，扫描会持续运行，直至您停止扫描。示例请参阅 [MAC server](./mac-server.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">要扫描的接口，或使用 `all` 表示所有接口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr">设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">设备在邻居发现中通告的 IPv4 地址。</ArgTableRow>
<ArgTableRow arg="age" typ="num">距离设备上次邻居发现通告的秒数。</ArgTableRow>
</ArgTable>
