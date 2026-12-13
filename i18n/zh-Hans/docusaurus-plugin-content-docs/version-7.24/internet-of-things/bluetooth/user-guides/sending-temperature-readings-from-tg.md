---
title: "Sending temperature readings from the TG-BT5-OUT tag to ThingsBoard"
source: https://manual.mikrotik.com/docs/7.24/internet-of-things/bluetooth/user-guides/sending-temperature-readings-from-tg
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T17:00:18.755Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

### 简介 {#introduction}

我们的 [TG-BT5-OUT](https://mikrotik.com/product/tg_bt5_out) Bluetooth 标签型号内置温度传感器。这意味着它可用于测量周围温度。

温度值会被“写入”标签通过 Bluetooth 广播信道广播的广播载荷中。根据标签的配置方式，标签可以定期广播该载荷，也可以在检测到触发器时广播，或两者同时进行。有关标签配置选项的更多信息，请参阅[相关章节](/docs/internet-of-things/bluetooth/mikrotik-beacon-manager)。

在 **IoT>Bluetooth>Advertising reports** 选项卡下，可以使用我们的 [KNOT](https://mikrotik.com/product/knot) 型号查看/显示载荷：

![](/img/f27669ef09b2c2b0.webp)

载荷将显示在“Advertisement (hex)”字段中，格式为**十六进制**。

当标签配置为 MikroTik 格式时，载荷的第 14 和第 15 个八位组表示在广播时“感知”到的温度（环境温度，单位为摄氏度，采用**有符号 16 位整数[二进制补码] 8.8 定点格式**）。

下面展示了 MikroTik 格式的载荷示例：

| 15ff4f09010032a500000000ffff `5019` bd5954000061 |
| --- |

请注意，载荷中的所有多字节值均为小端序。因此，如果 #14 和 #15 八位组所表示的温度为“**50 19**” → 则需要调换八位组的位置，即 0x**1950**。

Positive temperature:

读取到的温度为 0x**1950**（十六进制） → **6480**（十进制）。要得到实际温度值，请将结果除以 256 → 6480/256=**25.31 C**。

Negative temperature:

读取到的温度为 0x**FE80**（十六进制）。请注意，此处使用的是**二进制补码格式** → **-384**（有符号二进制补码的十进制值）。要得到实际温度值，请将结果除以 256 → -384/256=**-1.5 C**。

借助这些知识，即可利用 RouterOS 脚本将接收到的有效载荷组织成一条消息，并发送到 MQTT/HTTP 服务器。建议由服务器负责将 **十六进制** 格式转换为 **十进制** 格式。**但是！** 如果你愿意增加 RouterOS 设备的负载，也可以使用 RouterOS 脚本将 **十六进制** 值转换为 **十进制** 格式（这会增加设备负载，并可能影响 RouterOS 性能 → 建议在服务器上转换值，而不是在 RouterOS 上）。本指南通过向 [ThingsBoard](https://thingsboard.io/) 发送 MQTT 消息来实现目标。

### ThingsBoard 服务器与 MQTT 配置 {#thingsboard-server-and-mqtt-configuration}

你需要有一个正常运行中的 ThingsBoard 服务器。你可以通过以下[链接](https://thingsboard.io/docs/installation/)找到有关如何设置服务器的有用信息。你可以将服务器安装在本地机器上，也可以使用其云解决方案。

服务器准备就绪后，你需要对其进行配置，以便能够接收 MQTT 消息。请参阅 [ThingsBoard 配置](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration) 链接，以设置你的“设备”。

### RouterOS 配置 {#routeros-configuration}

请查看[此链接](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration)，了解如何根据 ThingsBoard 服务器所使用的设备凭证来设置 MQTT 代理。

设置代理后，请确认蓝牙标签正在广播信息，如上图 **IoT>Bluetooth>Advertising reports** 选项卡所示。

#### 脚本 {#script}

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

```
 :local broker "tb"
```

ThingsBoard 使用的默认主题如下（无需更改）：

```
 :local topic "v1/devices/me/telemetry"
```

**更改 MAC 地址**：将你要监控的标签的 MAC 地址改为新地址（示例中为 **2C:C8:1B:4B:BB:0A**）：

```
:local addressRegex "2C:C8:1B:4B:BB:0A"
```

以下各行将提取载荷的第 14 和第 15 个八位字节，并将值从“ABCD”“重新组织”为“CDAB”（按照 **简介** 部分的示例，从“**5019**”变为“**1950**”）→ 简单来说，就是将消息中的温度按**十六进制**格式组织：

```
    :local tempf [:pick ($adv->"data") 28 32]
    :local temp ([:pick $tempf 2 4].[:pick $tempf 0 2])
```

Your second option is to convert the temperature from **hexadecimal** to **decimal** format using RouterOS (if you want to keep hexadecimal format - ignore this step). This can be achieved by "commenting" (adding `#`) to the previous line (or removing it altogether) and "uncommenting" (removing the `#`) from the upcoming line, like so:

```
#  :local temp ([:pick $tempf 2 4].[:pick $tempf 0 2])
    :local temp [$from88 [:pick $ad 28 32]]
```

Because of the fact that floating point is not supported → every calculation behind a decimal point will be "rounded up" to a whole number. This is why the script will calculate the temperature **scaled by 1000** (multiplied by **1000**) and as a result, the temperature will look like "**25546**" (that would mean 25.546 C). You can add additional scripting to set up a decimal point (but remember that additional manipulations will load the device) and you can also do it on the server itself.

The MQTT message that we are posting is structured in the following section (you do not have to change it):

```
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

The message that is structured per the example above will be displayed in JSON (the only real value we are going to focus on are "timestamp"→ "ts" and "temperature"→ "temp", so feel free to remove additional parameters). If the temperature is calculated in **hexadecimal** format, the message would look like this:

```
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

If the temperature is calculated in **decimal** format, it would look like this:

```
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

Save the script and run it:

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

#### Scheduler

Apply a scheduler to the script to run it with a required interval. **Please note!** If you have set up a scheduler to run the script, for example, every 2 minutes, it will mean that every received payload (broadcasted by the tag) during the 2-minute interval will be "structured" into the MQTT message. You will, most likely, not need to know the temperature of the tag every 2-5 seconds, so you can either change the MQTT message that is structured to only post the latest temperature reading or just change the **IoT>Bluetooth>Scanners** setting **Filter duplicates** to "**keep-newest**" (that way, the Bluetooth scanner will overwrite every new report from each individual tag's MAC address) and the script will only post 1 payload that was "scanned" at the moment when the script ran.

#### Results

You will be able to verify the results under the **Latest telemetry** section under the device you have created for ThingsBoard (in our example, we called the "device" **KNOT**):

![](/img/0e9796c6af1fc040.webp)

The result is a successful MQTT post! From the screenshot above, we can see that the **temp** parameter is in **hexadecimal** format.

**But!** we would like to display the temperature (**temp** parameter) in **decimal** format and we would also like to display the data easier to perceive.

And in case, we have posted the temperature in the **decimal** format, we would like to set up a decimal point.

This is where [Widgets](https://thingsboard.io/docs/reference/widgets/widget-library/) come into play.

### ThingsBoard widgets

After you receive the value under the **Latest telemetry** section, you can show it on the [**Widget**](https://thingsboard.io/docs/reference/widgets/widget-library/).

The Javascripts used in the widgets should be able to convert the data from the hexadecimal format to the decimal format.

Select the value you wish to display in the widget (in our example, **temp**) and click on the "**Show on widget**" button:

![](/img/9a72513b07ecb866.webp)

You will be able to browse the widgets in the window that pops up:

![](/img/425bf9428fc12142.webp)

Click on the "**Add to dashboard**" button:

![](/img/41301e711031f806.webp)

Select a new dashboard to be created or choose an existing dashboard that you already have pre-installed/pre-made. Click on "**Add"**.

By applying the checkbox "**Open dashboard**" you will be redirected to the dashboard menu or you can go there manually.

We have also added a second table and, as a result, our test dashboard looks like this:

![](/img/2f1fe9db70477aaa.webp)

#### In case we post the date in hexadecimal format

Both tables will display the value in the **hexadecimal format** as "17f9" (raw value as we've sent it from the KNOT → the javascript for the table did not convert it to a decimal value yet).

Because of the fact that the values in our tag's payload are in signed 8.8 fixed point format (keeping in mind the twos-complement format), we will need to add additional javascript code to "convert" the data to the decimal value.

Enter the "**Edit**" mode and click on the "**Edit widget**" button:

![](/img/d660e0155664ce0e.webp)

Click on the "**edit**" button to edit the parameter **temp**:

![](/img/8c092989aafd5e24.webp)

In the popup window "**Data key configuration**" enable the checkbox "**Use data post-processing function**" and input the code shown below:

![](/img/d4991082836ee6e1.webp)

The code:

```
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

Save and apply the changes.

Do the same steps for the second/first table.

#### In case we post the date in decimal format

You will see the results as:

![](/img/8bb9762b131302ce.webp)

Do the exact same steps from the example above, but for this scenario, **divide the result by "1000"**:

![](/img/e0c5860cefccf0bf.webp)

Save and apply the changes.

#### Verification

The end result should look like this:

![](/img/33deb05fef380365.webp)

Now both tables show **decimal temperature**.
:::info
You can also transform telemetry data before saving it to ThingsBoard. Using this scenario, the data won't be post-processed each time a dashboard is opened.

The following guide may be used as a general approach to transforming data: [Transformation nodes](https://thingsboard.io/docs/user-guide/rule-engine-2-0/transformation-nodes/).
:::
