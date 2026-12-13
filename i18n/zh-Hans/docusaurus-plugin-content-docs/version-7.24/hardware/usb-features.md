---
title: "USB Features"
description: 'This page documents USB features in MikroTik RouterOS, including USB power reset functionality with configurable duration and bus selection, USB port type routing options (auto/USB-type-A/mini-PCIe), and micro USB host mode support for specific models, with warnings about device compatibility.'
tags:
  - 'usb'
  - 'power-management'
source: https://manual.mikrotik.com/docs/7.24/hardware/usb-features
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T15:30:57.057Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

**子菜单：** `/system/routerboard/usb`  
**软件包：** `system (v6, v7)`

本文介绍 RouterBoard 设备支持的 USB 功能。

## USB 电源重置 {#usb-power-reset}

USB 电源重置会在指定时间内关闭 USB 端口电源。当 3G/LTE 调制解调器需要重启但无法物理接触设备时，此功能非常有用。

## 可用属性 {#available-properties}

- duration（*time*；默认值：“3s”）- 电源关闭的时间间隔。

例如，关闭 USB 端口电源 10 秒：

```ros
/system/routerboard/usb/power-reset duration=10s 
```

对于带有多条 USB 总线的 RouterBoards，进行 USB 电源重置时还需要指定总线。  

## 可用属性 {#available-properties-1}

- duration（*time*；默认值：“3s”）- 电源关闭的持续时间。
- bus（*integer*；默认值：1）- 执行电源复位的 USB 总线。

:::warning
**RB953GS**：RB953GS 板上更靠近以太网端口的 miniPCIe 插槽是与 USB 端口共用的插槽，具有可配置的 [USB port type](#usb-port-type)，其 USB 总线编号为 1。根据 [USB port type](#usb-port-type) 的不同，电源复位在 USB 端口或 miniPCIe 插槽上执行。更靠近 SFP 插槽的另一个 miniPCIe 插槽具有独立总线，编号为 2。
:::

:::warning
**RB922UAG**：USB 端口具有独立总线，编号为 1。miniPCIe 插槽具有独立总线，编号为 2。
:::

:::warning
**CCR1072-1G-8S+**：micro USB 端口具有独立总线 - 0。USB Type-A 端口具有独立总线 - 1。
:::

## USB 端口类型 {#usb-port-type}

具有可切换 USB 端口路由的主板使用共享 USB 线路，这些线路可路由到外部 USB-Type 端口或 mini-PCIe 插槽。更多参考请参阅主板规格页面中文档部分的主板框图。

```ros
[admin@MikroTik] > /system/routerboard/usb/set type=
USB-type-A     auto     mini-PCIe 
```

|  |  |
| :-- | :-- |
| **auto**（默认） | 在 RouterOS 启动期间检查 mini-PCIe 插槽中是否存在 USB 设备：<br/><ul><li>如果存在 - 使用 mini-PCIe 插槽中的设备</li><li>如果不存在 - 默认为外部 USB Type A 端口</li></ul> |
| **USB-type-A** | 使用连接到 USB Type A 接口的 USB 设备 |
| **mini-PCIe** | 将 USB 线路路由到对应的 mini-PCIe 插槽 |

:::warning
**RB953GS：** RB953GS 板上靠近 Ethernet 端口的 miniPCIe 插槽是与 USB 端口共用的那个，并且具有可配置的 [USB 端口类型](#usb-port-type)，其 USB 总线编号为 1。根据 [USB 端口类型](#usb-port-type) 的不同，电源复位在 USB 端口或 miniPCIe 插槽上执行。靠近 SFP 插槽的另一个 miniPCIe 插槽具有独立总线，编号为 2。
:::

## USB 端口模式 {#usb-port-mode}

RB2011 系列、CRS1xx 系列和 mAP 具有 micro USB 端口，当通过 USB OTG 线缆连接 USB 设备时，该端口以主机模式运行。某些厂商的线缆需要强制主机模式才能识别所连接的设备。

## 可用属性 {#available-properties-2}

- usb-mode (*automatic | force-host*; Default: "automatic") - Defines USB port mode.

:::warning
Warning

On RB2011 and CRS1xx series boards USB devices may not work the first time they are plugged in. In such cases a power cycle (not reboot) is required.

:::

## RouterBoard USB Port Limitations

Some RouterBoard devices have notable USB port limitations.

\* RB mAP 2n - does not support USB Power Reset  
\* RB750UP - does not support USB Power Reset  
\* RB751U-2HnD - does not support USB Power Reset  
\* RB751G-2HnD - does not support USB Power Reset  
\* RB411U - does not support USB Power Reset  
\* RB411UAHR - does not support USB Power Reset and USB Powering ([USB power injector](https://mikrotik.com/product/5VUSB) is required)  
\* RB433UAH - does not support USB Power Reset  
\* RB435G - does not support USB Power Reset  
\* RB493G - does not support USB Power Reset and USB Powering ([USB power injector](https://mikrotik.com/product/5VUSB) is required)

:::warning
RouterOS does not support memory slots from USB modems.

:::
