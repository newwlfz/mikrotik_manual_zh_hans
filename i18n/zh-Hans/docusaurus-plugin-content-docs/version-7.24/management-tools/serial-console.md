---
title: "串行控制台"
description: "串行控制台和终端工具可通过串口实现设备直接通信，用于初始配置或恢复配置，最多支持 132 台设备。本页介绍用于硬件流控的 null-modem 线缆配置，包括无握手以及具有部分或完全握手能力的选项。"
tags:
  - 'serial-console'
  - 'null-modem-cables'
  - 'rs232'
source: https://manual.mikrotik.com/docs/7.24/management-tools/serial-console
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T19:31:18.731Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "串行控制台"
---

Serial Console 和 Serial Terminal 是用于与通过串口互连的设备及其他系统进行通信的工具。串行终端可用于监控和配置许多设备，包括调制解调器、网络设备（包括 MikroTik 路由器），以及任何可连接到串行（异步）端口的设备。

Serial Console 功能用于配置直接访问的配置设施（显示器/键盘和串口），这些设施主要用于初始配置或恢复配置。连接两台主机（例如两台 PC 或两台路由器；而不是调制解调器）需要使用专用的 null-modem 电缆。请注意，要从另一台计算机访问串行控制台，需要终端仿真程序（例如 Windows 上的 HyperTerminal 或 Linux 上的 minicom）。路由器串口的默认设置为 115200 bits/s（x86 平台默认值为 9600 bits/s）、8 个数据位、1 个停止位、无奇偶校验、硬件（RTS/CTS）流控。

客户描述了以下情形，在这些情形中串行终端（管理端）功能会很有用：

- 在山顶上，MikroTik 无线设备安装位置紧邻无法通过带内方式（通过 IP 网络使用 telnet）管理的设备（包括交换机和 Cisco 路由器）。
- 通过串口监控气象报告设备。
- 连接到需要通过串行连接进行监控和管理的高速微波调制解调器。

借助 MikroTik 的串行终端功能，最多可监控和控制 132 台（甚至更多）设备。

## 串行控制台连接 {#serial-console-connections}

Serial communications between devices are done with RS232. It is one of the oldest and most widespread communication methods in the computer world. It was used for communication with the modems or other peripheral devices DTE/DCE. In the modern world, the main use of serial communication is DTE/DTE communication (Data Terminal Equipment) e.g. using a null-modem cable. There are several types of null modem cables and some of them may not work with RouterBoards at all.

### 无握手信号的 Null Modem {#null-modem-without-handshake}

此线缆完全不使用握手引脚：

| Side1 (DB9f) | Side2 (DB9f) | 功能 |
| --: | --: | :-- |
| 2 | 3 | Rx ← Tx |
| 3 | 2 | Tx → Rx |
| 5 | 5 | GND |

它允许在交叉连接的 Rx/Tx 线路上传输纯数据。使用此类线缆无法实现硬件流控。执行流控的唯一方法是使用 XOFF 和 XON 字符进行软件流控。

### 带环回握手的零调制解调器 {#null-modem-with-loopback-handshake}

第一种线缆的问题在于：当连接到启用了硬件流控的设备时，软件在检查调制解调器信号线时可能会挂起。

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

此线缆无法实现硬件流控。此外，如果远程软件不向 DTR 输出发送自身的就绪信号，通信将挂起。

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

下面的汇总表可帮助您为应用选择合适的线缆。

|  | 无握手 | 回环握手 | 部分握手 | 完全握手 |
| :-- | :-- | :-- | :-- | :-- |
| 端口功能受限的 RouterBoards | Y | Y | N\* | N |
| 功能完整的 RouterBoards | Y | Y | Y | N |

\* - 仅在禁用硬件流控制时可能有效

|  | 无握手 | 回环握手 | 部分握手 | 完全握手 |
| :-- | :-- | :-- | :-- | :-- |
| 仅软件流控制 | Y | Y\* | Y\*\* | Y\*\* |
| 兼容低速 DTE/DCE 的硬件流控制 | N | Y | Y\* | N |
| 兼容高速 DTE/DCE 的硬件流控制 | N | Y | Y\*\* | N |
| 使用专用软件的高速通信 | N | N | Y\* | Y |

* - 可作为替代方案使用

** - 可以使用，但不推荐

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

RouterOS 可通过 `/system/serial-terminal` 命令，与通过串口连接到路由器的设备及其他系统进行通信。所有键盘输入都会转发到串口，来自串口的所有数据都会输出到所连接的设备。

首先，需要有一个空闲的串口。如果设备只有一个串口（例如所有 RouterBoards、WRAP/ALIX 板卡等），则必须禁用该串口上的系统控制台，才能将其用作 **串口终端** 来连接其他设备（交换机、调制解调器等）：

```ros
/system/console/disable 0
```

务必只禁用控制台，而不要将其删除，因为如果真正删除它，RouterOS 会在下次重启后重新创建控制台。

