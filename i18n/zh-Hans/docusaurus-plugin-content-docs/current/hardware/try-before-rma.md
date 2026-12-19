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
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:46:58.961Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "先试用再 RMA"
---

在提交设备保修维修（RMA）前，请先完成以下检查。许多看似硬件故障的现象实际上由电源、线缆、软件版本或配置引起，无需寄回设备即可解决。

## 电源与启动 {#power-and-boot}

| 现象 | 可尝试的操作 |
| :-- | :-- |
| 设备无法开机 | 使用其他兼容的电源和/或 PoE 注入器。 |
| 设备无法启动 | 加载备份 RouterBOOT：按住 **Reset** 按钮，给设备上电，继续按住 **Reset** 2–3 秒。如果设备成功启动，请使用 `/system/routerboard/upgrade` 升级引导程序。如果仍然失败，请使用 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 重新安装。 |
| 设备在负载下重启 | 尝试使用其他电源。将 RouterOS 升级到最新 Stable 版本。使用 `/system/reset-configuration` 重置配置。 |
| 设备在空载时重启 | 将 RouterOS 升级到最新 Stable 版本。使用 `/system/reset-configuration` 重置配置。 |

## 以太网与 SFP {#ethernet-and-sfp}

| 现象 | 可尝试的操作 |
| :-- | :-- |
| 无法连接设备 | 尝试其他端口：您可能使用了默认配置中的 WAN 端口。请确认线缆和端口没有物理损坏。 |
| 无法进行 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) | 确保使用直连以太网连接、处于同一子网，并已禁用防火墙。尝试在 PC 与设备之间接入交换机。详情请参阅 [Netinstall 指南](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows)。 |
| 以太网端口未建立链路 | 尝试更换以太网线缆。如果使用 PoE-in，请尝试更换 PoE 注入器。 |
| SFP / SFP+ / QSFP 端口未建立链路或吞吐量低 | 确保链路两端兼容。使用正确的光缆类型（单模或多模）。确认 SFP 模块受支持。 |

## LTE

| 现象 | 可尝试的操作 |
| :-- | :-- |
| 无法识别 SIM 卡 | 尝试更换 SIM 卡。检查卡的插入方向，并确保其已完全插入或卡入插槽。 |
| LTE 无法连接 | 确认 APN 正确。请查阅服务提供商的文档以获取所需的 APN 值。 |
| LTE 已连接但无数据传输 | 确认 APN 正确。确保路由和防火墙规则允许流量通过。 |
| 缺少 LTE 接口 | 确认设备为 LTE Kit 型号，且调制解调器已物理安装。 |
| 无法识别 LTE 调制解调器 | 安装最新 RouterOS Stable 版本。 |

## Other

| 现象 | 可尝试的操作 |
| :-- | :-- |
| LED 不工作 | 安装最新 RouterOS Stable 版本并应用默认配置。 |
| 外壳弯曲或损坏 | 检查包装是否损坏。运输损坏应向运输公司报告。 |

:::info
如果上述步骤均无法解决问题，请联系 [MikroTik 支持](https://mikrotik.com/support)，并提供问题描述和[支持输出文件（`supout.rif`）](/docs/getting-started/supout-rif)。
:::
