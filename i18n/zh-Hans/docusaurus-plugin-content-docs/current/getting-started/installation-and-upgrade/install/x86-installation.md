---
sidebar_key: "getting-started/installation-and-upgrade/install/x86-installation"
sidebar_position: 2
title: "x86 安装"
description: "使用 USB 驱动器或 CD 上的 CD 镜像（ISO），或通过网络使用 Netinstall 在 x86 计算机上安装 RouterOS：UEFI、BIOS 和 NVMe 要求、安装步骤、使用 24 小时试用版进行首次登录，以及如何访问新安装的系统。"
tags:
  - 'usb'
  - 'installation'
  - 'boot-priority'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/x86-installation
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T04:52:41.242Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "x86 安装"
---

RouterOS 可运行在 x86 计算机（PC 和服务器）上，也可运行在 MikroTik 硬件上。安装方式有两种：

- 使用 U 盘或 CD 上的 **CD 映像**（ISO 文件）。计算机从该驱动器启动安装程序，在屏幕上选择目标磁盘和软件包。
- 通过网络使用 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)。计算机从网络启动，由另一台计算机上的 Netinstall 安装你提供的软件包。

两种方法都会格式化目标磁盘。

x86 安装需要许可证密钥。没有密钥时，RouterOS 以试用模式运行 24 小时。
有关 Software ID、试用和许可证级别的信息，请参阅 [x86 许可证](/docs/getting-started/routeros-licensing/x86)。要在虚拟机中运行 RouterOS，请改用 [Cloud Hosted Router](/docs/getting-started/installation-and-upgrade/install/chr-installation)。

## 固件设置 {#firmware-settings}

在计算机的 BIOS 或 UEFI 设置中设置启动顺序，使其从安装驱动器（或 Netinstall 时从网络）启动，安装完成后则从磁盘启动。

要在 NVMe 驱动器上安装，计算机必须以 UEFI 模式启动安装程序。在 legacy BIOS 模式下，安装程序会跳过 NVMe 驱动器：

```text
Looking for harddrives......
WARN: skip NVME disk 'NVME0001(1024 MB)', it can't boot in BIOS Legacy(current)
mode

ERROR: no valid harddrives found
Press ENTER to reboot
```

确保在启动设置中禁用 CSM（Compatibility Support Module），以免计算机以 legacy BIOS 模式启动安装程序。

## 从 USB 驱动器安装 {#install-from-a-usb-drive}

