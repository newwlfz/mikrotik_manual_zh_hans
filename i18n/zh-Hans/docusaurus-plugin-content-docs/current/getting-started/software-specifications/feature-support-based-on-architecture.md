---
sidebar_key: "getting-started/software-specifications/feature-support-based-on-architecture"
sidebar_position: 1
title: "基于架构的功能支持"
description: "各个 CPU 架构（ARM、ARM64、MIPSBE、MMIPS、SMIPS、TILE、PPC、x86 和 CHR）上不支持或仅部分支持的 RouterOS 功能、如何查看路由器的架构，以及在哪里查阅与硬件相关的功能说明。"
tags:
  - 'arm'
  - 'mips'
  - 'x86'
source: https://manual.mikrotik.com/docs/getting-started/software-specifications/feature-support-based-on-architecture
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "基于架构的功能支持"
---

## 各架构的功能支持 {#feature-support-by-architecture}

大多数功能在所有 CPU 架构上的工作方式相同，仅有少数例外。下表列出各架构不支持的功能，以及仅在最后一列列出该功能的架构上才支持的功能。BTH 即 [Back To Home（远程回家）](/docs/network-management/cloud/back-to-home)；Cloud 即 [云服务](/docs/network-management/cloud)。

| Architecture | Not Supported | Exclusively Supported |
| :-- | :-- | :-- |
| **ARM (ARM32)** | — | ZeroTier, Container, BTH |
| **ARM64** | — | ZeroTier, Container, BTH |
| **MIPSBE** | ZeroTier, Dude Server | — |
| **MMIPS** | ZeroTier | — |
| **SMIPS** | ZeroTier, DOT1X, BGP, MPLS, PIMSM, Dude Server, User Manager, Reverse Proxy | — |
| **TILE** | ZeroTier | BTH |
| **PPC** | ZeroTier, Dude Server | — |
| **x86 PC** | ZeroTier, Cloud | Container |
| **CHR (Cloud Hosted Router)** | ZeroTier (CHR on x86_64) | Container |

ZeroTier、Container、Dude 服务器和 User Manager 属于额外软件包：只有当对应架构的软件包存在且已安装时，该功能才可用。软件包列表请参阅 [Packages](/docs/getting-started/installation-and-upgrade/packages)。在 SMIPS 上，HotSpot 也是一个单独的软件包，即 `hotspot`。

## 查找路由器的架构 {#find-the-architecture-of-a-router}

[`/system/resource`](/docs/cli-reference/system/resource) 中的 `architecture-name` 显示架构：

```text
[admin@MikroTik] > :put [/system/resource/get architecture-name]
arm
```

运行在 x86_64 主机上的 CHR 显示为 `x86_64`，并使用 `x86` 软件包。

## Hardware-dependent features

除架构外，硬件能力也因设备型号而异。参见：

- [WiFi](/docs/wireless/wifi)：适用于 802.11ax 和 802.11be 设备的驱动程序以及所支持的较旧设备。
- [L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading)：哪些设备支持该功能。
- [Precision Time Protocol (PTP)](/docs/system-information-and-utilities/precision-time-protocol)：概述和配置。
- [交换芯片功能](/docs/bridging-and-switching/switch-chip-features)：功能与限制。
