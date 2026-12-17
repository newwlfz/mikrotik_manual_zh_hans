---
title: "串口控制台"
description: "Serial Console 和 Terminal 工具可通过串行端口实现与设备的直接通信，用于初始配置或恢复配置，最多支持 132 个设备。本页介绍用于硬件流控制的 null-modem 线缆配置，包括无握手以及具备部分或完整握手能力的选项。"
tags:
  - 'serial-console'
  - 'null-modem-cables'
  - 'rs232'
source: https://manual.mikrotik.com/docs/7.25/management-tools/serial-console
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "串口控制台"
translated_at: "2026-12-17T06:44:48.351Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

串行控制台和串行终端是用于与通过串行端口互连的设备及其他系统通信的工具。串行终端用于监控和配置多种设备，包括调制解调器、网络设备（含 MikroTik 路由器），以及任何可连接到串行（异步）端口的设备。

串行控制台功能用于配置直接访问式配置设施（显示器/键盘和串行端口），这些设施主要用于初始配置或恢复配置。连接两台主机（例如两台 PC 或两台路由器；而非调制解调器）需要专用的 null-modem 线缆。要从另一台计算机访问串行控制台，需要使用终端仿真程序（例如 Windows 上的 HyperTerminal 或 Linux 上的 minicom）。路由器串行端口的默认设置为：115200 bits/s（x86 的默认值为 9600 bits/s）、8 个数据位、1 个停止位、无奇偶校验、硬件（RTS/CTS）流控制。

串行终端（管理端）功能适用于以下场景：

- 在山顶上，MikroTik 无线设备安装位置紧邻无法通过带内方式（通过 IP 网络使用 telnet）管理的设备（包括交换机和 Cisco 路由器）。
- 通过串口监控气象报告设备。
- 连接到需要通过串行连接进行监控和管理的高速微波调制解调器。

借助 MikroTik 的串口终端功能，最多可监控和控制 132 台（甚至更多）设备。

## 串行控制台连接 {#serial-console-connections}

设备之间的串行通信通过 RS232 完成。它是计算机领域最古老、应用最广泛的通信方式之一。过去，它用于与调制解调器或其他 DTE/DCE 外设进行通信。在现代，串行通信的主要用途是 DTE/DTE 通信（数据终端设备），例如通过 null-modem 电缆实现。null modem 电缆有几种类型，其中一些可能完全无法与 RouterBoards 配合使用。

### 无握手信号的 Null Modem {#null-modem-without-handshake}

该线缆完全不使用握手引脚：

| Side1 (DB9f) | Side2 (DB9f) | 功能 |
| --: | --: | :-- |
| 2 | 3 | Rx ← Tx |
| 3 | 2 | Tx → Rx |
| 5 | 5 | GND |

它允许在交叉连接的 Rx/Tx 线路上传输仅含数据的流量。此类线缆无法实现硬件流控制。执行流控制的唯一方式是使用软件流控制，即使用 XOFF 和 XON 字符。

### 带环回握手的零调制解调器 {#null-modem-with-loopback-handshake}

无握手信号线缆的问题在于：当连接到已启用硬件流控的设备时，软件在检查调制解调器信号线时可能会挂起。

带有环回握手的 Null modem 线缆可解决该问题；其主要用途是让按规范实现的软件误以为存在可用的握手信号：

| Side1 (DB9f) | Side2 (DB9f) | 功能 |
| :-- | :-- | :-- |
| 2 | 3 | Rx ← Tx |
| 3 | 2 | Tx → Rx |
| 5 | 5 | GND |
| 1+4+6 | - | DTR → CD + DSR |
| - | 1+4+6 | DTR → CD + DSR |
| 7+8 | - | RTS → CTS |
| - | 7+8 | RTS → CTS |

此线缆无法实现硬件流控。此外，如果远程软件不向 DTR 输出发送其自身的就绪信号，通信将挂起。

### 带部分握手的零调制解调器电缆 {#null-modem-with-partial-handshake}

在启用流控制的情况下可以使用这种电缆，同时不会与 DTE/DCE 通信中原有的流控制使用方式不兼容。

不建议将此类电缆与 RouterOS 一起使用。

| Side1 (DB9f) | Side2 (DB9f) | 功能 |
| :-- | :-- | :-- |
| 1 | 7+8 | RTS2 → CTS2 + CD1 |
| 2 | 3 | Rx ← Tx |
| 3 | 2 | Tx → Rx |
| 4 | 6 | DTR → DSR |
| 5 | 5 | GND |
| 6 | 4 | DSR ← DTR |
| 7+8 | 1 | RTS1 → CTS1 + CD2 |

