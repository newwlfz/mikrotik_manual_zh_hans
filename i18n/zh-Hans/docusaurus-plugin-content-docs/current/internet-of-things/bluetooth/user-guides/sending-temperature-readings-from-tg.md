---
sidebar_key: "internet-of-things/bluetooth/user-guides/sending-temperature-readings-from-tg"
sidebar_position: 7
title: "将 TG-BT5-OUT 标签的温度读数发送到 ThingsBoard"
source: https://manual.mikrotik.com/docs/internet-of-things/bluetooth/user-guides/sending-temperature-readings-from-tg
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "将 TG-BT5-OUT 标签的温度读数发送到 ThingsBoard"
---

## 简介 {#introduction}

我们的 [TG-BT5-OUT](https://mikrotik.com/product/tg_bt5_out) Bluetooth 标签型号内置温度传感器。这意味着它可用于测量周围温度。

温度值会被“写入”标签通过 Bluetooth 广播信道广播的广播载荷中。根据标签的配置方式，标签可以定期广播该载荷，也可以在检测到触发器时广播，或两者同时进行。有关标签配置选项的更多信息，请参阅[相关章节](/docs/internet-of-things/bluetooth/mikrotik-beacon-manager)。

在 **IoT>Bluetooth>Advertising reports** 选项卡下，可以使用我们的 [KNOT](https://mikrotik.com/product/knot) 型号查看/显示载荷：

![WinBox Bluetooth Advertising reports tab listing advertisement payloads from the tag](/img/f27669ef09b2c2b0.webp)

载荷将显示在“Advertisement (hex)”字段中，格式为**十六进制**。

当标签配置为 MikroTik 格式时，载荷的第 14 和第 15 个八位组表示在广播时“感知”到的温度（环境温度，单位为摄氏度，采用**有符号 16 位整数[二进制补码] 8.8 定点格式**）。

下面展示了 MikroTik 格式的载荷示例：

| 15ff4f09010032a500000000ffff `5019` bd5954000061 |
| --- |

请注意，载荷中的所有多字节值均为小端序。因此，如果 #14 和 #15 八位组所表示的温度为“**50 19**” → 则需要调换八位组的位置，即 0x**1950**。

温度为正时：

读取到的温度为 0x**1950**（十六进制） → **6480**（十进制）。要得到实际温度值，请将结果除以 256 → 6480/256=**25.31 C**。

负温度：

读取到的温度为 0x**FE80**（十六进制）。请注意，此处使用的是**二进制补码格式** → **-384**（有符号二进制补码的十进制值）。要得到实际温度值，请将结果除以 256 → -384/256=**-1.5 C**。

借助这些知识，即可利用 RouterOS 脚本将接收到的有效载荷组织成一条消息，并发送到 MQTT/HTTP 服务器。建议由服务器负责将 **十六进制** 格式转换为 **十进制** 格式。**但是！** 如果你愿意增加 RouterOS 设备的负载，也可以使用 RouterOS 脚本将 **十六进制** 值转换为 **十进制** 格式（这会增加设备负载，并可能影响 RouterOS 性能 → 建议在服务器上转换值，而不是在 RouterOS 上）。本指南通过向 [ThingsBoard](https://thingsboard.io/) 发送 MQTT 消息来实现目标。

## ThingsBoard 服务器和 MQTT 配置 {#thingsboard-server-and-mqtt-configuration}

您需要拥有一个正在运行的 ThingsBoard 服务器。要设置服务器，请参阅 [ThingsBoard 安装指南](https://thingsboard.io/docs/installation/)。您可以将服务器本地安装到一台机器上，或使用其云解决方案。

服务器准备就绪后，你需要对其进行配置，以便能够接收 MQTT 消息。请参阅 [ThingsBoard 配置](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration) 链接，以设置你的“设备”。

## RouterOS configuration

请查看[此链接](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration)，了解如何根据 ThingsBoard 服务器所使用的设备凭证来设置 MQTT 代理。

设置代理后，请确认蓝牙标签正在广播信息，如上图 **IoT>Bluetooth>Advertising reports** 选项卡所示。

### 脚本 {#script}

将以下脚本粘贴到 **System>Scripts>Add** 中：

```ros
## Required packages: iot

################################ Configuration ################################
## Name of an existing MQTT broker that should be used for publishing
 :local broker "tb"

## MQTT topic where the message should be published
 :local topic "v1/devices/me/telemetry"

 # Interface whose MAC should be used as 'Locator ID'
:local locatorIface "ether1"

## POSIX regex for filtering advertisement Bluetooth addresses. E.g. "^BC:33:AC"
## would only include addresses which start with those 3 octets.
## To disable this filter, set it to ""
:local addressRegex "2C:C8:1B:4B:BB:0A"

## POSIX regex for filtering Bluetooth advertisements based on their data. Same
## usage as with 'addressRegex'.
:local advertisingDataRegex ""

## Signal strength filter. E.g. -40 would only include Bluetooth advertisements
## whose signal strength is stronger than -40dBm.
## To disable this filter, set it to ""
:local rssiThreshold ""

####The lines below are used for the data conversion from hex to dec###

    :global invertU16 do={
        :local inverted 0
        :for idx from=0 to=15 step=1 do={
            :local mask (1 << $idx)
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

################################## Bluetooth ##################################
:put ("[*] Gathering Bluetooth info...")
:global btOldestAdvertisementTimestamp
:if ([:typeof $btOldestAdvertisementTimestamp] = "nothing") do={
    # First time this script has been run since booting, need to initialize
    # persistent variables
    :set $btOldestAdvertisementTimestamp 0
}
:local btProcessingStart [/system clock get time]
:local advertisements [/iot bluetooth scanners advertisements print detail \
    as-value where \
        epoch > $btOldestAdvertisementTimestamp and \
        address ~ $addressRegex and \
        data ~ $advertisingDataRegex and \
        rssi > $rssiThreshold
]
:local advJson ""
:local advCount 0
:local advSeparator ""
:local lastAdvTimestamp 0
## Remove semicolons from MAC/Bluetooth addresses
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
    :local ts ($adv->"epoch")
    :local rssi ($adv->"rssi")
    :local ad ($adv->"data")
    :local tempf [:pick ($adv->"data") 28 32]

#The line below will set temperature in hexadecimal format, like "0x1950"
    :local temp ([:pick $tempf 2 4].[:pick $tempf 0 2])

#The line below will set temperature in decimal format, like "25313". It is commented with "#", so if you wish to use it instead of the hexadecimal format value, comment the line above and uncomment the line below > remove "#" from the line below and add "#" to the line above.

##    :local temp [$from88 [:pick $ad 28 32]]

    :local obj "{\
        \
           \"ts\":$ts,\
           \"values\":{\
            \"id\":\"$[$minimizeMac address=$address]\",\
            \"rssi\":\"$rssi\",\
            \"temp\":\"$temp\",\
            \"ad\":\"$ad\"\
            }\
        }"
    :set $advCount ($advCount + 1)
    :set $lastAdvTimestamp $ts
    # Ensure that the last object is not terminated by a comma
    :set $advJson "$advJson$advSeparator$obj"
    :if ($advSeparator = "") do={
        :set $advSeparator ","}
}

:if ($advCount > 0) do={

    :set $btOldestAdvertisementTimestamp $lastAdvTimestamp

}

:put ("[*] Found $advCount new advertisements \
    (processing time: $[([/system clock get time] - $btProcessingStart)])")

#################################### MQTT #####################################
:local message \
    "[$advJson]"
:log info "$message";
:put ("[*] Total message size: $[:len $message] bytes")
:put ("[*] Sending message to MQTT broker...")
/iot mqtt publish broker=$broker topic=$topic message=$message
:put ("[*] Done")
```

**更改 broker 的名称**，即你在引号内为 MQTT broker 选定的名称（示例中将其命名为 **tb**）：

```ros
 :local broker "tb"
```

ThingsBoard 使用的默认主题如下（无需更改）：

```ros
 :local topic "v1/devices/me/telemetry"
```

**更改 MAC 地址**：将你要监控的标签的 MAC 地址改为新地址（示例中为 **2C:C8:1B:4B:BB:0A**）：

```ros
:local addressRegex "2C:C8:1B:4B:BB:0A"
```

以下各行将提取载荷的第 14 和第 15 个八位字节，并将值从“ABCD”“重新组织”为“CDAB”（按照 **简介** 部分的示例，从“**5019**”变为“**1950**”）→ 简单来说，就是将消息中的温度按**十六进制**格式组织：

```ros
    :local tempf [:pick ($adv->"data") 28 32]
    :local temp ([:pick $tempf 2 4].[:pick $tempf 0 2])
```

第二种方案是使用 RouterOS 将温度从**十六进制**格式转换为**十进制**格式（如需保留十六进制格式，请忽略此步骤）。具体做法是：对上一行进行“注释”（添加 `#`）（或将其完全删除），并对下一行“取消注释”（移除 `#`），如下所示：

```ros
#  :local temp ([:pick $tempf 2 4].[:pick $tempf 0 2])
    :local temp [$from88 [:pick $ad 28 32]]
```

由于不支持浮点数 → 小数点后的每次计算都会被“向上取整”为整数。因此，脚本会**按 1000 倍缩放**（乘以 **1000**）来计算温度，结果温度将显示为“**25546**”（即 25.546 C）。可添加额外的脚本来设置小数点（但请记住，额外操作会增加设备负载），也可以在服务器本身上完成。

所发布的 MQTT 消息结构如下节所示（无需更改）：

```ros
    :local obj "{\
        \
           \"ts\":$ts,\
           \"values\":{\
            \"id\":\"$[$minimizeMac address=$address]\",\
            \"rssi\":\"$rssi\",\
            \"temp\":\"$temp\",\
            \"ad\":\"$ad\"\
            }\
        }"
```

按上述示例构造的消息将以 JSON 显示（唯一真正需要关注的值是“timestamp”→ “ts” 和 “temperature”→ “temp”，因此可随意删除其他参数）。如果温度按**十六进制**格式计算，消息将如下所示：

```json
[
  {
    "ts": 1661333913375,
    "values": {
      "id": "2CC81B4BBB0A",
      "rssi": "-43",
      "temp": "1939",
      "ad": "15ff4f0901002de0ffff010000003919877c54000061"
    }
  }
]
```

如果温度按**十进制**格式计算，则如下所示：

```json
[
  {
    "ts": 1661333913375,
    "values": {
      "id": "2CC81B4BBB0A",
      "rssi": "-43",
      "temp": "25222",
      "ad": "15ff4f0901002de0ffff010000003919877c54000061"
    }
  }
]
```

请提供脚本内容（或附上文件）：「Save the script and run it:」后面没有脚本。收到后我会先把它保存为文件，再执行并反馈输出。

```ros
[admin@MikroTik] > system script run name_of_the_script
[*] Gathering system info...
[*] Gathering Bluetooth info...
[*] Found 1 new advertisements (processing time: 00:00:00)
[*] Total message size: 134 bytes
[*] Sending message to MQTT broker...

[*] Done
[admin@MikroTik] > 
```

### 调度器 {#scheduler}

为脚本应用调度器，使其按所需间隔运行。**请注意！** 如果你已设置调度器来运行该脚本，例如每 2 分钟运行一次，这意味着在这 2 分钟间隔内收到的每个负载（由标签广播）都会被“结构化”到 MQTT 消息中。你很可能不需要每 2-5 秒就知道标签的温度，因此你可以更改已结构化的 MQTT 消息，使其只发布最新的温度读数，或者直接更改 **IoT>Bluetooth>Scanners** 设置中的 **Filter duplicates** 为“**keep-newest**”（这样，蓝牙扫描器将覆盖来自每个单独标签 MAC 地址的每次新上报），脚本将只发布在脚本运行时刻“扫描”到的 1 个负载。

### 结果 {#results}

你将能够在为 ThingsBoard 创建的设备的 **Latest telemetry** 部分中验证结果（在示例中，该“设备”名为 **KNOT**）：

![ThingsBoard Devices page with the KNOT device and the router Certificates list](/img/0e9796c6af1fc040.webp)

结果是 MQTT 发布成功！从上方的截图可以看到，**temp** 参数为 **十六进制** 格式。

**但是！**我们希望以**十进制**格式显示温度（**temp** 参数），并且希望更直观地显示数据。

如果温度已以**十进制**格式提交，还需设置小数点。

这正是[小部件](https://thingsboard.io/docs/reference/widgets/widget-library/)发挥作用的地方。

## ThingsBoard widgets

收到 **Latest telemetry** 部分中的值后，可以将其显示在 [**Widget**](https://thingsboard.io/docs/reference/widgets/widget-library/) 上。

部件中使用的 Javascript 应能将十六进制格式的数据转换为十进制格式。

选择要在部件中显示的值（在本例中为 **temp**），然后单击“**Show on widget**”按钮：

![ThingsBoard KNOT latest telemetry with the temp key selected and the Show on widget button](/img/9a72513b07ecb866.webp)

在弹出的窗口中即可浏览部件：

![ThingsBoard widget bundle window with a timeseries table and the Add to dashboard button](/img/425bf9428fc12142.webp)

点击“**Add to dashboard**”按钮：

![ThingsBoard Add widget to dashboard dialog for creating a new dashboard](/img/41301e711031f806.webp)

选择要新建的仪表板，或选择已预装/预先创建的现有仪表板。点击“**Add**”。

勾选“**Open dashboard**”复选框后，将跳转到仪表板菜单，也可以手动前往该菜单。

我们还添加了第二个表格，因此测试仪表板如下所示：

![ThingsBoard TemperatureDashboard with a timeseries table and a temp card showing the hexadecimal value 17f9](/img/2f1fe9db70477aaa.webp)

### 如果以十六进制格式发布日期 {#in-case-we-post-the-date-in-hexadecimal-format}

两个表格都会以**十六进制格式**显示该值，即“17f9”（原始值，即从 KNOT 发送的值 → 表格的 javascript 尚未将其转换为十进制值）。

由于标签负载中的值采用有符号 8.8 定点格式（请注意是二进制补码格式），需要添加额外的 javascript 代码，将数据“转换”为十进制值。

进入“**Edit**”模式，然后单击“**Edit widget**”按钮：

![ThingsBoard temp card showing 17f9 with the Edit widget button](/img/d660e0155664ce0e.webp)

点击“**编辑**”按钮，编辑参数 **temp**：

![ThingsBoard widget editor with the temp data key and its edit button highlighted](/img/8c092989aafd5e24.webp)

在弹出窗口“**数据键配置**”中，勾选“**使用数据后处理函数**”复选框，并输入下方所示的代码：

![ThingsBoard Data key configuration with the post-processing function code for the hexadecimal temperature](/img/d4991082836ee6e1.webp)

代码如下：

```js
function f(p){

this.p = p;

}

f.prototype.calculate = function(mes){

let intValue = parseInt(mes, 16);

let sign = 1;

if(intValue & 0x8000) {

intValue = (~intValue + 1) & 0xFFFF;

sign = -1;

}

intValue = sign * intValue / Math.pow(2, this.p);

return intValue;

}

let res = new f(8);

return (res.calculate(value));
```

保存并应用更改。

对第二张/第一张表执行相同的步骤。

### 以十进制格式发布日期时 {#in-case-we-post-the-date-in-decimal-format}

你将看到如下结果：

![ThingsBoard TemperatureDashboard with a temp card showing the converted value 23628](/img/8bb9762b131302ce.webp)

对上述示例执行完全相同的步骤，但在本场景中，**将结果除以“1000”**：

![ThingsBoard Data key configuration with the post-processing function dividing the value by 1000](/img/e0c5860cefccf0bf.webp)

保存并应用更改。

### 验证 {#verification}

最终结果应如下所示：

![ThingsBoard TemperatureDashboard with both tables showing the decimal temperature 25 °C](/img/33deb05fef380365.webp)

现在两个表格都显示**十进制温度**。
:::info
也可以在将遥测数据保存到 ThingsBoard 之前对其进行转换。采用此方案后，每次打开仪表板时都不会再对数据进行后处理。

以下指南可作为数据转换的通用方法：[Transformation nodes](https://thingsboard.io/docs/user-guide/rule-engine-2-0/transformation-nodes/)。
:::
