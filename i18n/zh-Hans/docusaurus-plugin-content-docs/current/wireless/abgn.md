---
sidebar_key: "wireless/abgn"
title: "802.11 a/b/g/n"
description: "MikroTik 802.11 a/b/g/n 设备使用 wireless 软件包提供的旧版 /interface/wireless 菜单。本节介绍无线接口、MikroTik 专有协议（Nstreme、Nv2）、HWMP+ 网状网、互通配置文件、频谱扫描、/caps-man CAPsMAN 控制器以及相关案例研究。"
tags:
  - 'wireless'
  - '802-11abgn'
  - 'nstreme'
source: https://manual.mikrotik.com/docs/wireless/abgn
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:11:40.428Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**软件包：** `wireless`

本节介绍 `wireless` 软件包及其 `/interface/wireless` 菜单。配备 802.11a/b/g/n 射频的设备使用该软件包，运行该软件包而非 `wifi-qcom-ac` 的 802.11ac 设备也使用它。`/system/package/print` 显示设备运行的软件包。

该软件包包含用于室外链路的 MikroTik 协议 Nstreme 和 Nv2，以及 WDS、HWMP+ mesh 和原始 CAPsMAN（`/caps-man`）。

| 页面 | 涵盖内容 |
| :-- | :-- |
| [无线接口](/docs/wireless/abgn/wireless-interface) | 接入点和站点模式、安全配置文件、访问列表和连接列表、虚拟接入点、扫描、WPS、中继器设置 |
| [Nv2](/docs/wireless/abgn/nv2) | 用于点对点和点对多点链路的 TDMA 协议 |
| [HWMP+ mesh](/docs/wireless/abgn/hwmpplus-mesh) | 基于 WDS 链路的二层 mesh |
| [无线 VLAN](/docs/wireless/abgn/vlans-on-wireless) | 各自位于独立 VLAN 中的虚拟接入点，以及网桥 VLAN 过滤 |
| [互通配置文件](/docs/wireless/abgn/interworking-profiles) | 供客户端使用的 Hotspot 2.0 (802.11u) 信息 |
| [频谱扫描](/docs/wireless/abgn/spectral-scan) | 支持的射频的频谱分析仪 |
| [无线故障排查](/docs/wireless/abgn/wireless-troubleshooting) | 调试日志、重传和常见连接问题 |
| [wireless 软件包的 CAPsMAN](/docs/wireless/abgn/capsman) | 集中管理 `wireless` 接入点 |

:::info
部分 802.11ac 设备可使用 `wifi-qcom-ac` 软件包运行 `/interface/wifi` 菜单。选择时请参阅 [Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac)。`wireless` 软件包不支持 WPA3，也不支持快速漫游（802.11r）；这些功能需要使用 `/interface/wifi` 菜单。
:::

<DocCardList />
