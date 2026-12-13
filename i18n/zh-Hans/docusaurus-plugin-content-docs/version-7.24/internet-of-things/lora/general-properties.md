---
title: "General Properties"
description: 'This page documents the configuration settings for setting up a LoRaWAN gateway on MikroTik RouterOS, including antenna gain, channel plans, server connections, and traffic forwarding rules. It explains how to enable the gateway, select frequency bands, configure LBT protocols, and manage channels through sub-menus like `/iot/lora` and `/iot/lora/channels`.'
tags:
  - 'lora'
  - 'iot-package'
  - 'sub-menu'
source: https://manual.mikrotik.com/docs/7.24/internet-of-things/lora/general-properties
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T17:29:37.943Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

凡带有支持 LTE 调制解调器的 miniPCI-e 插槽的 RouterBOARD，均可通过安装 **R11e-LR8** 或 **R11e-LR9** 卡用作 LoRaWAN 网关。支持 UDP 和 LNS（从 **v7.12rc1** 测试版本开始）两种协议。

:::info
要使用 LoRa，需安装 IoT 软件包。可在 [download](https://mikrotik.com/download) 页面的 extra packages 归档中找到适用于你的设备架构的软件包。

**重要：** 从 v**7.11**（稳定版）开始，LoRa 功能已移入 **IoT 软件包**，该软件包可在 [download](https://mikrotik.com/download) 页面的 extra packages 下获取。单独的 Lora 软件包仍可下载。

使用 IoT 软件包时，LoRa 功能将移至 `/iot/lora` 子菜单。使用 LoRa 软件包时，可通过 `/lora` 子菜单使用 LoRa 功能。

LoRa 软件包不再是必需的，仅出于兼容性原因保留。

**注意：** ***说明**：* RouterOS 不支持第三方 LoRaWAN 网关卡。
:::

## 属性 {#properties}

此菜单用于将设置应用到 LoRa 接口。

**子菜单：** `/iot/lora`

| 属性 | 描述 |
| :-- | :-- |
| **antenna-gain** (*integer [-128..127]*；默认：**0**) | 天线增益，单位为 dBi。该值应等于 <code>setup-antenna-gain</code> 减去 <code>cable-loss</code>。使用 6.5 dBi 天线时，应配置为 6.5（不考虑线缆损耗）。 <br/> 网关的输出功率由服务器决定。网关通过从 <code>server_value</code>（下行消息中收到的值）中减去 <code>antenna-gain</code> 设置来计算其实际输出功率。 |
| **channel-plan** (*2.4-ghz \| as-923 \| as-923-2 \| as-923-3 \| as-923-4 \| au-915 \| au-915-1 \| au-915-2 \| custom \| eu-868 \| in-865 \| kr-920 \| ru-864 \| ru-864-mid \| us-915 \| us-915-1 \| us-915-2 \| us-915-3 \| us-915-4 \| us-915-5 \| us-915-6 \| us-915-7 \| us-915-8*；默认：**eu-868**) | 各地区的频率计划。 |
| **disabled** (*yes \| no*；默认：**yes**) | 是否禁用 LoRaWAN 网关。 |
| **forward** (*crc-validation \| dev-addr-validation \| proprietary-traffic*；默认：**crc-validation**) | 定义应转发至网络服务器的数据包类型：<ul><li>crc-validation - 转发 CRC 正确的有效数据包。</li><li>dev-addr-validation - 检查数据包的 DevAddr 是否与 NetID 对应，若不对应则丢弃该数据包。具体流程如下：1) 从收到的 LoRa 数据包中“获取” Dev. Addr 值；2) 将 Dev. Addr 与<a href="https://www.thethingsnetwork.org/docs/lorawan/prefix-assignments/" rel="nofollow">“有效” Net ID</a> 列表进行“比对”；3) 若 Dev. Addr 没有对应的 Net ID，则不转发该数据包；4) 若 Net ID 有效且 Dev. Addr 范围有效，则转发该数据包。</li><li>proprietary-traffic - 检查 LoRa 数据包的内容，若帧的“类型”为“专有”，则不转发该数据包。</li></ul> |
| **gateway-id**(string) | 向服务器注册网关时使用的 Gateway ID 或 Gateway EUI。 |
| **lbt-enabled** (*yes \| no*；默认：**no**) | 网关是否使用 LBT（Listen Before Talk，先听后说）协议。 |
| **listen-time** (*integer [0us..4294967295us]*；默认：**5000us**) | 发送前跟踪 RSSI 的时间，单位为微秒（在 **lbt-enabled=yes** 时使用）。 |
| **name** (*string*；默认：) | LoRaWAN 网关的名称。 |
| **network** (*private \| public*；默认：**public**) | 通信时是否使用同步字：**network=private** 表示使用，**network=public** 表示不使用。 |
| **rssi-threshold** (*integer [-32,768 .. 32,767]*；默认：**-65dBm**) | 用于判断转发器能否使用特定信道发送的 RSSI 值。若 RSSI 值低于 **rssi-threshold**，则可使用该信道（在 **lbt-enabled=yes** 时使用）。 |
| **servers** (*list of string*；默认：) | 来自 `/iot/lora/servers` 部分的服务器名称。 |
| **src-address** (*IP*；默认：) | 必要时指定上行数据包的源地址（该地址应与 RB 上配置的地址一致）。 |
| **spoof-gps** (*bool \| lat \| long \| alt*；默认：) | 设置自定义 GPS 位置。使用 `lat`、`long`、`alt` 指定纬度、经度和海拔值。 |

