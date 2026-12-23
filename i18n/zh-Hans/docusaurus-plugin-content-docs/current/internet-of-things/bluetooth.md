---
sidebar_key: "internet-of-things/bluetooth"
title: "蓝牙"
description: "本页介绍 MikroTik RouterOS 的蓝牙 IoT 功能，涵盖蓝牙通道结构、广播数据包格式，以及通过 `/iot/bluetooth` 子菜单进行的配置。文中说明了 PDU 类型、天线选择与用于蓝牙芯片管理的设备命名，并提出了对 iot 软件包或 USB-Bluetooth 适配器支持的要求。"
tags:
  - 'bluetooth'
  - 'iot'
  - 'packet-structure'
source: https://manual.mikrotik.com/docs/internet-of-things/bluetooth
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "蓝牙"
---

Bluetooth 是一种短距离无线技术，可在特定的 Bluetooth 信道上广播数据。带有 Bluetooth Low Energy 芯片的路由器（例如 [KNOT](https://mikrotik.com/product/knot)）会以三种方式使用它：

- 扫描器接收附近设备（例如 [Bluetooth 标签](./bluetooth/mikrotik-beacon-manager.md)）发出的广播数据包。这是 RouterOS 中 Bluetooth 接口的主要应用。
- 广播器从路由器发出广播数据包。
- 连接用于读取和写入单个设备的特征值。

典型部署是：由 KNOT 监听仓库或冷库中的标签，读取其温度、电池电量和移动触发信息，并将数据转发到服务器。本节页面展示了使用 MQTT、HTTPS、电子邮件和云平台的此类部署，并介绍这些标签及其载荷格式：

<DocCardList />

## 前提条件 {#prerequisites}

- 带有内置 Bluetooth 芯片的设备（例如 [KNOT](https://mikrotik.com/product/knot) 或 [KNOT Embedded LTE](https://mikrotik.com/product/knot_embedded_lte4)）需要 `iot` 软件包。
- 在具有 USB 端口的 ARM 或 ARM64 架构设备上，`iot-bt-extra` 软件包可通过 USB Bluetooth 适配器启用 Bluetooth。适配器必须支持 LE 4.0 或更高版本。并非所有 Bluetooth 适配器都经过测试，也没有可用的受支持适配器列表。

两者均为额外软件包。安装方法请参阅[软件包](../getting-started/installation-and-upgrade/packages.md)。

## 查找路由器周围的设备 {#find-the-devices-around-the-router}

扫描器默认处于禁用状态。请在 KNOT 上为蓝牙设备 `bt1` 启用扫描器：

```ros
/iot/bluetooth/scanners/enable bt1
```

检查扫描器。不带 `X` 标志的条目表示已启用：

```ros
[admin@MikroTik] > /iot/bluetooth/scanners/print detail
0  device=bt1 type=passive interval=100ms window=50ms
   own-address-type=random-static filter-policy=default filter-duplicates=off
   phy=1M
```

使用这些默认设置时，扫描器会被动监听，并接收范围内每台设备的通告。扫描器每收到一台设备，就会在 `peripheral-devices` 列表中生成一条条目。当范围内有许多手机和其他蓝牙设备时，该列表会很长。要仅列出发送 MikroTik 标签负载的设备，请使用 `/iot/bluetooth/peripheral-devices/print where beacon-types~"mikrotik"`。要查看路由器已知的某台设备的全部信息，请按其地址打印该设备的条目：

```ros
[admin@MikroTik] > /iot/bluetooth/peripheral-devices/print detail \
    where address=DC:2C:6E:0F:C0:3D
0  address-type=public address=DC:2C:6E:0F:C0:3D name="DC:2C:6E:0F:C0:3D"
   persist=no mtik-key="" rssi=-45
   last-data="0201060303AAFE1116AAFE20000B9417E1001277A815A4637F"
   last-seen=2026-12-07 12:57:35
   beacon-types=mikrotik,ibeacon,eddystone-uid,eddystone-tlm mtik-version=1
   mtik-encrypted=no mtik-acc-x=0g mtik-acc-y=0g mtik-acc-z=0g
   mtik-temperature=23.937C mtik-battery=94% mtik-uptime=36309485s
   mtik-flags="" ibeacon-uuid="88888888-8888-3333-3333-333333333333"
   ibeacon-major=65535 ibeacon-minor=8 ibeacon-rssi-at-1m=-68dBm
   eddy-rssi-at-1m=-27dBm eddy-namespace="22222222222222222228"
   eddy-instance="000000000003" eddy-version=0 eddy-battery-voltage=2.964V
   eddy-temperature=23.878C eddy-packet-count=1210280 eddy-uptime=36309491.1s
```

RouterOS 可解码 MikroTik、iBeacon、Eddystone-UID 和 Eddystone-TLM 负载，并在条目中显示其值：

- `beacon-types` 列出设备发送的负载类型。
- `mtik-` 值来自 MikroTik 负载：加速度、温度、电池电量、运行时间以及触发该通告的条件。[MikroTik Tag 通告格式](./bluetooth/mikrotik-beacon-manager/mikrotik-tag-advertisement-formats.md) 页面介绍了此负载。
- `ibeacon-` 和 `eddy-` 值来自 iBeacon 和 Eddystone 负载。
- `last-data` 是最后收到的负载，采用十六进制格式；`rssi` 和 `last-seen` 分别显示其信号强度和最近一次收到的时间。

如果设备不发送任何 RouterOS 可解码的负载类型，则其条目中的 `beacon-types` 为空。

### 命名标签并将其保留在列表中 {#name-a-tag-and-keep-it-in-the-list}

RouterOS 在超过一分钟未收到某设备的广播时，会将该设备从列表中移除。要识别自己的标签，并在标签超出范围时保留其条目，请为条目命名并设置 `persist=yes`：

```ros
/iot/bluetooth/peripheral-devices/set \
    [find address=DC:2C:6E:0F:C0:3D] name=cold-room persist=yes
```

```ros
[admin@MikroTik] > /iot/bluetooth/peripheral-devices/print \
    where name=cold-room
Columns: NAME, ADDRESS, RSSI
#  NAME       ADDRESS            RSSI
0  cold-room  DC:2C:6E:0F:C0:3D  -45
```

当持久化设备停止广播时，其条目会保留名称、`rssi`、`last-data` 和 `last-seen`，而解码值会被清除，直到下一次广播到达。持久化条目及其名称在重启后仍会保留。`peripheral-devices` 列表不属于配置导出内容。

脚本使用 `get` 读取解码值。温度以千分之一摄氏度为单位返回：

```ros
[admin@MikroTik] > :put [/iot/bluetooth/peripheral-devices/get \
    [find name=cold-room] mtik-temperature]
23937
```

## 仅接收自己的标签 {#receive-only-your-own-tags}

在默认过滤策略下，扫描器会报告范围内的所有广播设备。若只想接收您选择的设备，请将其地址加入白名单，并将扫描器切换为白名单策略。白名单条目需要包含 Bluetooth 设备、地址类型和地址：

```ros
/iot/bluetooth/whitelist/add device=bt1 address-type=public \
    address=DC:2C:6E:0F:C0:3D comment=cold-room
/iot/bluetooth/scanners/set bt1 filter-policy=whitelist
```

```ros
[admin@MikroTik] > /iot/bluetooth/whitelist/print
Columns: DEVICE, ADDRESS-TYPE, ADDRESS
# DEVICE  ADDRESS-TYPE  ADDRESS
;;; cold-room
0 bt1     public        DC:2C:6E:0F:C0:3D
```

扫描器随后只接受来自与已启用白名单条目匹配的地址的广播。广播报告和 `peripheral-devices` 列表仅包含这些设备；其他设备在对应条目超时后会从 `peripheral-devices` 列表中移除。地址类型也必须匹配：`address-type=random` 的条目不会匹配使用公共地址的标签。使用 `address-type=any` 可匹配两种类型。

要将一组地址加入白名单，请用星号代替最后几个字节。该条目匹配所有以 `DC:2C:6E` 开头的地址：

```ros
/iot/bluetooth/whitelist/add device=bt1 address-type=any \
    address=DC:2C:6E:*:*:* comment="MikroTik tags"
```

```ros
[admin@MikroTik] > /iot/bluetooth/whitelist/print
Columns: DEVICE, ADDRESS-TYPE, ADDRESS
# DEVICE  ADDRESS-TYPE  ADDRESS
;;; cold-room
0 bt1     public        DC:2C:6E:0F:C0:3D
;;; MikroTik tags
1 bt1     any           DC:2C:6E:*:*:*
```

星号通配符不能位于具体八位组之间：`AA:*:*:BB:*:*` 是无效条目。有效条目为：

- `AA:BB:CC:DD:*:*`
- `AA:BB:CC:DD:EE:*`
- `AA:*:*:*:*:*`

## 读取广播报告 {#read-the-advertising-reports}

扫描器将收到的每个广播数据包存储为一条广播报告。以紧凑表格打印这些报告：

```ros
[admin@MikroTik] > /iot/bluetooth/scanners/advertisements/print \
    proplist=time,address,rssi,length
Columns: TIME, ADDRESS, RSSI, LENGTH
#  TIME                 ADDRESS            RSSI    LENGTH
;;; cold-room
0  2026-12-07 12:57:59  DC:2C:6E:0F:C0:3D  -41dBm      25
;;; cold-room
1  2026-12-07 12:58:05  DC:2C:6E:0F:C0:3D  -42dBm      30
;;; cold-room
2  2026-12-07 12:58:05  DC:2C:6E:0F:C0:3D  -42dBm      31
;;; cold-room
3  2026-12-07 12:58:09  DC:2C:6E:0F:C0:3D  -42dBm      25
;;; cold-room
4  2026-12-07 12:58:19  DC:2C:6E:0F:C0:3D  -52dBm      25
;;; cold-room
5  2026-12-07 12:58:29  DC:2C:6E:0F:C0:3D  -46dBm      25
```

每条报告的 `;;;` 行是与该广播者匹配的白名单条目的注释。相同文本位于该报告的 `filter-comment` 属性中。

该列表最多可容纳 1024 个条目。列表已满时，每条新报告都会覆盖最旧的报告。要清空列表，请运行 `/iot/bluetooth/scanners/advertisements/clear`。

报告的每个属性都可以用作筛选条件。例如，打印某个地址的报告，或信号强度高于 -40 dBm 的报告：

```ros
/iot/bluetooth/scanners/advertisements/print \
    where address=DC:2C:6E:0F:C0:3D
/iot/bluetooth/scanners/advertisements/print where rssi > -40
```

`print detail` 显示报告的所有属性，其中有效载荷位于 `data` 属性中。报告的 [CLI 参考](../cli-reference/iot/bluetooth/scanners/advertisements.md) 介绍了每个属性。

## 减少重复报告 {#reduce-duplicate-reports}

每隔几秒广播一次的标签会用同一地址的报告填满报告列表。扫描仪的 `filter-duplicates` 设置决定保留其中哪些报告。重复广播报告是指从同一设备地址发出的广播报告。数据（载荷中的 AdvData 部分）可能不同，判定重复时不考虑该数据，但 `keep-unique` 除外。例如，当 Bluetooth 接口依次收到来自同一标签的 10 个载荷时：

- 使用 `keep-oldest` 时，列表仅显示从该标签收到的第一个载荷，后续的 9 个载荷会被过滤掉。
- 使用 `keep-newest` 时，列表仅显示从该标签收到的最后一个载荷，因为每个载荷都会替换前一个载荷。
- 使用 `keep-unique` 时，列表显示数据与该标签已收到的载荷不同的所有载荷。完全相同的副本会被丢弃。
- 使用默认值 `off` 时，列表显示全部 10 个载荷。

如需为每个标签保留一条最新报告，请使用 `keep-newest`：

```ros
/iot/bluetooth/scanners/set bt1 filter-duplicates=keep-newest
```

```ros
[admin@MikroTik] > /iot/bluetooth/scanners/advertisements/print detail
0  ;;; cold-room
   device=bt1 pdu-type=adv-noconn-ind time=2026-12-07 12:59:49
   epoch=1796648389676ms address-type=public address=DC:2C:6E:0F:C0:3D
   rssi=-52dBm length=25
   data="02010615ff4f09010099b9000000000000e117790a2a02405e" phy=1M
   phy-secondary=NONE legacy=yes filter-comment="cold-room"
```

## 解码载荷 {#decode-a-payload}

`decode-ad` 命令用于解码以十六进制格式提供的 MikroTik、iBeacon、Eddystone-UID 或 Eddystone-TLM 载荷，例如广播报告中的 `data`。该命令会打印它所识别到的载荷类型的各项值：

```ros
[admin@MikroTik] > /iot/bluetooth/decode-ad \
    data=02010615ff4f090100f147000000000000f0176b042a02405e
         type: mikrotik
      version: 1
    encrypted: no
        acc-x: 0g
        acc-y: 0g
        acc-z: 0g
  temperature: 23.937C
       uptime: 36308075s
        flags:
      battery: 94%
```

```ros
[admin@MikroTik] > /iot/bluetooth/decode-ad \
    data=0201061aff4c00021588888888888833333333333333333333ffff0008bc
        type: ibeacon
        uuid: 88888888-8888-3333-3333-333333333333
       major: 65535
       minor: 8
  rssi-at-1m: -68dBm
```

对于 `peripheral-devices` 列表中的每个设备，显示的值相同。

标签可以对自己的 MikroTik 载荷进行加密。对于加密的载荷，`decode-ad` 会显示 `encrypted: yes` 和全零值。要解码这些值，请在 `key` 参数中提供该标签的密钥（32 个十六进制字符）。`peripheral-devices` 条目中的 `mtik-key` 属性即为该标签的密钥。

## 从路由器广播 {#advertise-from-the-router}

广播器配置蓝牙芯片以广播广播数据包。数据包的有效载荷由 AD 结构组成。支持四种类型：Shortened Local Name、Complete Local Name、Service Data 和 Manufacturer Specific Data。

使用路由器广播的名称创建 AD 结构：

```ros
/iot/bluetooth/advertisers/ad-structures/add name=beacon-name \
    type=short-local-name data=KNOT
```

```ros
[admin@MikroTik] > /iot/bluetooth/advertisers/ad-structures/print
Columns: NAME, TYPE, DATA
#  NAME         TYPE              DATA
0  beacon-name  short-local-name  KNOT
```

在广播器中选择该结构，并启用默认禁用的广播器：

```ros
/iot/bluetooth/advertisers/set bt1 ad-structures=beacon-name \
    disabled=no
```

```ros
[admin@MikroTik] > /iot/bluetooth/advertisers/print detail
0  device=bt1 min-interval=1280ms max-interval=2560ms
   own-address-type=random-static channel-map=37,38,39 phy=1M legacy=yes
   ad-size=6 ad-structures=beacon-name
```

广播数据包每隔 `min-interval` 到 `max-interval` 毫秒广播一次。`ad-size` 显示有效载荷的大小，单位为字节。

当使用 Shortened Local Name 类型且 `data=KNOT` 时，载荷的 AdvData 部分以十六进制格式表示如下：

```text
05 08 4B 4E 4F 54
```

第一个字节（`05`）表示后续的字节数（5 字节），第二个字节（`08`）表示类型（Shortened Local Name）。其余字节为数据：在 ASCII 中，`4B` 是 K，`4E` 是 N，`4F` 是 O，`54` 是 T。

Complete Local Name 类型同理。只有 AdvData 载荷中的第二个字节不同，设置为 `09`。对于 Manufacturer Specific Data 类型，以十六进制格式配置 `data` 字段，从公司 ID 的两个字节开始。该类型的第二个字节设置为 `FF`。

可在 `ad-structures` 中选择多个结构，用逗号分隔。使用传统广播（`legacy=yes`，默认值）时，载荷限制为 31 字节，超出长度的结构列表会被拒绝。[advertiser CLI 参考](../cli-reference/iot/bluetooth/advertisers.md) 介绍了扩展广播和其他设置。

## 连接设备 {#connect-to-a-device}

仅支持 `central` 角色。不支持 `peripheral device` 角色、`pairing` 和 `encryption` 选项。

`/iot/bluetooth/connections` 菜单包含以下命令和列表：

- `connect` - 连接到处于 `connectable` 状态的设备。
- `disconnect` - 断开与设备的连接。
- `characteristics` - 查看设备支持的所有特征。
- `read` - 读取特征值。
- `write` - 写入特征值。
- `subscribe` - 订阅特征值。
- `unsubscribe` - 取消订阅特征值。
- `async-data` - 查看已订阅的数据。

要连接处于 `connectable` 状态的 Bluetooth 设备，请使用以下命令（其中 `pdev` 是设备地址）：

```ros
/iot/bluetooth/connections/connect pdev=DC:2C:6E:0F:C0:3D
```

设备必须位于 `peripheral-devices` 列表中，因此必须先启用扫描器，并让它接收到该设备。`pdev` 也接受 `peripheral-devices` 条目的名称。如果无法建立连接，命令将以 `failure: Connection failed` 结束。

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

## 技术细节 {#technical-details}

### Bluetooth 设备及其地址 {#bluetooth-device-and-its-addresses}

`/iot/bluetooth` 菜单列出路由器的 Bluetooth 芯片，并设置每个芯片的名称、天线和随机静态地址：

```ros
[admin@MikroTik] > /iot/bluetooth/print
Columns: NAME, PUBLIC-ADDRESS, RANDOM-STATIC-ADDRESS, ANTENNA
# NAME  PUBLIC-ADDRESS     RANDOM-STATIC-ADDRESS  ANTENNA
0 bt1   00:00:00:00:00:00  FF:76:87:3A:B8:CC      internal
```

公共地址是 IEEE 注册的永久地址。该地址无法更改。在此输出中，设备未分配公共地址（所有八位组均设为 0）。

随机静态地址是用户可配置的地址。其最高两位必须为 1，因此第一个八位组为 `C0` 或更高。该地址存储在配置中，重启后保持不变。

扫描器和广播器各自都有一个 `own-address-type` 设置，用于选择芯片使用哪种地址：公共地址、随机静态地址，或可解析私有地址（RPA）——只有持有路由器身份解析密钥（IRK）的接收方才可解析该地址。当 `type=active` 时，扫描器在扫描请求中使用其地址。广播器在广播数据包的 AdvA 字段中使用其地址。

### 芯片计数器 {#chip-counters}

`print stats` 显示 Bluetooth 芯片的流量计数器：

```ros
[admin@MikroTik] > /iot/bluetooth/print stats
Columns: NAME, RX-BYTES, TX-BYTES, RX-ERRORS, TX-ERRORS, RX-EVT, TX-CMD,
         RX-ACL, TX-ACL
# NAME  RX-BYTES  TX-BYTES  RX-ERRORS  T  RX-EVT  TX-CMD  RX-ACL  TX-ACL
0 bt1    1791271      3919          0  0   36807     799       0       0
```

要将计数器清零，运行 `/iot/bluetooth/reset-counters bt1`。

### 扫描间隔和窗口 {#scan-interval-and-window}

扫描器 `interval` 是扫描器开始扫描下一个广播信道之前的时间。`window` 是扫描器扫描单个广播信道所用的时间。窗口不能长于间隔。

例如，如果扫描器间隔设置为 20 ms，设备仅在 20 ms 后才开始扫描序列中的下一个信道。如果扫描器窗口设置为 10 ms，设备仅在该 10 ms 窗口内扫描每个信道。设备扫描信道 37 持续 10 ms（即窗口时间），并在再过 10 ms 后开始扫描下一个信道（即 20 ms 间隔减去 10 ms 窗口）。扫描信道 38 需要 10 ms，再过 10 ms 后，设备开始扫描信道 39。

被动扫描器仅监听。主动扫描器（`type=active`）在收到可扫描广播时还会发送扫描请求（SCAN_REQ），以获取广播器的扫描响应（SCAN_RSP）。

### 物理层和广播类型 {#physical-layer-and-advertising-type}

扫描器和广播器的 `phy` 设置用于选择物理层：

- `CODED` - The lowest rate of 125 kbps, longer range.
- `1M` - The standard rate of 1 Mbps, average range.
- `2M` - The highest rate of 2 Mbps, short range.

`CODED` is supported by the [KNOT Embedded LTE4 (EC25)](https://mikrotik.com/product/knot_embedded_lte4) and the L14G KNOT Gateways: [LR8](https://mikrotik.com/product/knot_gateway_lr8) and [HL9](https://mikrotik.com/product/knot_gateway_hl). A device whose chip does not support the selected physical layer refuses the setting with `target phy is not supported`.

The advertiser sends legacy or extended advertising, selected with `legacy`. Legacy advertising uses only the primary Bluetooth channels to advertise the payload. Extended advertising uses primary and secondary channels at the same time. The scanner captures both extended and legacy advertising at the same time. The `legacy`, `phy` and `phy-secondary` properties of an advertising report show how the packet was sent.

### Advertising channels and packets

Bluetooth Low Energy uses 40 unique bands (channels), and each band has a 2 MHz separation. Channels 37, 38, and 39 are used for primary advertising, and 0-36 are used for data transmission.

During the advertising process, the BLE advertising packet is broadcast. This packet contains the Preamble, Access Address, PDU and CRC fields.

The Preamble and Access Address fields help the receiver detect frames. The CRC field is used to check errors. The PDU consists of the PDU Header and the PDU Payload. The PDU defines the packet itself.

The PDU Header contains information about the PDU type. Based on the type, the payload fields differ.

For example, when the PDU type is ADV_NOCONN_IND, the PDU Payload consists of the AdvA field (the address of the advertiser) and the AdvData field (the data). One octet is one byte, 8 bits:

| Name | Length |
| :-- | :-- |
| Preamble | 1 octet |
| Access Address | 4 octets |
| PDU | PDU Header (2 octets) and PDU Payload: AdvA (6 octets) and AdvData (0 to 31 octets) |
| CRC | 3 octets |

The PDU types include:

- ADV_IND - The payload consists of AdvA (6 octets) and AdvData (0 to 31 octets). It is used for connectable, scannable undirected advertising.
- ADV_NOCONN_IND - The payload consists of AdvA (6 octets) and AdvData (0 to 31 octets). It is used for non-connectable, non-scannable undirected advertising.
- ADV_SCAN_IND - The payload consists of AdvA (6 octets) and AdvData (0 to 31 octets). It is used for scannable, undirected advertising.
- SCAN_REQ - The payload consists of ScanA (6 octets), the address of the scanner, and AdvA (6 octets), the address of the advertiser. It is used to request a SCAN_RSP response.
- SCAN_RSP - The payload consists of AdvA (6 octets) and ScanRspData (0 to 31 octets). ScanRspData can contain any data from the host of the advertiser. It is used to respond to a SCAN_REQ request.
- ADV_DIRECT_IND - The payload consists of AdvA (6 octets) and TargetA (6 octets), the address of the device that the PDU is addressed to. It is used for connectable, directed advertising.

The filter policy of the scanner works on these PDU types at the controller level. With either policy the scanner accepts ADV_DIRECT_IND PDUs whose TargetA is the Bluetooth address of the scanner. The ADV_IND, ADV_NOCONN_IND, ADV_SCAN_IND and SCAN_RSP PDUs are accepted from every advertiser with the `default` policy, and only from whitelisted advertisers with the `whitelist` policy.

数据包结构在 [Bluetooth Core Specification](https://www.bluetooth.com/specifications/specs/core-specification/) 中描述。

All settings and commands are described in the CLI reference: [`/iot/bluetooth`](./bluetooth.md), [scanners](../cli-reference/iot/bluetooth/scanners.md), [advertisements](../cli-reference/iot/bluetooth/scanners/advertisements.md), [whitelist](../cli-reference/iot/bluetooth/whitelist.md), [peripheral-devices](../cli-reference/iot/bluetooth/peripheral-devices.md), [decode-ad](../cli-reference/iot/bluetooth/decode-ad.md), [advertisers](../cli-reference/iot/bluetooth/advertisers.md), [ad-structures](../cli-reference/iot/bluetooth/advertisers/ad-structures.md) and [connections](../cli-reference/iot/bluetooth/connections.md).
