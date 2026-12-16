---
title: "HTTPS post and Azure configuration"
source: https://manual.mikrotik.com/docs/7.25/internet-of-things/bluetooth/user-guides/https-post-and-azure-configuration
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T07:54:45.636Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

### 简介 {#introduction}

本文将演示如何配置 [Azure](https://azure.microsoft.com/en-us) 和 RouterOS，以使用 HTTPS 协议发布数据。在此场景中，RouterOS 将充当网关，并将 BLEtag 广播的数据发布到云端（Azure）。

继续配置之前，请先在 Azure 系统中创建账户。有关操作方法，请参阅此[链接](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account?icid=azurefreeaccount)。

Azure 提供许多不同的选项和服务，其中许多选项和服务都有价目表。有关定价的详细信息，请参阅此[链接](https://www.azure.cn/en-us/pricing/)。

### Azure 配置 {#azure-configuration}

完成订阅设置后（Azure Portal>All Services>Subscriptions），需要配置资源组、IoT hub 和设备，并生成 SAS 令牌。

#### 资源组 {#resource-group}

前往 All Services>Resource groups 并创建一个资源组。

![](/img/49ca1fcea673b94e.png)

更详细的指南请参阅[链接](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal)。

成功配置资源组后，还需要创建 IoT Hub。

#### IoT Hub

导航到 All services>IoT Hub 并创建一个。

![](/img/488293d4d2aa6e3b.png)

将 IoT Hub 关联到之前创建的资源组。不要忘记检查/设置“Networking”（网络连接）和 Management（[订阅层](https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-scaling)）选项卡。

更多信息请参阅[此处](https://learn.microsoft.com/en-us/azure/iot-hub/iot-concepts-and-iot-hub)。

#### 设备 {#devices}

导航到 IoT Hub>IoT Devices 并添加新设备：

![](/img/ff71dfe858dcad62.webp)

选择 `Authentication type=Symmetric Key` 并保存设置。

#### SAS Token

在本示例中，我们将使用 [Visual Studio Code](https://code.visualstudio.com/) 程序生成 [SAS token](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)。

只需下载该程序并将其连接到你的 [IoT Hub](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.azure-iot-toolkit)。

完成后，先前配置的设备名称会显示在你的 IoT HUB 中；右键单击该设备名称，并按下方截图所示生成令牌：

![](/img/bfcfb4024079eae8.webp)

系统将提示你输入令牌的过期时间（以小时为单位），并按 “enter” 确认设置。

完成此步骤后，令牌应在 “OUTPUT” 字段中生成：

![](/img/fca492d6f6a82ace.webp)

复制该令牌，稍后在 HTTPS post 脚本中会用到。

至此，Azure 部分的配置已完成。

### RouterOS 配置 {#routeros-configuration}

本指南使用 [KNOT](https://mikrotik.com/product/knot) 作为网关，并借助一个专为 KNOT 创建的脚本发布数据。在具体应用场景中，你可以使用任意 RouterOS 设备发送所需的数据。

#### 使用脚本进行 HTTPS POST {#https-post-with-a-script}

HTTPS post can be achieved using the [fetch tool](/docs/system-information-and-utilities/fetch). In order to post the data from the Bluetooth tag (in our example, TG-BT5-XX) to Azure, we will be using the script. Script example is shown below.

Every line that begins with a symbol `#` is instructional and it describes the parameter that is going to be configured below the line. Change the parameters within quotation marks `""` that would apply to your specific case.

```ros
################################ Configuration ################################
## Interface whose MAC should be used as 'Locator ID'
:local locatorIface "ether1"

## POSIX regex for filtering advertisement Bluetooth addresses. E.g. "^BC:33:AC"
## would only include addresses which start with those 3 octets.
## To disable this filter, set it to ""
:local addressRegex ""

## POSIX regex for filtering Bluetooth advertisements based on their data. Same
## usage as with 'addressRegex'.
:local advertisingDataRegex ""

## Signal strength filter. E.g. -40 would only include Bluetooth advertisements
## whose signal strength is stronger than -40dBm.
## To disable this filter, set it to ""
:local rssiThreshold "-40"

#################################### System ###################################
:put ("[*] Gathering system info...")
:local ifaceMac [/interface get [/interface find name=$locatorIface] mac-address]
:local cpuLoad [/system resource get cpu-load]
:local freeMemory [/system resource get free-memory]
:local usedMemory ([/system resource get total-memory] - $freeMemory)
:local rosVersion [/system package get value-name=version \
    [/system package find where name ~ "^routeros"]]
:local model [/system routerboard get value-name=model]
:local serialNumber [/system routerboard get value-name=serial-number]
## Health is a bit iffy since '/system health' does not have 'find' in ROS6
:local health [/system health print as-value]
:local supplyVoltage 0
:local boardTemp 0
:foreach entry in=$health do={
    :if ($entry->"name" = "voltage") do={:set $supplyVoltage ($entry->"value")}
    :if ($entry->"name" = "board-temperature1") do={:set $boardTemp ($entry->"value")}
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
    :local obj "\
        {\
            \"id\":\"$[$minimizeMac address=$address]\",\
            \"ts\":$ts,\
            \"rssi\":$rssi,\
            \"ed\":{\
                \"ad\":\"$ad\"\
            }\
        }"
    :set $advCount ($advCount + 1)
    :set $lastAdvTimestamp $ts
    # Ensure that the last object is not terminated by a comma
    :set $advJson "$advJson$advSeparator$obj"
    :if ($advSeparator = "") do={
        :set $advSeparator ","
    }
}

:if ($advCount > 0) do={

    :set $btOldestAdvertisementTimestamp $lastAdvTimestamp

}

:put ("[*] Found $advCount new advertisements \
    (processing time: $[([/system clock get time] - $btProcessingStart)])")

#################################### message #####################################
:local message \
    "{\
        \"t\":0,\
        \"v\":1,\
        \"OldestAdvertisementTimestamp\":$btOldestAdvertisementTimestamp,\
        \"locs\":[{\
            \"id\":\"$[$minimizeMac address=$ifaceMac]\",\
            \"tags\":[$advJson],\
            \"ed\":{\
                \"model\":\"$model\",\
                \"sn\":\"$serialNumber\",\
                \"ros\":\"$rosVersion\",\
                \"cpu\":$cpuLoad,\
                \"umem\":$usedMemory,\
                \"fmem\":$freeMemory,\
                \"psu\":$supplyVoltage,\
                \"temp\":$boardTemp\
            }\
        }]\
    }"
:log info "$message";
:put ("[*] Total message size: $[:len $message] bytes")
/tool fetch http-method=post output=user http-header-field="authorization:{sas_token}" http-data=$message url="https://{iot_hub_name}.azure-devices.net/devices/{device_id}/messages/events\?api-version=2020-03-13"

:put ("[*] Done")
```

1 script line should be taken into account:

```ros
/tool fetch http-method=post output=user http-header-field="authorization:{sas_token}" http-data=$message url="https://{iot_hub_name}.azure-devices.net/devices/{device_id}/messages/events\?api-version=2020-03-13"
```

Change the `{sas_token}` in the HTTP header to the token that was generated in the SAS Token section.

Change the `{iot_hub_name}` and `{device_id}` in the URL to the actual IoT Hub name and Device ID that were configured on the Azure portal.

The rest of the script configuration depends on the overall requirements. The script explains which exact parameters are configured to be published.

Navigate to System>Scripts, add a new script there, and paste the script that is shown above (name it, for example, script1).

To run the script, you can use the command line:

```ros
/system script run script1
```

### Verification

There are many different ways to view the received/published message on the Azure portal. Please check Azure tutorials on the options you have.

We will be using the [Visual Studio Code](https://code.visualstudio.com/) program to verify the results.

Open your IoT Hub and start monitoring the endpoint (the device):

![](/img/da7967098f77735b.webp)

You can view published messages in the "OUTPUT" section as shown in the screenshot below. Just run the script and check the received message:

![](/img/9f41852699b32df6.webp)
