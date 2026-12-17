---
title: "MQTT"
description: 'This page documents MQTT integration in MikroTik RouterOS, covering publisher/subscriber workflows for IoT platforms like Kaa and ThingsBoard. It explains MQTT protocol basics, RouterOS capabilities as an MQTT broker/client, and provides configuration examples for AWS/Azure cloud platforms.'
tags:
  - 'mqtt'
  - 'iot'
  - 'publish-subscribe'
source: https://manual.mikrotik.com/docs/7.25/internet-of-things/mqtt
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T06:11:13.460Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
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

| Property | Description |
| :-- | :-- |
| **address** (*IP\|hostname*; Default: ) | Broker 的 IP 地址或主机名。 |
| **auto-connect** (*yes \| no*; Default: **no**) | 启用后，当与 MQTT broker 的连接断开或被中断时，RouterOS 会不断尝试重新建立连接。 |
| **certificate** (*string*; Default: ) | 用于 SSL 连接的[证书存储中的证书](/docs/authentication-authorization-accounting/certificates)。 |
| **client-id** (*string*; Default: ) | 用于该连接的唯一 ID。Broker 使用此 ID 识别客户端。 |
| **keep-alive** (*integer:30..64800*; Default: **60**) | 定义时间（单位为秒）的参数，超过该时间后客户端应向 MQTT broker 发送 "ping"，表明自己"存活"，以确保连接持续保持。该值应根据 MQTT broker 的设置进行配置。 |
| **name** (*string*; Default: ) | Broker 的描述性名称。 |
| **parallel-scripts-limit**(*integer:3..1000;* Default: off) | 定义该 broker 的 [on-message](#subscriptions) 功能允许在同一时刻运行的脚本数量的参数。在消息持续大量发布的情况下，可用于降低 CPU 负载。 |
| **password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Broker 的密码（如果 broker 要求）。 |
| **port** (*integer:*0..4294967295**; Default: **1883**) | Broker 使用的网络端口。 |
| **ssl** (*yes \| no*; Default: **no**) | Secure Socket Layer 配置。 |
| **username** (*string*; Default: ) | Broker 的用户名（如果 broker 要求）。 |
| **will-message** (*string*; Default: ) | 配置遗嘱（Last Will and Testament，LWT）消息，该消息将在连接期间发送给 broker。此消息会存储在 broker 上。除非 RouterOS 意外断开与 broker 的连接（未发送正常的 "DISCONNECT" 数据包），否则 broker 不会发布该消息。 |
| **will-qos**(*integer*; Default: ) | 配置 LWT 消息的 QoS 值。 |
| **will-retain**(yes \| no; Default: ) | 配置是否保留 LWT 消息。 |
| **will-topic**(*string*; Default: ) | 配置 LWT 主题，即 **will-message** 的发布位置。 |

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

This section is used to manage already-added subscriptions (that were previously added via the [Subscribe](/docs/internet-of-things/mqtt#subscribe) section).

It has the same properties as the [Subscribe](/docs/internet-of-things/mqtt#subscribe) section.

:::info
Starting with **v7.12beta9**, this menu allows you to add the "**on-message**" setting to your subscriptions.
:::

| Property | Description |
| :-- | :-- |
| **on-message** (*string*; Default: ) | Configure a [script](/docs/developer-guides/scripting) that will be automatically initiated/run whenever a new message is received in the subscribed topic. |

To check already subscribed topics, issue the command:

```ros
/iot/mqtt/subscriptions/print
0 broker=broker topic="my/test/topic" qos=0
```

After you publish a test message as shown in the **Publish** section above:

```ros
/iot/mqtt/publish message="test-message" broker="broker" topic="my/test/topic"
```

You should be able to check the received message under:

```ros
/iot/mqtt/subscriptions/recv/print
 0 broker=broker topic="my/test/topic" data="test-message" time=2023-05-22 16:57:00 
```

:::info
The received message list is limited to 1024 entries, after which, older entries will get overwritten with the new ones.
:::

To clear stored messages, issue the command:

```ros
/iot/mqtt/subscriptions/recv/clear
```

To run a [script](/docs/developer-guides/scripting) (for example, a basic "log" script) whenever any new message appears in the subscribed topic, you can use the `on-message` feature:

```ros
/iot/mqtt/subscriptions/set on-message={:log info "Got data {$msgData} from topic {$msgTopic}"} broker=broker 0
```

The script can use **$msgData** and **$msgTopic** variables. **$msgData** defines the MQTT message that was published and **$msgTopic** defines the MQTT topic where the message was published. Both variables are automatically generated when a new message appears.

:::note

- **$msgData** and **$msgTopic** variables will not work when used in the "**System>Script**" section-created scripts, meaning, they will not work inside "/iot/mqtt/subscriptions/set **on-message=\{`/system/script/run` x}**" added scripts. Both variables will work only when they are used inside the "**on-message=\{}**" written script, like, for example, "**on-message=\{:log info "Got data \{$msgData} from topic \{$msgTopic}"}**".
- The same applies to [global](/docs/developer-guides/scripting#scopes) variable usage. If there are global variables that are "generated" using other scripts (variables that appear under the System>Script>Environment section), they will not work inside the "on-message" script.

:::

After you publish a new MQTT message to the subscribed topic, a new log entry should appear:

```ros
/log/print
10:19:15 script,info Got data {test-message} from topic {my/test/topic}
```

A second example shows how to run a script whenever a specific message (keywords from the message) appears. To achieve a scenario where we want to run a script only when the MQTT message has specific content or a keyword, we can utilize the **if** [condition statement](/docs/developer-guides/scripting#conditional-statement):

```ros
/iot/mqtt/subscriptions/set 0 on-message={:if ($msgData~"\\{\"test\":\"123\"\\}") do={:log info "Got data {$msgData} from topic {$msgTopic}"}}
```

Or:

```ros
/iot/mqtt/subscriptions/set 0 on-message={:if ($msgData~"test") do={:log info "Got data {$msgData} from topic {$msgTopic}"}}
```

As a result, on every received MQTT message, the script will check whether the if condition is true. If it is true (if **$msgData** contains the JSON string **\{"test":"123"}**or if **$msgData** contains the string "**test**"), the log entry will be generated. Otherwise, nothing will happen.

Meaning, the script will be run only when you publish a message like this:

```ros
/iot/mqtt/publish broker=broker topic="my/test/topic" message="{\"test\":\"123\"}"
```

When you receive a message from a topic that falls under multiple subscriptions with `on-message` configuration, only **x1** `on-message` script will be run. RouterOS will choose which `on-message` script to run using the following logic/priority:

1. If the topic configured for the subscription is an exact match → the first priority.
2. If the topic name is not an exact match (wildcard is used) → the second priority is for single level wildcard topics.
3. If the topic does not fall under the single level wildcard category → the third priority is for multi-level wildcard topics based on the topic level.

An example:

```ros
/iot/mqtt/subscriptions/print
 0 broker=broker topic="some/sort/of/topic" qos=0 on-message="/system/script/run script1" 

 1 broker=broker topic="some/#" qos=0 on-message="/system/script/run script2" 

 2 broker=broker topic="some/sort/of/+" qos=0 on-message="/system/script/run script3"  

 3 broker=broker topic="some/thing/#" qos=0 on-message="/system/script/run script4"   
```

When you publish the data to `some/sort/of/topic`, script1 will be initiated because the topic is an exact match.

When you publish the data to `some/sort/of/thing`, script3 will be initiated → because it falls under the single 1v1 wildcard topic name.

When you publish the data to `some/name`, script2 will be initiated →  because it falls under the multi-level wildcard topic name.

When you publish the data to `some/thing/else`, script 4 will be initiated → because it falls under the multi-level wildcard topic name (even though it is also matched by `some/#` wildcard, it is one level closer to the `some/thing/#` entry).

### Unsubscribe

**Sub-menu:** `/iot/mqtt/unsubscribe`

| Property | Description |
| :-- | :-- |
| **broker** (*string*; Default: ) | Select the broker to unsubscribe from. |
| **topic** (*string*; Default: ) | Select a topic, as defined by the broker, to unsubscribe from. |

An example of unsubscribing from the broker and the topic is shown below:

```ros
/iot/mqtt/unsubscribe broker="broker" topic="my/test/topic"
```

## Publishing RouterOS statistics using scripts

You can also use [scripts](/docs/developer-guides/scripting) to structure MQTT messages that contain RouterOS statistics. Then, you can apply the [scheduler](/docs/system-information-and-utilities/scheduler) to run the script whenever you like.

For example, you can run a script like [mqttpublish.rsc](pathname:///assets/200573055_mqttpublish.rsc) (copy the content of the RouterOS code shown below into a new terminal and press <kbd>Enter</kbd>):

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

The script collects the data from the RouterOS (model name, serial number, RouterOS version, current CPU, used memory, free memory, and uptime) and publishes the message (the data) to the broker in the JSON format:

```ros
/system/script/run mqttpublish
[*] Gathering system info...
[*] Total message size: 125 bytes
[*] Sending message to MQTT broker...

[*] Done
```

You can subscribe to the topic to check the results:

```ros
/iot/mqtt/subscriptions/recv/print
 0 broker=broker topic="my/test/topic" data="{"model":"RB924i-2nD-BT5&BG77","sn":"E9C80EAEXXXX","ros":"7.9","cpu":13,"umem":47476736,
     "fmem":19632128,"uptime":"02:21:18"}" 
   time=2023-05-22 17:03:52 
```

Do not forget to change the "Configuration" part of the script (topic and the broker) based on your settings.
