---
sidebar_key: "bridging-and-switching/user-guides/loop-protect"
sidebar_position: 6
title: "Loop Protect"
description: "Loop Protect 通过检测并禁用收到自身 loop-protect 数据包的接口来防止二层环路，检测间隔和禁用时长均可配置。它支持以太网、VLAN、EoIP 和 VXLAN 接口，但对于网桥，建议使用 (R/M)STP。"
tags:
  - 'loop-protect'
  - 'ethernet'
  - 'vlan'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/loop-protect
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T14:46:15.379Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Loop Protect 功能通过发送 Loop Protect 协议数据包，并在接口收到源自自身的 Loop Protect 数据包时关闭该接口，从而防止二层环路。该功能的工作原理是：将收到的 Loop Protect 数据包的源 MAC 地址与已启用 Loop Protect 的接口的 MAC 地址进行比对。如果匹配成功，Loop Protect 会禁用收到该 Loop Protect 数据包的接口。日志消息会对此事件发出警告，系统会为该接口添加 Loop Protect 注释标记。RouterOS 的 Loop Protect 功能既可用于网桥接口，也可用于在 RouterBOARD 交换芯片上设置为交换模式的以太网接口。

Loop Protect 适用于以太网、VLAN、EoIP、VXLAN 接口，其数据包使用 EtherType 0x9003 封装。  
Loop Protect 数据包间隔和接口禁用时间均可调整。配置变更或禁用时间到期会重置接口上的 Loop Protect。

在支持 ACL 规则的交换芯片上，以太网接口上的 Loop Protect 会添加一条动态 ACL 规则，将 Loop Protect 数据包重定向到 CPU。

在不可信的接入端口上启用 Loop Protect，因为连接的终端设备可能造成环路。例如非管理型交换机，以及将以太网和 Wi-Fi 接口进行桥接的主机。这些设备通常不运行 STP，因此网桥无法检测到环路。

:::warning
尽管 Loop Protect 可用于已添加到网桥的接口，但仍建议使用 (R/M)STP 而非 Loop Protect，因为 (R/M)STP 与大多数交换机兼容，且 STP 各变体提供了更多配置选项，可用于精细调整网络。
:::

**Sub-menu:** `/interface/ethernet, /interface/vlan, /interface/eoip, /interface/eoipv6, /interface/vxlan`

| 属性 | 说明 |
| :-- | :-- |
| **loop-protect**（*on \| off \| default*；默认值：**default**） | 在所选接口上启用或禁用 Loop Protect。**default** 等效于关闭。 |
| **loop-protect-send-interval**（*time interval*；默认值：**5s**） | 设置所选接口上发送 Loop Protect 数据包的频率。 |
| **loop-protect-disable-time**（*time interval \| 0*；默认值：**5m**） | 设置检测到环路时禁用所选接口的时长。**0** 表示永久。 |

## Read-only properties

| Property | Description |
| :-- | :-- |
| **loop-protect-status** (*on \| off \| disabled*) | <ul><li><strong>on</strong> - loop-protect feature is turned on, the interface is sending and listening for loop protect packets</li><li><strong>off</strong> - loop-protect feature is turned off</li><li><strong>disabled</strong> - loop-protect feature is turned on, the interface has received a loop protect packet and disabled itself to prevent a loop.</li></ul> |
