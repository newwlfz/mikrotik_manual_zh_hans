---
title: "逐步安装"
description: "本页提供在 MikroTik RouterOS 上安装和配置 LoRa mini-PCIe 卡的分步指南，涵盖硬件安装、GUI 设置、包管理以及初始网络服务器配置。"
tags:
  - 'lora'
  - 'winbox'
source: https://manual.mikrotik.com/docs/7.24/internet-of-things/lora/user-guides/step-by-step-installation
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "逐步安装"
translated_at: "2026-12-13T17:29:37.943Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

### LoRa 卡安装 {#lora-card-installation}

本节以 LtAP LTE kit 为例。

打开路由器外壳。对于 LtAP，卸下所有螺丝后，请小心地将上盖移到左侧，因为 LTE 天线连接在其内侧：

![1.png](/img/e6edfdc7248e1ed2.webp)

将 R11e-LoRa 卡插入 mini-PCIe 插槽，并将两颗螺丝拧入螺纹嵌件：

![](/img/3216d372cb58a8f1.webp)

将天线连接到卡上（UFL 连接器）。在这种情况下，也会使用 UFL → SMA 线缆，因为 LtAP 的外壳为其预留了专用槽位。

![](/img/05f26ab703eb8d36.webp)

完成上述步骤后，即可合上路由器外壳并继续进行配置。

### 配置 {#configuration}

#### GUI 设置 {#gui-setup}

通过 Winbox 或 WebFig 连接路由器。

Winbox 可从 [链接](https://mikrotik.com/download/winbox) 下载。

运行它：

![](/img/b7d80526b099c3a2.webp)

强烈建议将 RouterOS 升级到最新可用版本。安装该版本会重启设备：

![](/img/64b1cc1f682aa7fd.webp)

如果设备没有 **IoT>LoRa** 菜单，请针对路由器的架构和 rOS 版本下载“**Extra packages**”。可在 Winbox 窗口顶部或 System → Resources → Architecture Name 中查看路由器的架构类型。
[https://mikrotik.com/download](https://mikrotik.com/download)
![](/img/7decbeb5ac631167.webp)

下载并解压软件包后，将 **IoT** 软件包上传到路由器。也可以直接拖放完成上传。上传完成后，该软件包应出现在 Files 文件夹中。重启路由器（System → Reboot）以安装软件包：
![](/img/c32844e13e18cf6c.webp)

重启后，软件包应显示在 Package 列表中：
![](/img/ce2d0ed5613a49ce.webp)

检查 LoRa 网关是否已在 **IoT>LoRa>Devices** 下完成初始化。如果设备是 LtAP 型号，请确保将 USB Type 设置为 Mini-PCIe：
![](/img/d9b29f2a829113c8.webp)

网关出现后（位于 **IoT>LoRa>Devices** 下），选中它，从默认项中选择 Network Servers，或添加自己的服务器（位于 **IoT>LoRa>Servers** 下），然后启用它：
![](/img/fe16df773e7591ff.webp)

导航到 Traffic 选项卡，以监控周围节点发送的请求：
![](/img/399073389e674daf.webp)

以上是 LoRa mini-PCIe 卡的基本安装和配置。如需其他设置，请参阅：[General Properties](/docs/internet-of-things/lora/general-properties)
