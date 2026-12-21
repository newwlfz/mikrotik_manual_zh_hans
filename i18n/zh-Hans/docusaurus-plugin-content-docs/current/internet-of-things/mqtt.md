---
sidebar_key: "internet-of-things/mqtt"
title: "MQTT"
description: "本页介绍 MikroTik RouterOS 中的 MQTT 集成，涵盖面向 Kaa 和 ThingsBoard 等 IoT 平台的发布者/订阅者工作流程。文档说明了 MQTT 协议基础知识、RouterOS 作为 MQTT broker/client 的能力，并提供了面向 AWS/Azure 云平台的配置示例。"
tags:
  - 'mqtt'
  - 'iot'
  - 'publish-subscribe'
source: https://manual.mikrotik.com/docs/internet-of-things/mqtt
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

MQTT 是 OASIS 和 ISO 的开放标准，是一种轻量级的发布-订阅协议，用于在设备之间传输消息。典型的 MQTT 部署包含三种角色：

- 发布者向代理上的主题发送消息。
- 代理（MQTT 服务器）接收消息，并将每条消息转发给订阅了该主题的客户端。
- 订阅者接收其订阅主题的消息。

RouterOS 是 MQTT 客户端：它在代理上发布消息并订阅主题。如需在路由器本身上运行代理，请使用 [Container](../containers.md)，具体示例请参阅 [Container - mosquitto MQTT 服务器](../containers/user-guides/container-mosquitto-mqtt-server.md)。

MQTT 客户端属于 `iot` 软件包，这是针对路由器架构的额外软件包（请参阅[软件包](../getting-started/installation-and-upgrade/packages.md)）。安装后会出现 `/iot/mqtt` 菜单。

使用云平台和 IoT 服务的示例：

- [MQTT/HTTPS example with the AWS cloud platform](./bluetooth/user-guides/mqtt-https-and-aws-configuration.md)
- [MQTT example with the Azure cloud platform](./bluetooth/user-guides/mqtt-and-azure-configuration.md)
- [MQTT 和 ThingsBoard 配置](./mqtt/mqtt-and-thingsboard-configuration.md)
- [Kaa IoT 设置](./mqtt/kaa-iot-setup.md)

