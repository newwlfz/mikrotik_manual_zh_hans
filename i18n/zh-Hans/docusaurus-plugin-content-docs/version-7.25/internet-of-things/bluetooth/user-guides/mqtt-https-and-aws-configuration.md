---
title: "MQTT/HTTPS and AWS configuration"
description: 'Forward MikroTik Bluetooth tag data to Amazon AWS using MQTT over HTTPS, covering AWS account setup, certificates, and broker configuration.'
source: https://manual.mikrotik.com/docs/7.25/internet-of-things/bluetooth/user-guides/mqtt-https-and-aws-configuration
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T05:43:30.311Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

### 简介 {#introduction}

可用于监控 Bluetooth 标签广播信息的选项之一是云系统，例如 AWS（Amazon WEB Services）。本文将展示如何配置 AWS 和 RouterOS，以使用 MQTT 和 HTTPS 协议发布数据。在此场景中，RouterOS 将充当网关，并将 BLEtag 广播的数据发布到云（AWS）。在此场景中，AWS 将充当 MQTT 代理和 MQTT 订阅者（服务器，数据将在其中发布/显示）。

在开始配置之前，需先在 AWS 系统中创建账户。有关如何创建账户的详细信息，请参阅此[链接](https://repost.aws/knowledge-center/create-and-activate-aws-account)。

创建账户后，请确保支付卡已在 **Your_Username>My account** 下通过验证，否则账户将无法激活。

前往 **Services>Internet of Things>IoT Core**。

在 **Test** 部分，您可以使用内置的 MQTT 测试客户端来测试主题的发布和订阅。其中提供 **Subscribe to a topic** 和 **Publish to a topic** 两个选项卡，可用于检查这两个过程。MQTT 测试客户端部分还可以显示 HTTPS 发布内容。

### AWS IoT configuration

:::info
本节所示的配置适用于 MQTT 发布/订阅场景，但您也可以使用相同的 AWS 设置测试 HTTPS 发布。
:::

#### Things

步骤 1：转到 **Manage>Things**。这是开始配置的菜单（Things 菜单表示设备或逻辑实体）。

**

![](/img/e4b443fbae06aae6.webp)

**

点击 **Create>Create a single thing>**选择名称**>Next>Create certificate.**

步骤 2：下载 "AmazonRootCA1.pem" 证书（AWS 的根 CA）、"xxxx.cert.pem" 证书（"thing" 的证书）和 "xxxx.private.key" 密钥（私钥）——其中 "xxxx" 部分对每个新创建的证书都是唯一的。

![](/img/7b7c0c910ab10e9d.webp)

步骤 3：你可以选择完成设置（选择 **Done**），也可以配置策略（选择 **Attach a policy**）。你需要为创建的 "thing" 添加策略，但如果你使用的是新账户，可能没有任何策略可供选择。不用担心，你可以稍后手动创建。

另外还有两个重要的菜单：**Secure>Certificates** 和 **Secure>Policies**。

#### 证书 {#certificates}

在 **Certificates** 菜单中，可以创建证书、激活证书并将其附加到策略。“Things” 配置应已创建该证书。只需确保证书处于“activated”状态。为此，选择该证书，点击“**Actions**”，然后点击“**Activate**”。

![](/img/0ca286e97be93851.webp)

#### Policies

![](/img/61c2acd5a1f96b13.webp)

步骤 1：创建新策略。点击“**Create**”，然后输入策略名称。在“**Create a policy**”选项卡中，可以选择设置“actions”。本示例将使用 4 个操作（`iot:Publish`、`iot:Receive`、`iot:Subscribe` 和 `iot:Connect`）。有关策略的更多信息及示例，请参阅[链接](https://docs.aws.amazon.com/iot/latest/developerguide/example-iot-policies.html)。

步骤 2：转到“**Add statements**”部分。在“**Action**”字段中，选择 **iot:Publish** 和 **iot:Receive** 操作，并用逗号“,”分隔。在“**Resource ARN**”字段中，将文本“`replaceWithATopic`”替换为实际相关的主题（例如“`my/test/topic`”）。在“**Effect**”复选框中，勾选“**Allow**”。

![](/img/a0cdd99f9c91876a.webp)

步骤 3：单击“**Add statement**”添加新语句。通过选择 **iot:Subscribe** 为语句添加操作，并将“**Resource ARN**”字段中的文本“`replaceWithATopicFilter`”替换为实际相关的主题（例如“`my/test/topic`”）。在“**Effect**”复选框中勾选“**Allow**”。

![](/img/5c54b0d50ae0f057.webp)

步骤 4：添加最后一条语句并设置 **iot:Connect** 操作。仅将“`replaceWithAClientId`”部分更改为合适的 client-id（例如“`test-client`”），然后勾选“**Allow**”复选框。要完成设置，请单击“**Create**”。

步骤 5：需要将证书附加到新建的策略。为此，请转到 **Secure>Certificates**，选择该证书，依次单击“**Actions**”和“**Attach policy**”。

![](/img/b72f51a124767122.webp)

选择该策略，然后单击“**Attach**”。

![](/img/3585aca6bc3b85d9.webp)

至此，AWS 设置已完成。

#### Endpoint Address (Broker's address)

可在“**Settings**”部分（Settings>Device data endpoint）找到 **Endpoint** 地址。应在 RouterOS 设置中将该地址配置为消息代理的 IP/FQDN 地址。

![](/img/c88cf0d50ff1a63b.webp)

### RouterOS configuration

:::info
配置 MQTT 之前，请确保已预先安装 **iot** 软件包。
:::
在本示例中，使用 [KNOT](https://mikrotik.com/product/knot) 作为网关，并使用一个（专为 KNOT 创建的）脚本来发布数据。在您的具体应用场景中，可使用任意 RouterOS 设备（已安装 iot 软件包）发布所需的数据。

#### 证书 {#certificates-1}

由于 AWS 使用 SSL 连接，因此需要用到此前下载的证书和密钥。

转到“Files”菜单，并将 *AmazonRootCA1.pem*、*xxxx.cert.pem.crt* 和 *xxxx.private.pem.crt* 添加到“File list”。

![](/img/3d82fd90f15721b1.webp)

转到 System>Certificates 并导入全部 3 个文件（通过“Import”按钮，逐个导入）：

![](/img/4cfb83ec34cf5d94.webp)

请确保两个证书均受信任（T），并且“xxxx.certificate.pem.crt”带有私钥（K）。

#### MQTT Broker

转到 IoT>MQTT 并添加新的 broker（“+”按钮）。

![](/img/35928a714e886639.webp)

在“Name”字段中为 Broker 命名（例如 **AWS**）。

在“Address”字段中输入/粘贴 AWS 地址（可在 AWS 设置的“**Settings>Device data endpoint**” - **Endpoint address** 中找到）。

在“Port”字段中配置 Broker 使用的端口，并通过 SSL 复选框启用 SSL（此场景中 AWS 使用 **8883**，且由于使用证书，因此需要**启用 SSL**）。

此场景中不需要“Username”和“Password”字段（取决于 Broker 的配置 - 跳过这两个字段）。

在“Client Id”字段中设置 client-id（即已在 AWS 策略中配置的 ID，本示例中为 **`test-client`**）。

由于使用 SSL，必须在“Certificate”字段中选择证书（选择 ***xxxx.certificate.pem.crt***）。

单击“Apply”和“OK”，完成 broker 的设置。

#### 使用脚本发布 MQTT {#mqtt-publish-with-a-script}

为了将 Bluetooth 标签（本示例中为 TG-BT5-IN）的数据发布到 AWS，将使用脚本。脚本示例如下。

以符号 `#` 开头的每一行都是说明性内容，用于描述将在该行下方配置的参数。请修改引号 `""` 内适用于你具体情况的参数。

```ros
## Required packages: iot

################################ Configuration ################################
## Name of an existing MQTT broker that should be used for publishing
:local broker "AWS"

## MQTT topic where the message should be published
:local topic "my/test/topic"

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

需要考虑 2 行脚本。

```
:local broker "AWS"
```

该行需要在引号 `""` 内指定 broker 名称（在本示例中为 **AWS**）。

```
:local topic "my/test/topic"
```

该行需要在引号 `""` 内指定正确的 topic。topic 在 AWS 策略中配置（在本示例中为 **my/test/topic**）。

脚本配置的其余部分取决于整体需求。脚本中说明了配置为发布的具体参数。

转到 System>Scripts，在其中新增脚本，并粘贴上方显示的脚本（例如命名为 script1）。

要运行脚本，可以使用命令行：

```
/system script run script1
```

#### 使用脚本进行 HTTPS POST {#https-post-with-a-script}

Another protocol that can be used to post the data from the gateway to the cloud is - HTTPS. This can be achieved using the [fetch tool](/docs/system-information-and-utilities/fetch). Until 7.1beta6 RouterOS version, fetch did not have an option to select a client certificate for the authentication (meaning HTTPS posting with client certificate was not supported) and in 7.1beta6 a new feature was added that enables this setting/support. HTTPS post examples using CURL and Python (as well as other useful information) are shown in the [AWS HTTPS manual](https://docs.aws.amazon.com/iot/latest/developerguide/http.html).

In order to post the data from the Bluetooth tag (in our example, TG-BT5-IN) to AWS, we will be using the script. Script example is shown below.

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

#################################### MQTT #####################################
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
/tool fetch certificate=f79dda4ec5-certificate.pem.crt.txt_0 http-method=post output=user http-header-field="Content-Type:application/json" http-data=$message url="https://xxxxx.iot.us-east-2.amazonaws.com:8443/topics/my/test/topic"

:put ("[*] Done")
```

1 script line should be taken into account:

```
/tool fetch certificate=f79dda4ec5-certificate.pem.crt.txt_0 http-method=post output=user http-header-field="Content-Type:application/json" http-data=$message url="https://xxxxxx.iot.us-east-2.amazonaws.com:8443/topics/my/test/topic"
```

Change the certificate name and the URL accordingly to your specific case:

`url="https://xxxx:8443/topics/yyyy"`, where "xxxx" is AWS endpoint address and "yyyy" is the topic that was configured in the AWS policies - steps 2 and 3 (in our example, my/test/topic).

The rest of the script configuration depends on the overall requirements. The script explains which exact parameters are configured to be published.

Navigate to System>Scripts, add a new script there, and paste the script that is shown above (name it, for example, script2).

To run the script, you can use the command line:

`/system script run script2`

### Verification

To verify that AWS gets the data, go back to the AWS portal. Navigate to the **Test** page. Use **Subscribe to a topic** option. Type in the topic that was configured in the AWS policies (in our example, **my/test/topic**) in the **Topic filter** field and press **Subscribe**. Below, you should see the **Subscriptions** section where the data is going to be shown. Run the script (in RouterOS) and you should see the collected data in the "**Subscriptions**" tab.

![](/img/6aa5a7ba0bbb2709.webp)

The same page/tab should display HTTPS posted packets as well.
