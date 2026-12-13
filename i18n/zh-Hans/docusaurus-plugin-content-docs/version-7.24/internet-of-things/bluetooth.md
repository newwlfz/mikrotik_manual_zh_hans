---
title: "Bluetooth"
description: 'This page documents MikroTik RouterOS''s Bluetooth IoT functionality, covering Bluetooth channel structure, advertising packet formats, and configuration via the `/iot/bluetooth` submenu. It explains PDU types, antenna selection, and device naming for Bluetooth chip management, with requirements for the iot package or USB-Bluetooth dongle support.'
tags:
  - 'bluetooth'
  - 'iot'
  - 'packet-structure'
source: https://manual.mikrotik.com/docs/7.24/internet-of-things/bluetooth
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T17:29:37.943Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍基于蓝牙的 IoT 示例。可用于配置蓝牙标签跟踪，并将采集的数据集成到 MQTT 和 ThingsBoard。

<DocCardList />

蓝牙是一种短距离无线技术，可通过特定的蓝牙信道广播数据。

共有 40 个不同的频段（信道），每个频段间隔 2 MHz。信道 37、38 和 39 用于主广播，0-36 用于数据传输。

在广播过程中，会广播 BLE 广播数据包。该数据包包含 Preamble、Access Address、PDU 和 CRC 字段。

Preamble 和 Access Address 字段有助于接收方检测帧。CRC 字段用于校验错误。PDU 由 PDU Header 和 PDU Payload 组成。PDU 定义数据包本身。

PDU Header 包含有关 PDU 类型的信息。根据类型的不同，载荷字段可能有所差异。

例如，当 PDU 类型为 ADV\_NOCONN\_IND 时，PDU Payload 由 “AdvA”（包含广播者地址信息的字段）和 “AdvData”（包含数据信息的字段）字段组成：

1 个八位组 = 1 个字节 = 8 位

| 名称 | 长度 |
| :-- | :-- |
| 前导码 | 1 个八位组 |
| Access-Address | 4 个八位组 |
| PDU | <ul><li>PDU Header = 2 个八位组</li><li>PDU Payload = AdvA（6 个八位组）+AdvData（0...31 个八位组）</li></ul> |
| CRC | 3 个八位组 |

PDU 类型有多种：

- ADV\_IND（其负载由 AdvA [6 个八位组] + AdvData [0-31 个八位组] 组成，用于可连接、可扫描的非定向广播）。
- ADV\_NOCONN\_IND（其负载由 AdvA [6 个八位组] + AdvData [0-31 个八位组] 组成，用于不可连接、不可扫描的非定向广播）。
- ADV\_SCAN\_IND（其负载由 AdvA [6 个八位组] + AdvData [0-31 个八位组] 组成，用于可扫描的非定向广播）。
- SCAN\_REQ（其负载由 ScanA [6 个八位组] + AdvA [6 个八位组] 组成，其中 ScanA 字段包含扫描器的地址，AdvA 包含广播器的地址，用于请求 SCAN\_RSP 响应）。
- SCAN\_RSP（其负载由 AdvA [6 个八位组] + ScanRspData [0-31 个八位组] 组成，其中 ScanRspData 可包含来自广播器主机的任意数据，用于响应 SCAN\_REQ 请求）。
- ADV\_DIRECT\_IND（其负载由 AdvA [6 个八位组] + TargetA [6 个八位组] 组成，其中 TargetA 是 PDU 所寻址的目标设备地址字段，用于可连接的定向广播）。
- 等等。

