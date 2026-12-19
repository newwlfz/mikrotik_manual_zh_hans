---
sidebar_key: "wireless/abgn/capsman"
title: "用于 wireless 软件包的 CAPsMAN"
description: "无线软件包中的 CAPsMAN（/caps-man）：应选用哪个 CAPsMAN、CAPsMAN 路由器与接入点上分别运行什么，以及本节包含的页面：CAPsMAN 的工作原理和使用 VLAN 的办公室部署。设置内容见 CLI 参考。"
tags:
  - 'caps-man'
  - 'radius'
  - 'access-list'
source: https://manual.mikrotik.com/docs/wireless/abgn/capsman
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:40:13.013Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "用于 wireless 软件包的 CAPsMAN"
---

**软件包：** `wireless`

CAPsMAN（Controlled Access Point system Manager，受控接入点系统管理器）可从一台路由器管理大量接入点。本节介绍 `wireless` 软件包的 CAPsMAN（`/caps-man`），适用于使用 `/interface/wireless` 的接入点：即运行 `wireless` 软件包的 802.11a/b/g/n/ac 接入点。`/system/package/print` 显示设备所安装的软件包。

:::info
使用 `wifi-qcom` 或 `wifi-qcom-ac` 软件包（`/interface/wifi`）的接入点使用另一套 CAPsMAN：请参阅 [WiFi CAPsMAN](/docs/wireless/abgn/capsman)。`wireless` CAP 只能连接到 `wireless` 软件包的 CAPsMAN，WiFi CAP 只能连接到 WiFi CAPsMAN。没有 Wi-Fi 射频的路由器可以同时安装这两个软件包，并同时运行两套 CAPsMAN。
:::

## 各部分运行位置 {#what-runs-where}

| | CAPsMAN 路由器 | CAP（接入点） |
| :-- | :-- | :-- |
| 服务 | `/caps-man/manager`，`enabled=yes` | `/interface/wireless/cap`，`enabled=yes` |
| Wi-Fi 设置 | 配置、信道、安全、datapath 和速率配置文件；预配规则 | 仅设置 CAPsMAN 管理哪些接口以及在哪里找到 CAPsMAN |
| Wi-Fi 接口 | 每个 CAP 的每个射频和 SSID 对应一个接口，位于 `/caps-man/interface` | 其自身的无线接口，由 CAPsMAN 设置 |
| 客户端流量 | 使用管理器转发（默认） | 使用本地转发 |

## 本节内容 {#in-this-section}

<DocCardList />

`/caps-man` 所有菜单的设置均见 CLI reference：[`/caps-man/manager`](/docs/cli-reference/caps-man/manager) 以及其他 `/caps-man` 菜单。
