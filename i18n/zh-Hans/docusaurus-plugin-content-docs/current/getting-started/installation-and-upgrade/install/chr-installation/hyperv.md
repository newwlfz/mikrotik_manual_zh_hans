---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation/hyperv"
sidebar_position: 4
title: "CHR：Hyper-V 安装"
description: "在 Microsoft Hyper-V 上运行 MikroTik CHR：使用 Generation 1 虚拟机，将 VHDX 镜像置于 IDE 控制器上，采用受支持的网络适配器（synthetic 和 legacy）与磁盘控制器，并配置 VLAN。"
tags:
  - 'chr'
  - 'hyper-v'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/hyperv
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CHR：Hyper-V 安装"
---

按照 [CHR: Installation](/docs/getting-started/installation-and-upgrade/install/chr-installation) 中的说明，使用下载页面提供的 VHDX 镜像创建虚拟机。仅支持 Generation 1 虚拟机。

## 支持的网络适配器和磁盘控制器 {#supported-network-adapters-and-disk-controllers}

网络适配器：

- 网络适配器（合成）
- 旧版网络适配器

磁盘控制器：

- IDE
- SCSI

将系统磁盘镜像挂载到 IDE 控制器。Hyper-V SCSI 控制器仅支持附加磁盘。

## 虚拟网络 {#virtual-networks}

- Microsoft：[Create and configure a virtual switch with Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-switch-for-hyper-v-virtual-machines)，对于较旧的主机，请参阅 [Configuring Virtual Networks](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc816585(v=ws.10))（Windows Server 2008 R2）。
- 关于 CHR 上的 VLAN，请参阅 [CHR：故障排除](/docs/getting-started/installation-and-upgrade/install/chr-installation/troubleshooting)。
