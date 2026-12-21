---
sidebar_key: "hardware/try-before-rma"
sidebar_position: 12
title: "先试用再 RMA"
description: "MikroTik 硬件 RMA 前诊断检查清单。提交保修申请前，排除常见的电源、启动、连接和 LTE 问题。"
tags:
  - 'hardware'
  - 'troubleshooting'
  - 'rma'
source: https://manual.mikrotik.com/docs/hardware/try-before-rma
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "先试用再 RMA"
---

在将设备送修（RMA）之前，请先完成以下检查。电源、线缆、软件版本和配置可能导致许多看似硬件故障的问题，无需寄回设备即可解决。

## 电源与启动 {#power-and-boot}

| 症状 | 尝试方法 |
| :-- | :-- |
| 设备无法开机 | 尝试使用其他兼容电源、PoE 注入器，或同时更换两者。 |
| 设备无法启动 | 加载备份 RouterBOOT：按住 **Reset** 按钮，给设备上电，并继续按住 **Reset** 2–3 秒。如果设备能够启动，使用 `/system/routerboard/upgrade` 升级引导程序。如果仍然失败，请使用 [Netinstall](../getting-started/installation-and-upgrade/netinstall.md) 重新安装。 |
| 设备在负载下重启 | 尝试更换电源。将 RouterOS 升级到最新的 Stable 版本。使用 `/system/reset-configuration` 重置配置。 |
| 设备在无负载时重启 | 将 RouterOS 升级到最新的 Stable 版本。使用 `/system/reset-configuration` 重置配置。 |

## 以太网与 SFP {#ethernet-and-sfp}

| 症状 | 尝试方法 |
| :-- | :-- |
| 无法连接到设备 | 尝试使用其他端口。可能连接到了默认配置中的 WAN 端口。检查线缆和端口是否存在物理损坏。 |
| [Netinstall](../getting-started/installation-and-upgrade/netinstall.md) 失败 | 确保使用以太网直连，PC 和设备位于同一子网，并已禁用防火墙。尝试在 PC 和设备之间加入交换机。详情请参阅 [Windows 版 Netinstall](../getting-started/installation-and-upgrade/netinstall/netinstall-windows.md)。 |
| 以太网端口无法建立链路 | 尝试更换以太网线缆。如果使用 PoE-in，尝试更换 PoE 注入器。 |
| SFP、SFP+ 或 QSFP 端口无法建立链路或吞吐量低 | 确保链路两端兼容。使用正确的光缆类型（单模或多模）。确认支持该 SFP 模块。 |

## LTE

| 症状 | 尝试方法 |
| :-- | :-- |
| SIM 卡无法识别 | 尝试更换 SIM 卡。检查卡的朝向，并确保其完全插入或卡入插槽。 |
| LTE 无法连接 | 确认 APN 正确。查阅服务提供商的文档以获取所需的 APN 值。 |
| LTE 已连接但无数据传输 | 确认 APN 正确。确保路由和防火墙规则允许流量通过。 |
| 缺少 LTE 接口 | 确认设备为 LTE Kit 型号，且调制解调器已安装。 |
| LTE 调制解调器无法识别 | 安装最新的 RouterOS Stable 版本。 |

## Other

| 症状 | 可尝试的操作 |
| :-- | :-- |
| LED 不工作 | 安装最新的 RouterOS Stable 版本并应用默认配置。 |
| 外壳弯曲或损坏 | 检查包装是否损坏。如运输途中损坏，请向承运公司报告。 |

:::info
如果这些步骤均无法解决问题，请联系 [MikroTik 支持](https://mikrotik.com/support)，并提供问题描述以及[支持输出文件（`supout.rif`）](../getting-started/supout-rif.md)。
:::
