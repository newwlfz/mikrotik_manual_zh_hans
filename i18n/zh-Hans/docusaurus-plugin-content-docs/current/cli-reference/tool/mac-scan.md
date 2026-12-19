---
sidebar_key: "cli-reference/tool/mac-scan"
sidebar_position: 11
title: "mac-scan"
source: https://manual.mikrotik.com/docs/cli-reference/tool/mac-scan
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T00:52:40.029Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/mac-scan 
**条件：** !smips
**类型：** 命令

列出在接口上发送 MikroTik Neighbor Discovery（MNDP）通告的设备，包含其 MAC 地址和 IPv4 地址，用于查找 MAC Telnet 或 MAC WinBox 的 MAC 地址。无论 MAC server 的设置如何，设备都会出现；若设备在该接口上关闭了 neighbor discovery，则不会出现。未指定 `duration` 时，扫描会持续运行，直至您停止扫描。示例请参阅 [MAC server](/docs/cli-reference/tool/mac-server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Interface to scan, or `all` for all interfaces.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr">MAC address of the device.</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">IPv4 address the device announces in neighbor discovery.</ArgTableRow>
<ArgTableRow arg="age" typ="num">Seconds since the device's last neighbor discovery announcement.</ArgTableRow>
</ArgTable>
