---
title: "802.11 a/b/g/n"
description: "MikroTik 802.11 a/b/g/n 设备使用 wireless 软件包提供的旧版 /interface/wireless 菜单。本节介绍无线接口、MikroTik 专有协议（Nstreme、Nv2）、HWMP+ 网状网、互通配置文件、频谱扫描、/caps-man CAPsMAN 控制器以及相关案例研究。"
tags:
  - 'wireless'
  - '802-11abgn'
  - 'nstreme'
source: https://manual.mikrotik.com/docs/7.25/wireless/abgn
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T10:51:50.529Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "memory"
---

本节介绍 MikroTik **802.11 a/b/g/n** 设备（以及任何运行 `wireless` 软件包的 802.11ac 设备），这些设备通过 **`/interface/wireless`** 菜单（**`wireless`** 驱动程序包）进行配置——在基于 MIPS 的设备上，这是唯一可用的选项。

该菜单还包含 MikroTik 特有的、面向吞吐量的功能——**Nstreme** 和 **Nv2**（TDMA）、**WDS** 以及 **HWMP+ mesh**——以及原有的 **[CAPsMAN](/docs/wireless/abgn/capsman/ap-controller-capsman)**（`/caps-man`）控制器。

:::info
部分 802.11ac 设备可通过 `wifi-qcom-ac` 软件包改用新的 `/interface/wifi` 菜单——请参阅 [Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac) 进行选择。WPA3 和快速漫游仅可通过新菜单使用。
:::

<DocCardList />
