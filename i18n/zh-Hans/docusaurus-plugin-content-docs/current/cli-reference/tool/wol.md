---
sidebar_key: "cli-reference/tool/wol"
sidebar_position: 28
title: "wol"
source: https://manual.mikrotik.com/docs/cli-reference/tool/wol
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## tool/wol
**类型：** 命令

完整文档请参阅 [Wake on LAN](../../system-information-and-utilities/wake-on-lan.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">用于发送魔法数据包的接口，例如 LAN 网桥。指定接口后，路由器会在该接口上向广播 MAC 地址发送一个以太网帧（EtherType `0x0842`）。不指定接口时，路由器会通过默认路由向 `255.255.255.255` 的端口 9 发送 UDP 数据包；在大多数路由器上，默认路由就是互联网连接。</ArgTableRow>
<ArgTableRow arg="mac" typ="macAddr">要唤醒的计算机的 MAC 地址。魔法数据包中会包含该地址 16 次。</ArgTableRow>
</ArgTable>
