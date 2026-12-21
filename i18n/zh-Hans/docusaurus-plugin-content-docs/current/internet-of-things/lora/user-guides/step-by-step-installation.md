---
sidebar_key: "internet-of-things/lora/user-guides/step-by-step-installation"
sidebar_position: 3
title: "分步安装"
description: "本页提供在 MikroTik RouterOS 上安装和配置 LoRa mini-PCIe 卡的分步指南，涵盖硬件安装、GUI 设置、包管理以及初始网络服务器配置。"
tags:
  - 'lora'
  - 'winbox'
source: https://manual.mikrotik.com/docs/internet-of-things/lora/user-guides/step-by-step-installation
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "分步安装"
---

## 安装 LoRa 卡 {#lora-card-installation}

本节以 LtAP LTE kit 为例。

打开路由器外壳。对于 LtAP，卸下所有螺丝后，请小心地将上盖移到左侧，因为 LTE 天线连接在其内侧：

![1.png](/img/e6edfdc7248e1ed2.webp)

将 R11e-LoRa 卡插入 mini-PCIe 插槽，并将两颗螺丝拧入螺纹嵌件：

![LtAP board opened with arrows at the two screws and the R11e-LoRa card in the mini-PCIe slot](/img/3216d372cb58a8f1.webp)

将天线连接到卡上（UFL 连接器）。在这种情况下，也会使用 UFL → SMA 线缆，因为 LtAP 的外壳为其预留了专用槽位。

![LtAP board with arrows at the UFL connector on the LoRa card and the SMA antenna cable](/img/05f26ab703eb8d36.webp)

完成上述步骤后，即可合上路由器外壳并继续进行配置。

## 配置 {#configuration}

### GUI 设置 {#gui-setup}

通过 Winbox 或 WebFig 连接路由器。

从 [MikroTik 下载页面](https://mikrotik.com/download/winbox) 下载 WinBox。

运行它：

![WinBox login window with arrows at the Neighbors tab, the device MAC address and the Connect button](/img/b7d80526b099c3a2.webp)

强烈建议将 RouterOS 升级到最新可用版本。安装该版本会重启设备：

![WinBox Check For Updates window with arrows at the System menu, Packages and the Download and Install button](/img/64b1cc1f682aa7fd.webp)

如果设备没有 **IoT>LoRa** 菜单，请下载专用于路由器架构和 rOS 版本的“**Extra packages**”。可以在 Winbox 窗口顶部或 System → Resources → Architecture Name 中查看路由器架构类型。
[https://mikrotik.com/download](https://mikrotik.com/download)
![MikroTik 下载页面，显示针对各架构的 RouterOS v7 稳定版软件包](/img/7decbeb5ac631167.webp)

下载并解压软件包后，将 **IoT** 软件包上传到路由器。也可以通过拖放完成。上传完成后，它应出现在 Files 文件夹中。重启路由器（System → Reboot）以安装该软件包：
![WinBox 文件列表，箭头指向 Files 和 Upload，文件对话框中已选中 iot 软件包](/img/c32844e13e18cf6c.webp)

重启后，该软件包应显示在软件包列表中：
![WinBox Package List，已列出 iot 软件包，箭头指向 System 菜单和 Packages](/img/ce2d0ed5613a49ce.webp)

在 **IoT>LoRa>Devices** 下检查 LoRa 网关是否已初始化。如果是 LtAP 型号，请确保将 USB Type 设置为 Mini-PCIe：
![WinBox System RouterBOARD 窗口，其中 USB 对话框设置为 Mini PCIe，位于 LoRa Devices 列表上方](/img/d9b29f2a829113c8.webp)

当网关出现后（位于 **IoT>LoRa>Devices** 下），选中它，在 Network Servers 中从默认项选择或添加自定义项（位于 **IoT>LoRa>Servers** 下），然后启用：
![WinBox LoRa 设备对话框，箭头指向 Devices 选项卡、Network Servers 和 Enable 按钮](/img/fe16df773e7591ff.webp)

转到 Traffic 选项卡，监控周围节点发送的请求：
![WinBox LoRa Traffic 选项卡，列出周围节点发送的 join-request 数据包](/img/399073389e674daf.webp)

以上是 LoRa mini-PCIe 卡的基本安装和配置。如需其他设置，请参阅：[General Properties](/docs/internet-of-things/lora/general-properties)
