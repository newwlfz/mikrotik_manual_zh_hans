---
sidebar_key: "internet-of-things/mqtt"
title: "MQTT"
description: "本页介绍 MikroTik RouterOS 中的 MQTT 集成，涵盖面向 Kaa 和 ThingsBoard 等 IoT 平台的发布者/订阅者工作流程。文档说明了 MQTT 协议基础知识、RouterOS 作为 MQTT broker/client 的能力，并提供了面向 AWS/Azure 云平台的配置示例。"
tags:
  - 'mqtt'
  - 'iot'
  - 'publish-subscribe'
source: https://manual.mikrotik.com/docs/internet-of-things/mqtt
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本节介绍 MQTT 集成示例。可借助这些示例将 RouterOS 的 MQTT 发布和订阅工作流连接到 Kaa IoT、ThingsBoard 等物联网平台。

<DocCardList />

MQTT 是一种开放的 OASIS 和 ISO 标准轻量级发布-订阅网络协议，用于在设备之间传输消息。典型的 MQTT 通信拓扑包括：

- MQTT 发布者 → 向服务器发送信息的设备。
- MQTT 代理 → 存储数据的服务器。
- MQTT 订阅者 → 读取/监控服务器上发布的数据的设备。

RouterOS 可以充当 MQTT 发布者和订阅者（从 **7.11beta2** 开始）。还可以通过 [Container](/docs/containers) 功能运行 MQTT 代理/服务器。有关 Mosquitto MQTT 代理配置，请访问[此链接](/docs/containers/user-guides/container-mosquitto-mqtt-server)。

以下列出了 MQTT 发布场景的应用示例：

a) [MQTT/HTTPS example with AWS cloud platform](https://help.mikrotik.com/docs/pages/viewpage.action?pageId=63045633)

b) [MQTT example with Azure cloud platform](https://help.mikrotik.com/docs/display/UM/MQTT+and+Azure+configuration)

c) [MQTT and ThingsBoard configuration](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration)

