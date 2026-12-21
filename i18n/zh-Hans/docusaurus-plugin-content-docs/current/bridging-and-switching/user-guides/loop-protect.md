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
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Loop protect 用于防止二层环路。启用了 loop protect 的接口会发送 loop protect 数据包；当启用了 loop protect 的接口收到由路由器自身发送的 loop protect 数据包时，loop protect 会禁用该接收接口。为检测这种情况，它会将接收数据包的源 MAC 地址与该路由器上已启用 loop protect 的接口的 MAC 地址进行比较。接口被禁用时，路由器会向日志写入一条警告，并为该接口添加注释。loop protect 可用于网桥接口，也可用于在 RouterBOARD 的 switch chip 中设置为交换模式的以太网接口。

Loop protect 适用于以太网、VLAN、EoIP、VXLAN 和 MACVLAN 接口，`loop-protect` 参数在 EoIPv6 和 PWR-LINE 接口上也可用。其数据包是 EtherType 为 `0x9003` 的广播帧。在支持 ACL 规则的 switch chip 上，以太网接口上的 loop protect 会添加一条动态 ACL 规则，将 loop protect 数据包重定向到 CPU。

在不可信的接入端口上启用 Loop Protect，因为连接的终端设备可能造成环路。例如非管理型交换机，以及将以太网和 Wi-Fi 接口进行桥接的主机。这些设备通常不运行 STP，因此网桥无法检测到环路。

:::warning
Loop protect 对已加入网桥的接口同样有效，但在网桥上应使用 [(R/M)STP](./spanning-tree-protocol.md) 而非 loop protect。(R/M)STP 适用于大多数交换机，并且 STP 的各种变体提供了更多用于精细调整网络的选项。
:::

## Enable loop protect on access ports

在此示例中，`ether6` 到 `ether9` 是办公室内的接入端口，用户可在这些端口上连接非网管交换机。请在这些端口上启用 loop protect：

```ros
/interface/ethernet
set ether6,ether7,ether8,ether9 loop-protect=on
```

每个端口每 5 秒发送一个 loop protect 数据包（`loop-protect-send-interval`）。当环路将某个端口的数据包返回到另一个已启用 loop protect 的端口时，接收端口会被禁用 5 分钟（`loop-protect-disable-time`）。日志显示哪个端口收到了数据包以及哪个端口发送了该数据包：

```text
 2026-12-18 09:27:52 interface,warning ether7 received loop protect packet originated from EE:35:3D:79:8E:75 (ether6)
```

被禁用的端口不再运行，其 `loop-protect-status` 为 `disabled`，并带有一条注释，其中包含事件发生的时间以及与日志行相同的文本。只有启用了 loop protect 的接口才会监听 loop protect 数据包，因此请在环路可能返回的所有端口上启用它。

## 行为方式 {#how-it-behaves}

- `loop-protect=default` 的作用与 `off` 相同。
- 当接口发送并监听 loop protect 数据包时，`loop-protect-status` 为 `on`；当 loop protect 关闭时为 `off`；当接口收到 loop protect 数据包并被禁用时为 `disabled`。
- 当 `loop-protect-disable-time` 到期后，接口会重新启用。如果环路仍然存在，下一个 loop protect 数据包会再次将其禁用。若 `loop-protect-disable-time=0`，接口会一直保持禁用。
- 更改接口的 loop protect 设置会重置该接口上的环路保护，这也会启用已禁用的接口。
- 当 loop protect 禁用某个 VLAN 接口时，该 VLAN 所运行的接口仍保持启用。

Loop Protect 设置在各接口菜单的 CLI 参考中说明，例如 [`/interface/ethernet`](../../cli-reference/interface/ethernet.md)。
