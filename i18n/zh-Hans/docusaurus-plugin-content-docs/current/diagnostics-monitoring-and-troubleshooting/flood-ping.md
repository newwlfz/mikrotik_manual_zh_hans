---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/flood-ping"
sidebar_position: 7
title: "Flood Ping"
description: "Flood Ping 在一次运行中发送最多 1000 个 ICMP 回显请求，仅显示汇总结果：已发送请求数、已接收回复数以及最短、平均和最长往返时间。需要 traffic-gen Device-mode 功能。"
tags:
  - 'icmp'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/flood-ping
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Flood Ping 向单个主机发送一系列 ICMP echo 请求，与 [ping](/docs/diagnostics-monitoring-and-troubleshooting/ping) 为每条回复打印一行不同，仅显示总计：发送的请求数、收到的回复数，以及最短、平均和最长往返时间。使用该功能可通过大量请求检查链路丢包，例如无线链路或 VPN 隧道。该功能支持 IPv4 和 IPv6 地址，但不适用于 SMIPS 架构设备。

Flood Ping 会对链路和目标主机造成负载，请仅在所管理的链路和主机上使用。

## Enable flood ping

Flood Ping 属于 [device mode](/docs/system-information-and-utilities/device-mode) 的 `traffic-gen` 功能，该功能在每种 device mode 中默认关闭。在关闭了该功能的路由器上执行该命令将失败，并返回 `failure: not allowed by device-mode`。要启用该功能，请运行更新，并在路由器显示的时限内直接在路由器上确认：按下 reset 或 mode 按钮，或关闭电源后重新开启。随后路由器将重启。[device mode](/docs/system-information-and-utilities/device-mode) 页面介绍了确认操作及其限制：

```ros
/system/device-mode/update traffic-gen=yes
```

## 测试链路丢包 {#test-a-link-for-packet-loss}

向链路的远端发送带有 `size=1400` 的 1000 个请求：

```ros
/tool/flood-ping address=10.0.0.2 count=1000 size=1400
```

运行结束时，路由器会显示总计：`sent` 和 `received` 请求数，以及往返时间 `min-rtt`、`avg-rtt` 和 `max-rtt`。`sent` 与 `received` 之间的差值表示数据包丢失，丢失可能发生在链路上或目标端：许多主机会限制其响应的 ICMP 请求数量，因此请使用已知不限流的设备进行测试。要查找路径上的 MTU 问题，请改用[使用 `do-not-fragment` 的 Ping](/docs/diagnostics-monitoring-and-troubleshooting/ping#find-the-path-mtu)：Flood Ping 没有此选项。

对于 IPv6 主机，请提供 IPv6 地址：

```ros
/tool/flood-ping address=2001:db8::2 count=500
```

## Limits

- `count` - 每次运行最多 1000 个请求。
- `size` - 每个请求的大小（按整个 IP 数据包计），38 到 1500。
- `timeout` - 等待每个回复的时长，10 ms 到 5 s。
- `interval` - 运行中显示的刷新间隔，20 ms 到 5 s。它不会改变请求的发送频率：Flood Ping 在收到上一个回复或其 `timeout` 到期后立即发送下一个请求。

对于更多请求、更长时间的测试，或源地址、VRF 等选项，请使用 [ping](/docs/diagnostics-monitoring-and-troubleshooting/ping)，并设置 `count` 和 `interval`。

有关全部参数，请参阅 [`/tool/flood-ping` CLI 参考](/docs/diagnostics-monitoring-and-troubleshooting/flood-ping)。
