---
title: "Wiliot"
description: 'Wiliot is an IoT company offering battery-free Bluetooth tags that broadcast telemetry data, requiring MikroTik RouterOS devices with Bluetooth support for gateway and bridge modes. The documentation guides users through registering MikroTik boards as Wiliot gateways, including API token setup and MQTT connection establishment.'
tags:
  - 'wiliot'
  - 'mqtt'
  - 'bluetooth'
source: https://manual.mikrotik.com/docs/7.25/internet-of-things/wiliot
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T06:11:13.460Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**[Wiliot](https://www.wiliot.com/company)** 是一家**物联网**公司，以其 [IoT Pixels](https://www.wiliot.com/product/iot-pixels)（标签）等解决方案而闻名。Pixel 的一大优势在于，它是一枚无需电池、标签大小（紧凑）的蓝牙“标签”（通过蓝牙信标广播遥测数据）。

- 要为 IoT Pixel 供电，你需要一个 bridge（“energizer”）设备。它通过无线电波提供“能量”，并从远处为 IoT Pixel 供电。
- 要将 IoT Pixel 的数据转发到服务器（“dashboard”），你需要一个 gateway 设备。它通过 TCP/IP 连接与服务器建立连接，并转发标签中携带传感器数据（如温度）的负载。

这两种工作模式可由同一台设备执行，也可由不同设备分别执行。

RouterOS 可在支持蓝牙的设备上使用 Wiliot 的 `gateway` 和 `bridge` 模式。

Wiliot `gateway` 模式负责建立与 MQTT 服务器的连接（通过 API 注册网关、获取所需的令牌和凭据，并对设备进行授权）。它还负责通过已建立的 MQTT 连接转发其空口捕获的 Pixel 蓝牙载荷，并通过蓝牙广播中继其可能从已订阅的 MQTT 主题获取的附加命令。

Wiliot `bridge` 模式负责通过该频率提供能量，并保持 IoT Pixels 供电。

:::warning
`bridge` 模式尚未实现。
:::

## 分步操作 {#step-by-step}

分步操作包含两个快速步骤：

1. 注册设备并激活 MikroTik 板；
2. 设置 IoT Pixels。

### 步骤 1：网关注册 {#step-1-gateway-registration}

#### 在 Wiliot 门户上 {#on-the-wiliot-portal}

- 登录 Wiliot 注册页面 →  [https://deployment-tool.wiliot.com](https://deployment-tool.wiliot.com)

![](/img/b2a9c9652ca2bb5d.webp)

- 选择“Gateway Registration”。
- 选择“Manual input”（位于屏幕右上角）。
- 输入“Gateway ID”。

可以从 RouterOS 设置（`gateway-id` 字段）中复制“Gateway ID”：

```routeros
[admin@MikroTik] > /iot wiliot configuration print
                  status: inactive                
              gateway-id: XXXXXXXXX          
                    type: mikrotik-knot-embedded
                   owner: xxxx              
               spoof-gps: xx                   
                     lat: xx                    
                    long: xx                    
  token-refresh-handicap: 3600                  
                  server: Wiliot US East        
                 scanner: bt1                   
              advertiser: bt1                   
                   wi-fi: none                  
                features: gateway  
```

- 新网关应会在平台上显示为“pre-registered”状态 → [https://platform.wiliot.com/edge/gateways](https://platform.wiliot.com/edge/gateways)

#### 在 RouterOS 中 {#in-the-routeros}

:::info
可以通过多种工具浏览和修改设置。推荐使用 [Winbox](/docs/management-tools/winbox) 软件进行管理。[通过此链接下载该工具](https://mikrotik.com/download/winbox) 并运行。用“ethernet”网线将 PC 连接到以 ether2+ 开头的任意端口（避免使用 ether1，因为多数情况下它被配置为 WAN 端口并受防火墙限制，而其余端口为 LAN 端口，开放访问且已启用 DHCP-server），或者使用 Wi-Fi 连接（如果设备带有 Wi-Fi 芯片）。

在 Winbox 中，转到“Neighbors”选项卡（选择：Neighbors），找到你的 MikroTik 设备的 MAC 地址（印在设备的标签上），点击该 MAC 地址，输入登录凭据（同样印在标签上），然后“connect”连接。

在这里，你可以使用“GUI”或“CLI”命令。**本指南展示的是“CLI”命令示例**，你可以从 Winbox 选项中打开“New Terminal”来运行这些命令。不过，GUI 中也提供完全相同的分区和选项卡。例如，如果命令显示为“**`/iot/wiliot/enable`**”，请转到 **IoT→ Wiliot** 选项卡，然后点击“**enable**”按钮。
:::

- 启用“wiliot”功能。

```routeros
[admin@MikroTik] > /iot/wiliot/enable
```

- 确认设备已成功获取令牌、获得授权，并以“**active**”状态（`status: active`）连接到 MQTT 服务器。

```routeros
[admin@MikroTik] > /iot/wiliot/configuration/print
                  status: active                  
              gateway-id: XXXXXXXXX           
                    type: mikrotik-knot-embedded
                   owner: xxxx              
  token-refresh-handicap: 3600                  
                  server: Wiliot US East        
                 scanner: bt1                   
              advertiser: bt1                   
                   wi-fi: none                  
                features: gateway               
```

 在 Wiliot 平台上，网关状态应从“pre-registered”变为“approved”（和/或变为“online”）→ [https://platform.wiliot.com/edge/gateways](https://platform.wiliot.com/edge/gateways)

### 步骤 #2：添加 IoT Pixel（标签） {#step-2-adding-iot-pixel-label}

#### 在 Wiliot 门户上 {#on-the-wiliot-portal-1}

- 登录 Wiliot 平台并转到“Category”选项卡 → [https://platform.wiliot.com/categories](https://platform.wiliot.com/categories)。添加新的“Category”（“Add new”）。为其命名并选择所需的类别类型。
- 转到“Pixels”选项卡 → [https://platform.wiliot.com/edge/pixels](https://platform.wiliot.com/edge/pixels)。检查标签的“ID”。标签应已分配到您的账户。
- 转到“Assets”选项卡 → [https://platform.wiliot.com/assets](https://platform.wiliot.com/assets)。创建新资产（“Add New”）。将资产选择/关联到先前创建的“Category”，输入“Asset ID”（或生成随机 ID），然后从列表中选择 pixel 的 ID。
- 单击已创建的“asset”条目（在标签通电且网关就绪后），即可查看标签的读数（温度等）。

## RouterOS settings

**Sub-menu:** `/iot/wiliot`

***注意**：* 需要 **iot** 软件包。

| 属性 | 描述 |
| :-- | :-- |
| **configuration** | Wiliot 网关/网桥的常规设置。 |
| **servers** | MQTT 服务器配置。 |
| **bluetooth traffic** | Bluetooth 流量菜单。 |
| **mqtt traffic** | MQTT 流量菜单。 |

### Configuration（常规选项） {#configuration-general-options}

要启用配置，请使用以下命令：

```routeros
/iot/wiliot/enable
```

要禁用配置，请使用以下命令：

```routeros
/iot/wiliot/disable
```

清除（清空）MQTT 连接/认证数据（仅在 “disabled” 时可用）：

```routeros
/iot/wiliot/disable
/iot/wiliot/clear
```

:::info
“清除”配置后，需要删除网关（[https://platform.wiliot.com/edge/gateways](https://platform.wiliot.com/edge/gateways)）并重新注册网关（[https://deployment-tool.wiliot.com/](https://deployment-tool.wiliot.com/)）。
:::

可使用 “set” 命令应用配置属性（仅在 “disabled” 时可用）：

```routeros
/iot/wiliot/set
```

Example:

```routeros
/iot/wiliot/set features=gateway
```

| 属性 | 说明 |
| :-- | :-- |
| **advertiser**（默认值：bt1） | 选择用于广播的 Bluetooth 接口（转发从 MQTT 服务器获取的命令）。 |
| **scanner**（默认值：bt1） | 选择用于扫描（捕获 Pixel 的载荷）的 Bluetooth 接口。 |
| **spoof-gps**（*yes \| no*；默认值：no） | 选择是否使用手动 GPS 坐标，该坐标将被发送到服务器。 |
| **lat**（默认值：） | 设置使用 “spoof-gps” 时与服务器建立连接期间要包含的 GPS 纬度值。 |
| **long**（默认值：） | 设置使用 “spoof-gps” 时与服务器建立连接期间要包含的 GPS 经度值。 |
| **features**（*gateway \| bridge*；默认值：） | 为设备选择角色：<br/><ul><li><strong>gateway</strong>。在此模式下，设备与服务器建立 MQTT 连接，并将扫描器捕获的 IoT Pixel 信标转发给服务器。它还会向附近的网桥广播从所订阅主题收到的命令。</li><li><strong>bridge</strong>。在此模式下，设备为周围的 IoT Pixel 供电（为其上电）。</li></ul><br/><strong>注意：</strong><code>bridge</code> 模式尚未实现。 <br/> |
| **server**（默认值：） | 设置用于 MQTT 连接的服务器。 |

### Servers

更改 MQTT 服务器的设置：

| Property | Description |
| :-- | :-- |
| **address** (Default: ) | IP/domain name address of the MQTT server. |
| **certificate** (Default: ) | Specify [certificate from certificate store](/docs/authentication-authorization-accounting/certificates) to be used for the SSL MQTT connection if required by the server. |
| **name** (Default: ) | Server's name. |
| **port** (Default: ) | TCP port used by the MQTT server. |
| **ssl** (yes \| no; Default: ) | To enable SSL communication with the server. |

### Bluetooth traffic

Displays nearby IoT Pixel raw data:

```routeros
/iot/wiliot/bluetooth-traffic/print 
Columns: TIME, ADDRESS, RSSI, PAYLOAD
 #  TIME        ADDRESS            RSSI    PAYLOAD                                                                                     
 0  2026-01-07  E9:B7:32:XX:XX:XX  -34dBm  1E 16 C6 FC 03 00 7C 7B 3C 22 0E D8 54 38 B0 03 E0 DA 8C 06 36 B4 CF AC 8A D6 76 54 BD FC B9
    14:23:26                                                                                                                           
 1  2026-01-07  E9:B7:32:XX:XX:XX  -41dBm  1E 16 C6 FC 03 00 3C DB 7D 72 BF A0 C1 62 9C 5F B6 D5 90 00 C1 62 BF 68 EC E5 64 02 63 F9 C3
    14:23:26                                                                                                                           
 2  2026-01-07  E9:B7:32:XX:XX:XX  -42dBm  1E 16 C6 FC 03 00 3C A8 3B 27 17 25 BC 6D 01 F5 49 E1 98 03 CA 3C 64 04 30 B2 E1 86 FC 80 CB
    14:23:28                                                                                                                           
 3  2026-01-07  E9:B7:32:XX:XX:XX  -33dBm  1E 16 C6 FC 03 00 3C F5 AF 22 CC E2 60 FA BC 4E 57 F7 8C 01 80 6A 21 EF 82 CB 62 2A 16 5A 3F
    14:23:29                                                                                                                           
 4  2026-01-07  E9:B7:32:XX:XX:XX  -33dBm  1E 16 C6 FC 03 00 3C FC AC 9A 1B 9A BD 2C DE B7 02 FF 7C 03 C7 28 BD AB 20 1B 91 89 B9 ED 88
```

### MQTT traffic

Displays MQTT traffic:

```routeros
/iot/wiliot/mqtt-traffic/print
   time: 2026-03-02                                                                                                                      >
         07:37:43                                                                                                                        >
  topic: update/mikrotik/XXXXXXXXXXX                                                                                                     >
   data: {"txPacket":"1E16C6FC0000ED070C3443B7D39DE2CE08993D7F40B2F56B822096AA19CD00","txMaxRetries":8,"txMaxDurationMs":700,"action":0} >
```

### Debugging

You can enable "wiliot" debug logging, using the command:

```routeros
/system/logging
add topics=wiliot
```

As a result, you should see more detailed entries in the logs (`/log/print` command):

```routeros
 2026-02-12 12:04:54 wiliot,debug [CFG] authorizing...
 2026-02-12 12:04:54 wiliot,debug [CFG] authorization complete
 2026-02-12 12:04:54 wiliot,debug [CFG] registering...
 2026-02-12 12:04:55 wiliot,debug [CFG] registration complete
 2026-02-12 12:04:55 wiliot,debug [CFG] polling for token...
 2026-02-12 12:04:55 wiliot,debug [CFG] token obtained
 2026-02-12 12:04:55 wiliot,debug [CFG] ownerId
 2026-02-12 12:04:55 wiliot,debug [CFG] authorization complete
 2026-02-12 12:04:55 wiliot,debug [CFG] updating MQTT credentials
 2026-02-12 12:04:56 wiliot,debug [CFG] MQTT credentials updated
 2026-02-12 12:04:56 wiliot,debug [CFG] connecting to MQTT server
  2026-02-12 12:04:56 wiliot,debug [CFG] subscribing to BLE advertisements
 2026-02-12 12:04:56 wiliot,debug [CFG] active
```

### Certificates

Wiliot functionality initiates HTTP posts using [/tool/fetch](/docs/system-information-and-utilities/fetch) and establishes an MQTT connection using [/mqtt](/docs/internet-of-things/mqtt). Both HTTP and MQTT require SSL certificates. RouterOS has a "builtin trust store" which contains all the required certificates from the get-go.

**[By default](/docs/authentication-authorization-accounting/certificates#settings),** "**all**" **services should be allowed to use the built-in certificate store**, so you do not have to do anything. However, if you decide to restrict that (if you decide not to allow "all" services to have access to the "store"), for "wiliot" to work, you need to enable "wiliot", "mqtt" and "fetch" services (or disable builtin-trust-store and upload certificates manually):

```routeros
[admin@MikroTik] > /certificate/settings/print
  builtin-trust-store: fetch                    
                       mqtt                      
                       wiliot                     
         crl-download: no    
              crl-use: no    
            crl-store: ram 
```