:::info
选择服务器并使用 `/iot/lora/enable [find]` 命令启用 LoRa 接口后，设备将开始作为 LoRaWAN 网关运行，并开始将 LoRa 载荷从 [`/iot/lora/traffic`](/docs/internet-of-things/lora/general-properties#traffic) 标签页转发至已配置的服务器。
:::

## Channels

本节用于修改与信道/频率相关的设置。

**子菜单：** `/iot/lora/channels`

| 属性 | 说明 |
| :-- | :-- |
| **bandwidth** (*200\_kHz \| 400\_kHz \| 62.5\_kHz \| 125\_kHz \| 250\_kHz \| 500\_kHz*；默认值：**125\_kHz**) | 特定信道的带宽。使用任一 channel-plan 预设时该项为预定义值，但当 channel-plan 设为 custom 时可手动修改。 |
| **disabled** (*yes \| no*；默认值：**no**) | 禁用或启用该信道。 |
| **freq-off** (*integer* [-400000..400000]；默认值：  ) | 信道频率相对于射频中心频率的偏移，可用于调整信道频率以避免信道重叠。 |
| **radio** (*radio0 \| radio1*；默认值： ) | 指定哪个射频使用所选信道。 |
| **spread-factor** (*SF5 \| SF6 \| SF7 \| SF8 \| SF9 \| SF10 \| SF11 \| SF12*；默认值： ) | 定义 type=LoRa 的信道的扩频因子。扩频因子越低，数据速率越高。 |

要查看当前信道，请执行命令 `/iot/lora/channels/print`：

```ros
/iot/lora/channels/print
Columns: NAME, TYPE, RADIO, FREQ-OFF, BANDWIDTH, FREQ, SPREAD-FACTOR, DATARATE
# NAME       TYPE  RADIO   FREQ-OFF  BANDWIDTH  FREQ   SPREAD-FACTOR  DATARATE
0 gateway-0  MSF   radio1  -400000   125_kHz    868.1                         
1 gateway-0  MSF   radio1  -200000   125_kHz    868.3                         
2 gateway-0  MSF   radio1  0         125_kHz    868.5                         
3 gateway-0  MSF   radio0  -400000   125_kHz    867.1                         
4 gateway-0  MSF   radio0  -200000   125_kHz    867.3                         
5 gateway-0  MSF   radio0  0         125_kHz    867.5                         
6 gateway-0  MSF   radio0  200000    125_kHz    867.7                         
7 gateway-0  MSF   radio0  400000    125_kHz    867.9                         
8 gateway-0  LoRa  radio1  -200000   250_kHz    868.3  SF7                    
9 gateway-0  FSK   radio1  300000    125_kHz    868.8                    50000
```

信道通过 `freq-off` 和 radio 的 `center-freq` 频率创建。要查看 **radios** 的中心频率，请使用命令 `/iot/lora/radios/print`。

要了解各信道频率的计算方式，请参见以下示例：

```ros
# NAME       TYPE  RADIO   FREQ-OFF  BANDWIDTH  FREQ   SPREAD-FACTOR  DATARATE
0 gateway-0  MSF   radio1  -400000   125_kHz    868.1                         
```

`radio1` 被选中用于信道 #0，并配置为 `center-freq=868500000`（868500000 Hz 或 868.5 MHz）。

通过使用频率偏移 `freq-off=-400000`（-400000 Hz 或 -0.4 MHz），可将信道 #0 定义为 `868500000-400000=868100000` Hz 或 868.1 MHz。

:::info
要配置自定义信道，请使用以下命令选择“custom”信道配置：

```ros
/iot/lora/set [find] channel-plan=custom
```
:::

## Join EUI

网关会将收到的每一个 LoRaWAN 载荷转发到服务器。这也包括相邻 LoRaWAN 节点的载荷。转发所有内容可能并不理想，例如，这会增加所用的数据量（并直接影响 ISP 套餐费用）。

Join EUI 菜单允许你指定 JOIN EUI 的黑名单或白名单范围：若为“白名单”，网关应转发该范围；若为“黑名单”，网关应阻止该范围。添加范围后，请务必将其应用到[服务器](/docs/internet-of-things/lora/general-properties#servers)设置。

过滤器按以下原则工作：

1) 默认允许所有内容（除非添加了白名单/黑名单过滤器）；

2) **如果添加了“blacklist”过滤范围**，随后附近出现一个匹配该黑名单范围的 JOIN EUI 数据包 → **该数据包会被丢弃**；

