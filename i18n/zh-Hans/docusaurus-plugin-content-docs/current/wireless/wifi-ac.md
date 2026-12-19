---
sidebar_key: "wireless/wifi-ac"
sidebar_position: 2
title: "Wi-Fi 5 (802.11ac)"
description: "MikroTik 802.11ac（Wi-Fi 5）ARM 设备可通过两种方式驱动：通过新的 /interface/wifi 菜单并使用 wifi-qcom-ac 软件包（WPA3、快速漫游、新版 CAPsMAN），或通过旧版 /interface/wireless 菜单并使用 wireless 软件包（Nstreme、Nv2、旧版 CAPsMAN）。本页帮助在这两种方式之间进行选择，并链接到对应的配置参考。"
tags:
  - 'wifi'
  - 'wireless'
  - '802-11ac'
source: https://manual.mikrotik.com/docs/wireless/wifi-ac
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T14:08:08.082Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本节介绍 MikroTik **802.11ac (Wi-Fi 5)** 的 ARM 架构设备。这些产品较为特殊：**同一硬件可通过两个 RouterOS 菜单中的任意一个进行配置**，具体取决于所安装的驱动软件包。请选择与所需功能匹配的菜单。

:::warning
`wifi-qcom-ac` 驱动程序占用大量资源。对于 Wi-Fi 5 (802.11ac) 设备，原有的 `wireless` 驱动程序是轻量级选择。
:::

## 运行 802.11ac 设备的两种方式 {#two-ways-to-run-an-80211ac-device}

| 如果需要… | 安装软件包 | 配置菜单位置 | 文档 |
| :-- | :-- | :-- | :-- |
| WPA3、快速漫游（802.11r）、新 CAPsMAN | `routeros` + `wifi-qcom-ac` | `/interface/wifi` | [Wi-Fi 6 / 7 (802.11ax/be)](/docs/wireless/wifi) - 共用 `/interface/wifi` 菜单 |
| Nstreme、Nv2、WDS、HWMP+ mesh、旧版 CAPsMAN | `routeros` + `wireless` | `/interface/wireless` | [802.11 a/b/g/n](/docs/wireless/abgn) - 共用 `/interface/wireless` 菜单 |

内置射频不能同时使用这两个软件包。如需切换，请参阅[替换“wireless”软件包](/docs/wireless/wifi#replacing-wireless-package)。

:::info
新的 `/interface/wifi` 菜单管理 **Wi-Fi 5 wave2 及更新版本** 的接口，因此运行 `wifi-qcom-ac` 的 802.11ac 设备与 802.11ax/be 设备使用同一菜单，但存在一些例外，例如缺少 **distance** 设置。该菜单的文档位于 [Wi-Fi 6 / 7 (802.11ax/be)](/docs/wireless/wifi)。本节链接到该参考文档，而不重复其内容。
:::

## 可选择驱动程序的设备 {#devices-with-a-choice-of-driver}

以下 802.11ac ARM 型号可运行 `wifi-qcom-ac`（新的 `/interface/wifi` 菜单）或 `wireless`（旧版 `/interface/wireless` 菜单）：

> Audience, Audience LTE kit, Chateau（D53 的所有版本）, hAP ac², hAP ac³, cAP ac, cAP XL ac, LDF 5 ac, LHG XL 5 ac, LHG XL 52 ac, NetMetal ac², mANTBox 52 15s, wAP ac (RBwAPG-5HacD2HnD), SXTsq 5 ac

:::warning
`wifi-qcom-ac` 驱动适用于室内设备。它们可以安装在室外型号（LDF 5 ac、LHG XL 5 ac、LHG XL 52 ac、NetMetal ac²、mANTBox 52 15s、SXTsq 5 ac）上，但不支持 **distance** 设置，而超过 2 km 的链路需要该设置。所有室外设备均使用 `wireless` 驱动。
:::

如需按设备类型和 CAPsMAN 场景选择软件包，请参阅[无线概览](/docs/wireless/docs/wireless)中的决策表。