:::danger
**请注意，有一些注意事项需要了解！请花些时间理解这些限制，以避免将设备连接到 RouterBoard 上的串口时出现异常情况：**

- 如上所述，将 RouterBoard 上的 Serial0 端口重新配置后，你将失去对 RouterOS 的串口控制台访问权限。这意味着，如果你无法再通过网络访问 RouterBoard，甚至可能需要重置其整个配置才能重新获得访问权限。
- 重启 RouterBoard 时，引导加载程序（RouterBOOT）将始终使用串口控制台（RouterBoards 上的 Serial0）发送一些启动消息，并提供对 RouterBOOT 菜单的访问。

  串口向所连接设备输出文本可能会使连接的设备产生混淆。此外，在标准配置中，按 **任意** 键即可进入 RouterBOOT 菜单。因此，如果串口设备在启动期间向 RouterBoard 的串口发送任何字符，RouterBoard 将进入 RouterBOOT 菜单，并且除非你手动干预，否则将 **不会** 启动 RouterOS！

  你可以重新配置 RouterBOOT，使其仅在收到 <kbd>Delete</kbd> 字符时才进入 RouterBOOT 菜单——利用这一点可降低重启时路由器卡住的可能性！

  或者，如果使用较新版本，可使用 ["Silent boot"](/docs/getting-started/installation-and-upgrade/routerboot) 功能来抑制串口上的所有输出，包括移除启动声音。
:::

接下来，你需要根据所连接设备的串口设置来配置串口。使用以下命令，可将串口设置为 19200 Baud 8N1。具体需要使用哪些设置取决于你要连接的设备：

```ros
/port/set serial0 baud-rate=19200 data-bits=8 parity=none stop-bits=1
```

你也可以尝试通过设置让 RouterOS 猜测所需的波特率

```ros
/port/set serial0 baud-rate=auto
```

现在该连接设备了，如果还没有连接的话。通常需要使用 [null modem 线缆](#serial-console-connections)（等同于以太网的交叉线）。现在可以开始了：

```ros
/system/serial-terminal serial0
```

这样就能访问连接到 Serial0 端口的设备。*<kbd>Control</kbd>+<kbd>A</kbd>* 是前缀键，也就是说你会进入一个小型“菜单”。如果需要向远端设备发送 *<kbd>Control</kbd>+<kbd>A</kbd>* 字符，请按两次 *<kbd>Control</kbd>+<kbd>A</kbd>*。

要退出与串口设备的连接，请键入 *<kbd>Control</kbd>+<kbd>A</kbd>*，然后按 ***Q***。这样就会返回到 RouterOS 控制台。

:::danger
不要以错误的速度连接设备，并避免转储二进制数据。
:::

## 特殊登录 {#special-login}

特殊登录可用于访问通过串行线缆连接的另一台设备（例如交换机）：打开 telnet/ssh 会话即可直接进入该设备（无需先登录 RouterOS）。

For this demonstration we will use two RouterBoards and one PC.

![](/img/060c953cc7f1d5cd.webp)

路由器 R1 和 R2 通过串行线缆连接，PC 通过以太网连接到 R1。假设要从 PC 经串行线缆访问路由器 R2。为此，需在 R1 上设置串行接口代理。可通过名为 **special-login** 的功能完成。

:::info
默认情况下，控制台绑定到串口。
:::

第一个任务是通过在 `/system/console` 菜单中禁用相应条目，解除控制台与串口的绑定：

```ros
[admin@MikroTik] /system/console> print
Flags: X - disabled, U - used, F - free
 #   PORT                                                                    TERM
 0 X serial0                                                                 vt102
```

下一步是添加一个新用户，本例中为 *serial*，并将其绑定到串口

```ros
[admin@MikroTik] > /user/add name=serial group=full
[admin@MikroTik] > /special-login/add user=serial port=serial0 disabled=no
[admin@MikroTik] > /special-login/print
Flags: X - disabled
 #   USER                                                                    PORT
 0   serial                                                                  serial0
```

现在可以从我们的 PC 访问 R2 了。

```ros
maris@bumba:/$ ssh serial@10.1.101.146

[Ctrl-A is the prefix key]
R2 4.0beta4
R2 Login:

[admin@R2] >
```

要退出特殊登录模式，请按 <kbd>Ctrl</kbd>+<kbd>A</kbd> 和 Q

```ros
[admin@MikroTik] >
[Q - quit connection]      [B - send break]
[A - send Ctrl-A prefix]   [R - autoconfigure rate]

Connection to 10.1.101.146 closed.
```

:::danger
路由器重启并连接串口线后，可能会停留在 Bootloader 主菜单
:::

要解决此问题，需要将进入 Bootloader 主菜单的按键从 `<any>` 更改为 `<delete>`：

- 进入 Bootloader 菜单。
- 按“k”查看启动键选项。
- 按“2”将按键更改为 `<delete>`。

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
