---
title: "RouterBOOT"
description: 'RouterBOOT manages RouterOS startup on MikroTik hardware, featuring a main and backup loader with force-backup-booter option. The reset button has multiple functions including configuration reset, CAPs mode activation, and Netinstall server search. Serial console access is available for RouterBOARD devices with specific settings.'
tags:
  - 'routerboot'
  - 'configuration-management'
  - 'firmware-upgrade'
source: https://manual.mikrotik.com/docs/7.24/getting-started/installation-and-upgrade/routerboot
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T09:10:41.076Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterBOOT 负责在 MikroTik 硬件设备（如接入点、路由器和其他型号）中启动 RouterOS。由于 MikroTik 在各地推出了许多新的硬件系列，因此无论在此处还是其他地方，只要使用 RouterBOARD 这一术语，它也同样适用于所有运行 RouterOS 的其他硬件系列。

### 主加载器与备份加载器 {#main-and-backup-loaders}

默认情况下，使用主（常规）加载器，但 RouterBOARD 设备还具有辅助（备份）引导程序，可在主加载器无法工作时使用。可以通过 RouterOS 中的配置设置调用备份加载器：

```ros
/system/routerboard/settings/set force-backup-booter=yes
```

还可以在按住 RESET 按钮的同时开启设备，以使用备份引导程序。只能升级主 RouterBOOT，因此如果升级失败，可以使用备份引导程序启动设备并降级主加载器。升级说明请参阅 [RouterBOARD#UpgradingRouterBOOT](/docs/hardware/routerboard) 中的单独说明

### RouterBOARD 复位按钮 {#routerboard-reset-button}

RouterBOOT 复位按钮具有三种功能：

- 在启动过程中按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，直到 LED 常亮，此时松开即可开启 CAPs 模式（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器。

:::warning
如果在通电前按住按钮，则除了执行上述所有操作外，还将使用备份的 RouterBOOT。若要在不加载备份引导程序的情况下执行上述操作，请在设备通电后立即按下按钮。
:::

[Reset the password](https://help.mikrotik.com/docs/spaces/RKB/pages/328274/Reset+the+password)

[https://www.youtube.com/watch?v=6Unz92rABs8](https://www.youtube.com/watch?v=6Unz92rABs8)

### Wireless Wire 套件的配置重置 {#configuration-reset-for-wireless-wire-kits}

重置按钮的功能与其他设备相同，详见 [/docs/Getting%20Started/routeros-configuration-reset](/docs/getting-started/configuration-management/routeros-configuration-reset)

启动时按住按钮 5 秒（USR LED 开始闪烁）——重置为受密码保护的状态。

启动时按住按钮 10 秒（闪烁后 USR LED 变为常亮）——完全清除配置。

### 配置 {#configuration}

对于配备串口控制台连接器的 RouterBOARD 设备，可以访问 RouterBOOT 加载器配置菜单。所需线缆在[串口控制台](/docs/management-tools/serial-console)手册中有所说明。RouterBOARD 的串口配置为 **115200bit/s**、**8 个数据位**、**1 个停止位**和**无校验**。建议禁用硬件流控制。

此示例显示 RouterBOOT 7.4beta4 中可用的菜单：

```ros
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

各选项的含义不言自明。

| 字母 | 说明 | 解释 |
| :-- | :-- | :-- |
| d | 启动延迟 | 延迟 RouterOS 启动，以便接口完成初始化 |
| k | 启动键 | 用于打开配置菜单的按键 |
| s | 串口控制台 | 设置串口的波特率 |
| n | 静默启动 | 在串口连接了某些设备（如 GPS 设备或温度监控器）时，抑制串口上的所有输出 |
| o | 启动设备 | 允许启用 Netinstall 启动 |
| z | 额外内核参数 |  |
| r | 重置引导程序配置 | 重置此菜单中的设置。**警告：无确认！** |
| e | 格式化存储 | 销毁 NAND 上的所有数据，包括 RouterOS 配置和许可证 |
| w | 重新分区 NAND | 详情请参阅[分区](/docs/system-information-and-utilities/partitions)文档 |
| y | 活动分区 | 选择活动分区，以尝试从该分区加载 RouterOS |
| g | 升级固件 | 允许通过网络或 XModem 协议升级 RouterBOOT 版本 |
| i | 板卡信息 |  |
| p | 启动协议 |  |
| b | 引导程序选项 | 选择默认使用的引导加载程序 |
| t | 执行内存测试 |  |
| j | 启动操作系统 |  |
| l | 擦除许可证 |  |
| x | 退出设置 |  |

Hitting the appropriate keyboard letter will give you a list of further options; they are shown below:

```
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

### Simple Upgrade

RouterBOOT can be upgraded from RouterOS by:

- Run command *`/system/routerboard/upgrade`*.
- Reboot your router to apply the upgrade (*`/system/reboot`*).

```ros
[admin@admin] > /system/routerboard/upgrade 
Do you really want to upgrade firmware? [y/n] 

```

:::warning
Every ROS version has a new RouterBoot version included in it. Once you perform a ROS upgrade, we always recommend upgrading RouterBoot also.
:::

### Checking RouterBOOT version

This command shows the current RouterBOOT version of your device and the available upgrade which is included in the *routeros-x.yy.npk* package, or if you uploaded a *\*.FWF* file corresponding to the device model:

```ros
[admin@admin] >  /system/routerboard/print 
                ;;; Firmware upgraded successfully, please reboot for changes 
                    to take effect!
       routerboard: yes
        board-name: hAP ac
             model: RouterBOARD 962UiGS-5HacT2HnT
     serial-number: 6737057562DD
     firmware-type: qca9550L
  factory-firmware: 3.29
  current-firmware: 6.49.5
  upgrade-firmware: 7.4beta5 

```

In this case, you see, there is **a newer version** of the Bootloader firmware available already inside your current RouterOS version and it has been updated and requires a reboot.

:::warning
A downgrade is also possible by uploading an \*.FWF file with an older version, which may be required for troubleshooting purposes when contacting MikroTik support.
:::
