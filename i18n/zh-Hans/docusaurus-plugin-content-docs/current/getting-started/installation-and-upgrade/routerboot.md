---
sidebar_key: "getting-started/installation-and-upgrade/routerboot"
sidebar_position: 5
title: "RouterBOOT"
description: "RouterBOOT 是 MikroTik 硬件的引导加载程序：包括主引导加载程序和备份引导加载程序、复位按钮功能、串口控制台上的 RouterBOOT 设置菜单及其选项，以及如何从 RouterOS 检查并升级 RouterBOOT 版本。"
tags:
  - 'routerboot'
  - 'configuration-management'
  - 'firmware-upgrade'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/routerboot
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

RouterBOOT 是 MikroTik 硬件（路由器、交换机、接入点及其他设备）的引导加载程序。它用于启动 RouterOS，也可以从网络启动设备以进行 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)。本页中的 RouterBOARD 一词指所有运行 RouterOS 的 MikroTik 硬件。x86 计算机和 Cloud Hosted Router 不使用 RouterBOOT。

RouterBOOT 版本与 RouterOS 版本相互独立。`/system/routerboard/print` 会显示当前运行的 RouterBOOT 版本以及已安装的 RouterOS 中包含的版本；请参阅“检查 RouterBOOT 版本”。

## 主加载器和备份加载器 {#main-and-backup-loaders}

RouterBOARD 设备有两个引导加载程序：默认使用的主（常规）加载器，以及在主加载器无法工作时使用的备份加载器。要让设备每次启动都使用备份加载器，请在 RouterOS 中进行设置：

```ros
/system/routerboard/settings/set force-backup-booter=yes
```