AWS 和 Azure 示例会发布 Bluetooth 标签数据，因此需要使用内置 Bluetooth 芯片的设备，例如 [KNOT](https://mikrotik.com/product/knot)。

<DocCardList />

## 连接到代理 {#connect-to-a-broker}

添加代理并连接到它。在本示例中，代理位于 192.168.99.10，使用默认的 MQTT 端口 1883，并接受用户 `mario`：

```ros
/iot/mqtt/brokers/add name=mq-broker address=192.168.99.10 \
    client-id=office-router username=mario password=mqtt-example-pass
/iot/mqtt/connect broker=mq-broker
```

检查路由器是否已连接：

```ros
[admin@MikroTik] > /iot/mqtt/brokers/print proplist=name,client-id,username,connected
0  name="mq-broker" client-id="office-router" username="mario" connected=yes
```

为每台路由器设置各自的 `client-id`。代理通过此 ID 识别客户端；当第二个客户端使用已连接的 ID 连接时，代理会关闭第一个连接。`client-id` 为空时，路由器以 `MT` 身份连接。

`connect` 仅打开一次连接。要在代理重启或网络故障后保持路由器连接，请设置 `auto-connect=yes`，如本页“遗嘱”一节所述。要关闭连接，请运行 `/iot/mqtt/disconnect broker=mq-broker`。无法删除已连接的代理：请先断开连接。

## 发布消息 {#publish-a-message}

将路由器的状态发布到 `office/router/status` 主题：

```ros
/iot/mqtt/publish broker=mq-broker topic="office/router/status" \
    message="online" qos=1 retain=yes
```

设置 `retain=yes` 后，代理会保留该主题的最后一条消息，并将其发送给之后订阅的每个客户端。在另一台主机上使用 Mosquitto 命令行客户端进行检查：

```bash
$ mosquitto_sub -h 192.168.99.10 -u mario -P mqtt-example-pass \
    -t office/router/status -v -C 1
office/router/status online
```

`qos` 参数用于选择消息的 MQTT 服务质量：

- `0`（默认）- 消息最多接收一次：路由器发送一次，不等待确认。
- `1` - 消息至少接收一次：路由器会持续发送，直到收到代理的确认（`PUBACK`）。
- `2` - 消息恰好接收一次：路由器与代理交换四个数据包（`PUBLISH`、`PUBREC`、`PUBREL`、`PUBCOMP`）。

`publish` 在路由器尚未连接时会先连接到代理，之后连接保持打开。若仅通过已打开的连接发布，请设置 `force=no`：此时命令会失败并返回 `Broker not connected`。若要在消息发送后关闭连接，请设置 `disconnect-after=yes`。

不能向包含通配符 `+` 或 `#` 的主题发布。此时命令会失败并返回 `Invalid topic`。

## 订阅主题 {#subscribe-to-topics}

订阅路由器接收命令的主题，以及 `office/sensors/` 下的所有主题：

```ros
/iot/mqtt/subscribe broker=mq-broker topic="office/router/cmd"
/iot/mqtt/subscribe broker=mq-broker topic="office/sensors/#" qos=1
```

主题可以包含 MQTT 通配符：

- `#` 匹配主题末尾任意数量的层级。`office/sensors/#` 会接收 `office/sensors/humidity` 和 `office/sensors/hall/temperature`。
- `+` 匹配恰好一个层级。`office/+/temperature` 会接收 `office/kitchen/temperature`，但不会接收 `office/sensors/hall/temperature`。

`subscribe` 命令会在已打开的连接上立即订阅；如果路由器尚未连接，则先建立连接（设置 `force=no` 则改为直接失败）。该命令还会将订阅保存到 `/iot/mqtt/subscriptions`，路由器每次连接时都会订阅该列表中的每个主题。

:::info
直接在 `/iot/mqtt/subscriptions` 中添加（使用 `add`）的订阅只会在下一次连接时到达代理：如果路由器已连接，请重新建立连接。
:::

当传感器发布值时，例如使用 Mosquitto 客户端：

```bash
$ mosquitto_pub -h 192.168.99.10 -u mario -P mqtt-example-pass \
    -t office/sensors/hall/temperature -m 21.5
```

订阅和接收到的消息会显示在 RouterOS 中：

```ros
[admin@MikroTik] > /iot/mqtt/subscriptions/print
0  broker=mq-broker topic="office/router/cmd" qos=0 on-message=""
 
1  broker=mq-broker topic="office/sensors/#" qos=1 on-message=""

[admin@MikroTik] > /iot/mqtt/subscriptions/recv/print
0  broker=mq-broker topic="office/sensors/hall/temperature" data="21.5"
   time=2026-12-18 14:58:30
```

:::info
接收到的消息列表最多约 1024 条：新消息会覆盖最旧的消息。
:::

路由器订阅某个主题后，就会收到代理上的保留消息。要清空列表，请运行 `/iot/mqtt/subscriptions/recv/clear`。要实时查看到达的消息，请运行 `/iot/mqtt/subscriptions/monitor-data`。该命令显示最后接收到的消息，并在有新消息到达时刷新。

要停止接收某个主题，请取消订阅。该命令还会从 `/iot/mqtt/subscriptions` 中删除该条目：

```ros
/iot/mqtt/unsubscribe broker=mq-broker topic="office/sensors/#"
```

## 收到消息时运行脚本 {#run-a-script-when-a-message-arrives}

订阅的 `on-message` 设置包含一个 [脚本](../developer-guides/scripting.md)，该脚本会在其主题收到每条消息时运行。在脚本中，`$msgData` 保存消息，`$msgTopic` 保存消息发布到的主题。记录路由器收到的每条命令：

```ros
/iot/mqtt/subscriptions/set [find topic="office/router/cmd"] \
    on-message={:log info "MQTT {$msgTopic}: {$msgData}"}
```

客户端向 `office/router/cmd` 发布 `ping` 后，日志显示：

```ros
[admin@MikroTik] > /log/print where message~"^MQTT"
 2026-12-18 14:58:32 script,info MQTT {office/router/cmd}: {ping}
```

使用[条件语句](../developer-guides/scripting.md#conditional-statement)仅对部分消息执行操作。该订阅通过将路由器的运行时间发布到 `office/router/uptime` 来应答消息 `uptime`：

```ros
/iot/mqtt/subscriptions/set [find topic="office/router/cmd"] \
    on-message={
    :if ($msgData = "uptime") do={
        /iot/mqtt/publish broker=mq-broker \
            topic="office/router/uptime" \
            message=[/system/resource/get uptime]
    }
}
```

客户端将 `uptime` 发布到 `office/router/cmd` 后，`office/router/uptime` 的订阅者会收到应答：

```bash
$ mosquitto_sub -h 192.168.99.10 -u mario -P mqtt-example-pass \
    -t office/router/uptime -v -C 1
office/router/uptime 00:16:41
```

要匹配消息的一部分，请使用正则表达式运算符 `~`。例如，`($msgData~"\\{\"test\":\"123\"\\}")` 对包含 JSON 文本 `{"test":"123"}` 的消息为真，而 `($msgData~"test")` 对任何包含 `test` 的消息为真。

:::note

`$msgData` 和 `$msgTopic` 仅存在于 `on-message` 脚本本身中。通过 `on-message="/system/script/run <name>"` 启动的来自 `/system/script` 的脚本无法获取它们，即使使用 `:global msgData` 也不行。其他脚本创建的全局变量在 `on-message` 内同样为空。
:::

### 匹配多个订阅的消息 {#messages-that-match-several-subscriptions}

当收到的消息与多个订阅的主题匹配时，RouterOS 会按以下顺序运行其中一个订阅的 `on-message` 脚本：

1. 主题与消息主题完全相同的订阅。
2. 使用单级通配符 `+` 的订阅。
3. 使用多级通配符 `#` 的订阅。在多个此类订阅中，`#` 之前主题层级更多的订阅优先。

例如，订阅了以下四个主题时：

| 订阅主题 | 其脚本针对发布到以下主题的消息运行 |
| :-- | :-- |
| `some/sort/of/topic` | `some/sort/of/topic` |
| `some/sort/of/+` | `some/sort/of/thing` |
| `some/thing/#` | `some/thing/else` 和 `some/thing`（两者也匹配 `some/#`） |
| `some/#` | `some/name` 和 `some/sort/x/y` |

对于匹配的每个订阅，代理都可以发送一份消息副本（Mosquitto 即如此）。每份副本随后都会显示在接收列表中，并且每份副本都会运行一次所选脚本。

### 限制同时运行的脚本数量 {#limit-the-number-of-scripts-that-run-at-once}

代理设置 [`parallel-scripts-limit`](../cli-reference/iot/mqtt/brokers.md#parallel-scripts-limit) 用于设置该代理可同时运行多少个 `on-message` 脚本（默认 3）。达到该限制时，新消息不会启动其脚本。该消息仍会显示在接收列表中，日志中会显示类似如下的一行：

```text
 2026-12-18 14:53:01 mqtt,warning mq-broker: Ignoring script execution on topic 'office/test/slow'. Too many broker scripts already running (3/3)
```

## 按计划发布路由器统计信息 {#publish-router-statistics-on-a-schedule}

该脚本收集型号、序列号、RouterOS 版本、CPU 负载、已用和可用内存以及运行时间，并将其作为一条 JSON 消息发布。[scheduler](../system-information-and-utilities/scheduler.md) 条目每五分钟运行一次。将 `broker` 和 `topic` 改为你自己的值：

```ros
/system/script/add name=mq-publish-stats source={
    :local broker "mq-broker"
    :local topic "office/router/stats"
    :local free [/system/resource/get free-memory]
    :local total [/system/resource/get total-memory]
    :local data {
        "model"=[/system/routerboard/get model];
        "sn"=[/system/routerboard/get serial-number];
        "ros"=[/system/package/get [find name=routeros] version];
        "cpu"=[/system/resource/get cpu-load];
        "umem"=($total - $free);
        "fmem"=$free;
        "uptime"=[/system/resource/get uptime]
    }
    :local message [:serialize to=json value=$data]
    :put "Sending $[:len $message] bytes to broker $broker"
    /iot/mqtt/publish broker=$broker topic=$topic message=$message
}
/system/scheduler/add name=mq-publish-stats interval=5m \
    on-event=mq-publish-stats
```

运行一次脚本以检查：

```ros
[admin@MikroTik] > /system/script/run mq-publish-stats
Sending 123 bytes to broker mq-broker
```

订阅 `office/router/stats` 的客户端会收到一个 JSON 对象，其中包含键 `cpu`、`fmem`、`model`、`ros`、`sn`、`umem` 和 `uptime`。

## 通过 TLS 连接 {#connect-over-tls}

为加密连接，代理需要 TLS 监听器，通常使用端口 8883。路由器会校验代理的证书，因此需要签发该证书的证书颁发机构（CA）的证书。将 CA 证书上传到路由器（例如通过 SFTP 或将其拖入 WinBox 的 **Files** 窗口），导入该证书，然后将代理切换为 TLS：

```ros
/certificate/import file-name=mq-ca.crt name=mq-ca
/iot/mqtt/disconnect broker=mq-broker
/iot/mqtt/brokers/set [find name=mq-broker] ssl=yes port=8883
/iot/mqtt/connect broker=mq-broker
```

`ssl=yes` 不会更改端口：请将 `port` 设置为代理的 TLS 端口。如果没有签发代理证书的可信 CA 证书，`connect` 会失败并提示 `Connection failed`，日志中会显示 `mqtt,error ssl failure [ssl: no trusted CA certificate found]`。导入证书并信任证书的方法请参阅[证书](../authentication-authorization-accounting/certificates.md)。

当代理要求客户端证书时，导入路由器证书及其私钥，并在代理的 `certificate` 设置中选择该证书：

```ros
/certificate/import file-name=mq-client.crt name=mq-client
/certificate/import file-name=mq-client.key name=mq-client
/iot/mqtt/brokers/set [find name=mq-broker] certificate=mq-client
```

## 保持连接并设置遗嘱消息 {#keep-the-connection-up-and-set-a-last-will}

使用 `auto-connect=yes` 时，路由器会在连接丢失后（例如 broker 重启时）重新连接到 broker，并持续尝试直到 broker 响应。通过 `/iot/mqtt/disconnect` 断开的 broker 会保持断开状态。

遗嘱消息是当路由器的连接在没有路由器发送 `DISCONNECT` 数据包的情况下结束时，由 broker 代路由器发布的消息。其他客户端可由此得知该路由器已离线。路由器在连接时会向 broker 发送遗嘱消息，因此更改后请重新连接：

```ros
/iot/mqtt/brokers/set [find name=mq-broker] auto-connect=yes \
    will-topic="office/router/status" will-message="offline" \
    will-qos=1 will-retain=yes
/iot/mqtt/disconnect broker=mq-broker
/iot/mqtt/connect broker=mq-broker
```

`W` 标志表示该 broker 条目已设置遗嘱消息：

```ros
[admin@MikroTik] > /iot/mqtt/brokers/print proplist=name,will-topic,will-message,auto-connect,connected
Flags: W - WILL MESSAGE ENABLED
0  W name="mq-broker" will-topic="office/router/status" will-message="offline"
     auto-connect=yes connected=yes
```

将 `will-retain=yes` 时，代理会将 `offline` 保留为 `office/router/status` 的保留消息。之后以 `retain=yes` 执行 `publish` 发布 `online`（如本页发布示例所示）会将其替换。当路由器通过 `/iot/mqtt/disconnect` 或 `disconnect-after=yes` 断开连接时，代理不会发布遗嘱消息。

路由器按 [`keep-alive`](../cli-reference/iot/mqtt/brokers.md#keep-alive) 间隔（默认 60 秒）向代理发送 `PINGREQ` 数据包，以便代理确认客户端仍在线。请根据代理的设置调整该值。

## 故障排除 {#troubleshooting}

- `connect` 后出现 `connected=no`：使用 `/log/print where topics~"mqtt"` 查看日志。用户名或密码错误会显示为 `mqtt,warning peer disconnected`。
- TLS 错误显示为 `mqtt,error ssl failure [...]`，同时会有一条 `ssld,error` 行指明代理地址。检查 CA 证书和 `port`。
- 当 `auto-connect=yes` 尝试连接无响应的代理时，`mqtt,warning mq-broker: couldn't write packet (-1) [Connection refused]` 会重复出现。
- 脚本收不到消息：应在 `on-message` 脚本本身中使用 `$msgData` 和 `$msgTopic`，而不是在其启动的脚本中使用。
- 在 `/iot/mqtt/subscriptions` 中添加的订阅收不到任何内容：请断开后重新连接，或使用 `subscribe` 命令。
- 删除代理时出现 `failure: Broker is connected`：请先断开连接。

## 技术细节 {#technical-details}

- 路由器使用 MQTT 版本 3.1.1 和 clean session 进行连接。
- `publish` 支持 `qos` 0、1 和 2。更高的值会失败并提示 `Max QoS is 2`。
- 主题最长可达 16384 个字符，消息最长可达 32768 个字符。
- `mqtt` 日志主题记录客户端的连接和 TLS 消息。
- 当 `auto-connect=yes` 无法连接代理时，路由器每 10 秒重试一次。
- 代理的密码属于[敏感参数](../getting-started/configuration-management/list-of-menus-with-sensitive-parameters.md)：`export` 仅在启用 `show-sensitive` 时显示该密码。

所有设置和命令均在 CLI 参考中有说明：[`/iot/mqtt`](./mqtt.md)、[brokers](../cli-reference/iot/mqtt/brokers.md)、[publish](../cli-reference/iot/mqtt/publish.md)、[subscribe](../cli-reference/iot/mqtt/subscribe.md)、[unsubscribe](../cli-reference/iot/mqtt/unsubscribe.md) 和 [subscriptions](../cli-reference/iot/mqtt/subscriptions.md)。
