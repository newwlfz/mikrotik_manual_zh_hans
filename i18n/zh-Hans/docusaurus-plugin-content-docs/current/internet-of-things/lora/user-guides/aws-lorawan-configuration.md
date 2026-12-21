---
sidebar_key: "internet-of-things/lora/user-guides/aws-lorawan-configuration"
sidebar_position: 1
title: "AWS LoRaWAN 配置"
description: "本页介绍如何在 MikroTik RouterOS 上配置 AWS LoRaWAN 集成，涵盖在 AWS IoT Core 中注册网关、生成并导入证书，以及为 LNS 连接配置服务器。"
tags:
  - 'aws'
  - 'iot'
  - 'lora'
source: https://manual.mikrotik.com/docs/internet-of-things/lora/user-guides/aws-lorawan-configuration
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "AWS LoRaWAN 配置"
---

:::info
该场景从 RouterOS **7.14beta8** 版本开始可用。
:::

在继续设置之前，需要在 AWS 系统中创建账户。具体操作方法请参阅[创建并激活 AWS 账户](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/)。

登录后，请前往门户中的 **Services>IoT Core** 部分。

## AWS - 注册网关 {#aws---registering-the-gateway}

第一步是注册 LoRaWAN 网关。

导航到 [Gateways](https://eu-central-1.console.aws.amazon.com/iot/home?region=eu-central-1#/wireless/gateways) 部分（位于 [LPWAN devices](https://eu-central-1.console.aws.amazon.com/iot/home?region=eu-central-1#/wireless/landing) 下）。

![AWS IoT Core for LoRaWAN Gateways page with the Add gateway button](/img/ed4ee05927b02491.webp)

点击“**添加网关**”按钮。

### 步骤 1 - 添加网关 {#step-1---add-gateway}

- 输入网关的 EUI。
- 选择设备的频段。
- 根据需要配置可选字段。

![AWS IoT Core Add gateway page with the gateway details form](/img/60a9686c5527b7cc.webp)

再次点击“**添加网关**”完成该步骤。

在 RouterOS 设置中，可在 **IoT>LoRa>Devices** 选项卡下查看网关的 EUI 和频率计划：

![WinBox LoRa Device dialog showing the gateway ID and the EU868 channel plan](/img/680040c219bd18d6.webp)

### 步骤 2 - 配置网关 {#step-2---configure-your-gateway}

- 生成网关证书（点击“**Create certificate**”按钮），并下载证书文件和私钥文件（点击“**Download certificate files**”按钮）。
- 复制 CUPS 和 LNS 端点，并下载服务器信任证书（点击“**Download server trust certificates**”按钮）。
- 添加建议的网关权限。

![AWS IoT Core Configure your gateway page with the gateway certificate, CUPS and LNS endpoints](/img/821bda4083751dfe.webp)

点击“**Submit**”完成该步骤。

页面将跳转至新建网关应出现的页面。

## RouterOS - 连接网关 {#routeros---connecting-the-gateway}

### 上传和导入证书 {#uploading-and-importing-certificates}

:::info
默认情况下，**lora** 服务在[证书 **trust-store**](/docs/authentication-authorization-accounting/certificates)中受信任，并且内置存储已包含所需的 AWS Root 证书。
以下步骤介绍在需要手动操作时如何获取并安装 Root AWS 证书。

如果 **lora** 服务已在[证书 **trust-store**](/docs/authentication-authorization-accounting/certificates)中启用，则跳过导入 AWS Root CA。
仍需导入各设备独有的证书。
:::

开始设置前，需要下载 [Amazon Root CA](https://www.amazontrust.com/repository/)，并将其与网关证书文件及其密钥一起上传到 RouterOS 的文件列表菜单：

![WinBox File List with the Amazon root CA, gateway certificate and private key files highlighted](/img/679d93cd6d29f923.webp)

文件上传后，在 **System>Certificates** 下逐个导入证书：

![WinBox Certificates window with the Import dialog for AmazonRootCA1.pem](/img/7dac383ebfcf0a67.webp)

请确保先上传网关证书，再上传其密钥（使网关证书同时带有 K-key 和 T-trusted 标志）。最终应已导入全部 3 个文件，如下所示：

![WinBox Certificates list with the Amazon root CA and the gateway certificate imported](/img/2c8c5590f53d016a.webp)

### 服务器配置 {#server-configuration}

#### LNS 场景 {#lns-scenario}

转到 **IoT>LoRa>Servers** 选项卡，并添加一个新服务器：

![WinBox LoRa Servers tab with the aws server using the LNS protocol, port 443, SSL and the gateway certificate](/img/582b6fdeddc052ca.webp)

- 为服务器命名。
- 输入 LNS 端点地址（不含 `wss://` 和 `:443`）。
- 选择 LNS 协议。
- 将端口改为“443”。
- 勾选 SSL 复选框。
- 选择网关证书。

确保在 **IoT>LoRa>Devices** 选项卡下应用新配置的服务器：

![WinBox LoRa Device dialog with the aws network server selected and EU868 channel plan](/img/5104a0a5720db60f.webp)

然后，**启用** LoRa 接口。

#### CUPS 场景 {#cups-scenario}

转到 **IoT>LoRa>Servers** 选项卡，并添加一个新服务器：

![WinBox LoRa Servers tab with the aws server using the CUPS protocol, port 443, SSL and the gateway certificate](/img/771be9bf7ade270f.webp)

- 为服务器命名。
- 输入 CUPS 端点地址（不含 `https://` 和 `:443`）。
- 选择 CUPS 协议。
- 将端口改为“443”。
- 启用 SSL 复选框。
- 选择网关证书。

确保在 **IoT>LoRa>Devices** 选项卡下应用新配置的服务器：

![WinBox LoRa Device dialog with the aws network server selected and EU868 channel plan](/img/5104a0a5720db60f.webp)

然后，**启用** LoRa 接口。

### 连接验证 {#connection-verification}

如果配置正确，应在 AWS 门户上看到 “connected” 状态：

![AWS IoT Core gateway details page showing the connected status](/img/d8cbfa6776b4b431.webp)
