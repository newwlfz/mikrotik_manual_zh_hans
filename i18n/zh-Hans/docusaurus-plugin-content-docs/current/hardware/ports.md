---
sidebar_key: "hardware/ports"
sidebar_position: 8
title: "端口"
description: "本页介绍 MikroTik RouterOS 的端口配置选项，涵盖用于初始设置的串口和 USB 端口、3G 调制解调器连接、通过 RFC 2217 进行远程访问，以及波特率、流控制和停止位等详细的端口属性。"
tags:
  - 'serial-port'
  - 'baud-rate'
  - 'remote-access'
source: https://manual.mikrotik.com/docs/hardware/ports
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "端口"
---

`/port` 菜单列出路由器的串口：内置串口，以及 USB 串行适配器和调制解调器的端口。串口最常见的用途是串口控制台，安装后可通过它访问 RouterOS 进行初始配置。默认情况下，`serial0` 用于串口控制台。

串行端口和 USB 端口还可用于：

- 连接 3G 调制解调器。
- 通过串口线连接到另一台设备。
- 通过网络远程访问通过串口线连接的设备。

## 查看端口 {#view-the-ports}

:::warning
端口列表由 RouterOS 自动维护：无法添加或删除端口，只能更改其设置。
:::

`USED-BY` 列显示使用该端口和通道的服务：

```ros
[admin@MikroTik] > /port/print
Columns: NAME, CHANNELS, USED-BY, BAUD-RATE
#  NAME     CHANNELS  USED-BY             BAUD-RATE
0  serial0         1  Serial Console(#0)     115200
```

具有更多端口的设备会为每个端口列出一行。在 LtAP 上，GPS 模块拥有自己的端口：

```ros
/port/print
```

```text
Columns: DEVICE, NAME, CHANNELS, USED-BY, BAUD-RATE
# DEVICE  NAME     CHANNELS  USED-BY                                     BAUD-RATE
0         serial0         1  Serial Console(#0)                          auto     
1         gps             1  GPS(#0)                                     115200   
```

## 释放串口控制台 {#release-the-serial-console}

服务正在使用的端口无法更改，也无法分配给其他服务：当串口控制台位于 `serial0` 时，`/port/set serial0` 会失败并提示 `Cannot change port while in use!`。

:::warning
默认情况下，`serial0` 由串行控制台使用。在将其用于远程访问或其他服务之前，请先释放该端口。在重新启用控制台之前，该端口上的控制台访问将停止。
:::

禁用该端口上的控制台以释放它：

```ros
/system/console/disable [find port=serial0]
```

随后 `/port/print` 的 `USED-BY` 列为空。要将端口交还给控制台，请移除使用该端口的服务，然后使用 `/system/console/enable [find port=serial0]` 重新启用控制台。

## 设置串行线路参数 {#set-the-serial-line-parameters}

将端口设置与线缆另一端的设备匹配。大多数设备使用 8 个数据位、无奇偶校验和 1 个停止位，只有速度不同：

```ros
/port/set serial0 baud-rate=9600 data-bits=8 parity=none stop-bits=1
```

端口会拒绝其硬件不支持的设置。例如，CRS326-24G-2S+ 的内置串口会拒绝 `flow-control=hardware`（`port does not support hardware flow control`），而 `latency-timer` 仅在 FTDI USB 串口适配器的端口上有效。

## 远程访问串行设备 {#access-a-serial-device-remotely}

远程访问功能可将连接到路由器串口的串行设备与网络中的客户端连接起来。使用 RFC 2217（默认协议）时，RouterOS 通过 TCP 连接与串行设备之间传输数据。

在此示例中，交换机的 console 线连接到 `serial0`。路由器从自身的 console 释放该端口，设置交换机的 console 速率，并仅接受来自管理网络 192.168.99.0/24 的、发往 TCP 端口 9999 的连接：

```ros
/system/console/disable [find port=serial0]
/port/set serial0 baud-rate=9600
/port/remote-access/add port=serial0 ip-port=9999 \
    remote-addresses=192.168.99.0/24
```

使用 RFC 2217 客户端连接到路由器地址的 TCP 端口 9999。`protocol` 属性用于选择其他模式，其中包括：

- `tcp-server` - 路由器在 `ip-port` 上接受 TCP 连接，与 `rfc2217` 相同。
- `tcp-client` - 路由器连接到 `remote-addresses` 中的地址和端口（例如 `remote-addresses=192.168.99.10@7777`），并在对端拒绝连接时持续重试。

客户端连接期间，远程访问条目带有 `A`（活动）标志，`active-peer` 和 `active-peer-port` 显示客户端的地址和端口。`/port/print` 在 `USED-BY` 列中显示 `remote-access(#0)`。

### 检查并排查远程访问 {#check-and-troubleshoot-remote-access}

远程访问日志使用 `sertcp` 主题。路由器会在开始监听（`listening on :::9999 for port serial0`）、每次接受连接（`connection to serial remote-access`）、每次来自 `remote-addresses` 之外地址的连接（`connection from forbidden IP`），以及在 `tcp-client` 模式下每次连接失败时记录日志。

要保留数据记录，请将 `log-file` 设置为文件名。写入文件期间，该条目带有 `L`（logging-active）标志。

默认情况下，该服务监听路由器的所有地址。使用 `remote-addresses` 限制客户端，并像保护其他服务一样使用防火墙保护端口。

所有端口和远程访问属性均在 CLI 参考中说明：[`/port`](/docs/hardware/docs/cli-reference/port) 和 [`/port/remote-access`](../cli-reference/port/remote-access.md)。