3) **如果添加了“whitelist”过滤范围，则其优先级高于“blacklist”过滤器**。也就是说，如果“blacklist”和“whitelist”同时匹配同一个 JOIN EUI，则“whitelist”优先，数据包会被转发。

你可以借助 RouterOS GUI 查找节点使用的 Join EUI。进入“LoRa”部分，再进入“Traffic”子菜单（该子菜单仅在图形界面中可用）。为 LoRaWAN 节点上电后，节点应发送“Join-request”数据包。双击该数据包即可查看：

![](/img/66e2220bdef5fcad.webp)

**子菜单：** `/iot/lora/joineui`

| Property | Description |
| :-- | :-- |
| **joineuis** (*string*; Default: ) | Defines a range of Join EUIs. |
| **logging**(*yes \| no*; Default: no) | Enables additional logging for the filter feature. |
| **name** (*string*; Default: ) | Defines the name for the range. |
| **type** (blacklist \| whitelist; Default: whitelist) | Defines the type for the filter: <br/><ul><li>blacklist (if the range matches it blocks/drops packets)</li><li>whitelist (if the range matches it forwards the packets)</li></ul> |

An example of Join EUI would look like this **E0 E1 E2 01 02 03 04 05**. It consists of 8 octets in HEX format.

To add a range that **blocks everything**, add a filter like this:

```ros
/iot/lora/joineui/add name=block_all joineuis=0000000000000000-ffffffffffffffff type=blacklist logging=yes
```

To allow a specific single Join EUI, add a filter like this:

```ros
/iot/lora/joineui/add name=allow_my_node joineuis=E0E1E20102030405-E0E1E20102030405 type=whitelist logging=yes
```

Disable LoRa interface:

```ros
/iot/lora/disable [find where ]
```

