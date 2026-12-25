---
title: "基于架构的功能支持"
description: "本页面概述了 MikroTik RouterOS 各架构之间的功能支持差异，列出了 ARM、MIPS 和 PPC 等平台分别不支持或独有的功能。页面还引用了有关 WiFi、L3 offloading、PTP 和交换芯片能力的其他资源。"
tags:
  - 'arm'
  - 'mips'
  - 'x86'
source: https://manual.mikrotik.com/docs/7.24/getting-started/software-specifications/feature-support-based-on-architecture
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "基于架构的功能支持"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

## 各架构的功能支持 {#feature-support-by-architecture}

大多数功能在所有设备架构上的支持情况是一致的，仅有少数例外。下表说明了各架构不支持或独占支持的功能：

| 架构 | 不支持 | 独占支持 |
| :-- | :-- | :-- |
| **ARM (ARM32)** | — | ZeroTier, Container, BTH |
| **ARM64** | — | ZeroTier, Container, BTH |
| **MIPSBE** | ZeroTier, Dude Server | — |
| **MMIPS** | ZeroTier | — |
| **SMIPS** | ZeroTier, DOT1X, BGP, MPLS, PIMSM, Dude Server, User Manager, Reverse Proxy | — |
| **TILE** | ZeroTier | BTH |
| **PPC** | ZeroTier, Dude Server | — |
| **x86 PC** | ZeroTier, Cloud | Container |
| **CHR (Cloud Hosted Router)** | — | Container |

除功能差异外，硬件能力也因设备型号而异。详情请参阅以下资源：

- **WiFi** — 适用于 802.11ax 设备及受支持的旧款设备的新驱动实现
- **L3 硬件卸载** — 设备支持详情
- **PTP (Precision Time Protocol)** — 概述与配置
- **交换机芯片功能** — 能力与限制