### 带完整握手的空调制解调器 {#null-modem-with-full-handshake}

与专用软件配合使用，不应与 RouterOS 一起使用。

| Side1 (DB9f) | Side2 (DB9f) | 功能 |
| --: | --: | :-- |
| 2 | 3 | Rx ← Tx |
| 3 | 2 | Tx → Rx |
| 4 | 6 | DTR → DSR |
| 5 | 5 | GND |
| 6 | 4 | DSR ← DTR |
| 7 | 8 | RTS → CTS |
| 8 | 7 | CTS ← RTS |

### 空调制解调器兼容性 {#null-modem-compatibility}

以下汇总表可帮助您为应用选择合适的线缆。

|  | 无握手 | 回环握手 | 部分握手 | 完全握手 |
| :-- | :-- | :-- | :-- | :-- |
| 端口功能受限的 RouterBoards | Y | Y | N\* | N |
| 功能完整的 RouterBoards | Y | Y | Y | N |

\* - 仅在禁用硬件流控制时可能有效

|  | 无握手 | 环回握手 | 部分握手 | 完全握手 |
| :-- | :-- | :-- | :-- | :-- |
| 仅软件流控 | Y | Y\* | Y\*\* | Y\*\* |
| 低速 DTE/DCE 兼容硬件流控 | N | Y | Y\* | N |
| 高速 DTE/DCE 兼容硬件流控 | N | Y | Y\*\* | N |
| 使用特殊软件进行高速通信 | N | N | Y\* | Y |

\* - 可作为替代方案

\*\* - 可用，但不推荐

### RJ45 类型串口 {#rj45-type-serial-port}

此类端口用于 RouterBOARD 2011、3011、4011、CCR1072、CCR1036 r2、CCR2xxx 和 CRS 系列设备，有时称为“Cisco 风格”串口。

#### RJ45 转 DB9 线缆引脚定义 {#rj45-to-db9-cable-pinout}

![](/img/3f6e76a55153f3e0.webp)

| 信号 | 控制台端口 (DTE) RJ-45 | RJ-45 反转线 RJ-45 引脚 | 适配器 DB-9 引脚 | 适配器 DB-25 引脚 | 信号 |
| :-- | --: | --: | --: | --: | :-- |
| RTS | 1 | 8 | 8 | 5 | CTS |
| DTR | 2 | 7 | 6 | 6 | DSR |
| TxD | 3 | 6 | 2 | 3 | RxD |
| Ground | 4 | 5 | 5 | 7 | Ground |
| Ground | 5 | 4 | 5 | 7 | Ground |
| RxD | 6 | 3 | 3 | 2 | TxD |
| DSR | 7 | 2 | 4 | 20 | DTR |
| CTS | 8 | 1 | 7 | 4 | RTS |

### RB M33G Additional Serial Header

对于 RBM33G，可将额外的串行排针连接到 GPIO 引脚 U3\_RXD、GND、U3\_TXD 和 3V3

### CCR Serial Header

Cloud Core Router 系列设备在 PCB 板上有一个串行排针，称为 J402 或 100

以下是该连接器的引脚定义：

![](/img/ca319263debe6708.webp)

## 串口终端用法 {#serial-terminal-usage}

RouterOS 允许通过串口与连接到路由器的设备和其他系统通信，可使用 [`/system/serial-terminal`](/docs/cli-reference/system/serial-terminal) 命令。所有键盘输入都会转发到串口，来自该端口的所有数据都会输出到所连接的设备。

First, you must have a free serial port. If the device has only one serial port (like all RouterBoards, WRAP/ALIX boards, and so on), you must disable the system console on this serial port to be able to use it as **Serial Terminal** for connection to other equipment (switches, modems, for example):

```ros
/system/console/disable 0
```

请务必只禁用控制台，而不要将其删除：当您真正删除控制台后，RouterOS 会在下一次重启后重新创建它。

:::danger
在将设备连接到 RouterBoard 的串口时，需要注意以下事项：

- 如前所述，重新配置 RouterBoard 上的 Serial0 端口后，您将失去对 RouterOS 的串口控制台访问权限。这意味着，如果您无法通过网络访问 RouterBoard，就可能需要重置整个配置才能重新获得访问权限。
- 重启 RouterBoard 时，引导加载程序（RouterBOOT）始终使用串口控制台（RouterBoard 上的 Serial0）发送一些启动消息，并提供对 RouterBOOT 菜单的访问。

  串口向所连接设备输出的文本可能会让所连接的设备产生混淆。此外，在标准配置中，按 **任意** 键即可进入 RouterBOOT 菜单。因此，如果您的串口设备在启动期间向 RouterBoard 的串口发送任何字符，RouterBoard 就会进入 RouterBOOT 菜单，并且 **不会** 启动 RouterOS，除非您手动干预！

  您可以将 RouterBOOT 重新配置为仅在收到 <kbd>Delete</kbd> 字符时才进入 RouterBOOT 菜单，从而降低重启时路由器卡住的概率！

  或者，对于较新版本，可以使用 ["Silent boot"](/docs/getting-started/installation-and-upgrade/routerboot) 功能来抑制串行接口上的任何输出，包括移除启动声音。