Apply both ranges to the LoRa server you are using and enable the interface again:

```ros
/iot/lora/servers/set joineui=block_all,allow_my_node [find where address ~ "eu1.cloud.thethings.network"]
/iot/lora/enable [find where ]
```

As a result, we will only allow "JOIN EUI=**E0 E1 E2 01 02 03 04 05**" node payloads to be forwarded, while every single possible other JOIN EUI will be dropped by the blacklist rule.

## Network ID

The gateway will forward to the server every single LoRaWAN payload it receives. That includes neighboring LoRaWAN nodes' payloads as well. It might not be ideal to forward everything, as, for example, it can increase the data amount used (and directly impact ISP plan cost).

The NetID menu allows you to specify a blacklisted or a whitelisted range of NetIDs that the gateway should forward (if it is "whitelisted") or should block (if it is "blacklisted"). After adding the list, make sure to apply it to the [server](/docs/internet-of-things/lora/general-properties#servers) settings.

The filters work using the following principle:

1) By default, everything is allowed (unless whitelist/blacklist filters are added);

2) **If "blacklist" filter range is added**, and then a NetID of the packet matches the blacklisted range → **it is dropped**;

3) **If "whitelist" filter range is added, it has priority over the "blacklisted" filters**. Meaning that if both "blacklist" and "whitelist" match the same NetID,  "whitelist" takes priority and the packet is forwarded.

