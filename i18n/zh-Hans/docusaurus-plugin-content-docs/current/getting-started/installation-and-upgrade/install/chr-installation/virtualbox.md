---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation/virtualbox"
sidebar_position: 7
title: "CHR：VirtualBox 安装"
description: "分步介绍在 Oracle VirtualBox 中安装 MikroTik CHR：使用 CHR VDI 镜像创建虚拟机，设置启动顺序和网络适配器，启动并登录；还包括支持的网络适配器和磁盘控制器。"
tags:
  - 'virtualbox'
  - 'routeros-configuration'
  - 'network-adapters'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/virtualbox
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CHR：VirtualBox 安装"
---

MikroTik 视频“CHR：在 VirtualBox 上安装”演示了安装过程：

[![Thumbnail of the MikroTik video CHR: installing on VirtualBox](/img/b1b6f1c2752c2ba1.png)](https://www.youtube.com/watch?v=oHXkaHkSVVo)

## 开始之前 {#before-you-start}

1. 安装最新版本的 [VirtualBox](https://www.virtualbox.org/)。
2. 从 [MikroTik 下载页面](https://mikrotik.com/download/chr) 下载所需发布通道的 CHR **VDI** 镜像（x86 版本；arm64 镜像适用于配备 ARM CPU 的计算机），并解压归档文件。

   ![The CHR section of the MikroTik download page with the release channels, the version and the install images, with the VDI image marked](/img/b8bbe080282650df.png)

## 步骤 1：创建新虚拟机 {#step-1-create-a-new-virtual-machine}

1. 启动 VirtualBox，然后选择 **New**。

   ![The VirtualBox Manager window with the New button marked](/img/72af47c1e8a1a068.png)

2. 输入名称和操作系统：
   - **VM Name**：虚拟机名称，例如 `MikroTik_CHR`
   - **OS**：Linux
   - **OS Distribution**：Other Linux
   - **OS Version**：Other Linux (64-bit)

   ![The New Virtual Machine dialog with the name MikroTik_CHR and the operating system Linux, Other Linux, Other Linux (64-bit) marked](/img/093f05cdebabf23f.png)

## 第 2 步：设置内存和 CPU {#step-2-set-the-memory-and-the-cpus}

- 为虚拟机分配至少 **256 MB** 内存；建议 512 MB（参阅 [CHR: Installation](/docs/getting-started/installation-and-upgrade/install/chr-installation) 中的系统要求）。
- 选择 CPU 数量。

![The Specify virtual hardware part of the dialog with 512 MB base memory and 1 CPU](/img/4e95cf301fba533d.png)

## 第 3 步：添加虚拟硬盘 {#step-3-add-the-virtual-hard-disk}

1. 选择 **Use an Existing Virtual Hard Disk File**。
2. 选择解压后的 `.vdi` 镜像。

   ![The Specify virtual hard disk part of the dialog with Use an Existing Virtual Hard Disk File and a CHR .vdi image of 128 MB selected](/img/dd215579bb02c177.png)

3. 选择 **Finish** 创建虚拟机。

## 第 4 步：配置虚拟机 {#step-4-configure-the-virtual-machine}

选择该虚拟机，然后选择 **Settings**。

![The VirtualBox Manager with the MikroTik_CHR machine selected and the Settings button marked; the details show the CHR disk on the SATA controller](/img/0fc6a478e46dae13.png)

### 系统 {#system}

在启动顺序中，取消勾选 **Floppy** 和 **Optical**，使虚拟机从硬盘启动。

![The System settings with Hard Disk as the only selected boot device](/img/10efb5ed4436b0bf.png)

### Processor

如需更改 CPU 数量，请进行设置。

### Network

对于 **Adapter 1**：

- 选择 **Enable Network Adapter**。
- 在 **Attached to** 中，根据路由器连接到网络的方式，选择 **Bridged Adapter** 或 **NAT**。使用 **NAT** 时，除非在 VirtualBox 中设置端口转发，否则虚拟机外部的计算机（包括你自己的计算机）无法访问 CHR。要从你的网络使用 WinBox 连接，请使用 **Bridged Adapter**。
- 如需使用更快的半虚拟化适配器，请在 **Adapter Type** 中选择 **Paravirtualized Network (virtio-net)**。

![The Network settings with Adapter 1 enabled, attached to a bridged adapter, with the adapter type Intel PRO/1000 MT Desktop](/img/a9efaeab9a73ba15.png)

## 步骤 5：启动虚拟机 {#step-5-start-the-virtual-machine}

选择 **Start**。

![The VirtualBox Manager with the Start button marked](/img/38b5dcfb21bfadc3.png)

虚拟机的控制台显示 RouterOS 登录提示符。以 `admin` 身份登录，无需密码。RouterOS 询问是否显示软件许可证，然后要求设置新密码。

![The console of the running virtual machine with the MikroTik login prompt](/img/c90c90493a21cb3c.png)

在控制台、WinBox 或 WebFig 中继续配置（请参阅[首次配置](/docs/getting-started/first-time-configuration)和[保护路由器安全](/docs/getting-started/securing-your-router)）。

## 支持的网络适配器和磁盘控制器 {#supported-network-adapters-and-disk-controllers}

网络适配器：

- Intel PRO/1000 (E1000)
- 半虚拟化网络适配器 (virtio-net)

磁盘控制器：

- IDE
- SATA

半虚拟化适配器（virtio-net）的性能优于 E1000 适配器。仅在无法使用 virtio-net 时才使用 E1000。
