---
sidebar_key: "hardware/usb-features"
sidebar_position: 13
title: "USB 功能"
description: "本页介绍 MikroTik RouterOS 中的 USB 功能，包括可配置持续时间和总线选择的 USB 电源复位功能、USB 端口类型路由选项（auto/USB-type-A/mini-PCIe），以及特定型号对 micro USB 主机模式的支持，并包含有关设备兼容性的警告。"
tags:
  - 'usb'
  - 'power-management'
source: https://manual.mikrotik.com/docs/hardware/usb-features
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "USB 功能"
---

`/system/routerboard/usb` 菜单包含 RouterBOARD 设备的 USB 功能：USB 电源重置，以及在某些板卡上的 USB 端口类型和 USB 端口模式。这些设置仅出现在具有相应硬件的板卡上；例如，在 hAP ac³ 或 CCR2116 上，`/system/routerboard/usb/print` 不显示任何设置，并且只有电源重置命令可用。

## 通过电源重置重启 USB 设备 {#restart-a-usb-device-with-a-power-reset}

USB 电源重置会在指定时间内关闭 USB 端口的电源。当无法物理接触 3G/LTE 调制解调器时，可用它来重启该调制解调器。例如，关闭 USB 端口电源 10 秒：

```ros
/system/routerboard/usb/power-reset duration=10s
```

该命令不输出任何内容。默认 `duration` 为 3 秒。

### 具有多条 USB 总线的板卡 {#boards-with-several-usb-buses}

具有多条 USB 总线的 RouterBOARD 设备还需要指定用于 USB 电源复位的总线。`bus` 的值为 0 到 3 之间的数字：

```ros
/system/routerboard/usb/power-reset bus=2 duration=10s
```

:::warning
**RB953GS**：靠近以太网端口的 miniPCIe 插槽与 USB 端口共用 USB 线路，并且具有可配置的 USB 端口类型；其 USB 总线编号为 1。根据 USB 端口类型，电源复位在 USB 端口或该 miniPCIe 插槽上执行。另一个靠近 SFP 插槽的 miniPCIe 插槽具有独立总线，编号为 2。
:::

:::warning
**RB922UAG**：USB 端口具有独立总线，编号为 1。miniPCIe 插槽具有独立总线，编号为 2。
:::

:::warning
**CCR1072-1G-8S+**：micro USB 端口具有独立总线 0。USB Type-A 端口具有独立总线 1。
:::

## 选择 USB 端口类型 {#choose-the-usb-port-type}

支持可切换 USB 端口路由的板卡共用 USB 线路，可将其路由到外部 USB Type-A 端口或 mini-PCIe 插槽。详情请参阅板卡规格页面文档部分中的板卡框图。

使用 `type` 选择路由：

```ros
[admin@MikroTik] > /system/routerboard/usb/set type=
USB-type-A     auto     mini-PCIe 
```

- `auto`（默认）：RouterOS 启动期间，检查 mini-PCIe 插槽中是否存在 USB 设备。如果存在，则使用 mini-PCIe 插槽中的设备；如果不存在，则使用外部 USB Type-A 端口。
- `USB-type-A`：使用连接到 USB Type-A 接口的 USB 设备。
- `mini-PCIe`：将 USB 线路路由到 mini-PCIe 插槽。

## 强制 USB 主机模式 {#force-usb-host-mode}

RB2011 系列、CRS1xx 系列和 mAP 具有一个 micro USB 端口，当通过 USB OTG 线缆连接 USB 设备时，该端口以主机模式工作。某些厂商的线缆需要强制主机模式（`usb-mode=force-host`）才能识别所连接的设备。

:::warning
在 RB2011 和 CRS1xx 系列板上，USB 设备首次插入时可能无法工作。此时需要断电重启（而非重新启动）。
:::

## RouterBOARD USB 端口限制 {#routerboard-usb-port-limitations}

部分 RouterBOARD 设备存在以下 USB 端口限制：

- RB mAP 2n：不支持 USB 电源复位。
- RB750UP：不支持 USB 电源复位。
- RB751U-2HnD：不支持 USB 电源复位。
- RB751G-2HnD：不支持 USB 电源复位。
- RB411U：不支持 USB 电源复位。
- RB411UAHR：不支持 USB 电源复位和 USB 供电（需要 [USB power injector](https://mikrotik.com/product/5VUSB)）。
- RB433UAH：不支持 USB 电源复位。
- RB435G：不支持 USB 电源复位。
- RB493G：不支持 USB 电源复位和 USB 供电（需要 [USB power injector](https://mikrotik.com/product/5VUSB)）。

:::warning
RouterOS 不支持 USB 调制解调器的内存插槽。
:::

所有 USB 设置均在 CLI 参考中说明：[`/system/routerboard/usb`](../cli-reference/system/routerboard/usb.md) 和 [`power-reset`](../cli-reference/system/routerboard/usb/power-reset.md)。
