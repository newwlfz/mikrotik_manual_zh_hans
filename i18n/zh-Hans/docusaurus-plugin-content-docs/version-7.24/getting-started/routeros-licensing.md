---
title: "RouterOS 许可证密钥"
description: "本文说明 RouterOS 授权机制，并详细介绍 MikroTik 硬件、CHR 和 x86 系统的 Software ID 与 System ID。各平台的授权具体内容及安装说明请参阅单独的指南。"
tags:
  - 'licensing'
  - 'mikrotik-hardware'
  - 'chr'
source: https://manual.mikrotik.com/docs/7.24/getting-started/routeros-licensing
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "RouterOS 授权"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

## 概述 {#overview}

RouterOS 许可基于两个标识符：**Software ID** 和 **System ID**。这些标识符决定了许可证在不同平台上的分配和管理方式。

- **Software ID** 用于 MikroTik 产品（RouterBOARD）和 x86 系统。
- **System ID** 用于 Cloud Hosted Router（CHR）。

由于不同平台的许可机制不同，因此针对每种情况分别提供了指南。

## 许可指南 {#licensing-guides}

### MikroTik 硬件许可 {#mikrotik-hardware-licensing}

介绍许可证级别、Software ID 的行为以及 MikroTik 硬件设备的许可。

[MikroTik 硬件许可](./routeros-licensing/mikrotik-hardware.md)

### CHR 许可 {#chr-licensing}

介绍基于 System ID 的授权、CHR 激活以及虚拟环境中的授权选项。

[CHR：授权](./routeros-licensing/chr/chr-licensing.md)

### x86 Licensing

涵盖许可证获取、Software ID 行为以及基于 x86 的 RouterOS 安装的许可证级别。

[x86 授权](./routeros-licensing/x86.md)

## 安装指南 {#installation-guides}

### MikroTik 硬件重新安装 {#mikrotik-hardware-reinstallation}

涵盖使用 Netinstall 重新安装和恢复 RouterOS。

[Netinstall Guide](./installation-and-upgrade/netinstall.md)

### x86 Installation

涵盖 x86 系统要求与安装方法，包括 USB 和 Netinstall 部署。

[x86 安装](./installation-and-upgrade/install/x86-installation.md)

### CHR 安装 {#chr-installation}

涵盖在受支持的虚拟化平台上部署和安装 CHR。

[CHR：安装](./installation-and-upgrade/install/chr-installation.md)
