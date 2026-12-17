---
title: "Wi-Fi 5 (802.11ac)"
description: "MikroTik 802.11ac（Wi-Fi 5）ARM 设备可通过两种方式驱动：通过新的 /interface/wifi 菜单并使用 wifi-qcom-ac 软件包（WPA3、快速漫游、新版 CAPsMAN），或通过旧版 /interface/wireless 菜单并使用 wireless 软件包（Nstreme、Nv2、旧版 CAPsMAN）。本页帮助在这两种方式之间进行选择，并链接到对应的配置参考。"
tags:
  - 'wifi'
  - 'wireless'
  - '802-11ac'
source: https://manual.mikrotik.com/docs/7.25/wireless/wifi-ac
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T10:51:50.529Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 MikroTik **802.11ac (Wi-Fi 5)** 的 ARM 架构设备。这些产品较为特殊：**同一硬件可通过两个 RouterOS 菜单中的任意一个进行配置**，具体取决于所安装的驱动软件包。请选择与所需功能匹配的菜单。
:::warning
`wifi-qcom-ac` 驱动非常占用资源。建议在 WiFi 5 (802.11ac) 设备上使用其原有的 `wireless` 驱动，因为这些驱动更轻量。
:::

## 运行 802.11ac 设备的两种方式 {#two-ways-to-run-an-80211ac-device}

| 如果需要…… | 安装软件包 | 在以下位置配置 | 文档 |
| :-- | :-- | :-- | :-- |
| WPA3、快速漫游（802.11r）、新版 CAPsMAN | `routeros` + `wifi-qcom-ac` | `/interface/wifi` | [Wi-Fi 6 / 7 (802.11ax/be)](/docs/wireless/wifi) — `/interface/wifi` 菜单共用 |
| Nstreme、Nv2、WDS、HWMP+ 网状网、旧版 CAPsMAN | `routeros` + `wireless` | `/interface/wireless` | [802.11 a/b/g/n](/docs/wireless/abgn) — `/interface/wireless` 菜单共用 |

在内置无线射频上不能同时使用这两个软件包——如何切换请参阅[替换“wireless”软件包](/docs/wireless/wifi)。

:::info
新的 `/interface/wifi` 菜单用于管理 **Wi-Fi 5 wave2 及更新版本**的接口，因此运行 `wifi-qcom-ac` 的 802.11ac 设备与 [Wi-Fi 6 / 7 (802.11ax/be)](/docs/wireless/wifi) 中记录的 802.11ax/be 设备使用完全相同的配置。因此本节链接到该参考文档，而不重复其内容。
:::

## 可选择驱动程序的设备 {#devices-with-a-choice-of-driver}

以下 802.11ac ARM 型号可运行 `wifi-qcom-ac`（新的 `/interface/wifi` 菜单）或 `wireless`（旧版 `/interface/wireless` 菜单）：

> Audience, Audience LTE kit, Chateau（D53 的所有版本）, hAP ac², hAP ac³, cAP ac, cAP XL ac, LDF 5 ac, LHG XL 5 ac, LHG XL 52 ac, NetMetal ac², mANTBox 52 15s, wAP ac (RBwAPG-5HacD2HnD), SXTsq 5 ac

:::warning
`wifi-qcom-ac` 驱动程序升级主要面向室内设备。尽管也可以安装到我们的室外型号（LDF 5 ac、LHG XL 5 ac、LHG XL 52 ac、NetMetal ac²、mANTBox 52 15s、SXTsq 5 ac）上，但 `wifi-qcom-ac` 并非专为室外使用而设计。这主要是因为该驱动程序不支持 **distance** 设置，而超过 2 km 的链路需要此设置。因此，建议在所有室外板卡上使用 `wireless` 驱动程序。
:::

如需按设备类型和 CAPsMAN 场景选择软件包，请参阅[无线概览](/docs)中的决策表。