:::

接下来，必须根据所连接设备的串口设置来配置串口。使用以下命令可将串口设置为 19200 Baud 8N1。需要使用哪些设置取决于所连接的设备：

```ros
/port/set serial0 baud-rate=19200 data-bits=8 parity=none stop-bits=1
```

你也可以尝试通过设置让 RouterOS 猜测所需的波特率

```ros
/port/set serial0 baud-rate=auto
```

如果尚未连接设备，现在就可以连接。通常，您需要一根 [null modem 线缆](#serial-console-connections)（相当于以太网中的交叉线）。现在可以开始了：

```ros
/system/serial-terminal serial0
```

这样即可访问连接到 Serial0 端口的设备。<kbd>Control</kbd>+<kbd>A</kbd> 是前缀键，表示您会进入一个小型“菜单”。如果需要将 <kbd>Control</kbd>+<kbd>A</kbd> 字符发送到远程设备，请按两次 <kbd>Control</kbd>+<kbd>A</kbd>。

如果要退出与串行设备的连接，请按 <kbd>Control</kbd>+<kbd>A</kbd>，然后按 <kbd>Q</kbd>。这样会返回到 RouterOS 控制台。

:::danger
不要以错误的速度连接设备，并避免转储二进制数据。
:::

## 特殊登录 {#special-login}

特殊登录可用于访问另一台通过串行线缆连接的设备（例如交换机）：打开 telnet/ssh 会话即可直接连接到该设备（无需先登录 RouterOS）。

This demonstration uses two RouterBoards and one PC.

![](/img/060c953cc7f1d5cd.webp)

路由器 R1 和 R2 通过串行线缆连接，PC 通过以太网连接到 R1。要从 PC 通过串行线缆访问路由器 R2，必须在 R1 上设置串行接口代理。这可通过使用名为 **special-login** 的功能来完成。

:::info
默认情况下，控制台绑定到串行端口。
:::

首先，通过禁用 [`/system/console`](/docs/cli-reference/system/console) 菜单中的条目，解除控制台与串口的绑定：

```ros
[admin@MikroTik] /system/console> print
Flags: X - disabled, U - used, F - free
 #   PORT                                                                    TERM
 0 X serial0                                                                 vt102
```

接下来，添加一个新用户（此处为 *serial*），并将其绑定到串口：

```ros
[admin@MikroTik] > /user/add name=serial group=full
[admin@MikroTik] > /special-login/add user=serial port=serial0 disabled=no
[admin@MikroTik] > /special-login/print
Flags: X - disabled
 #   USER                                                                    PORT
 0   serial                                                                  serial0
```

现在可以从 PC 访问 R2。

```ros
maris@bumba:/$ ssh serial@10.1.101.146

[Ctrl-A is the prefix key]
R2 4.0beta4
R2 Login:

[admin@R2] >
```

要退出特殊登录模式，请按 <kbd>Control</kbd>+<kbd>A</kbd>，然后按 <kbd>Q</kbd>：

```ros
[admin@MikroTik] >
[Q - quit connection]      [B - send break]
[A - send Ctrl-A prefix]   [R - autoconfigure rate]

Connection to 10.1.101.146 closed.
```

:::danger
路由器重启后，如果连接了串口线，可能会卡在 Bootloader 主菜单。
:::

要解决此问题，需要将进入 Bootloader 主菜单的按键从**任意**键改为 <kbd>Delete</kbd>：

- 进入 Bootloader 菜单。
- 选择 `k` 进入启动按键选项。
- 选择 `2` 将按键改为 <kbd>Delete</kbd>。

```
What do you want to configure?
d - boot delay
k - boot key
s - serial console
n - silent boot
o - boot device
u - cpu mode
f - cpu frequency
r - reset booter configuration
e - format nand
g - upgrade firmware
i - board info
p - boot protocol
b - booter options
t - call debug code
l - erase license
x - exit setup
your choice: k - boot key

Select key which will enter setup on boot:
 * 1 - any key
   2 - <Delete> key only

your choice: 2

```
