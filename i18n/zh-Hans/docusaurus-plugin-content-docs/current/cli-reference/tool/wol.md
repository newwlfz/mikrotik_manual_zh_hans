---
sidebar_key: "cli-reference/tool/wol"
sidebar_position: 28
title: "wol"
source: https://manual.mikrotik.com/docs/cli-reference/tool/wol
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## tool/wol
**类型：** 命令

完整文档请参阅 [Wake on LAN](../../system-information-and-utilities/wake-on-lan.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Interface to send the magic packet out of, for example the LAN bridge. With an interface, the router sends an Ethernet frame (EtherType `0x0842`) to the broadcast MAC address on it. Without an interface, it sends a UDP packet to `255.255.255.255` port 9 through the default route, which on most routers is the internet connection.</ArgTableRow>
<ArgTableRow arg="mac" typ="macAddr">MAC address of the computer to wake. The magic packet holds it 16 times.</ArgTableRow>
</ArgTable>