备用加载器也会在按住 reset 按钮开机时启动。只有主 RouterBOOT 可以升级，因此如果升级失败，请使用备用加载器启动设备，然后降级主加载器。升级步骤请参阅 [Upgrading RouterBOOT](/docs/hardware/routerboard#upgrading-routerboot)。

## Reset 按钮 {#reset-button}

`reset` 按钮在设备启动时有三种功能：

- 按住按钮，直到 LED 开始闪烁后松开，即可重置 RouterOS 配置（约 5 秒）。
- 继续按住约 5 秒，直到 LED 变为常亮后松开，即可启用 CAPs 模式（约 10 秒）。
- 继续按住约 5 秒，直到 LED 熄灭后松开，设备将开始查找 Netinstall 服务器。

:::warning
如果在通电前按住按钮，则除上述操作外还会使用备份 RouterBOOT。要在不加载备份引导程序的情况下执行这些操作，请在设备通电后立即按下按钮。
:::

详情请参阅 [RouterOS configuration reset](/docs/getting-started/configuration-management/routeros-configuration-reset) 了解复位按钮的详细信息、[Reset the password](https://help.mikrotik.com/docs/spaces/RKB/pages/328274/Reset+the+password) 以及视频 [reset sequence](https://www.youtube.com/watch?v=6Unz92rABs8)。

### Wireless Wire 套件的配置复位 {#configuration-reset-on-wireless-wire-kits}

复位按钮的工作方式与其他设备相同，设备启动时按住按钮的时间对应以下操作：

- 5 秒（USR LED 开始闪烁）：重置为受密码保护的状态。
- 10 秒（USR LED 在闪烁后变为常亮）：完全移除配置。

## RouterBOOT 设置菜单 {#routerboot-setup-menu}

在带有串行控制台端口的 RouterBOARD 设备上，可以打开 RouterBOOT 设置菜单。线缆说明请参阅[串行控制台](/docs/management-tools/serial-console)。串行端口配置为 **115200 bit/s**、**8 个数据位**、**1 个停止位**和**无奇偶校验**。建议禁用硬件流控制。

设备启动时，RouterBOOT 会打印其版本和板卡信息，然后等待 2 秒（默认启动延迟），以接收打开设置菜单的按键。<kbd>Control</kbd>+<kbd>E</kbd> 则会启动 Etherboot 模式。

CRS328-24P-4S+ 上的设置菜单示例如下：

```text
RouterBOOT booter 7.4beta4

CRS328-24P-4S+

built by build at 2022-06-15 11:34:09 from revision 73B4521C

CPU frequency: 800 MHz
  Memory size: 512 MiB
 Storage size:  16 MiB

Press Ctrl+E to enter etherboot mode
Press any key within 2 seconds to enter setup

RouterBOOT-7.4beta4
What do you want to configure?
   d - boot delay
   k - boot key
   s - serial console
   n - silent boot
   o - boot device
   z - extra kernel parameters
   r - reset booter configuration
   e - format storage
   w - repartition nand
   g - upgrade firmware
   i - board info
   p - boot protocol
   b - booter options
   j - boot os
   t - hardware tests
   l - erase license
   x - exit setup
your choice: 
```

菜单选项：

| Key | Option | Description |
| :-- | :-- | :-- |
| d | boot delay | 延迟 RouterOS 启动，以便接口完成初始化 |
| k | boot key | 打开设置菜单的按键：任意键或仅 <kbd>Delete</kbd> |
| s | serial console | 设置串行端口的波特率 |
| n | silent boot | 禁止串行端口上的所有输出，例如当该端口连接了 GPS 接收器或温度监控器等设备时 |
| o | boot device | RouterOS 的启动位置：存储、Ethernet（Netinstall）或两者的组合，详见下方选项 |
| z | extra kernel parameters |  |
| r | reset booter configuration | 重置此菜单中的设置。没有确认提示。 |
| e | format storage | 销毁存储上的所有数据，包括 RouterOS 配置和许可证。会要求确认（输入 `yes`）。 |
| w | repartition nand | 设置分区数量，请参阅[分区](/docs/system-information-and-utilities/partitions) |
| y | active partition | 加载 RouterOS 所在的分区（适用于带分区的设备） |
| g | upgrade firmware | 通过 Ethernet 或串行端口（XModem）升级 RouterBOOT |
| i | board info | 显示板卡类型、序列号、固件版本、CPU、内存、存储和 MAC 地址 |
| p | boot protocol | 网络启动所用的协议：BOOTP（默认）或 DHCP |
| b | booter options | 要加载的引导程序：常规 booter（默认）或备份 booter |
| t | hardware tests | 启动内置内存测试 |
| j | boot os |  |
| l | erase license |  |
| x | exit setup | 退出设置菜单并继续设备启动 |

每个按键都会打开一个包含更多选项的列表。默认值以 `*` 标记：

```text
# d - boot delay:

Select boot delay:
   1 - 1s
 * 2 - 2s
   3 - 3s
   4 - 4s
   5 - 5s
   6 - 6s
   7 - 7s
   8 - 8s
   9 - 9s

# k - boot key:

Select key which will enter setup on boot:
 * 1 - any key
   2 - <Delete> key only

# s - serial console:

Select baud rate for serial console:
 * 1 - 115200
   2 - 57600
   3 - 38400
   4 - 19200
   5 - 9600
   6 - 4800
   7 - 2400
   8 - 1200
   9 - off

# n - silent boot:

Silent boot:
   0 - off
 * 1 - on

# o - boot device:

Select boot device:
   e - boot over Ethernet
 * n - boot from NAND, if fail then Ethernet
   1 - boot Ethernet once, then NAND
   o - boot from NAND only
   b - boot chosen device
   f - boot Flash Configure Mode
   3 - boot Flash Configure Mode once, then NAND

# f - cpu frequency:

Select CPU frequency:
   a -  200MHz
   b -  400MHz
   c -  600MHz
   d -  800MHz
   e - 1000MHz
 * f - 1200MHz

# r - reset booter configuration:

# e - format nand:

Do you really want to format your storage device?
that would result in losing all your data
type "yes" to confirm: 

# w - repartition nand:

Select partition count:
   1 - partition
 * 2 - partitions
   3 - partitions
   4 - partitions

# y - active partition:

Select active partition:
 * 0 - partition
   1 - partition

# g - upgrade firmware:

Upgrade firmware options:
   e - upgrade firmware over ethernet
   s - upgrade firmware over serial port

# i - board info:

Board Info:

        Board type: CCR1009-8G-1S-1S+
     Serial number: 48FF01DDE6FD
  Firmware version: 3.19
     CPU frequency: 1200 MHz
       Memory size: 2048 MiB
         NAND size: 128 MiB
        Build time: 2014-09-23 15:02:34
  eth1 MAC address: 00:0C:42:00:BE:4A
  eth2 MAC address: 00:0C:42:00:BE:4B
  eth3 MAC address: 00:0C:42:00:BE:4C
  eth4 MAC address: 00:0C:42:00:BE:4D
  eth5 MAC address: 00:0C:42:00:BE:4E
  eth6 MAC address: 00:0C:42:00:BE:4F
  eth7 MAC address: 00:0C:42:00:BE:50
  eth8 MAC address: 00:0C:42:00:BE:51
  eth9 MAC address: 00:0C:42:00:BE:52
 eth10 MAC address: 00:0C:42:00:BE:53

# p - boot protocol:

Choose which boot protocol to use:
 * 1 - bootp protocol
   2 - dhcp protocol

# b - booter options:

Select which booter you want to load:
 * 1 - load regular booter
   2 - force backup-booter loading

#t - do memory testing:

launches built in memory test!

# x - exit setup:

Exit bios configuration menu and continues with system startup.

```

## 检查 RouterBOOT 版本 {#check-the-routerboot-version}

`/system/routerboard/print` 显示当前运行的 RouterBOOT 版本（`current-firmware`）和可用于升级的版本（`upgrade-firmware`）。升级版本随已安装的 `routeros` 软件包提供，或来自针对该设备型号上传的 `.fwf` 文件：

```text
[admin@MikroTik] > /system/routerboard/print
       routerboard: yes
        board-name: hAP ac^3
             model: RBD53iG-5HacD2HnD
     serial-number: HE20812AB3C4
     firmware-type: ipq4000
  minimum-firmware: 6.46.6
  current-firmware: 7.26beta7
  upgrade-firmware: 7.26beta7
```

此处 `current-firmware` 和 `upgrade-firmware` 相同，因此无需升级。当 `upgrade-firmware` 较新时，运行 `/system/routerboard/upgrade`。升级后，在路由器重启之前，print 输出会显示提示 **Firmware upgraded successfully, please reboot for changes to take effect!**。

:::note
上传包含较旧版本的 `.fwf` 文件也可以降级。MikroTik 支持人员在排查问题时可能会要求这样做。
:::

## 简单升级 {#simple-upgrade}

要从 RouterOS 升级 RouterBOOT：

1. 运行 `/system/routerboard/upgrade` 并确认。
2. 重启路由器（`/system/reboot`）以应用升级。

```text
[admin@MikroTik] > /system/routerboard/upgrade
Do you really want to upgrade firmware? [y/n]
```

每个 RouterOS 版本都包含一个 RouterBOOT 版本。升级 RouterOS 后，也要升级 RouterBOOT。要自动执行该操作，请在 [`/system/routerboard/settings`](/docs/cli-reference/system/routerboard/settings) 中设置 `auto-upgrade=yes`。
