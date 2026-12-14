---
title: "Wake on LAN"
description: "Wake on LAN（WoL）通过向设备的 MAC 地址发送 UDP Magic Packet 来远程开机，需正确配置接口和硬件。"
tags:
  - 'wol'
  - 'ip-broadcast'
  - 'mac'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/wake-on-lan
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T23:46:09.377Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

[*Wake on LAN CLI Reference*](/docs/cli-reference/tool/wol)

**子菜单：** `/tool/wol`

Wake on LAN（WoL）是一项网络功能，会向广播地址发送 UDP Magic Packet。该数据包包含目标设备的 MAC 地址。如果目标设备支持 Wake on LAN（即具备所需的硬件和软件配置），便会从睡眠或关机状态开机。不支持 Secure WoL。

## Wake-on-LAN 命令 {#wake-on-lan-command}

`/tool/wol` 命令需要 MAC 地址参数和一个接口才能正常工作。

:::warning
如果未指定接口，Magic Packet 将以 IP 广播方式从默认网关接口发送。
:::

```ros
/tool/wol mac=FE:4B:71:05:EA:8B interface=ether1
```

以下示例展示了 [WinBox](/docs/management-tools/winbox) 中的 Wake on LAN 工具。

![Wake on LAN tool in WinBox](/img/c63eb8e43babeb3a.webp)