请注意，AWS 和 Azure 示例（脚本）演示了发布蓝牙标签数据。目前，只有 [KNOT](https://mikrotik.com/product/knot) 内置蓝牙芯片。

## 配置 {#configuration}

**Sub-menu:** `/iot/mqtt`

***注意**：* 需要 **iot** 软件包。

IoT 软件包在 RouterOS 6.48.3 版本中提供。可从[下载页面](https://mikrotik.com/download)获取，位于“Extra packages”下。

| 属性 | 说明 |
| :-- | :-- |
| **brokers** | 已配置的 MQTT broker 列表。 |
| **connect** | 用于指定要连接的 broker 的命令。 |
| **disconnect** | 用于指定要断开连接的 broker 的命令。 |
| **publish** | 用于定义需要发布的 MQTT 消息的命令。 |
| **subscribe** | 用于定义要订阅的 MQTT 主题的命令。 |
| **subscriptions** | 已订阅主题和已接收消息的列表。 |
| **unsubscribe** | 用于指定要取消订阅的主题的命令。 |

### Brokers

**Sub-menu:** `/iot/mqtt/brokers`

要添加新的 MQTT broker（或 MQTT 服务器），请运行以下命令：

```ros
/iot/mqtt/brokers/add
```

可配置属性如下所示：

| 属性 | 描述 |
| :-- | :-- |
| **address** (*IP\|hostname*; Default: ) | 代理的 IP 地址或主机名。 |
| **auto-connect** (*yes \| no*; Default: **no**) | 启用后，当与 MQTT 代理的连接断开或中断时，RouterOS 会反复尝试重新建立连接。 |
| **certificate** (*string*; Default: ) | 用于 SSL 连接的[证书存储中的证书](/docs/authentication-authorization-accounting/certificates)。 |
| **client-id** (*string*; Default: ) | 用于连接的唯一 ID。代理使用此 ID 识别客户端。 |
| **keep-alive** (*integer:30..64800*; Default: **60**) | 定义时间（以秒为单位）的参数，超过该时间后客户端应“ping”MQTT 代理以表明自己“存活”，从而确保连接持续。此值应根据 MQTT 代理设置进行设置。 |
| **name** (*string*; Default: ) | 代理的描述性名称。 |
| **parallel-scripts-limit**(*integer:3..1000;* Default: off) | 定义此代理的 [on-message](/docs/internet-of-things/mqtt#subscriptions) 功能允许同时运行的脚本数量。当大量消息持续发布时，可用于降低 CPU 使用率。 |
| **password** (*string*; Default: ) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 代理的密码（如果代理要求）。 |
| **port** (*integer:*0..4294967295**; Default: **1883**) | 代理使用的网络端口。 |
| **ssl** (*yes \| no*; Default: **no**) | 安全套接层配置。 |
| **username** (*string*; Default: ) | 代理的用户名（如果代理要求）。 |
| **will-message** (*string*; Default: ) | 配置最后遗嘱（LWT）消息，该消息将在连接期间发送到代理。此消息将存储在代理上。除非 RouterOS 意外断开与代理的连接（未发送正确的“DISCONNECT”数据包），否则该消息不会（由代理）发布。 |
| **will-qos**(*integer*; Default: ) | 配置 LWT 消息的 QoS 值。 |
| **will-retain**(yes \| no; Default: ) | 配置是否保留 LWT 消息。 |
| **will-topic**(*string*; Default: ) | 配置 LWT 主题，**will-message** 将发布到该主题。 |

添加代理的示例：

```ros
/iot/mqtt/brokers/add name="broker" address="192.168.88.33" port=1883 ssl=no client-id="test-client" auto-connect=no keep-alive=60
```

结果：

```ros
/iot/mqtt/brokers/print
 0 name="broker" address="192.168.88.33" port=1883 ssl=no client-id="test-client" auto-connect=no keep-alive=60 connected=no 
```

### 连接 {#connect}

**Sub-menu:** `/iot/mqtt/connect`

要连接到预配置的 MQTT 代理，请执行以下命令：

```ros
/iot/mqtt/connect broker="broker"
```

如果连接成功，“**connected**”参数应变为“**yes**”：

```ros
/iot/mqtt/brokers/print
 0 name="broker" address="192.168.88.33" port=1883 ssl=no client-id="test-client" auto-connect=no keep-alive=60 connected=yes
```

### Disconnect

**Sub-menu:** `/iot/mqtt/disconnect`

要从 MQTT 代理断开连接，请执行以下命令：

```ros
/iot/mqtt/disconnect broker="broker"
```

要确认已从代理断开连接，请执行以下命令，应显示“**connected=no**”：

```ros
/iot/mqtt/brokers/print            
 0 name="broker" address="192.168.88.33" port=1883 ssl=no client-id="test-client" auto-connect=no keep-alive=60 connected=no 
```

### 发布 {#publish}

**Sub-menu:** `/iot/mqtt/publish`

Publish 菜单用于向 MQTT broker 发送 MQTT 消息。

| Property | Description |
| :-- | :-- |
| **broker** (*string*; Default: ) | 选择 broker，即消息发布的目标位置。 |
| **disconnect-after** (*yes \| no*; Default: **no**) | 该参数确保发布的消息发送后，与 broker 的连接自动断开。 |
| **force** (*yes \| no*; Default: **yes**) | 若设为 “yes”，当与 broker 的连接尚未建立（“**connected=no**”）且尝试发布消息时，RouterOS 会先尝试与指定的 broker 建立 MQTT 连接，然后再发布消息。若设为 “no”，除非连接事先已建立（“**connected=yes**”），否则 RouterOS 无法发送该消息。 |
| **message** (*string*; Default: ) | 希望发布到 broker 的消息。 |
| **qos** (*integer*: 0..2; Default: **0**) | 服务质量参数，由 broker 定义。 <br/><ul><li>qos=0 → 消息最多被接收一次（消息发出后即不再关心结果，fire and forget）；</li><li>qos=1 → 消息至少被接收一次（消息会持续发送，直到发布者从 broker 收到确认数据包 <code>PUBACK</code>）；</li><li>qos=2 → 消息恰好被接收一次（消息发出后经过四次数据包交互，以确保只投递一次）；</li></ul> |
| **retain** (*yes \| no*; Default: **no**) | 在无人订阅该主题时，是保留消息还是丢弃消息。该参数由 broker 定义。 <br/> 保留消息保存在 broker 上，并由 broker 自动发送给新的订阅者。 |
| **topic** (*string*; Default: ) | 主题，由 broker 定义。 |

发布消息的示例：

```ros
/iot/mqtt/publish message="test-message" broker="broker" topic="my/test/topic"
```

### 订阅 {#subscribe}

**Sub-menu:** `/iot/mqtt/subscribe`

:::info
请记住，如果与 broker 的连接仍在进行中（连接状态为“**connected=yes**”），且你通过该 broker 订阅主题，则必须重新建立连接！
:::

该菜单用于从 broker 订阅 MQTT 主题。

| 属性 | 说明 |
| :-- | :-- |
| **broker** (*string*; Default: ) | 选择要订阅的 broker。 |
| **force** (*yes \| no*; Default: **yes**) | 如果设置为“yes”，当与 broker 的连接尚未建立（“**connected=no**”）并尝试订阅时，RouterOS 会先尝试与指定的 broker 建立 MQTT 连接，然后订阅该主题。如果设置为“no”，除非事先已建立连接（“**connected=yes**”），否则 RouterOS 将无法订阅该主题。 |
| **qos** (*integer:*0..2**; Default: **0**) | 服务质量参数，由 broker 定义。 |
| **topic** (*string*; Default: ) | 要订阅的主题，由 broker 定义。 |

#### 订阅示例 {#an-example-of-a-subscription}

```ros
/iot/mqtt/subscribe broker="broker" topic="my/test/topic"
```

也支持通配符订阅（单级通配符 “**+**” 和多级通配符 “**#**”）（RouterOS **不允许向通配符主题发布消息，但允许订阅**此类主题）：

```ros
/iot/mqtt/subscribe broker="broker" topic="my/test/#"
/iot/mqtt/subscribe broker="broker" topic="my/test/+"
```

这意味着，如果订阅 `topic="my/test/#"`，就能收到发布到任何以通配符符号 “#” 之前那段模式开头的主题的消息（例如 `"my/test/topic"`、`"my/test/topic/something"`）。

同样，如果订阅 `topic="my/test/+"`，就能收到发布到 +1 级主题上的消息（例如 `"my/test/topic"`、`"my/test/something"`）。

### 订阅 {#subscriptions}

**Sub-menu:** `/iot/mqtt/subscriptions`

本节用于管理已添加的订阅（此前通过 [Subscribe](/docs/internet-of-things/mqtt#subscribe) 一节添加）。

其属性与 [Subscribe](/docs/internet-of-things/mqtt#subscribe) 一节相同。

:::info
从 **v7.12beta9** 开始，此菜单允许你为订阅添加“**on-message**”设置。
:::

| Property | Description |
| :-- | :-- |
| **on-message** (*string*; Default: ) | Configure a [script](/docs/developer-guides/scripting) that will be automatically initiated/run whenever a new message is received in the subscribed topic. |

要检查已订阅的主题，请执行以下命令：

```ros
/iot/mqtt/subscriptions/print
0 broker=broker topic="my/test/topic" qos=0
```

按上文 **发布** 部分所示发布测试消息后：

```ros
/iot/mqtt/publish message="test-message" broker="broker" topic="my/test/topic"
```

你应当可以在以下位置查看接收到的消息：

```ros
/iot/mqtt/subscriptions/recv/print
 0 broker=broker topic="my/test/topic" data="test-message" time=2023-05-22 16:57:00 
```

:::info
接收到的消息列表最多保留 1024 个条目，超过后，较旧的条目将被新条目覆盖。
:::

要清除已存储的消息，请执行以下命令：

```ros
/iot/mqtt/subscriptions/recv/clear
```

要在订阅的主题中出现任何新消息时运行[脚本](/docs/developer-guides/scripting)（例如一个基本的“log”脚本），可以使用 `on-message` 功能：

```ros
/iot/mqtt/subscriptions/set on-message={:log info "Got data {$msgData} from topic {$msgTopic}"} broker=broker 0
```

脚本可以使用 **$msgData** 和 **$msgTopic** 变量。**$msgData** 表示已发布的 MQTT 消息，**$msgTopic** 表示该消息发布到的 MQTT 主题。当有新消息出现时，这两个变量会自动生成。

:::note

- **$msgData** 和 **$msgTopic** 变量在“**System>Script**”中创建的脚本里不会生效，也就是说，它们不会在通过“/iot/mqtt/subscriptions/set **on-message=\{`/system/script/run` x}**”添加的脚本中生效。这两个变量仅在“**on-message=\{}**”中编写的脚本内使用时才会生效，例如“**on-message=\{:log info "Got data \{$msgData} from topic \{$msgTopic}"}**”。
- 对 [global](/docs/developer-guides/scripting#scopes) 变量的使用也是如此。如果某些全局变量是由其他脚本“生成”的（即出现在 System>Script>Environment 下的变量），它们在“on-message”脚本中也不会生效。
:::

向已订阅的主题发布新的 MQTT 消息后，应出现一条新的日志记录：

```ros
/log/print
10:19:15 script,info Got data {test-message} from topic {my/test/topic}
```

第二个示例演示如何在出现特定消息（消息中的关键字）时运行脚本。若要在 MQTT 消息包含特定内容或关键字时才运行脚本，可以使用 **if** [条件语句](/docs/developer-guides/scripting#conditional-statement)：

```ros
/iot/mqtt/subscriptions/set 0 on-message={:if ($msgData~"\\{\"test\":\"123\"\\}") do={:log info "Got data {$msgData} from topic {$msgTopic}"}}
```

Or:

```ros
/iot/mqtt/subscriptions/set 0 on-message={:if ($msgData~"test") do={:log info "Got data {$msgData} from topic {$msgTopic}"}}
```

因此，每收到一条 MQTT 消息，脚本都会检查 if 条件是否为真。如果为真（即 **$msgData** 包含 JSON 字符串 **\{"test":"123"}**，或 **$msgData** 包含字符串“**test**”），就会生成日志条目。否则不会发生任何事。

这意味着，仅当您发布如下消息时，脚本才会运行：

```ros
/iot/mqtt/publish broker=broker topic="my/test/topic" message="{\"test\":\"123\"}"
```

当从同时属于多个配置了 `on-message` 的订阅的主题收到消息时，只会运行 **1 个** `on-message` 脚本。RouterOS 将按以下逻辑/优先级选择要运行哪个 `on-message` 脚本：

1. 如果为订阅配置的主题精确匹配 → 第一优先级。
2. 如果主题名称不是精确匹配（使用了通配符）→ 第二优先级用于单层通配符主题。
3. 如果主题不属于单层通配符类别 → 第三优先级用于按主题层级划分的多层通配符主题。

示例：

```ros
/iot/mqtt/subscriptions/print
 0 broker=broker topic="some/sort/of/topic" qos=0 on-message="/system/script/run script1" 

 1 broker=broker topic="some/#" qos=0 on-message="/system/script/run script2" 

 2 broker=broker topic="some/sort/of/+" qos=0 on-message="/system/script/run script3"  

 3 broker=broker topic="some/thing/#" qos=0 on-message="/system/script/run script4"   
```

将数据发布到 `some/sort/of/topic` 时，将启动 script1，因为该主题完全匹配。

将数据发布到 `some/sort/of/thing` 时，将启动 script3 → 因为它属于单层 1v1 通配符主题名称。

将数据发布到 `some/name` 时，将启动 script2 → 因为它属于多级通配符主题名称。

当向 `some/thing/else` 发布数据时，脚本 4 将被触发 → 因为它落在多级通配符主题名下（尽管它也会被 `some/#` 通配符匹配，但它距离 `some/thing/#` 条目更近一级）。

### 取消订阅 {#unsubscribe}

**Sub-menu:** `/iot/mqtt/unsubscribe`

| 属性 | 描述 |
| :-- | :-- |
| **broker**（*字符串*；默认值：） | 选择要取消订阅的 broker。 |
| **topic**（*字符串*；默认值：） | 选择要取消订阅的主题（由 broker 定义）。 |

以下示例展示了如何从 broker 和主题取消订阅：

```ros
/iot/mqtt/unsubscribe broker="broker" topic="my/test/topic"
```

## 使用脚本发布 RouterOS 统计信息 {#publishing-routeros-statistics-using-scripts}

还可以使用[脚本](/docs/developer-guides/scripting)来构建包含 RouterOS 统计信息的 MQTT 消息。然后，可使用 [scheduler](/docs/system-information-and-utilities/scheduler) 随时运行该脚本。

例如，可以运行类似 [mqttpublish.rsc](pathname:///assets/200573055_mqttpublish.rsc) 的脚本（将下方显示的 RouterOS 代码内容复制到新终端中，然后按 <kbd>Enter</kbd>）：

```ros
/system/script/add dont-require-permissions=no name=mqttpublish owner=admin policy=\
    ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon source="#\
    \_Required packages: iot\r\
    \n\r\
    \n################################ Configuration #########################\
    #######\r\
    \n# Name of an existing MQTT broker that should be used for publishing\r\
    \n:local broker \"broker\"\r\
    \n\r\
    \n# MQTT topic where the message should be published\r\
    \n:local topic \"my/test/topic\"\r\
    \n\r\
    \n#################################### System ############################\
    #######\r\
    \n:put (\"[*] Gathering system info...\")\r\
    \n:local cpuLoad [/system/resource/get cpu-load]\r\
    \n:local freeMemory [/system/resource/get free-memory]\r\
    \n:local usedMemory ([/system/resource/get total-memory] - \$freeMemory)\r\
    \n:local rosVersion [/system/package/get value-name=version \\\r\
    \n\A0 \A0 [/system/package/find where name ~ \"^routeros\"]]\r\
    \n:local model [/system/routerboard/get value-name=model]\r\
    \n:local serialNumber [/system/routerboard/get value-name=serial-number]\r\
    \n:local upTime [/system/resource/get uptime]\r\
    \n\r\
    \n#################################### MQTT ##############################\
    #######\r\
    \n:local message \\\r\
    \n\A0 \A0 \"{\\\"model\\\":\\\"\$model\\\",\\\r\
    \n\A0 \A0 \A0 \A0 \A0 \A0 \A0 \A0 \\\"sn\\\":\\\"\$serialNumber\\\",\\\r\
    \n\A0 \A0 \A0 \A0 \A0 \A0 \A0 \A0 \\\"ros\\\":\\\"\$rosVersion\\\",\\\r\
    \n\A0 \A0 \A0 \A0 \A0 \A0 \A0 \A0 \\\"cpu\\\":\$cpuLoad,\\\r\
    \n\A0 \A0 \A0 \A0 \A0 \A0 \A0 \A0 \\\"umem\\\":\$usedMemory,\\\r\
    \n\A0 \A0 \A0 \A0 \A0 \A0 \A0 \A0 \\\"fmem\\\":\$freeMemory,\\\r\
    \n\A0 \A0 \A0 \A0 \A0 \A0 \A0 \A0 \\\"uptime\\\":\\\"\$upTime\\\"}\"\r\
    \n\r\
    \n:log info \"\$message\";\r\
    \n:put (\"[*] Total message size: \$[:len \$message] bytes\")\r\
    \n:put (\"[*] Sending message to MQTT broker...\")\r\
    \n/iot/mqtt/publish broker=\$broker topic=\$topic message=\$message\r\
    \n:put (\"[*] Done\")"
```

脚本从 RouterOS 收集数据（型号名称、序列号、RouterOS 版本、当前 CPU、已用内存、空闲内存和运行时间），并以 JSON 格式将消息（数据）发布到消息代理：

```ros
/system/script/run mqttpublish
[*] Gathering system info...
[*] Total message size: 125 bytes
[*] Sending message to MQTT broker...

[*] Done
```

可以订阅该主题以查看结果：

```ros
/iot/mqtt/subscriptions/recv/print
 0 broker=broker topic="my/test/topic" data="{"model":"RB924i-2nD-BT5&BG77","sn":"E9C80EAEXXXX","ros":"7.9","cpu":13,"umem":47476736,
     "fmem":19632128,"uptime":"02:21:18"}" 
   time=2023-05-22 17:03:52 
```

不要忘记根据你的设置修改脚本中的“Configuration”部分（主题和消息代理）。