1. 从 [MikroTik 下载页面](https://mikrotik.com/download) 下载 x86 **CD 镜像**（`mikrotik-<version>.iso`）。
2. 将镜像写入 USB 驱动器（参见后续章节）。USB 驱动器上的所有内容都将丢失。
3. 将 USB 驱动器连接到 x86 计算机，并从该驱动器启动计算机。
4. 使用安装程序安装 RouterOS（参见下文“运行安装程序”一节）。

使用 `dd` 写入的 USB 驱动器不含传统 BIOS 引导代码，因此计算机必须以 UEFI 模式从该驱动器启动。由该镜像刻录的 CD 在两种模式下均可启动。

### 在 Windows 上写入镜像 {#write-the-image-on-windows}

1. 下载 [Rufus](https://github.com/pbatard/rufus/releases)（使用最新版本）。
2. 连接 USB 驱动器并打开 Rufus。
3. 选择已下载的 ISO 镜像，然后单击 **START**。

### 在 Linux 或 macOS 上写入镜像 {#write-the-image-on-linux-or-macos}

:::danger
仔细检查设备名称。`dd` 会不经询问直接覆盖你指定的设备，且该设备上的数据无法恢复。
:::

1. 连接 USB 驱动器并找到其设备名称，例如 Linux 上的 `/dev/sdb` 或 macOS 上的 `/dev/disk4`。

   在 macOS 上：

   ```bash
   diskutil list
   ```

   在 Linux 上：

   ```bash
   sudo fdisk -l
   ```

2. 将镜像写入整块驱动器，而非写入分区（例如 `/dev/sdb1`）。

   在 Linux 上：

   ```bash
   sudo dd if=mikrotik-<version>.iso of=/dev/sdb bs=1M status=progress
   ```

   在 macOS 上：

   ```bash
   sudo dd if=mikrotik-<version>.iso of=/dev/disk4 bs=1m status=progress
   ```

## 运行安装程序 {#run-the-installer}

在 UEFI 模式下，计算机首先显示启动菜单，其中包含条目 **Boot Install RouterOS from ROUTEROS**。按 <kbd>Enter</kbd> 启动安装程序。在 BIOS 模式下，安装程序直接启动。

1. 如果计算机有多块磁盘，安装程序会先要求选择目标磁盘：**Select 'Output Disk' using arrow keys. Press ENTER to confirm.** 选择磁盘并按 <kbd>Enter</kbd>。
2. 选择软件包。`system` 软件包（RouterOS）默认已选中。使用方向键或 <kbd>P</kbd> 和 <kbd>N</kbd> 移动，按 <kbd>Space</kbd> 选择单个软件包，按 <kbd>A</kbd> 选中全部软件包，或按 <kbd>M</kbd> 仅选中最小集合。按 <kbd>Q</kbd> 取消安装并重新启动计算机。

   ![RouterOS installer with the list of packages and the system package selected](/img/06bcca185dedc13f.webp)

3. 按 <kbd>I</kbd> 开始安装。安装程序会警告磁盘上的所有数据都将被擦除：

   ```text
   Warning: all data on the disk '/dev/sda' will be erased!

   Continue? [y/n]:
   ```

4. 按 <kbd>Y</kbd>。安装完成后，安装程序显示：

   ```text
   Software installed.
   Press ENTER to reboot
   ```

5. 移除 USB 驱动器（或将磁盘设置为启动顺序中的第一项），然后按 <kbd>Enter</kbd>。

安装程序不会询问是否保留先前安装中的任何内容：磁盘上的配置和文件都会被擦除。CD 镜像中未包含的额外软件包可在稍后从路由器上安装；详情请参阅 [Packages](/docs/getting-started/installation-and-upgrade/packages)。

## 首次登录 {#first-login}

在控制台（键盘和屏幕）上使用用户 `admin` 和空密码登录：

1. RouterOS 询问是否显示软件许可证。
2. 由于安装没有许可证密钥，RouterOS 会显示试用期的剩余时间和
   该安装的 Software ID：

   ```text
   ROUTER HAS NO SOFTWARE KEY
   ----------------------------
   You have 23h47m to configure the router to be remotely accessible,
   and to enter the key by pasting it in a Telnet window or in Winbox.
   Turn off the device to stop the timer.
   See www.mikrotik.com/key for more details.

   Current installation "software ID": G353-EXPG
   Please press "Enter" to continue!
   ```

3. 为 `admin` 设置新密码。

从 CD 镜像进行的安装以空配置启动：没有任何接口具有 IP 地址。若要通过网络访问路由器，请为连接到你的网络的接口添加地址，例如：

```ros
/ip/address/add address=192.168.88.1/24 interface=ether1
```

使用 `/ip/address/print` 检查地址：

```text
Columns: ADDRESS, NETWORK, INTERFACE, VRF
# ADDRESS          NETWORK       INTERFACE  VRF
0 192.168.88.1/24  192.168.88.0  ether1     main
```

然后使用 [WinBox](/docs/management-tools/winbox)、SSH 或 WebFig 连接到路由器，并继续执行[首次配置](/docs/getting-started/first-time-configuration)。

## 使用 Netinstall 安装 {#install-with-netinstall}

[Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 用于在从网络启动的 x86 计算机上安装 RouterOS。该 x86 计算机必须以 **UEFI 模式**启动网络引导（基于 IPv4 的 PXE）：Netinstall 不响应传统 BIOS 发出的网络引导请求。

1. 将 x86 计算机直接或通过交换机连接到运行 Netinstall 的计算机。使用固件可从中启动的网卡。
2. 从 [MikroTik 下载页面](https://mikrotik.com/download)下载适用于你的操作系统的 Netinstall，以及 x86 `routeros-<version>.npk` 软件包（和其他软件包）。
3. 使用这些软件包启动 Netinstall。请参阅 [Linux 版 Netinstall](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux) 或 [Windows 版 Netinstall](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows)。
4. 在 x86 计算机的固件设置中，为 IPv4 启用网络引导（PXE），然后从网络启动计算机：将网络引导置于启动顺序首位，或通过启动菜单从网络启动一次。
5. Netinstall 会安装这些软件包并重启计算机。安装完成后，将磁盘设为启动顺序中的第一项。如果网络引导仍排在首位，则每次启动都会等待网络引导尝试超时。

Netinstall 会保留现有安装的 Software ID。
