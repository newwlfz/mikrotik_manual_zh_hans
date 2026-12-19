---
sidebar_key: "internet-of-things/lora/user-guides/chirpstack"
sidebar_position: 2
title: "ChirpStack"
description: "本页指导 MikroTik RouterOS 用户将 LoRaWAN 网关注册到 ChiprStack 开源服务器。"
tags:
  - 'lora'
  - 'iot'
source: https://manual.mikrotik.com/docs/internet-of-things/lora/user-guides/chirpstack
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

[ChirpStack](https://www.chirpstack.io/) 是一个开源的 LoRaWAN 服务器，可在本地安装。

服务器启动并运行后，登录 ChirpStack 管理门户。

## 网关注册 {#gateway-registration}

### 注册网关 {#registering-gateway}

导航到“Tenant>Gateways”部分并选择“Add gateway”：

![ChirpStack Gateways page with no gateways and the Add gateway button](/img/7518e720ffd3b40e.png)

为设备命名，并输入“Gateway ID”：

![ChirpStack Add gateway form with the gateway ID field](/img/c4a01c848dbbdd57.png)

在 RouterOS 中，**Gateway EUI** 值可在“**IoT>LoRa>Devices>Gateway ID**”下找到）：

![WinBox LoRa Device dialog with the gateway enabled and its gateway ID](/img/95e95d931677b14b.webp)

### 连接网关 {#connecting-gateway}

网关可通过 **UDP** 或 **LNS** 连接。有关如何配置这两者的更多详细信息，请参阅 ChirpStack 文档。

在 RouterOS 中，添加新服务器，指向 ChripStack 的 IP/域名。如果使用 UDP：

```ros
/iot lora servers
add address=10.x.x.x name=Chirpstack protocol=UDP
```

如果使用 LNS：

```ros
/iot lora servers
add address=10.x.x.x name=Chirpstack port=3001 protocol=LNS ssl=no
```

:::info
端口、地址和 SSL 选项可能因你设置 ChirpStack 本身的方式而异。
:::

确保接口处于禁用状态（否则将无法应用任何更改）：

```ros
/iot lora disable [find]
```

将服务器绑定到接口：

```ros
/iot lora set servers=Chirpstack [find]
```

启用接口：

```ros
/iot lora enable [find]
```

### 网关注册验证 {#gateway-registration-verification}

在 RouterOS 中，可以通过日志确认网关已连接：

```ros
/log print where topics ~"lora"
```

应当会看到 “forwarder is ready” 消息：

```text
 2026-06-15 14:31:09 lora,info [FWD] gateway-0 forwarder started
 2026-06-15 14:31:22 lora,info [FWD] gateway-0 forwarder is ready
 2026-06-15 14:31:41 lora,debug [FWD] gateway-0, Rx, Freq 868.100, CRC Error
 2026-06-15 14:32:10 lora,debug [FWD] gateway-0, Rx, Freq 867.100, CRC Error
```

在 ChirpStack 门户中，在 “Gateway” 仪表板的 “Tenant>Gateway” 部分下检查状态：

![ChirpStack Gateways list showing the gateway as online](/img/c59399315b1543e5.png)

## 节点注册 {#node-registration}

### 创建设备配置文件 {#create-device-profile}

添加一个新的["Device Profile"](https://www.chirpstack.io/docs/chirpstack/use/device-profiles.html)：

![ChirpStack Add device profile page with region, MAC version and regional parameters](/img/3ed00b288a70ab80.png)

根据节点/传感器所支持的功能，配置“*Region*”、“*MAC version*”、“*Regional parameters revision*”、“*ADR algorithm*”及其他设置。
也可以选择启用不同的 Class（例如 Class B）。

关于 MikroTik **TG-LR** 标签，请参阅 [TG-LR 设置指南](/hardware/tg-lr-setup-guide)。

Add "Payload codec":

![ChirpStack Add device profile Codec tab with a JavaScript payload codec](/img/eaa77004ac43d16e.png)

- 选择“JavaScript functions”；
- 将[提供的脚本 **tg-lrx2-2.0-ul-dec.js**](/hardware/tg-lr-setup-guide#quickstart-guide)的内容复制/粘贴到“Codec functions”字段，然后点击“Submit”。

### 创建应用 {#create-application}

添加新的[“Application”](https://www.chirpstack.io/docs/chirpstack/use/applications.html)：

![ChirpStack Add application form with a name field](/img/5763a995e012a6aa.png)

### 创建设备 {#create-device}

如果使用的是 **TG-LR** MikroTik 标签，请在包装内的标签上找到印有的“**JoinEUI**”、“**DevEUI**”和“**AppKey**”。如果使用的是其他厂商的传感器，请向制造商了解这些信息。

在之前创建的“Application”下添加新的 ["Device"](https://www.chirpstack.io/docs/chirpstack/use/devices.html)：

![ChirpStack Add device form with Device EUI, Join EUI and device profile](/img/f31d2be1260d1519.png)

输入“**Device EUI**”、“**Join EUI**”，选择之前创建的“Device profile”，然后单击“Submit”。

Lastly:

![ChirpStack device Keys page with the Application key field](/img/bbb6f789355f7d47.png)

**Application key** 和 “Submit”。

### 为标签上电 {#power-on-the-tag}

请查阅 [TG-LR 选项](/hardware/tg-lr-setup-guide) 的完整指南。

标签一开始将处于“Shutdown”模式（休眠）。

要激活它，请参阅[快速入门指南](/hardware/tg-lr-setup-guide#quickstart-guide)，只需将磁铁贴在簧片开关上并保持约 1.5 秒，直到看到 LED 闪烁 2 次（之后移开磁铁）。

:::info
使用其他厂商的传感器时，请查明其激活方法。
:::

### 节点注册验证 {#node-registration-verification}

节点通电后，应立即开始尝试加入网络。

终端设备将发送 “Join-request” 数据包，并期望收到 “Join-accept” 作为响应。

在 RouterOS 中，可在 “**IoT>LoRa>Traffic**” 选项卡中查看该交互过程：

![WinBox LoRa Traffic tab showing the join exchange](/img/ed9fe119970c72dd.png)

在门户上，应能根据“LoRaWAN frames”选项卡确认注册：

![ChirpStack device LoRaWAN frames tab listing the join frames](/img/c2c239739507bf4d.png)
