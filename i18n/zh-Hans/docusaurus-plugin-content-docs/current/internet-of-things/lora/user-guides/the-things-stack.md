---
sidebar_key: "internet-of-things/lora/user-guides/the-things-stack"
sidebar_position: 4
title: "The Things Stack"
description: "本页指导 MikroTik RouterOS 用户将 LoRaWAN 网关注册到 The Things Stack，内容涵盖 UDP 和 LNS/CUPS 协议。页面说明如何查找 Gateway EUI 值、配置服务器设置、生成认证密钥，以及导入根证书以便与 TTN 服务器进行安全通信。"
tags:
  - 'lora'
  - 'iot'
source: https://manual.mikrotik.com/docs/internet-of-things/lora/user-guides/the-things-stack
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

[The Things Stack](https://console.cloud.thethings.network/) 是 The Things network 的新版本。

![The Things Network cluster picker with Europe 1, North America 1 and Australia 1](/img/85a06075ddcb3e2a.webp)

选择您所在的区域，并使用 The Things network 账户或其他凭据登录。

## 注册网关 {#registering-gateway}

登录后，导航到“Go to gateways”：

![The Things Stack welcome page with Go to applications and Go to gateways](/img/ce4dbbbc1730e36b.webp)

点击“**+ Register gateway**”按钮注册网关：

![The Things Stack Gateways page with the Register gateway button](/img/aeaf84f3b36a7b46.webp)

网关可以通过以下两种方式连接服务器：

- 使用 UDP 协议；

- 使用 LNS/CUPS 协议。

### UDP 场景 {#udp-scenario}

:::warning
[LNS/CUPS](/docs/internet-of-things/lora/user-guides/the-things-stack#lns-and-cups-scenario) 更加安全，建议改用该方式！
:::
UDP 是服务器与网关之间通信的传统方式。

#### UDP 协议网关注册 {#udp-protocol-gateway-registration}

填写空白字段。输入 **Gateway EUI**。确保选择正确的频率计划。不要启用“**Require authenticated connection**”选项（它用于 LNS 和 CUPS）！

![The Things Stack Register gateway form with the Gateway EUI, ID and frequency plan](/img/4fdda867b0f2455a.webp)

在 RouterOS 中，**Gateway EUI** 值可在“**IoT>LoRa>Devices>Gateway ID**”下找到：

![WinBox LoRa Device dialog with the gateway enabled and its gateway ID](/img/95e95d931677b14b.webp)

更多信息请参阅其[文档页面](https://www.thethingsindustries.com/docs/getting-started/)。

#### UDP 协议 RouterOS 配置 {#udp-protocol-routeros-configuration}

请复核 LoRa 设备（在 RouterOS 中）是否已选择正确的 TTN 服务器，以及服务器设置是否使用“UDP”协议：

![The Things Stack gateway page above the WinBox LoRa Servers tab using the UDP protocol](/img/e387d9dababfe19a.webp)

### LNS 和 CUPS 场景 {#lns-and-cups-scenario}

[**LNS/CUPS**](https://www.thethingsindustries.com/docs/hardware/gateways/concepts/lora-basics-station/) 是现代协议。它们通过使用 TCP (TLS) 提供更高的安全性，其中每个数据包都会被加密，并且引入了使用证书的网关认证（以及其他新功能）。

#### LNS 和 CUPS 协议网关注册 {#lns-and-cups-protocol-gateway-registration}

填写空白处。输入 **Gateway EUI**。确保选择正确的频率计划。启用“**Require authenticated connection**”，以及后续的（用于 LNS）“**Generate API key for LNS**”和（用于 CUPS）“**Generate API key for CUPS**”选项：

![The Things Stack Register gateway form with the authenticated connection and API key options enabled](/img/f4e048050dad02c9.webp)

在 RouterOS 中，**Gateway EUI** 值可在“**IoT>LoRa>Devices>Gateway ID**”下找到：

![WinBox LoRa Device dialog with the gateway enabled and its gateway ID](/img/95e95d931677b14b.webp)

单击“**Register gateway**”按钮后，系统应提示您下载密钥。请下载这些密钥。

要查看 LNS 和 CUPS 密钥，请检查下载的文件。LNS 密钥也应显示在“**LoRa Basics Station LNS authentication Key**”字段下：

![The Things Stack gateway general settings with the LNS authentication key field](/img/6b481c2675756635.webp)

更多信息请参阅其[文档页面](https://www.thethingsindustries.com/docs/getting-started/)。

#### LNS 协议 RouterOS 设置 {#lns-protocol-routeros-settings}

确保已选择正确的 TTN 服务器，已配置正确的端口（TTN 期望 LNS 使用 8887 端口），已选择 LNS 协议，已输入 LNS 密钥（来自“**LoRa Basics Station LNS authentication Key**”字段），并已启用“**SSL**”复选框：

![The Things Stack gateway page above WinBox LoRa Servers and the TTN V3 server dialog with LNS, key and SSL highlighted](/img/06acb23a58d3d095.webp)

如果使用默认设置，网关内部的 [**builtin-trust-store**](/docs/authentication-authorization-accounting/certificates#settings) 应针对 **lora** 服务启用，并且应已预装所需的 Root CA。**可以跳到下一步**。

**可选**：如果已禁用 [**builtin-trust-store**](/docs/authentication-authorization-accounting/certificates#settings) 并希望手动上传证书，请下载并导入 [根证书](https://www.thethingsindustries.com/docs/reference/root-certificates/)。

下载证书文件后，将其拖放到 RouterOS 文件菜单中，并导入证书列表：

![WinBox File List with the uploaded certificate list file and the Certificates Import dialog](/img/bbb71910231fbee8.webp)

这应该会使证书列表受信任：

![WinBox Certificates list with the trusted certificate authorities imported](/img/6d8106139a7b15ce.webp)

#### CUPS 协议 RouterOS 设置 {#cups-protocol-routeros-settings}

确保已选择正确的 TTN 服务器、已配置正确的端口（TTN 要求 CUPS 使用 443 端口）、已选择 CUPS 协议、已输入 CUPS 密钥（在网关注册步骤中从下载的 cups.key 文件获取），并且已启用“**SSL**”复选框：

![The Things Stack gateway page above WinBox LoRa server TTN V3 (eu1) with CUPS, port 443 and SSL set](/img/c3d21b3f77dbf8e1.webp)

如果使用默认设置，网关内部的 [**builtin-trust-store**](/docs/authentication-authorization-accounting/certificates#settings) 应针对 **lora** 服务启用，并且应已预装所需的 Root CA。**可以跳到下一步**。

**可选**：如果已禁用 [**builtin-trust-store**](/docs/authentication-authorization-accounting/certificates#settings) 并希望手动上传证书，请下载并导入 [根证书](https://www.thethingsindustries.com/docs/reference/root-certificates/)。

下载证书文件后，将其拖放到 RouterOS 文件菜单中，并导入证书列表：

![WinBox File List with the uploaded certificate list file and the Certificates Import dialog](/img/bbb71910231fbee8.webp)

这应该会使证书列表受信任：

![WinBox Certificates list with the trusted certificate authorities imported](/img/6d8106139a7b15ce.webp)

### 网关注册验证 {#gateway-registration-verification}

如果一切配置正确，在 RouterOS 中启用 LoRa 接口（“**IoT>LoRa>Devices>Enable**”）后，应立即看到：

![WinBox LoRa Device dialog showing the gateway enabled and starting](/img/c78b6928ce331176.webp)

网关连接“Live data”更新：

![The Things Stack gateway overview with the live data updating](/img/414378ecf0a2f937.webp)

## 注册节点 {#registering-the-node}

本节介绍如何将 MikroTik 的 **TG-LR** 标签（[**TG-LR82**](https://mikrotik.com/product/tg_lr82) 或 [**TG-LR92**](https://mikrotik.com/product/tg_lr92)）添加到门户。

相同的原则适用于其他厂商的节点/传感器/标签。

### 创建应用 {#create-application}

在 TTS portal 上，转到“**Applications**”选项卡，然后单击“**add application**”：

![The Things Stack Applications page with the Add application button](/img/205f51eca2e54255.png)

输入所需的 ID，为其命名，添加描述，然后创建（“**Create application**”）：

![The Things Stack Create application form with ID, name and description](/img/29afd2dd097c71e0.png)

### 注册终端设备 {#register-end-device}

在刚创建的应用程序下，转到“**End devices**”选项卡，然后单击“**+ Register end device**”：

![The Things Stack application End devices page with the Register end device button](/img/9359918e5bff4301.png)

你可以“Select the end device in the LoRaWAN Device Repository”（并自动化该过程），也可以手动添加（“Enter end device specifics manually”）：

![The Things Stack Register end device form with manual input, frequency plan and LoRaWAN version](/img/cbb773c9ffc92ddb.png)

- 输入“**Frequency plan**”（例如 *Europe 863-870 MHz (SF9 for RX2 - recommended)*，具体取决于你的标签所支持的频率）；
- “**LoRaWAN version**”（*LoRaWAN Specification 1.0.4*）；
- “**Regional Parameters version**”（*RP002 Regional Parameters 1.0.4*）。

在包装内的标签上找到“**JoinEUI**”、“**DevEUI**”和“**AppKey**”，然后继续填写配置信息：

![The Things Stack provisioning information with JoinEUI, DevEUI, AppKey and end device ID](/img/1440133c00145fad.png)

- 输入标签上的“**JoinEUI**”，并“Confirm”；
- 输入标签上的“**DevEUI**”；
- 输入标签上的“**AppKey**”；
- 为你的标签设置 ID/名称；
- 点击“**Register end device**”。

### Enable decoder

:::info
如果跳过此步骤，TTS portal 只会显示“raw hex”格式的载荷。
:::

为了让服务器以可读、易懂的格式显示标签的数据，服务器首先需要能够“解码”它接收到的载荷。
可以在新建标签的选项下，于“[Payload formatters](https://www.thethingsindustries.com/docs/integrations/payload-formatters/)”部分输入解码脚本：

![The Things Stack Payload formatters page with a custom JavaScript formatter](/img/6e8e3cfbb626c1fd.png)

- 选择“Custom Javascript formatter”；
- 将[提供的脚本 **tg-lrx2-2.0-ul-dec.js**](/hardware/tg-lr-setup-guide#quickstart-guide) 的内容复制/粘贴到“Formatter code”字段中，然后点击“Save changes”。

### 为标签上电 {#power-on-the-tag}

请查阅 [TG-LR 选项](/hardware/tg-lr-setup-guide) 的完整指南。

标签一开始将处于“Shutdown”模式（休眠）。

要激活它，请参阅[快速入门指南](/hardware/tg-lr-setup-guide#quickstart-guide)，只需将磁铁贴在簧片开关上并保持约 1.5 秒，直到看到 LED 闪烁 2 次（之后移开磁铁）。

### 节点注册验证 {#node-registration-verification}

节点上电后，应立即开始尝试[加入网络](https://www.thethingsnetwork.org/docs/lorawan/end-device-activation/)。

终端设备将发送 “Join-request” 数据包，并期望收到 “Join-accept” 作为响应。

在 RouterOS 中，可在 “**IoT>LoRa>Traffic**” 选项卡中查看该交互过程：

![WinBox LoRa Traffic tab showing the join exchange](/img/ed9fe119970c72dd.png)

最后，可根据 TTS 日志确认注册：

![The Things Stack end device live data log showing the join and uplink messages](/img/765de8dd9d41e26a.png)