NetIDs define the ranges of Device Addresses (DevAddr) that were assigned to different operators/servers by the LoRaWAN Alliance. A list with most ranges can be found in the [TTN guide](https://www.thethingsnetwork.org/docs/lorawan/prefix-assignments/).

DevAddr is assigned to the LoRaWAN node by the LoRaWAN server after the communication with the server takes place. For example, [TTN](https://www.thethingsnetwork.org/) will assign your node an address from within the range 26000000 - 27FFFFFF. You can find it under the LoRaWAN server dashboard or using the RouterOS GUI, under the "Traffic" sub-menu (after "join-request" and "join-accept" communication takes place) in the Dev Addr column/field.

Let's say TTN assigned **26 1B D8 D1** Dev Addr to your node. Based on the [TTN guide](https://www.thethingsnetwork.org/docs/lorawan/prefix-assignments/), it falls under the 26000000 - 27FFFFFF DevAddr range and it belongs to the **000013 NetID**.

**Sub-menu:** `/iot/lora/netid`

| Property | Description |
| :-- | :-- |
| **netids** (*string*; Default: ) | Define the NetIDs |
| **logging**(*yes \| no*; Default: no) | Enables additional logging for the filter feature. |
| **name** (*string*; Default: ) | Define the name for the ID. |
| **type** (blacklist \| whitelist; Default: whitelist) | Define the type for the filter: <br/><ul><li>blacklist (if the range matches, it blocks/drops packets)</li><li>whitelist (if the range matches, it forwards the packets)</li></ul> |

To add a filter that allows a specific NetID (in this example, **000013** NetID, which belongs to TTN), use the command:

```ros
/iot/lora/netid/add name=allow_TTN netids=000013-000013 type=whitelist
```

To block all other NetIDs use `type=blacklist`:

```ros
/iot/lora/netid/add name=block_all netids=000000-ffffff type=blacklist
```

Disable LoRa interface:

```ros
/iot/lora/disable [find where ]
```

Apply both ranges to the LoRa server you are using and enable the interface again:

```ros
/iot/lora/servers/set netid=block_all,allow_TTN [find where address ~ "eu1.cloud.thethings.network"]
/iot/lora/enable [find where ]
```

## Servers

This section is used to add new or alter current server settings.

**Sub-menu:** `/iot/lora/servers`

There are a few predefined servers that can be used (it requires making a [The Things Network](https://thethingsnetwork.org) account to use them):

```ros
[admin@MikroTik] /iot/lora/servers/print
Columns: NAME, UP-PORT, DOWN-PORT, ADDRESS
#  NAME              UP-PORT  DOWN-PORT  ADDRESS                                     
0  TTS Cloud (eu1)      1700       1700  eu1.cloud.thethings.industries         
1  TTS Cloud (nam1)     1700       1700  nam1.cloud.thethings.industries        
2  TTS Cloud (au1)      1700       1700  au1.cloud.thethings.industries         
3  TTN V3 (eu1)         1700       1700  eu1.cloud.thethings.network            
4  TTN V3 (nam1)        1700       1700  nam1.cloud.thethings.network           
5  TTN V3 (au1)         1700       1700  au1.cloud.thethings.network          
```

Custom servers can be added as well. Data forwarding to multiple servers can work simultaneously if the first server does not change the "DevAddress" part of the packet and under the condition that all servers are able to decode the packet.

| Property | Description |
| :-- | :-- |
| **address** (*domain name or IP address*; Default: ) | Defines the LoRaWAN Network server address. |
| **name** (*string*; Default: ) | Defines the server name. |
| **protocol** (*UDP \| LNS \| CUPS*; Default: **UDP**) | Specifies whether to use UDP, LNS or CUPS protocol for the communication with the LoRaWAN server. |
| **down-port** (*integer [0..65535]*; Default: **1700**) | Parameter that is used when UDP protocol is selected. Defines the port for down-link communication (from server to node) with the LoRaWAN Network server. Most of the known open source servers use port 1700 as default, but it can change if multiple servers are configured on the same machine. |
| **up-port** (*integer [0..65535]*; Default: **1700**) | Parameter that is used when UDP protocol is selected. Defines the port for up-link communication (from node to server) with the LoRaWAN Network server. Most of the known open source servers use port 1700 as the default, but it can change if multiple servers are configured on the same machine. |
| **netid**(*list of string*; Default: ) | Parameter that is used when UDP protocol is selected. Applies a filter to only send LoRaWAN payloads that match the Network ID (Net ID) filter configured. |
| **joineui** (*list of string*; Default: ) | Parameter that is used when UDP protocol is selected. Applies a filter to only send LoRaWAN payloads that match the Join EUI filter configured. |
| **port** (*integer [0..65535]*; Default: **8887**) | Parameter that is used when LNS or CUPS protocol is selected. For LNS, defines the WSS (WebSocket) port and, for CUPS, defines the HTTPS port. |
| **key** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Parameter that is used when LNS or CUPS protocol is selected. Specifies the LoRa Basics Station LNS Authentication Key or CUPS API KEY (both generated on the server). |
| **ssl** (*yes or no*; Default: no) | Parameter that is used when LNS or CUPS protocol is selected. Specifies whether to use or not to use SSL (if the server supports TLS server authentication). When this option is chosen, root SSL certificate(s) must be uploaded under the [certificates](/docs/authentication-authorization-accounting/certificates) menu. |
| **certificate** (*list of string*; Default: **none**) | Parameter that is used when LNS or CUPS protocol is selected. Selects an uploaded client certificate (if the server awaits TLS client authentication). If TLS client authentication is not required by the server, use the default "**none**" setting. |
| **interval**(*integer [0..65535]*; Default: ) | Parameter that is used when CUPS protocol is selected. Specifies the interval with which the LoRa Basics Station will query the CUPS server for configuration updates/changes. |

There are a few pre-configured The Things default servers. If you deleted one and want to recover default servers, you can use the command:

```ros
/iot/lora/servers/reset-servers
```

:::warning
Please be warned that resetting servers will delete all previously configured servers as well, so make sure to "save" them beforehand.
:::

## Traffic

This section displays LoRa payloads that were broadcasted by the surrounding nodes.

**Sub-menu:** `/iot/lora/traffic`

| Property | Description |
| :-- | :-- |
| **options** | Allows to configure additional options for the traffic tab: <br/><ul><li>crc-errors (yes &#124; no) → Set to "no" to discard packets that have "crc error" status from appearing in the traffic tab;</li><li>pckt-limit (10...1024) → To limit traffic tab's log list.</li></ul> |
| **clear** | To clear the list (to remove all entries). |

To view the list, use the `print` command:

```ros
[admin@MikroTik] /iot/lora/traffic/print
Columns: TIME, GWID, MSGTYPE, DEVADDR, MVER, FCNT, CRC, TYPE, JOINEUI, DEVEUI
 #  TIME                             GWID  MSGTYPE                DEVADDR      MVER         FCNT  CRC    TY  JOINEUI                  DEVEUI                 
 0  2024-11-08 13:33:28  xxxxxxxxxxxxxxxx  Unconfirmed Data Up    6C B9 XX XX  LoRaWAN R1  59434  Error  Rx                                                  
 1  2024-11-08 13:33:50  xxxxxxxxxxxxxxxx  Rejoin-request                      LoRaWAN R1         Error  Rx                           50 62 9F FE XX XX XX XX
 2  2024-11-08 13:34:09  xxxxxxxxxxxxxxxx  Unconfirmed Data Down  5E 00 XX XX  RFU         41736  Error  Rx                                                  
 3  2024-11-08 13:34:15  xxxxxxxxxxxxxxxx  Rejoin-request                      RFU                Error  Rx                           D9 C2 BD 4B XX XX XX XX
 4  2024-11-08 13:34:55  xxxxxxxxxxxxxxxx  Join-request                        LoRaWAN R1         Error  Rx  A1 AE B1 8A XX XX XX XX  F4 62 81 BE XX XX XX XX
```

To clear the list (to remove all entries), issue the `clear` command:

```ros
[admin@MikroTik] /iot/lora/traffic/clear
```

The Traffic tab displays "LoRa" payloads. As soon as the LoRa interface is enabled with the `/iot/lora/enable [find]` command, all the payloads from the list will be converted into TCP/UDP packets (depending on whether you use UDP 1700 or LNS/CUPS protocol) and forwarded to the configured server.

If you do not wish to use LoRaWAN topology, and if you wish to forward "raw" LoRa payloads to your own server, you have an option to do so, using [MQTT](/docs/internet-of-things/mqtt) or [Fetch](/docs/system-information-and-utilities/fetch) to run the script with an interval of your choice to constantly send the data.

A basic example (first step in the script) on how to convert traffic payloads into a variable called "traffic":

```ros
[admin@MikroTik] > :global traffic;:set traffic [/iot/lora/traffic/print as-value ];put $traffic 
.id=*4f;band=125 kHz;coderate=?/?;counter=890652548;crc=Error;datarate=SF 7;freqhz=868300;gwid=50313xxxxxx;ifcha
in=1;mod=LoRa;msgtype=Proprietary;mver=RFU;rfchain=1;rssi=-116.00;rxcrc=3809;size=213;snr=-12.00;snrmax=-8.25;snrmin=
-14.25;time=2024-11-08 14:39:45;type=Rx
```

## Debugging

If you have issues with the connection, make sure to enable logs:

```ros
/system/logging/add topics=debug,lora
```

This will enable debug logging and help you pinpoint where the potential issue could be. Logs can be viewed using:

```ros
/log/print
```

A successful connection would look like this:

```ros
 13:50:33 lora,info gateway-0 forwarder started
 13:50:38 lora,info [LNS] connecting to wss://eu1.cloud.thethings.network:8887/router-info
 13:50:39 lora,info [LNS] eu1.cloud.thethings.network discovered
 13:50:39 lora,info [LNS] eu1.cloud.thethings.network disconnected
 13:50:39 lora,info [LNS] connecting to wss://eu1.cloud.thethings.network:8887/traffic/eui-xxxx
 13:50:39 lora,info [LNS] eu1.cloud.thethings.network configured
 13:50:52 lora,info gateway-0 forwarder is ready
```

More logging information can be found in our [Log](/docs/diagnostics-monitoring-and-troubleshooting/log) guide.
