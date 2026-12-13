---
title: "Netinstall"
description: "本页介绍 Netinstall（用于安装和重新安装 RouterOS 的 MikroTik 工具），帮助在 Windows、Linux 和 Netinstall 软件包方式之间进行选择，并说明使用 Etherboot 模式的常见设备安装流程。"
tags:
  - 'netinstall'
source: https://manual.mikrotik.com/docs/7.24/getting-started/installation-and-upgrade/netinstall
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T09:10:41.076Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Netinstall 是一款用于在 MikroTik 设备上安装和重新安装 RouterOS 的工具。它可用于恢复无法访问的设备、执行全新安装，或在系统损坏或配置错误时重新安装 RouterOS。

该工具提供 Windows（图形界面）和 Linux（命令行）版本。从 RouterOS 7.24beta1 开始，**Netinstall 软件包**可用于除 SMIPS 设备之外的所有 MikroTik 架构。

## 选择 Netinstall 方式 {#choose-a-netinstall-method}

选择与你的环境匹配的安装方式：

- [**Windows Netinstall**](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows) - 适用于 Windows 系统的图形界面。
- [**Linux Netinstall**](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux) - 适用于 Linux 系统的命令行工具。
- [**Netinstall Package**](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-package) - 可直接在受支持的 MikroTik 设备上启用 Netinstall 功能的 RouterOS 软件包。

可从 [MikroTik Downloads](https://mikrotik.com/download) 页面下载 Netinstall 工具和 RouterOS 软件包。

:::danger
Netinstall 会重新格式化系统驱动器，从而清除所有配置数据和用户文件。

Netinstall 不会移除 RouterOS 许可证密钥，也不会重置 RouterBOOT 设置。例如，重新安装期间 CPU 频率保持不变。
:::

## 使用 Netinstall 安装设备的工作流程 {#device-installation-workflow-using-netinstall}

以下流程适用于所有 Netinstall 方式。

### 准备 Netinstall 主机 {#prepare-the-netinstall-host}

在与待重装设备位于同一二层（L2）网段的计算机或 MikroTik 路由器上启动 Netinstall。为获得最佳效果，请使用专用网络接口以及简单的交换机或集线器，以避免 IP、DHCP 或 BOOTP 冲突。

### 将设备引导至 Etherboot 模式 {#boot-the-device-into-etherboot-mode}

Etherboot 模式是 MikroTik 设备上的一种特殊启动状态，可用于通过 Netinstall 重新安装 RouterOS。

有两种 booter 选项：**Regular Booter** 和 **Backup Booter**。建议对两种选项都进行验证，以防其中一种无法使用。

- **Regular Booter：**要使用串口控制台进入 etherboot 模式，请按住 <kbd>Control</kbd>+<kbd>E</kbd>。或者，在设备上电并等待 1–2 秒后按下 **Reset** 按钮。

- **Backup Booter：**关闭设备电源。按住 **Reset** 按钮，然后给设备上电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将进入 **BOOTP** 模式，此时即可通过 Netinstall 重新安装 RouterOS。视型号而定，这可能由 **USR, USER, System** 或 **ACT** LED 指示，也可能由 SFP 端口 LED 指示。

### 安装设备 {#install-the-device}

使用 Netinstall 安装 RouterOS，并指定所需的软件包、参数和配置脚本。

## 其他参考资料 {#additional-references}

- [RouterOS configuration management](/docs/getting-started/configuration-management)
- [RouterOS packages](/docs/getting-started/installation-and-upgrade/packages)
- [RouterBOOT configuration](/docs/getting-started/installation-and-upgrade/routerboot)
- [MikroTik downloads](https://mikrotik.com/download)