有关数据包结构的更多信息，请参阅[此处](https://www.bluetooth.com/specifications/specs/core-specification/)（蓝牙规范）。

RouterOS 中蓝牙接口的主要用途是监听其他设备（例如 [Bluetooth tags](https://help.mikrotik.com/docs/display/UM/TG-BT5-IN)）广播的蓝牙广播数据包（scanner 功能），或广播广播数据包（advertiser 功能）。

## 配置 {#configuration}

**子菜单：** `/iot/bluetooth`

:::info
对于内置蓝牙芯片的设备（例如 [KNOT](https://mikrotik.com/product/knot) 或 [KNOT Embedded LTE](https://mikrotik.com/product/knot_embedded_lte4)），需要 **iot** 软件包。

如果您的设备为 ARM、ARM64 架构并带有 USB 插槽，可使用 **iot-bt-extra** 软件包，通过 USB 蓝牙适配器启用蓝牙功能。并非所有蓝牙适配器都经过测试。适配器必须支持 **LE 4.0+**。目前尚无“外设”列表。

**Iot** 软件包在 RouterOS 6.48.3 版本中提供。**Iot-bt-extra** 软件包在 RouterOS 7.18 中提供。可从我们的[下载页面](https://mikrotik.com/download)的“Extra packages”下获取它们。
:::

### 设备 {#devices}

在此菜单中，可以查看和设置蓝牙芯片的常规参数：

```ros
/iot/bluetooth/print
Columns: NAME, PUBLIC-ADDRESS, RANDOM-STATIC-ADDRESS, ANTENNA
  #  NAM  PUBLIC-ADDRESS     RANDOM-STATIC-ADD  ANTENNA 
  0  bt1  00:00:00:00:00:00  F4:4E:E8:04:77:3A  internal
/iot/bluetooth/set
```

***注意**：* 公共地址是 IEEE 注册的永久地址。该地址无法更改。在上面的 “print” 示例中，设备未分配公共地址（所有八位组均设为 0）。

可配置的设置如下所示：

| 属性 | 说明 |
| :-- | :-- |
| **antenna**（*string*；默认：internal） | 选择使用内置还是外置 Bluetooth 天线 |
| **name**（*string*；默认：） | Bluetooth 芯片/接口的描述性名称 |
| **random-static-address**（*MAC address*；默认：） | 用户可配置的 Bluetooth 芯片地址 |

可使用以下命令监控芯片统计信息：

```ros
/iot/bluetooth/print stats
Columns: NAME, RX-BYTES, TX-BYTES, RX-ERRORS, TX-ERRORS, RX-EVT, TX-CMD, RX-ACL, TX-ACL
  #  NAM  RX-BYTE  TX-  R  T  RX-EV  TX  R  T
  0  bt1  1857835  235  0  0  46677  45  0  0
```

### Advertisers

在此菜单中，可以配置 Bluetooth 芯片以广播数据包。可通过以下命令查看和设置广播参数：

```ros
/iot/bluetooth/advertisers/print
Flags: X - DISABLED
Columns: DEVICE, MIN-INTERVAL, MAX-INTERVAL, OWN-ADDRESS-TYPE, CHANNEL-MAP, AD-SIZE
#   DEVICE  MIN-INTERVAL  MAX-INTERVAL  OWN-ADDRESS-TYPE  CHANNEL-MAP  AD-SIZE
0 X bt1     1280ms        2560ms        random-static              37        0
                                                                   38         
                                                                   39         
/iot/bluetooth/advertisers/set
```

可配置的设置如下所示：

| 属性 | 说明 |
| :-- | :-- |
| **ad-structures** (*string*; Default: ) | 为广播数据包选择预配置的结构。详情请参阅“AD structures”一节。 |
| **channel-map** (*37 \| 38 \| 39*; Default: 37, 38, 39) | 用于广播的信道。 |
| **disabled** (*yes \| no*; Default: **yes**) | 用于禁用或启用 Bluetooth 芯片广播数据包的选项。 |
| **max-interval** (*integer:*20..10240;** Default: **2560** **ms**) | 广播数据包的最大间隔。 |
| **min-interval** (*integer:*20..10240;** Default: **1280 ms**) | 广播数据包的最小间隔。 |
| **own-address-type** (*public \| random-static \| rpa-fallback-to-public \| rpa-fallback-to-random*; Default: **random-static**) | 将在广播数据包负载中使用的 MAC 地址： <br/><ul><li>public → 使用 IEEE 注册的永久地址。</li><li>random-static → 使用用户可配置的地址（将在下次断电重启后更改）。</li><li>rpa-fallback-to-public → 使用可解析随机私有地址（RPA），仅当接收方拥有我们的身份解析密钥（IRK）时才能解析。如果无法生成 RPA，则改用 public 地址。</li><li>rpa-fallback-to-random → 与“rpa-fallback-to-public”相同，但如果无法生成 RPA，则改用 random-static 地址。</li></ul> |
| **phy** (*1M \| 2M \| CODED*; default: **1M**) | 设置设备在广播期间使用的“物理层”： <br/><ul><li>CODED → 最低速率 125 kbps = 更远距离；</li><li>1M → 标准速率 1 Mbps = 中等距离；</li><li>2M → 最高速率 2 Mbps = 短距离；</li></ul><br/><strong>重要：</strong>CODED 仅由 <a href="https://mikrotik.com/product/knot_embedded_lte4" target="_blank" rel="noopener noreferrer">KNOT Embedded LTE</a> 支持。 <br/> |
| **legacy** (*yes \| no*) | 设置广播类型 → 扩展或传统。 <br/> 使用 <code>legacy=no</code> 时，AD 结构长度可扩展至 191 字节。使用 <code>legacy=yes</code> 时，AD 结构长度限制为 31 字节。 <br/> 传统广播仅使用“主”Bluetooth 信道广播负载。扩展广播同时使用“主”和“次”信道。 <br/> |

***注意**：* 广播数据包将按 *min-interval* \<= **X** \<= *max-interval* 毫秒的间隔进行广播。

### AD 结构 {#ad-structures}

本节用于定义蓝牙芯片将要广播的广播数据包的有效载荷。

目前仅支持 4 种类型：0x08“Shortened Local Name”；0x09“Complete Local Name”；0xFF“Manufacturer Specific Data”；“Service Data”

可通过以下命令查看并设置“AD structures”：

```ros
/iot/bluetooth/advertisers/ad-structures/print
Columns: NAME, TYPE, DATA
#  NAME  TYPE              DATA
0  test  short-local-name  TEST
/iot/bluetooth/advertisers/ad-structures/set 
```

可配置属性如下所示：

| 属性 | 说明 |
| :-- | :-- |
| **data** (*string*; Default: ) | 定义广播数据包载荷中的 AdvData 部分 |
| **name**(*string*; Default: ) | AD 结构的描述性名称 |
| **type** (complete-local-name \| manufacturer-data \| short-local-name \| service-data; Default: ) | 用于设置 AD 结构类型的选项：<br/><ul><li>0x08 “Shortened Local Name”（“text” 格式）</li><li>0x09 “Complete Local Name”（“text” 格式）</li><li>0xFF “Manufacturer Specific Data”（“hex” 格式）</li><li>0x20 “Service Data 32-bit”（“hex” 格式）</li></ul> |

例如，若选择 “Shortened Local Name” 类型，并将 “data” 字段配置为 “TEST” → 载荷的 AdvData 部分将如下所示：

05 08 54 45 53 54（十六进制格式）

，其中第一个八位组 (05) 表示后续字节数（5 字节），第二个八位组 (08) 表示类型（Shortened Local Name）。第 3、4、5 和 6（等）个八位组是“data” [54（十六进制）=**T**（ASCII），45（十六进制）=**E**（ASCII），53（十六进制）=**S**（ASCII），54（十六进制）=**T**（ASCII）]。

“Complete Local Name”类型也是如此。仅 AdvData 载荷中的第二个八位组会不同，并将设置为 09。

对于“Manufacturer Specific Data”类型，需以十六进制格式配置“data”字段。该类型的第二个八位组将设置为 FF。

### Connections

:::info
自 v**7.12beta9** 起可用。
:::

目前仅支持 `central` 角色。不支持 `Peripheral device` 角色以及 `pairing` 和 `encryption` 选项。

可用部分如下：

| 部分 | 说明 |
| :-- | :-- |
| async-data | 用于查看已订阅的数据。 |
| characteristics | 用于查看设备支持的所有特征。 |
| connect | 用于连接处于 `connactable` 状态的设备。 |
| disconnect | 用于断开与设备的连接。 |
| read | 用于读取特征值。 |
| write | 用于写入特征值。 |
| subscribe | 用于订阅特征值。 |
| unsubscribe | 用于取消订阅特征值。 |

要连接处于 `connectable` 状态的 Bluetooth 设备，请使用以下命令（其中 `pdev` 是设备地址）：

```ros
/iot/bluetooth/connections/connect pdev=DC:2C:6E:0F:C0:3D
```

:::info
连接 TG-BT5-IN/OUT 标签时，将磁铁靠近磁性开关，使其进入 `connectable` 状态。
:::

查看已建立的连接：

```ros
/iot/bluetooth/connections/print
```

查看设备特征：

```ros
/iot/bluetooth/connections/characteristics/print
Columns: PDEV, NAME, UUID
 #  PDEV               NAME                              UUID                            
 0  DC:2C:6E:0F:C0:3D  Service Changed                   2a05                            
 1  DC:2C:6E:0F:C0:3D  Database Hash                     2b2a                            
 2  DC:2C:6E:0F:C0:3D  Client Supported Features         2b29                            
 3  DC:2C:6E:0F:C0:3D  Device Name                       2a00                            
 4  DC:2C:6E:0F:C0:3D  Appearance                        2a01                            
...
...
...
```

读取特定特征时，请指定 `pdev` 地址和 `uuid`：

```ros
/iot/bluetooth/connections/read pdev=DC:2C:6E:0F:C0:3D uuid=2a00
```

### Scanners

在此菜单中，可以设置蓝牙芯片的扫描器参数。禁用时，设备将无法再接收广播报告。启用后，可在“Advertising reports”选项卡中监控广播报告（本指南稍后将对此进行说明）。可使用以下命令查看和设置扫描器参数：

```ros
/iot/bluetooth/scanners/print
Flags: X - DISABLED
Columns: DEVICE, TYPE, INTERVAL, WINDOW, OWN-ADDRESS-TYPE, FILTER-POLICY, FILTER-DUPL
ICATES
#   DEVICE  TYPE     INTERVAL  WINDOW  OWN-ADDRESS-TYPE  FILTER-POLICY  FIL
0 X bt1     passive  10ms      10ms    random-static     default        off
/iot/bluetooth/scanners/set
```

可配置属性如下所示：

| 属性 | 说明 |
| :-- | :-- |
| **disabled**（*yes \| no*；默认值：**no**） | 用于禁用或启用蓝牙芯片接收广播报告的选项。 |
| **filter-duplicates**（keep-newest \| keep-oldest \| keep-unique \| off；默认值：**off**） | 用于丢弃来自同一广播者的重复广播的选项：<br/><ul><li>keep-newest → 保留最新的报告（丢弃最旧的）。对于单个 AdvA，仅保留最新的 PDU。</li><li>keep-oldest → 保留最旧的报告（丢弃最新的）。对于单个 AdvA，仅保留最旧的 PDU。此类 PDU 过滤在控制器层面进行，因此是最高效（在能耗/带宽方面）的重复过滤方法。</li><li>keep-unique → 仅显示具有唯一载荷的广播。也就是说，如果发现 1 个或更多相同的载荷（AdvData），则仅显示第一个载荷，而“克隆”载荷将被丢弃/忽略。</li><li>off → 不丢弃重复项。将保留所有具有相同 AdvA 的 PDU。</li></ul><br/><strong>重要：</strong>重复广播报告是指从同一设备地址发送的广播报告。实际数据（载荷中的“AdvData”部分）可能发生变化/不同，在判定重复广播报告时并不将其视为重要因素。也就是说，例如，如果蓝牙接口从同一标签接收到 10 个载荷（载荷逐个到达，间隔 1 秒）：<br/><ul><li> 如果使用“keep-oldest”设置 → 蓝牙接口将仅显示从该标签接收到的第一个载荷（后续 9 个载荷将被过滤掉）。<br/></li><li>如果使用“keep-newest”设置 → 蓝牙接口将仅显示从该标签接收到的最后一个载荷（每个后续载荷都会重写前一个载荷）。</li></ul> |
| **filter-policy**（default \| whitelist *\| no*；默认值：**default**） | 用于设置过滤策略（控制器级广播过滤）的选项：<br/><ul><li>default → 启用此策略后，扫描器将仅接受 ADV_IND、ADV_NOCONN_IND、ADV_SCAN_IND、SCAN_RSP 和 ADV_DIRECT_IND（其中 TargetA 为扫描器自身的蓝牙地址）PDU 类型。</li><li>whitelist → 启用此策略后，扫描器将仅接受由地址已在“Whitelist”部分配置的广播者广播的 ADV_IND、ADV_NOCONN_IND、ADV_SCAN_IND、SCAN_RSP PDU 类型，以及 ADV_DIRECT_IND 类型 PDU（其中 TargetA 为扫描器自身的蓝牙地址）。</li></ul> |
| **interval**（*integer:3..10240*；默认值：**10 ms**） | 扫描器开始扫描下一个广播信道之前的时间。 |
| **own-address-type**（*public \| random-static \| rpa-fallback-to-public \| rpa-fallback-to-random*；默认值：**random-static**） | 扫描请求中使用的地址类型（如果使用主动扫描类型）：<br/><ul><li>public → 使用 IEEE 注册的永久地址。</li><li>random-static → 使用用户可配置的地址（将在下一次断电重启时更改）。</li><li>rpa-fallback-to-public → 使用可解析随机私有地址（RPA），该地址只能通过我们的身份解析密钥（IRK）解析。如果无法生成 RPA，则改用公共地址。</li><li>rpa-fallback-to-random → 与“rpa-fallback-to-public”相同，但如果无法生成 RPA，则改用 random-static 地址。</li></ul> |
| **type**（*active \| passive*；默认值：**passive**） | 定义扫描器类型：<br/><ul><li>active → 如果接收到可扫描的广播，扫描器可发送扫描请求。扫描器可发送 SCAN_REQ 以获取 SCAN_RSP 响应。</li><li>passive → 扫描器仅监听广播，不发送任何数据（例如扫描请求）。</li></ul> |
| **window**（*integer:3..10240*；默认值：**10 ms**） | 扫描器扫描单个广播信道所花费的时间。 |
| **phy**（*1M \| 2M \| CODED*；默认值：**1M**） | 设置设备在扫描期间使用的“物理层”：<br/><ul><li>CODED → 最低速率 125 kbps = 更远的覆盖范围；</li><li>1M → 标准速率 1 Mbps = 中等覆盖范围；</li><li>2M → 最高速率 2 Mbps = 较短覆盖范围；</li></ul><br/><strong>重要：</strong>CODED 仅由 <a href="https://mikrotik.com/product/knot_embedded_lte4" target="_blank" rel="noopener noreferrer">KNOT Embedded LTE</a> 支持。 <br/><br/> |

例如，如果扫描器间隔设置为 20ms，则表示只有在 20ms 之后，设备才会开始扫描队列中的下一个信道。如果扫描器窗口设置为 10ms，则表示设备仅在该 10ms 窗口内扫描每个信道。这意味着它将扫描信道 37 达 10ms（窗口时间），并在再过 10ms 后（20ms[interval]-10ms[window]）开始扫描下一个信道。扫描信道 38 将花费 10ms，再过 10ms 后，设备将开始扫描信道 39。

The scanner will be able to capture both "extended" and "legacy" advertising types at the same time.

### Advertising reports

In this section, it is possible to monitor Bluetooth advertising reports (from the nearby broadcasters). The list is limited to 1024 entries (if the list gets full with 1024 entries, each new payload received will overwrite the "oldest" one). You can monitor advertising reports with the command:

```ros
/iot/bluetooth/scanners/advertisements/print      
Columns: DEVICE, PDU-TYPE, TIME, ADDRESS-TYPE, ADDRESS, RSSI
 #  DEV  PDU-TYPE        TIME                  ADDRES  ADDRESS            RSSI  
 0  bt1  adv-noconn-ind  2021-07-28 09:30:56  public  2C:C8:1B:93:16:49  -24dBm
 1  bt1  adv-noconn-ind  2021-07-28 09:30:56  random  0B:16:17:9E:7B:EF  -60dBm
```

It is possible to set up a filter for the reports with the command:

```ros
/iot/bluetooth/scanners/advertisements/print where  
```

For example, to print reports that are broadcasted by a specific Bluetooth address, use the command:

```ros
/iot/bluetooth/scanners/advertisements/print where address=XX:XX:XX:XX:XX:XX
 # DEVICE    PDU-TYPE       TIME                 ADD... ADDRESS                    RSSI     LENGTH DATA    
79 bt1       adv-noconn-ind 2021-07-28 09:46:38 public XX:XX:XX:XX:XX:XX        -70dBm         30 02010...
80 bt1       adv-noconn-ind 2021-07-28 09:46:43 public XX:XX:XX:XX:XX:XX        -67dBm         30 02010...
81 bt1       adv-noconn-ind 2021-07-28 09:46:44 public XX:XX:XX:XX:XX:XX        -70dBm         28 1bff0...
82 bt1       adv-noconn-ind 2021-07-28 09:46:48 public XX:XX:XX:XX:XX:XX        -75dBm         30 02010...
```

To show only advertising reports that have RSSI stronger than -30 dBm, use the command:

```ros
/iot/bluetooth/scanners/advertisements/print where rssi > -30
 # DEVICE         PDU-TYPE       TIME                 ADDRESS-TYPE ADDRESS                    RSSI     LENGTH DATA       
307 bt1            adv-noconn-ind 2021-07-29 10:11:31 public       2C:C8:1B:93:16:49        -24dBm         22 15ff4f09.>
308 bt1            adv-noconn-ind 2021-07-29 10:11:31 public       2C:C8:1B:93:16:49        -26dBm         22 15ff4f09.>
```

Possible filters (you can filter the list of advertising reports with the help of the following parameters):

| Filter | Description |
| :-- | :-- |
| **address** | Bluetooth advertiser's address |
| **address-type** | Advertiser's address type (for example, public or random) |
| **data** | Advertisement data in hex format (AdvData payload) |
| **device** | Bluetooth chip/interface name |
| **epoch** | Milliseconds since Unix Epoch |
| **filter-comment** | Comment of the matching whitelist filter |
| **length** | Advertisement data length |
| **pdu-type** | Advertisement PDU type |
| **rssi** | Signal strength |
| **time** | Time of the advertisement packet reception |

### Whitelist

In this tab, it is possible to configure a whitelist that is going to be used in the filter policy in the "Scanners" section. In other words, it is an option to specify which Bluetooth addresses are going to be scanned (displayed in the "Advertising reports").

You can view the whitelisted entries with the command:

```ros
/iot/bluetooth/whitelist/print
Columns: DEVICE, ADDRESS-TYPE, ADDRESS
# DEVICE  ADDRESS-TYPE  ADDRESS    
0 bt1     any           *:*:*:*:*:*
```

You can add a new whitelist entry with the command:

```ros
/iot/bluetooth/whitelist/add
```

### Configurable properties

| Property | Description |
| :-- | :-- |
| **address** (*MAC address*; Default: ) | Advertiser's address |
| **address-type** (*any \| public \| random*; Default:) | Advertiser's address type |
| **comment**(*string*; Default: ) | Short description of the whitelisted entry |
| **copy-from** | An option to copy an entry - for more information check the [console commands](/docs/developer-guides/scripting#common-commands) |
| **device** (*bt1*; Default: ) | Select the Bluetooth interface/chip name |
| **disabled** (*yes \| no*; Default: ) | An option to disable or to enable the entry |

:::info
Only 8 whitelisted entries can be added prior to the **7.14beta8** version.  
Starting with the **7.14beta8** version, the whitelist is no longer limited to 8 entries and the address field supports asterisk wildcards.
:::

If, for example, you want to whitelist all MAC addresses that begin with the "DC:2C:..." octets, add an entry using wildcard asterisk characters:

```ros
/iot/bluetooth/whitelist/add address=DC:2C:*:*:*:*
```

Wildcard asterisk cannot be used in-between specific octets, like `AA:*:*:BB:*:*` (it is an invalid entry).

Valid entries would be:

- `AA:BB:CC:DD:*:*`
- `AA:BB:CC:DD:EE:*`
- `AA:*:*:*:*:*`

### Peripheral Devices

This section displays decoded Eddystone TLM, Eddystone UID, iBeacon and MikroTik Bluetooth payloads. If the "Peripheral Devices" capture other beacon types, they will not be decoded.

You can view a decoded list with a `print detail` command:

```ros
/iot/bluetooth/peripheral-devices/print detail 
 0 address-type=public address=60:C0:BF:87:E2:1C name="60:C0:BF:87:E2:1C" persist=no 
   mtik-key="" rssi=-64 
   last-data="0201041BFFCD0960C0BF87E21C025B1F198B21AC62CDAE0045FAFEFE057D7B" 
   last-seen=2023-08-22 11:20:09 beacon-types="" 

 1 address-type=public address=DC:2C:6E:0F:C0:3D name="DC:2C:6E:0F:C0:3D" persist=no 
   mtik-key="" rssi=-47 
   last-data="0303AAFE1716AAFE00E5B2B98DE4C81C47C2B14E7500000000000000" 
   last-seen=2023-08-22 11:20:05 beacon-types=mikrotik,ibeacon,eddystone-uid 
   mtik-version=1 mtik-encrypted=no mtik-acc-x=-0.007G mtik-acc-y=-0.015G 
   mtik-acc-z=-0.007G mtik-temperature=23.808C mtik-battery=100% 
   mtik-uptime=14342160s mtik-flags="" 
   ibeacon-uuid="55555555-5555-5555-5555-222222222222" ibeacon-major=1280 
   ibeacon-minor=512 ibeacon-rssi-at-1m=-68dBm eddy-rssi-at-1m=-27dBm 
   eddy-namespace="b2b98de4c81c47c2b14e" eddy-instance="750000000000" 

 2 address-type=public address=DC:2C:6E:F6:54:7D name="DC:2C:6E:F6:54:7D" persist=no 
   mtik-key="" rssi=-74 
   last-data="0201060303AAFE1116AAFE20000B701549023532D802384F46" 
   last-seen=2023-08-22 11:20:13 beacon-types=eddystone-tlm eddy-version=0 
   eddy-battery-voltage=2.928V eddy-temperature=21.285C eddy-packet-count=37040856 
   eddy-uptime=3724474.2s 

 3 address-type=public address=DC:2C:6E:0F:C0:3E name="DC:2C:6E:0F:C0:3E" persist=no 
   mtik-key="" rssi=-72 last-data="15FF4F0901000214FFFF0200FDFF4F1774E00F000064" 
   last-seen=2023-08-22 11:20:06 beacon-types=mikrotik mtik-version=1 
   mtik-encrypted=no mtik-acc-x=-0.003G mtik-acc-y=0.007G mtik-acc-z=-0.011G 
   mtik-temperature=23.308C mtik-battery=100% mtik-uptime=1040500s mtik-flags="" 

 4 address-type=public address=60:C0:BF:20:9A:50 name="60:C0:BF:20:9A:50" persist=no 
   mtik-key="" rssi=-66 
   last-data="0201041BFF4160C0BF209A50FFA4CA8906E48C0377DCFDD2DF7AF02FFC6AC5" 
   last-seen=2023-08-22 11:20:11 beacon-types="" 
```

You can filter the list, for example, based on the "address" of the device (knowing the MAC-address of the tag):

```ros
/iot/bluetooth/peripheral-devices/print detail where address="DC:2C:6E:0F:C0:3E"
 0 address-type=public address=DC:2C:6E:0F:C0:3E name="my_tag" persist=yes 
   mtik-key="" rssi=-60 last-data="15FF4F090100669DFCFF0600FCFF6117F1E50F000064" 
   last-seen=2023-08-22 11:43:31 beacon-types=mikrotik mtik-version=1 
   mtik-encrypted=no mtik-acc-x=-0.015G mtik-acc-y=0.023G mtik-acc-z=-0.015G 
   mtik-temperature=23.378C mtik-battery=100% mtik-uptime=1041905s mtik-flags=""

/iot/bluetooth/peripheral-devices/print value-list where address="DC:2C:6E:0F:C0:3E"
      address-type: public
           address: DC:2C:6E:0F:C0:3E
              name: my_tag
           persist: yes
          mtik-key: 
              rssi: -71
         last-data: 15FF4F0901002AC60400000004004F17D4E90F000064
         last-seen: 2023-08-22 12:00:06
      beacon-types: mikrotik
      mtik-version: 1
    mtik-encrypted: no
        mtik-acc-x: 0.015G
        mtik-acc-y: 0G
        mtik-acc-z: 0.015G
  mtik-temperature: 23.308C
      mtik-battery: 100%
       mtik-uptime: 1042900s
        mtik-flags: 
```

Or, for example, filter the list based on the beacon type:

```ros
/iot/bluetooth/peripheral-devices/print detail where beacon-types=mikrotik 
 0 address-type=public address=DC:2C:6E:0F:C0:3E name="my_tag" persist=yes 
   mtik-key="" rssi=-69 last-data="15FF4F0901000747020002000100611778E60F000064" 
   last-seen=2023-08-22 11:45:46 beacon-types=mikrotik mtik-version=1 
   mtik-encrypted=no mtik-acc-x=0.007G mtik-acc-y=0.007G mtik-acc-z=0.003G 
   mtik-temperature=23.378C mtik-battery=100% mtik-uptime=1042040s mtik-flags="" 

 7 address-type=public address=2C:C8:1B:4B:BB:0A name="2C:C8:1B:4B:BB:0A" persist=no 
   mtik-key="" rssi=-44 last-data="15FF4F09010077090000FCFFFDFFD519BF9EFF00005B" 
   last-seen=2023-08-22 11:45:53 beacon-types=mikrotik mtik-version=1 
   mtik-encrypted=no mtik-acc-x=0G mtik-acc-y=-0.015G mtik-acc-z=-0.011G 
   mtik-temperature=25.832C mtik-battery=91% mtik-uptime=16752319s mtik-flags="" 
```

Additionally, you have the option to set `persist=yes`, which will make sure that the device/tag stays on the list forever (because devices that stop broadcasting payloads will be timed out after one minute and removed from the list until new payloads start appearing in the air):

```ros
/iot/bluetooth/peripheral-devices/set persist=yes address="DC:2C:6E:0F:C0:3E"
```

You can also set a name for the device, so you can more easily find it on the list, with the command:

```ros
/iot/bluetooth/peripheral-devices/set name="my_tag" address="DC:2C:6E:0F:C0:3E"
```

### Decode-ad

In this menu, you can decode static MikroTik, Eddystone TLM, Eddystone UID and iBeacon payloads.

To decode a payload, just input it into the "data" field:

```ros
/iot/bluetooth/decode-ad data=0201060303AAFE1116AAFE20000B6E158402353AF20238576B 
             type: eddystone-tlm
          version: 0
  battery-voltage: 2.926V
      temperature: 21.515C
     packet-count: 37042930
           uptime: 3724682.7s

/iot/bluetooth/decode-ad data=15FF4F090100032E0100FFFF00004F17C1E80F000064      
         type: mikrotik
      version: 1
    encrypted: no
        acc-x: 0.003G
        acc-y: -0.003G
        acc-z: 0G
  temperature: 23.308C
       uptime: 1042625s
        flags: 
      battery: 100%
```
