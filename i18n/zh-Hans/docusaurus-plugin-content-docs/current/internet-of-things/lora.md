---
sidebar_key: "internet-of-things/lora"
title: "Lora"
description: "本页介绍 MikroTik RouterOS 的 LoRa 与 LoRaWAN 配置，涵盖网关设置、通用属性、服务器集成，以及通过 MQTT/HTTP 转发非 LoRaWAN 载荷。文中详细说明了支持的硬件、拓扑元素，以及加密载荷所需的脚本要求。"
tags:
  - 'lora'
  - 'lorawan'
  - 'mqtt'
source: https://manual.mikrotik.com/docs/internet-of-things/lora
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本节介绍 RouterOS 中的 LoRa 和 LoRaWAN 功能。可用于配置 LoRa 网关、通用属性，以及与受支持的 LoRaWAN 网络集成。

<DocCardList />

可用设置：

- ## [General Properties](/docs/internet-of-things/lora/general-properties)

网关初始步骤和不同的 LoRaWAN 设置示例：

- ## [User Guides](/docs/internet-of-things/lora/user-guides)

术语“LoRa”指“无线电”本身（“LoRa 载荷”是节点使用 LoRa 频率广播的数据包），而术语“LoRaWAN”指其上的逻辑/链路层，用于实现“LoRa”设备之间的通信。换言之，“LoRaWAN”是“LoRa”无线电设备进行通信的方式。

**R11e-LR8**（工作于 863-870 MHz 频率）、**R11e-LR9**（工作于 902-928 MHz 频率）和 **R11e-LR2**（使用 2.4 GHz 频率工作）是基于 Semtech 芯片组、采用 mini PCIe 规格的 LoRa® 技术集中器网关卡。它们可为任何具有 mPCIe 插槽并连接 USB 线路的 MikroTik 产品提供 LoRa® 连接。

典型的 LoRaWAN 拓扑由 3 个主要元素组成 → 服务器、节点和网关。网关的职责只是将节点广播的（在相同支持频谱范围内）已接收 LoRa 数据包转发到服务器。

MikroTik LoRaWAN 网关是装有 R11e-LR**x** miniPCIe 卡并安装了“iot”[软件包](/docs/getting-started/installation-and-upgrade/packages)（用于启用 LoRa 驱动程序）的设备。

MikroTik 网关设备的主要设计用途是作为 LoRaWAN 设备运行。为此，只需在 LoRa 接口设置中配置/选择正确的服务器。可在[用户指南部分](/docs/internet-of-things/lora/user-guides)找到一些示例。

## 非 LoRaWAN 设置 {#non-lorawan-setup}

不过，如果您不想使用 LoRaWAN 网络/拓扑，而希望将“原始 LoRa”载荷转发到自己的服务器，也可以这样做。您可以使用 [MQTT](/docs/internet-of-things/mqtt) 或 [HTTP post](/docs/system-information-and-utilities/fetch) 将接收到的载荷转发到您的 MQTT/HTTP 服务器，但这需要额外的 [脚本](/docs/developer-guides/scripting)。脚本必须从 `IoT>LoRa>Traffic` 选项卡收集信息（载荷），将这些载荷存储为变量，用这些变量构造 MQTT/HTTP 消息并发送。

:::info
请注意，如果节点广播的载荷已加密，并且您希望将其转发到自己的 MQTT/HTTP 服务器（不使用 LoRaWAN），则需要在服务器端解密载荷。网关不具备解密节点数据的内置功能。服务器负责此项任务。

此外，无法将下行 MQTT/HTTP 消息从 MQTT/HTTP 服务器“中继”回 LoRa 节点（只有来自节点的“上行”载荷可以“转发”到服务器），主要是因为无法“使” LR 卡“广播”自定义载荷（无法将 MQTT/HTTP 下行消息的内容传入 LoRa 芯片）。
:::
