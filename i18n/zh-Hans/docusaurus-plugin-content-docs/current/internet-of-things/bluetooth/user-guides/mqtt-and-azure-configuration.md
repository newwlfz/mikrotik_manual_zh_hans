---
sidebar_key: "internet-of-things/bluetooth/user-guides/mqtt-and-azure-configuration"
sidebar_position: 5
title: "MQTT 和 Azure 配置"
description: "将 MikroTik MQTT 数据发布到 Microsoft Azure IoT，涵盖 Azure 账户设置、设备凭据和 MQTT 代理配置。"
source: https://manual.mikrotik.com/docs/internet-of-things/bluetooth/user-guides/mqtt-and-azure-configuration
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "MQTT 和 Azure 配置"
---

## 简介 {#introduction}

Microsoft [Azure](https://azure.microsoft.com/en-us) 是可用于监控 MQTT 发布者所发送信息的众多云服务之一。本文演示如何配置 Azure 和 RouterOS，以通过 MQTT 协议发布数据。在此场景中，RouterOS 将充当网关，并将 BLEtag 广播的数据发布到云（Azure）。在此场景中，Azure 将充当 MQTT 代理和 MQTT 订阅者（服务器，数据将在此发布/显示）。

在继续设置之前，需要在 Azure 系统中创建账户。具体方法请参阅 [Azure 账户选项](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account?icid=azurefreeaccount)。

Azure 提供许多不同的选项和服务，其中许多选项和服务都有价目表。详情请参阅 [Azure 定价](https://www.azure.cn/en-us/pricing/)。

## Azure 配置 {#azure-configuration}

订阅设置完成后（Azure Portal>All Services>Subscriptions），还需配置资源组、IoT hub、证书和设备。

### 资源组 {#resource-group}

前往 All Services>Resource groups 并创建一个资源组。

![Azure portal Create a resource group page with subscription, resource group name and region fields](/img/49ca1fcea673b94e.png)

将 IoT Hub 关联到之前创建的资源组。不要忘记检查/设置“Networking”（网络连接）和 Management（[订阅层](https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-scaling)）选项卡。

详情请参阅 [IoT 概念和 Azure IoT Hub](https://learn.microsoft.com/en-us/azure/iot-hub/iot-concepts-and-iot-hub)。

### IoT Hub

导航到 All services>IoT Hub 并创建一个。

![Azure portal Create IoT hub page with subscription, resource group, region and IoT hub name fields](/img/488293d4d2aa6e3b.png)

将 IoT Hub 关联到之前创建的资源组。不要忘记检查/设置“Networking”（网络连接）和 Management（订阅层级）选项卡。

更多信息请参阅此处。

### 证书 {#certificates}

本示例重点介绍 [X.509 CA 签名](https://learn.microsoft.com/en-us/azure/iot-edge/how-to-authenticate-downstream-device?view=iotedge-2020-11#x509-ca-signed-authentication) 身份验证。

可以使用 [Microsoft 提供的脚本](https://learn.microsoft.com/en-us/azure/iot-hub/tutorial-x509-test-certs?tabs=windows)) 或 [open SSL](https://learn.microsoft.com/en-us/azure/iot-hub/tutorial-x509-test-certs?tabs=windows) 生成测试证书。

生成 RootCA 后，进入 IoT Hub>Certificates 并在其中添加该证书：

![Azure IoT Hub Certificates page with the Add button highlighted](/img/4e87fb5da7e31a84.webp)

成功添加 RootCA 后，需要[证明拥有权](https://learn.microsoft.com/en-us/azure/iot-hub/tutorial-x509-test-certs?tabs=windows)（对其进行验证）。

如果使用脚本，[教程（步骤 3）](https://learn.microsoft.com/en-us/azure/iot-hub/tutorial-x509-test-certs?tabs=windows#step-3---prove-possession) 中有详细说明和演示；如果使用 open ssl，请参阅[教程（步骤 7）](https://learn.microsoft.com/en-us/azure/iot-hub/tutorial-x509-test-certs?tabs=windows#step-7---demonstrate-proof-of-possession)。

证书验证成功后，需要创建设备证书（[device certificate](https://learn.microsoft.com/en-us/azure/iot-hub/tutorial-x509-test-certs?tabs=windows#step-4---create-a-new-device)）；如果使用 OpenSSL，则在 IoT 中心[创建设备](https://learn.microsoft.com/en-us/azure/iot-hub/tutorial-x509-test-certs?tabs=windows#step-8---create-a-device-in-your-iot-hub)。

### 设备 {#devices}

导航到 IoT Hub>IoT Devices 并添加新设备：

![Azure Create a device form with Device ID, X.509 CA Signed authentication and IoT hub connection enabled](/img/da21843851a2de33.webp)

注意 “Device ID” 字段。Device ID 应与设备证书的 “Common name” 一致。

选择 `Authentication type=X.509 CA Signed` 并保存设置。

现在可以生成最后一个必需的证书——[设备证书](https://learn.microsoft.com/en-us/azure/iot-hub/tutorial-x509-test-certs?tabs=windows#step-4---create-a-new-device)（如果使用 OpenSSL，则[在 IoT hub 中创建设备](https://learn.microsoft.com/en-us/azure/iot-hub/tutorial-x509-test-certs?tabs=windows#step-8---create-a-device-in-your-iot-hub)）。

至此，Azure 部分的配置已完成。

## RouterOS configuration

:::info
配置 MQTT 之前，请确保已预先安装 **iot** 软件包。
:::
在本示例中，使用 [KNOT](https://mikrotik.com/product/knot) 作为网关，并使用一个（专为 KNOT 创建的）脚本来发布数据。在您的具体应用场景中，可使用任意 RouterOS 设备（已安装 iot 软件包）发布所需的数据。

### 证书 {#certificates-1}

由于使用 SSL 连接，需要用到之前生成的设备证书及其私钥。同时还将使用 [Baltimore CyberTrust Root 证书](https://learn.microsoft.com/en-us/azure/security/fundamentals/azure-certificate-authority-details?tabs=root-and-subordinate-cas-list)。

转到“Files”菜单，并在其中添加以下证书：*Baltimore CyberTrust Root certificate、先前生成的设备证书及其私钥*。

![WinBox File List with the Baltimore CyberTrust root certificate and the device certificate and key files](/img/436f4a58da3dbccc.webp)

转到 System>Certificates 并导入全部 3 个文件（通过“Import”按钮，逐个导入）：

![WinBox Certificates list with the imported root and device certificates](/img/7063592cc6f64e86.webp)

:::info
*请再次确认“Common Name”是否与在 Azure 门户上为设备配置的 Device ID 一致。在本例中，Device ID 为“testor”，并且与“Common Name”字段匹配。*
:::
确保两个证书均受信任（T），并且私钥（K）已添加到设备证书中。

### MQTT Broker

导航至 IoT>MQTT，并添加新的 broker（“+”按钮）：

![WinBox MQTT broker dialog named Azure with the Azure IoT Hub address, port 8883, SSL, username, client ID and certificate](/img/49a6543b8655b546.webp)

- 在“Name”字段中为 broker 命名（例如 **Azure**）。
- 在“Address”字段中输入/粘贴 Azure 主机名地址（可在 IoT Hub>Overview 菜单中找到该主机名）：

![Azure IoT Hub Overview page with the hostname highlighted](/img/f1970f1b2c9d830e.webp)

- 在“Port”字段中配置 broker 使用的端口，并通过 SSL 复选框启用 SSL（本例中 Azure 使用 **8883**，且由于使用证书，因此需要**启用 SSL**）。
- “Username”字段应按以下方式配置：`{iothubhostname}/{device_id}/?api-version=2018-06-30`，其中 `{iothubhostname}` 是 IoT Hub 的主机名，`{device_id}` 是在 Azure 门户中设置的 Device ID（与证书的“Common Name”相同，在本例中为“testor”）。
- 本场景中不需要“Password”字段（此配置取决于 broker 的设置，请跳过该字段）。
- “Client Id”应与设备的 ID 相同（在本例中为 **testor**）。
- 由于使用了 SSL，因此必须在“Certificate”字段中选择证书（选择设备证书）。

所需设置请参阅[直接将 MQTT 协议用作设备](https://learn.microsoft.com/en-us/azure/iot-hub/iot-mqtt-connect-to-iot-hub#using-the-mqtt-protocol-directly-as-a-device)。

单击“Apply”和“OK”，完成 broker 的设置。

### 使用脚本发布 MQTT {#mqtt-publish-with-a-script}

为了把蓝牙标签（本例中为 TG-BT5-IN）的数据发布到 Azure，需要使用脚本。脚本示例如下。

以符号 `#` 开头的每一行均为说明内容，用于描述将在该行下方配置的参数。请修改引号 `""` 内适用于您具体情况的参数。

```ros
## Required packages: iot

################################ Configuration ################################
## Name of an existing MQTT broker that should be used for publishing
:local broker "Azure"

## MQTT topic where the message should be published
:local topic "devices/testor/messages/events/"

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

:set $btOldestAdvertisementTimestamp $lastAdvTimestamp
:put ("[*] Found $advCount new advertisements \
    (processing time: $[([/system clock get time] - $btProcessingStart)])")

#################################### MQTT #####################################
:local message \
    "{\
        \"clientId\":\"$[/iot mqtt brokers get value-name=client-id \
            [/iot mqtt brokers find name=$broker]]\",\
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
:put ("[*] Sending message to MQTT broker...")
/iot mqtt publish broker=$broker topic=$topic message=$message
:put ("[*] Done")
```

应考虑 2 行脚本：

```ros
:local broker "Azure"
```

行：在引号 `""` 内指定消息代理的名称（在本示例中为 **Azure**）。

```ros
:local topic "devices/testor/messages/events/"
```

在该行中，在引号 `""` 内指定正确的主题。默认情况下，Azure 使用主题 `devices/{device_id}/messages/events/` 进行发布（如 [Azure 的 MQTT 文档](https://learn.microsoft.com/en-us/azure/iot-hub/iot-mqtt-connect-to-iot-hub#for-azure-iot-tools) 所述）。不要忘记将 `{device_id}` 部分改为在 Azure 门户上配置的“Device ID”。

脚本配置的其余部分取决于整体需求。脚本中说明了配置为发布的具体参数。

转到 System>Scripts，在其中新增脚本，并粘贴上方显示的脚本（例如命名为 script1）。

要运行脚本，可以使用命令行：

```ros
/system script run script1
```

## 验证 {#verification}

在 Azure 门户中查看已接收/已发布消息有多种不同方式。请查阅 Azure 教程了解可用选项。

在本示例中，我们将使用 [Visual Studio Code 程序](https://code.visualstudio.com/) 验证结果。

下载该程序，并将其连接到你的 [IoT Hub](https://marketplace.visualstudio.com/items?itemName=vsciot-vscode.azure-iot-toolkit)。

添加 IoT Hub 后，即可开始监控端点：

![Visual Studio Code Azure IoT Hub device menu with Start Monitoring Built-in Event Endpoint highlighted](/img/da76f9f1ace22e06.webp)

如下方截图所示，你可以在“OUTPUT”部分查看已发布的消息：

![Visual Studio Code output showing JSON messages received from the device on the IoT Hub](/img/a5d4b0d6ff3c1a13.webp)
