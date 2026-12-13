---
title: "MikroTik Tag advertisement formats"
source: https://manual.mikrotik.com/docs/7.24/internet-of-things/bluetooth/mikrotik-beacon-manager/mikrotik-tag-advertisement-formats
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T16:30:16.705Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

##

## 简介 {#introduction}

TG-BT5-XX 标签可在 4 种不同模式下运行：

- 工厂休眠模式
- 配置模式
- 广播模式
- 升级模式

在广播模式下，标签会通过 Bluetooth 广播数据包广播自身信息。具体信息取决于广播数据包类型。

目前，可通过 MikroTik Beacon Manager 应用程序配置的受支持类型如下：

DeviceName、MikroTik、[Eddystone-TLM](https://play.google.com/store/apps/details?id=com.mikrotik.android.bt5&hl=en_US&gl=US&pli=1)、[Eddystone-UID](https://github.com/google/eddystone/tree/master/eddystone-uid) 和 [iBeacon](https://developer.apple.com/ibeacon/)。

Bluetooth 技术在数据交换过程中使用 2 种信道（每种信道使用不同的频率）：

- 数据信道，用于传输数据；
- 广播信道，用于发送广播。

共有 40 个独立的频段（信道），每个频段间隔 2 MHz。37、38 和 39 信道用于广播，0-36 信道用于数据传输。

在广播过程中，BLE 广播数据包会以广播方式发送。该数据包包含 Preamble、Access Address、PDU 和 CRS 字段。

Preamble 和 Access Address 字段有助于接收方检测帧。CRS 字段用于检查错误。PDU 定义数据包本身。

MikroTik 标签支持传统的非连接、非扫描、非定向广播（`ADV_NOCONN_IND`）。在这种情况下，Payload 由 “AdvA”（包含广播方地址信息的字段）和 “AdvData”（包含数据信息的字段）组成。

1 个八位组 = 1 个字节 = 8 位

| 属性 | 说明 |
| --- | --- |
| Preamble | 1 个八位组 |
| Access-Address | 4 个八位组 |
| PDU | <ul><li>PDU Header = 2 个八位组 </li><li>PDU Payload = AdvA（6 个八位组）+AdvData（0...31 个八位组）</li></ul> |
| CRS | 3 个八位组 |

## MikroTik 数据包结构 {#mikrotik-packet-structure}

“AdvData” 字段结构（最多 31 个八位组/字节）：

| 属性 | 说明 | |
| --- | --- | --- |
| Flags | Flags 字段的长度、类型和数据。用于“告知”周围的扫描器设备当前处于什么状态。 | 3 个八位组（<code>020106</code>）： <br/><ul><li> 第 1 个八位组：长度 </li><li> 第 2 个八位组：类型</li><li> 第 3 个八位组：数据</li></ul> |
| Length | 有效载荷的长度。 | 1 个八位组（`15`） |
| Type | 制造商特定数据。 | 1 个八位组（`ff`） |
| ManufacturerData | 公司标识符。 | 2 个八位组（`4F09`） |
| Version | 此广播结构的版本。 | 1 个八位组（uint） |
| UserData | 用户配置的有效载荷部分。 | 1 个八位组（uint） |
| Secret | 有效载荷中可选加密（AES-ECB）的部分。 | <ul><li> secret: salt（用于加密）= 2 个八位组（uint） </li><li> secret: acceleration（有符号 8.8 定点格式的加速度 </li><li> 全部 3 个轴的加速度（0=x, 1=y, 2=z））= 6 个八位组（uint） </li><li> secret: temperature（环境温度，单位为摄氏度，采用有符号 8.8 定点格式）= 2 个八位组（int） </li><li> secret: uptime（运行时间，单位为秒）= 4 个八位组（uint） </li><li> secret: flags（标志位掩码）= 1 个八位组（uint） </li><li> secret: batteryPercentage（电池电量百分比）= 1 个八位组（uint） </li></ul> |

:::info
注意，所有多字节值均采用小端序。也就是说，例如，如果要获取温度值，而第 #14 和第 #15 个八位组将温度表示为“a1 19”（“正”温度）→ 实际温度值将是 (0x19a1)/256 = 25.6 C。
:::
关于如何将 **十六进制** 负载中的值转换为 **十进制** 值的详细示例，将在后面的 **PDU 负载结构** 部分展示。

UserData 和 Secret 字段通过 `flags` 进行配置。在“UserData”部分中，控制“Secret”是否加密的参数称为 `FLAG_ENCRYPTED`。当 `FLAG_ENCRYPTED=0` 时，表示 Secret 未加密（第 6 个八位组中的第 1 位将设置为 0）；当 `FLAG_ENCRYPTED=1` 时，表示 Secret 已加密（第 6 个八位组中的第 1 位将设置为 1）。

在“Secret”部分中，有 7 个 `flags`（第 24 个八位组）：

- `FLAG_REED_SWITCH`（第 1 位 - 若置为 1，表示广播时磁簧开关处于闭合状态）
- `FLAG_ACCEL_TILT`（第 2 位 - 若置为 1，表示该广播是通过倾斜设备发送的）
- `FLAG_ACCEL_FREE_FALL`（第 3 位 - 若置为 1，表示该广播是通过让设备跌落发送的）
- `FLAG_IMPACT_X`（第 4 位 - 若置为 1，表示广播时 x 轴受到冲击）
- `FLAG_IMPACT_Y`（第 5 位 - 若置为 1，表示广播时 y 轴受到冲击）
- `FLAG_IMPACT_Z`（第 6 位 - 若置为 1，表示广播时 z 轴受到冲击）
- `FLAG_ACCEL_DISABLED`（第 7 位 - 若置为 1，表示加速度计已被禁用）
例如，若十六进制消息的第 24 个八位组为 “02”（将 “02” 从**十六进制**转换为**二进制**为 “0010” → 第 2 位置为 1），则说明设备发生了倾斜。若为 “04”（**十六进制** “04” 转**二进制**为 “0100” → 第 3 位置为 1），则说明设备发生了跌落（触发自由落体）。若为 “38”（**十六进制**转**二进制**为 “00111000” → 第 4、5、6 位均置为 1），则说明发送广播时，加速度计在 x/y/z 三个轴上都检测到冲击/唤醒。

更多示例（针对 24 个八位字节的取值）：

- “08” 表示仅 x 轴方向的影响；
- “18” 表示 x 轴和 y 轴方向的影响；
- “28” 表示 x 轴和 z 轴方向的影响；
- “10” 表示仅 y 轴方向的影响；
- “30” 表示 y 轴和 z 轴方向的影响；
- “20” 表示仅 z 轴方向的影响。
- “40” 表示加速度计已禁用。

### MikroTik PDU 载荷结构 {#mikrotik-pdu-payload-structure}

| 八位组 | 值 | | |
| --- | --- | --- | --- |
| 0 | 02 | Flags | Flags 字段的长度 |
| 1 | 01 | Flags | Flags 字段的类型 |
| 2 | 06 | Flags | Flags 字段的数据 |
| 3 | 15 | Length | 载荷的长度 |
| 4 | FF | Type | 厂商自定义数据 |
| 5 | 4F | Company identifier | MikroTik |
| 6 | 09 | Company identifier | MikroTik |
| 7 | 01 | Version | 该广播结构的版本 |
| 8 | 00 | UserData | 载荷中由用户配置的部分 |
| 9 | xx* | Secret | 密钥：salt |
| 10 | xx* | Secret | 密钥：salt |
| 11 | xx* | Secret | 密钥：X 轴加速度 |
| 12 | xx* | Secret | 密钥：X 轴加速度 |
| 13 | xx* | Secret | 密钥：Y 轴加速度 |
| 14 | xx* | Secret | 密钥：Y 轴加速度 |
| 15 | xx* | Secret | 密钥：Z 轴加速度 |
| 16 | xx* | Secret | 密钥：Z 轴加速度 |
| 17 | xx* | Secret | 密钥：温度 |
| 18 | xx* | Secret | 密钥：温度 |
| 19 | xx* | Secret | 密钥：运行时间 |
| 20 | xx* | Secret | 密钥：运行时间 |
| 21 | xx* | Secret | 密钥：运行时间 |
| 22 | xx* | Secret | 密钥：运行时间 |
| 23 | 00 | Secret | 密钥：flags |
| 24 | xx* | Secret | 密钥：batteryPercentage |

\* - 可变

#### 示例 {#example}

以 MikroTik 格式配置的载荷（未加密）示例如下：

| 02010615ff4f090100cea6000000000200a01c91085700005f |
| --- |

**020106**（前 3 个八位组）→ Flags 字段的长度、类型和数据。

**15ff4f09**（第 4、5、6 和 7 个八位组）→ 长度（0x15 **十六进制转十进制** 为 21）。类型（0xff）。公司标识符（0x4f09）。

**01**（第 8 个八位字节）→ 负载结构的当前版本。每个负载都应该是相同的（常量数据）。

**00**（第 9 个八位字节）→ 表示负载未加密。“01”则表示已加密。

**cea6**（第 10 和第 11 个八位字节）→ 盐值。每个新负载都应生成不同的盐值。可用该值检查相同的负载是否以不同方式加密。**该值本身不包含任何有用信息**。如果在不同时间间隔收到的两个负载的盐值相同，说明这两个负载完全相同。可按照与运行时间计算相同的原理计算盐值——见下文。

**0000**（第 12 和第 13 个八位字节）→ 广播时刻 X 轴的加速度 = **0 m/s<sup>2</sup>**。Z 轴的加速度计算请见下文。

**0000**（第 14 和第 15 个八位组）→ 广播时刻 Y 轴加速度 = **0 m/s<sup>2</sup>**。下文的 Z 轴加速度计算可作参考。

**0200**（第 16 和第 17 个八位组）→ 广播时刻 Z 轴加速度 = **0.0078 m/s<sup>2</sup>**。要从十六进制格式中得出十进制值，请按以下步骤操作：

- 如前所述，多字节值为小端序，这意味着要计算实际值，需要交换八位组的位置（交换八位组顺序）。因此第一步是把 0x**0200** 的值交换为 0x**0002**。0x**0002** 从**十六进制**转换为**十进制**的结果为 **02**。
- 请注意，加速度采用有符号 8.8 定点格式（二进制补码），因此实际上需要将结果除以 “256”。第二步是将该值除以 256 →（0x**0002** **hex** 或 **02** **dec**）/256 = 0.0078 m/s<sup>2</sup>。
- X 轴和 Y 轴的加速度也适用相同的计算原理。在本例中，它们恰好为 0 → 0x0000/256=0。

**a01c**（第 18 和第 19 个八位组）→ 标签检测到的温度（摄氏度）= **28.625 C**。温度采用小端序（因为它是多字节值），并且为**有符号 16 位整数[二进制补码] 8.8 定点格式**，因此这里同样适用该 “公式”：
0x1ca0/256=28.625 C。

**91085700**（第 20、21、22、23 个字节）→ 标签运行时间（秒）= **5703825 s**。0x91085700 采用小端序，因此只需将字节交换为 0x00570891，十进制结果即为 5703825。也就是 1584.395833 小时，即 66 天的运行时间。

**00**（第 24 个字节）→ 发送该载荷的触发器（标志）。如果为“**00**”，表示未检测到触发器，该载荷只是周期性广播的载荷（取决于为标签配置的广播间隔）。如果值为“**04**”，则表示设备发生了跌落（触发了自由落体）。有关“flags”和“Secret”的更多信息，请参阅上文的**数据包结构**部分。

**5f**（第 25 个字节）→ 标签的电池电量百分比 = **95 %**。0x**5f** 从十六进制转换为十进制为 95。

:::info
从 v**7.11** 开始，您可以使用 Peripheral Device 部分和/或 Decode-ad 功能查看解码后的值！
:::

```
#### Script for decoding
Add a new script under the "**System>Scripts**" tab and import the script there (for non-encrypted payloads).

# POSIX regex for filtering advertisement Bluetooth addresses. E.g. "^BC:33:AC"
# would only include addresses which start with those 3 octets.
# To disable this filter, set it to ""
:local addressRegex "2C:C8:1B:4B:BB:0A"

# POSIX regex for filtering Bluetooth advertisements based on their data. Same
# usage as with 'addressRegex'.
:local advertisingDataRegex ""

# Signal strength filter. E.g. -40 would only include Bluetooth advertisements
# whose signal strength is stronger than -40dBm.
# To disable this filter, set it to ""
:local rssiThreshold ""

################################## Bluetooth ##################################
:global invertU16 do={
    :local inverted 0
    :for idx from=0 to=15 step=1 do={
        :local mask (1 &lt;&lt; $idx)
        :if ($1 & $mask = 0) do={
            :set $inverted ($inverted | $mask)
        }
    }
    return $inverted
}
:global le16ToHost do={
    :local lsb [:pick $1 0 2]
    :local msb [:pick $1 2 4]
    :return [:tonum "0x$msb$lsb"]
}
:local le32ToHost do={
    :local lsb [:pick $1 0 2]
    :local midL [:pick $1 2 4]
    :local midH [:pick $1 4 6]
    :local msb [:pick $1 6 8]
    :return [:tonum "0x$msb$midH$midL$lsb"]
}
:local from88 do={
    :global invertU16
    :global le16ToHost
    :local num [$le16ToHost $1]
    # Handle negative numbers
    :if ($num & 0x8000) do={
        :set num (-1 * ([$invertU16 $num] + 1))
    }
    # Convert from 8.8. Scale by 1000 since floating point is not supported
    :return (($num * 125) / 32)
}
:local flagStr do={
    :local str ""
    :if ($1 & 0x01) do={ :set $str " switch" }
    :if ($1 & 0x02) do={ :set $str "$str tilt" }
    :if ($1 & 0x04) do={ :set $str "$str free_fall" }
    :if ($1 & 0x08) do={ :set $str "$str impact_x" }
    :if ($1 & 0x10) do={ :set $str "$str impact_y" }
    :if ($1 & 0x20) do={ :set $str "$str impact_z" }
    :if ([:len $str] = 0) do={ :return "" }
    :return [:pick $str 1 [:len $str]]
}
# Find fresh Bluetooth advertisements
:global btOldestAdvertisementTimestamp
:if ([:typeof $btOldestAdvertisementTimestamp] = "nothing") do={
    # First time this script has been run since booting, need to initialize
    # persistent variables
    :set $btOldestAdvertisementTimestamp 0
}
:local advertisements [/iot bluetooth scanners advertisements print detail \
    as-value where \
        epoch > $btOldestAdvertisementTimestamp and \
        address ~ $addressRegex and \
        data ~ $advertisingDataRegex and \
        rssi > $rssiThreshold
]
:local advCount 0
:local lastAdvTimestamp 0
:local advJson ""
:local advSeparator ""
# Remove semicolons from MAC/Bluetooth addresses
:local minimizeMac do={
    :local minimized
    :local lastIdx ([:len $address] - 1)
    :for idx from=0 to=$lastIdx step=1 do={
        :local char [:pick $address $idx]
        :if ($char != ":") do={
            :set $minimized "$minimized$char"
        }
    }
    :return $minimized
}
:foreach adv in=$advertisements do={
    :local address ($adv->"address")
    :local rssi ($adv->"rssi")
    :local epoch ($adv->"epoch")
    :local ad ($adv->"data")
    :local version [:tonum "0x$[:pick $ad 14 16]"]
    :local encrypted [:tonum "0x$[:pick $ad 16 18]"]
    :local salt [$le16ToHost [:pick $ad 18 22]]
    :local accelX [$from88 [:pick $ad 22 26]]
    :local accelY [$from88 [:pick $ad 26 30]]
    :local accelZ [$from88 [:pick $ad 30 34]]
    :local temp [$from88 [:pick $ad 34 38]]
    :local uptime [$le32ToHost [:pick $ad 38 46]]
    :local flags [:tonum "0x$[:pick $ad 46 48]"]
    :local bat [:tonum "0x$[:pick $ad 48 50]"]
    :put ("$advCount: \
        address=$address \
        ts=$epoch \
        rssi=$rssi \
        version=$version \
        encrypted=$encrypted \
        salt=$salt \
        accelX=$accelX \
        accelY=$accelY \
        accelZ=$accelZ \
        temp=$temp \
        uptime=$uptime \
        flags=\"$[$flagStr $flags]\" \
        bat=$bat" \
    )
    :set $advCount ($advCount + 1)
    :set $lastAdvTimestamp $epoch
}
:if ($advCount > 0) do={
    :set $btOldestAdvertisementTimestamp $lastAdvTimestamp
}
```

唯一需要修改的行是：

```
:local addressRegex "2C:C8:1B:4B:BB:0A"
```

即需要填入 tag 的 MAC 地址的那一行。

以任意名称保存脚本，例如 **decode**。

通过命令行界面运行脚本（Winbox/Webfig 中的“**New Terminal**”按钮）：

```ros
[admin@MikroTik] > system script run decode
0: address=2C:C8:1B:4B:BB:0A ts=1662553431348 rssi=-45 version=1 encrypted=0 salt=57919 accelX=3 accelY=-35 accelZ=-70 temp=25535 uptime=1046174 flags="" bat=99
1: address=2C:C8:1B:4B:BB:0A ts=1662553436349 rssi=-40 version=1 encrypted=0 salt=24154 accelX=-19 accelY=-23 accelZ=0 temp=25546 uptime=1046179 flags="" bat=99
2: address=2C:C8:1B:4B:BB:0A ts=1662553446351 rssi=-37 version=1 encrypted=0 salt=37822 accelX=-15 accelY=35 accelZ=15 temp=25550 uptime=1046189 flags="" bat=99
```

如上面的示例所示，该脚本会将所有载荷从**十六进制**格式“转换”为**十进制**格式，并打印到终端中。

还可以进一步修改脚本，将“已解码”的值组织成一条消息，并发送到自选的 EMAIL、MQTT 或 HTTP 服务器，**但是！**请注意，这可能会增加设备负载。因此，运行脚本时需要测试性能。若在服务器端完成解码，对 RouterOS 资源的占用会更少。
:::info
由于不支持浮点数 → 小数点后的每次计算都会“取整”为整数。这就是脚本计算温度和加速度值时**按 1000 缩放**（乘以 **1000**）的原因。
因此，如果看到温度显示为 **temp=25546**，实际温度为 **25.546 C**（25546/1000）；如果看到 **accelZ=15**，则 z 轴方向的实际加速度为 **0.015 m/s<sup>2</sup>**（15/1000）。
:::

## iBeacon 数据包结构 {#ibeacon-packet-structure}

iBeacon 是支持的广播数据包类型之一。有关该协议的更多信息，请参阅[链接](https://en.wikipedia.org/wiki/IBeacon)。

在这种情况下，PDU Payload 由“AdvA”（长度为 6 个八位组）和“AdvData”（包含数据信息的字段）字段组成。旧版 Bluetooth 设备仅支持 31 字节长的信标消息。UUID 长度为 16 字节（MikroTik 默认 UID=b2b98de4-c81c-47c2-b14e-791b3e5587ec）。

“AdvData”字段结构：

| 属性 | 描述 | |
| --- | --- | --- |
| Flags | Flags 字段的长度、类型和数据。用于向周围扫描器“告知”设备处于何种状态。 | 3 个八位组（<code>020106</code>）：<br/><ul><li> 第 1 个八位组 - 长度 </li><li> 第 2 个八位组 - 类型 </li><li> 第 3 个八位组 - 数据 </li></ul> |
| ManufacturerData | 公司标识符 | 4 个八位组（`1aff4c00`） |
| BeaconType | 二级标识符 | 1 个八位组（const） |
| RemainingDataLength | 定义载荷的剩余长度（以字节为单位） | 1 个八位组（const） |
| UserData | 载荷中由用户配置的部分 | <ul><li> Proximity UUID（通用唯一标识符）= 16 个八位组（uint） </li><li> Major Number（特定组标识符）= 2 个八位组（uint） </li><li> Minor Number（特定信标标识符）= 2 个八位组（uint） </li></ul> |
| TxPower | 表示距设备一米处的信号强度 | 1 个八位组（int） |

### iBeacon PDU Payload structure

| Octet | Value | | |
| --- | --- | --- | --- |
| 0 | 02 | Flags | length of the flags field |
| 1 | 01 | Flags | type of the flags field |
| 2 | 06 | Flags | data of the flags field |
| 3 | 1a | ManufacturerData | company identifier |
| 4 | ff | ManufacturerData | company identifier |
| 5 | 4c | ManufacturerData | company identifier |
| 6 | 00 | ManufacturerData | company identifier |
| 7 | 02 | BeaconType | a secondary identifier |
| 8 | 15 | RemainingDataLength | defines the remaining length for the payload in bytes |
| 9 | xx* | UserData | Proximity UUID |
| 10 | xx* | UserData | Proximity UUID |
| 11 | xx* | UserData | Proximity UUID |
| 12 | xx* | UserData | Proximity UUID |
| 13 | xx* | UserData | Proximity UUID |
| 14 | xx* | UserData | Proximity UUID |
| 15 | xx* | UserData | Proximity UUID |
| 16 | xx* | UserData | Proximity UUID |
| 17 | xx* | UserData | Proximity UUID |
| 18 | xx* | UserData | Proximity UUID |
| 19 | xx* | UserData | Proximity UUID |
| 20 | xx* | UserData | Proximity UUID |
| 21 | xx* | UserData | Proximity UUID |
| 22 | xx* | UserData | Proximity UUID |
| 23 | xx* | UserData | Proximity UUID |
| 24 | xx* | UserData | Proximity UUID |
| 25 | xx* | UserData | Major Number |
| 26 | xx* | UserData | Major Number |
| 27 | xx* | UserData | Minor Number |
| 28 | xx* | UserData | Minor Number |
| 29 | xx* | TxPower | indicates the signal strength at one meter from the device |

\* - can vary

## Eddystone-TLM packet structure

Eddystone-TLM is one of the supported advertising packet types. You can find more information about the protocol following the [link](https://github.com/google/eddystone/blob/master/eddystone-tlm/tlm-plain.md).

The PDU Payload, in this case, consists of "AdvA" (that is 6 octets long) and "AdvData" (a field that contains data information) fields. MikroTik default CompleteUUID=03 03 aa fe; ServiceData=11 16 aa fe.

"AdvData" field structure:

| Property | Description | |
| --- | --- | --- |
| Flags | Flags field's length, type and data. Is used to "tell" surrounding scanners in which state the device is in. | 3 octets (<code>020106</code>): <br/><ul><li> 1st octet - length </li><li> 2nd octet - type </li><li> 3d octet - data </li></ul> |
| CommonPayload | part of the advertisement payload that is common for all Eddystone's frame types | <ul><li> CompleteUUID (universally unique identifier) = 4 octets (const) </li><li> ServiceData (<em>16 bit UUID</em> data type) = 4 octets (const) </li><li> FrameType (Value = <code>0x20</code>) = 1 octet (const) </li></ul> |
| TlmPayload | Eddystone-TLM frame payload | <ul><li> Version (TLM version) = 1 octet (const) </li><li> BatteryVoltageMv (Battery voltage, 1 mV/bit) = 2 octets (uint) </li><li> TemperatureC (Beacon temperature in Celsius) = 2 octets (int) </li><li> AdvertisementCount (Advertising PDU count) = 4 octets (uint) </li><li> UptimeCounter (Time since power-on or reboot) = 4 octets (uint) </li></ul> |

### Eddystone-TLM PDU Payload structure

| Octet | Value | | |
| --- | --- | --- | --- |
| 0 | 02 | Flags | length of the flags field |
| 1 | 01 | Flags | type of the flags field |
| 2 | 06 | Flags | data of the flags field |
| 3 | 03 | CommonPayload | CompleteUUID |
| 4 | 03 | CommonPayload | CompleteUUID |
| 5 | aa | CommonPayload | CompleteUUID |
| 6 | fe | CommonPayload | CompleteUUID |
| 7 | 11 | CommonPayload | ServiceData |
| 8 | 16 | CommonPayload | ServiceData |
| 9 | aa | CommonPayload | ServiceData |
| 10 | fe | CommonPayload | ServiceData |
| 11 | 20 | CommonPayload | FrameType |
| 12 | 00 | TlmPayload | Version |
| 13 | xx* | TlmPayload | BatteryVoltageMv |
| 14 | xx* | TlmPayload | BatteryVoltageMv |
| 15 | xx* | TlmPayload | TemperatureC |
| 16 | xx* | TlmPayload | TemperatureC |
| 17 | xx* | TlmPayload | AdvertisementCount |
| 18 | xx* | TlmPayload | AdvertisementCount |
| 19 | xx* | TlmPayload | AdvertisementCount |
| 20 | xx* | TlmPayload | AdvertisementCount |
| 21 | xx* | TlmPayload | UptimeCounter |
| 22 | xx* | TlmPayload | UptimeCounter |
| 23 | xx* | TlmPayload | UptimeCounter |
| 24 | xx* | TlmPayload | UptimeCounter |

\* - can vary

## Eddystone-UID packet structure

Eddystone-UID is one of the supported advertising packet types. You can find more information about the protocol following the [link](https://github.com/google/eddystone/blob/master/eddystone-uid/README.md).

The PDU Payload, in this case, consists of "AdvA" (that is 6 octets long) and "AdvData" (a field that contains data information) fields. MikroTik default CompleteUUID=03 03 aa fe; ServiceData=17 16 aa fe.

"AdvData" field structure:

| Property | Description | |
| --- | --- | --- |
| Flags | Flags field's length, type and data. Is used to "tell" surrounding scanners in which state the device is in. | 3 octets (<code>020106</code>): <ul><li> 1st octet - length </li><li> 2nd octet - type </li><li> 3d octet - data </li></ul> |
| CommonPayload | part of the advertisement payload that is common for all Eddystone's frame types | <ul><li> CompleteUUID (universally unique identifier) = 4 octets (const) </li><li> ServiceData (<em>16 bit UUID</em> data type) = 4 octets (const) </li><li> FrameType (value = <code>0x00</code>) = 1 octet (const) </li></ul> |
| UidPayload | Eddystone-UID frame payload | <ul><li> Ranging Data (calibrated Tx power at 0 m) = 1 octet (int) </li><li> Nspace (unique self-assigned beacon ID namespace) = 10 octets (uint) </li><li> Instance (unique ID within the namespace) = 6 octets (uint) </li><li> RFU1 (reserved for future use, value=<code>0x00</code>) = 1 octet (const) </li><li> RFU2 (reserved for future use, value=<code>0x00</code>) = 1 octet (const) </li></ul> |

### Eddystone-UID PDU Payload structure

| Octet | Value | | |
| --- | --- | --- | --- |
| 0 | 02 | Flags | length of the flags field |
| 1 | 01 | Flags | type of the flags field |
| 2 | 06 | Flags | data of the flags field |
| 3 | 03 | CommonPayload | CompleteUUID |
| 4 | 03 | CommonPayload | CompleteUUID |
| 5 | aa | CommonPayload | CompleteUUID |
| 6 | fe | CommonPayload | CompleteUUID |
| 7 | 17 | CommonPayload | ServiceData |
| 8 | 16 | CommonPayload | ServiceData |
| 9 | aa | CommonPayload | ServiceData |
| 10 | fe | CommonPayload | ServiceData |
| 11 | 00 | CommonPayload | FrameType |
| 12 | xx* | UidPayload | Ranging Data |
| 13 | xx* | UidPayload | Nspace |
| 14 | xx* | UidPayload | Nspace |
| 15 | xx* | UidPayload | Nspace |
| 16 | xx* | UidPayload | Nspace |
| 17 | xx* | UidPayload | Nspace |
| 18 | xx* | UidPayload | Nspace |
| 19 | xx* | UidPayload | Nspace |
| 20 | xx* | UidPayload | Nspace |
| 21 | xx* | UidPayload | Nspace |
| 22 | xx* | UidPayload | Nspace |
| 23 | xx* | UidPayload | Instance |
| 24 | xx* | UidPayload | Instance |
| 25 | xx* | UidPayload | Instance |
| 26 | xx* | UidPayload | Instance |
| 27 | xx* | UidPayload | Instance |
| 28 | xx* | UidPayload | Instance |
| 29 | 00 | UidPayload | RFU1 |
| 30 | 00 | UidPayload | RFU2 |

\* - can vary

## Device Name

When enabled, the tag will broadcast a short payload which contains configured "Device Name".

| Property | Description | |
| --- | --- | --- |
| Flags | Flags field's length, type and data. Is used to "tell" surrounding scanners in which state the device is in. | 3 octets (<code>020106</code>): <ul><li> 1st octet - length </li><li> 2nd octet - type </li><li> 3d octet - data </li></ul> |
| Complette Local Name | part of the advertisement payload, which contains Local Name information. | <ul><li> Length = 1 octet </li><li> AD type = 1 octet </li><li> Name bytes = x octets. </li></ul> |

### Device Name PDU Payload structure

If we configure "Device Name" to be "TG-BT5-OUT":

| Octet | Value | | |
| --- | --- | --- | --- |
| 0 | 02 | Flags | length of the flags field |
| 1 | 01 | Flags | type of the flags field |
| 2 | 06 | Flags | data of the flags field |
| 3 | 0b | Length | Length byte |
| 4 | 09 | AD Type | Complete Local Name type byte |
| 5 | 54 | Name byte #1 | ASCII "T" |
| 6 | 47 | Name byte #2 | ASCII "G" |
| 7 | 2d | Name byte #3 | ASCII "-" |
| 8 | 42 | Name byte #4 | ASCII "B" |
| 9 | 54 | Name byte #5 | ASCII "T" |
| 10 | 35 | Name byte #6 | ASCII "5" |
| 11 | 2d | Name byte #7 | ASCII "-" |
| 12 | 4f | Name byte #8 | ASCII "O" |
| 13 | 55 | Name byte #9 | ASCII "U" |
| 14 | 54 | Name byte #10 | ASCII "T" |
