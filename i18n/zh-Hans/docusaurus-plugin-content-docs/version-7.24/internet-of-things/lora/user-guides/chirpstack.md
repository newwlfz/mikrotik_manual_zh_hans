---
title: "ChirpStack"
description: 'This page guides MikroTik RouterOS users through registering LoRaWAN gateways with ChiprStack open-source server.'
tags:
  - 'lora'
  - 'iot'
source: https://manual.mikrotik.com/docs/7.24/internet-of-things/lora/user-guides/chirpstack
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T17:29:37.943Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

[ChirpStack](https://www.chirpstack.io/) 是一个开源的 LoRaWAN 服务器，可在本地安装。

服务器启动并运行后，登录 ChirpStack 管理门户。

## 网关注册 {#gateway-registration}

### 注册网关 {#registering-gateway}

导航到“Tenant>Gateways”部分并选择“Add gateway”：

![](/img/7518e720ffd3b40e.png)

为设备命名，并输入“Gateway ID”：

![](/img/c4a01c848dbbdd57.png)

在 RouterOS 中，**Gateway EUI** 值可在“**IoT>LoRa>Devices>Gateway ID**”下找到）：

![](/img/95e95d931677b14b.webp)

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

```
 2026-06-15 14:31:09 lora,info [FWD] gateway-0 forwarder started
 2026-06-15 14:31:22 lora,info [FWD] gateway-0 forwarder is ready
 2026-06-15 14:31:41 lora,debug [FWD] gateway-0, Rx, Freq 868.100, CRC Error
 2026-06-15 14:32:10 lora,debug [FWD] gateway-0, Rx, Freq 867.100, CRC Error
```

在 ChirpStack 门户中，在 “Gateway” 仪表板的 “Tenant>Gateway” 部分下检查状态：

![](/img/c59399315b1543e5.png)

## 节点注册 {#node-registration}

### 创建设备配置文件 {#create-device-profile}

添加一个新的["Device Profile"](https://www.chirpstack.io/docs/chirpstack/use/device-profiles.html)：

![](/img/3ed00b288a70ab80.png)

根据节点/传感器所支持的功能，配置“*Region*”、“*MAC version*”、“*Regional parameters revision*”、“*ADR algorithm*”及其他设置。
也可以选择启用不同的 Class（例如 Class B）。

MikroTik **TG-LR** 标签的信息可在[此处](/hardware/tg-lr-setup-guide)找到。

添加“Payload codec”：

![](/img/eaa77004ac43d16e.png)

- 选择“JavaScript functions”；
- 将[提供的脚本 **tg-lrx2-2.0-ul-dec.js**](/hardware/tg-lr-setup-guide#quickstart-guide)的内容复制/粘贴到“Codec functions”字段，然后点击“Submit”。

### 创建应用 {#create-application}

添加新的[“Application”](https://www.chirpstack.io/docs/chirpstack/use/applications.html)：

![](/img/5763a995e012a6aa.png)

### Create device

If you are using **TG-LR** MikroTik tags, find "**JoinEUI**", "**DevEUI**" and "**AppKey**" printed on the label within the package. If you are using another vendor sensors, find out what they are through the manufacturer.

Add a new ["Device"](https://www.chirpstack.io/docs/chirpstack/use/devices.html) under previously created "Application":

![](/img/f31d2be1260d1519.png)

Input "**Device EUI**", "**Join EUI**", select previously created "Device profile" and "Submit".

Lastly:

![](/img/bbb6f789355f7d47.png)

Input "**Application key**" and "Submit".

### Power on the tag

Please check our full guide on the [TG-LR options](/hardware/tg-lr-setup-guide).

From the get-go, the tag will be in the "Shutdown" mode (sleeping).

To activate it, check our [Quickstart Guide](/hardware/tg-lr-setup-guide#quickstart-guide), and simply hold the magnet against the reed switch for about ~1.5 seconds until you see x2 LED blinks (after which remove the magnet).

:::info
When using another vendor sensor, find out how to activate it.
:::

### Node registration verification

As soon as the node gets powered on, it should start attempting to join the network.

End device will send "Join-request" packet and will expect "Join-accept" in return.

In RouterOS, you can see the exchange in the "**IoT>LoRa>Traffic**" tab:

![](/img/ed9fe119970c72dd.png)

On the portal, you should be able to confirm registration per the "LoRaWAN frames" tab:

![](/img/c2c239739507bf4d.png)
