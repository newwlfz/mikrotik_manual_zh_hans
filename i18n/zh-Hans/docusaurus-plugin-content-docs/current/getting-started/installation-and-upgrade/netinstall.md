---
sidebar_key: "getting-started/installation-and-upgrade/netinstall"
title: "Netinstall"
description: "Netinstall 通过网络在 MikroTik 设备和 x86 计算机上安装或重新安装 RouterOS：说明它会擦除和保留哪些内容、如何在 Windows、Linux 和 RouterOS 软件包版本之间选择，以及配合 Etherboot 模式的常用工作流程。"
tags:
  - 'netinstall'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/netinstall
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Netinstall 通过网络安装 RouterOS。可用于恢复无法启动或无法访问的设备、进行全新安装，或在系统损坏或配置错误时重新安装 RouterOS。它适用于 MikroTik 设备和 x86 计算机。

Netinstall 在与设备处于同一二层网络的计算机或另一台路由器上运行。设备从网络启动（在 MikroTik 硬件上称为 Etherboot 模式），从 Netinstall 获取 IP 地址，加载一个小型安装程序，随后 Netinstall 格式化设备的系统存储并安装所选的软件包。

## 选择 Netinstall 版本 {#choose-a-netinstall-version}

- [Windows 版 Netinstall](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows)：带图形界面的程序。
- [Linux 版 Netinstall](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux)：`netinstall-cli`，命令行程序。
- [Netinstall 软件包](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-package)：一个 RouterOS 软件包，可使路由器成为其他设备的 Netinstall 服务器。除 SMIPS 外，所有架构均提供该软件包。

从 [MikroTik 下载页面](https://mikrotik.com/download) 下载 Netinstall 和 RouterOS 软件包。
软件包必须与要安装的设备的架构匹配，例如 `arm64` 或 x86（
x86 软件包名称中没有架构后缀）。

## Netinstall 会擦除和保留的内容 {#what-netinstall-erases-and-keeps}

:::danger
Netinstall 会格式化设备的系统存储。这将擦除设备上的所有文件。
:::

- 默认情况下，Netinstall 会保留配置：它在格式化存储之前从设备读取配置，并在安装完成后恢复该配置。设备上的文件（例如 User Manager 或 The Dude 数据库）不会被保留。也可以
  改为应用默认配置，或从空配置开始。
- Netinstall 不会移除 RouterOS 许可证密钥。
- Netinstall 不会重置 RouterBOOT 设置。例如，CPU 频率保持原样。

## 使用 Netinstall 安装设备 {#install-a-device-with-netinstall}

所有版本的 Netinstall 均采用相同的工作流程。

### 准备 Netinstall 主机 {#prepare-the-netinstall-host}

在与设备位于同一二层网段的计算机或 MikroTik 路由器上启动 Netinstall。为获得最佳效果，请使用专用接口和简单的交换机，或使用直连网线，以避免与其他设备发生 IP、DHCP 或 BOOTP 冲突。

### 将设备引导至 Etherboot 模式 {#boot-the-device-into-etherboot-mode}

Etherboot 模式是 MikroTik 设备的一种启动状态，设备从网络启动并等待 Netinstall。x86 计算机则使用 UEFI 模式下的网络启动（PXE）；详情请参阅[x86 安装](/docs/getting-started/installation-and-upgrade/install/x86-installation)。

启动 Etherboot 有两种方式：使用常规 RouterBOOT 加载器，或使用备份加载器。如果其中一种不起作用，请尝试另一种。

- **常规引导器：** 在串口控制台上，设备启动时按住 <kbd>Control</kbd>+<kbd>E</kbd>。或者，在设备上电后 1–2 秒按下 **Reset** 按钮并保持按住，直到设备进入 Etherboot 模式（按钮功能请参阅 [RouterBOOT](/docs/getting-started/installation-and-upgrade/routerboot)）。
- **备份引导器：** 关闭设备电源。按住 **Reset** 按钮，然后给设备上电。等待 LED 序列（闪烁、常亮、然后熄灭），随后松开按钮。设备将以 BOOTP 模式启动，准备进行 Netinstall。根据型号不同，**USR**、**USER**、**System** 或 **ACT** LED，或 SFP 端口 LED 会指示该状态。

设备也可以在每次启动时自动进入 Etherboot 数秒，详情请参阅[预启动 Etherboot](/docs/hardware/routerboard#preboot-etherboot)。

### 安装设备 {#install-the-device}

当设备出现在 Netinstall 中时，使用所需的软件包、配置选项和脚本安装 RouterOS。具体步骤请参阅各个 Netinstall 版本的页面。

## 其他参考资料 {#additional-references}

- [RouterOS configuration management](/docs/getting-started/configuration-management)
- [RouterOS packages](/docs/getting-started/installation-and-upgrade/packages)
- [RouterBOOT](/docs/getting-started/installation-and-upgrade/routerboot)
- [MikroTik download page](https://mikrotik.com/download)
