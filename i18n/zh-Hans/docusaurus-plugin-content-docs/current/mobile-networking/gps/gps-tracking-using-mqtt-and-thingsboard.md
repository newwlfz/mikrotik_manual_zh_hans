---
sidebar_key: "mobile-networking/gps/gps-tracking-using-mqtt-and-thingsboard"
sidebar_position: 2
title: "使用 MQTT 和 ThingsBoard 进行 GPS 跟踪"
description: "本页介绍如何在 MikroTik RouterOS 上使用 MQTT 和 ThingsBoard 配置 GPS 跟踪，并详细说明支持 GPS 的设备向服务器发送位置数据的设置步骤。内容涵盖消息代理配置、设备凭据生成，以及适用于 SSL 和非 SSL 环境的 MQTT 发布命令。"
tags:
  - 'mqtt'
  - 'thingsboard'
  - 'gps'
source: https://manual.mikrotik.com/docs/mobile-networking/gps/gps-tracking-using-mqtt-and-thingsboard
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "使用 MQTT 和 ThingsBoard 进行 GPS 跟踪"
---

许多 RouterOS 设备支持 [GPS](/docs/mobile-networking/gps/docs/mobile-networking/gps)。它使 RouterOS 能够确定其 GPS 接收器的精确位置。GPS 坐标将指示当前位置的纬度值和经度值（以及其他参数）。

假设你有一台 [LTAP](https://mikrotik.com/product/ltap)（或任何其他支持 GPS 的 RouterOS 设备），并希望跟踪其位置。你希望路由器将此数据发送到服务器，数据将在那里存储并集成到地图中，因为这样更便于监控。本指南将展示如何实现这一点。此场景将使用 MQTT 协议与名为 [ThingsBoard](https://thingsboard.io/) 的平台进行通信。

ThingsBoard 提供云解决方案以及不同的本地安装选项（适用于不同操作系统）。

由于已新增 [Container](/docs/containers) 功能，现在也可以在 RouterOS 内运行该平台。这意味着，你可以仅使用 RouterOS 设备构建此场景 → 即你希望跟踪的、支持 GPS 的设备（例如，配备 [LTAP](https://mikrotik.com/product/ltap) 的车辆 → 充当 **MQTT 发布者** 的 RouterOS 设备），以及运行在更强大的 RouterOS 设备内的 ThingsBoard 服务器（例如，[CHR](/docs/getting-started/routeros-licensing/chr) 机器 → 充当 **MQTT 代理** 的 RouterOS 设备）。

如果你要选择此路由（Container 路由），请务必谨慎选择计划用作“服务器”的设备，因为此实现可能占用大量 RAM（建议使用至少具有 **2 GB** **RAM** 或 **1 GB RAM** **且负载极低**，并且架构为 **ARM64** 或 **AMD64** 的设备）。

## 配置 {#configuration}

本指南将演示如何配置 GPS 接收器（MQTT 发布者）以及如何设置 ThingsBoard。

如果要使用 Container 功能运行 ThingsBoard 实例（MQTT 代理），请参阅[此处](/docs/containers/user-guides/container-thingsboard-mqtt-http-server)的指南。有关 ThingsBoard 和 MQTT 配置的一般性说明，可参阅[此处](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration)的指南。请务必阅读这两篇指南，其中包含更多有用信息。

继续操作之前，请确保 ThingsBoard 已启动并运行，且能够访问其 WEB 管理门户。确认 MQTT 端口已开放和/或已正确进行端口转发。

### ThingsBoard 准备工作 {#thingsboard-preparation}

:::info
为简便起见，本示例将展示 [access-token](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration#access-token-scenario-1) 与 [通过 access-token 进行单向 SSL 通信](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration#one-way-ssl-communication-scenario) 两种场景，但你也可以使用其他可用选项。
:::

进入“**Devices**”菜单，通过“**Add new device**”按钮添加新设备 → 为其命名并创建（例如 LTAP）：

![ThingsBoard Devices page with the add new device button](/img/062635ec753a108d.webp)

点击刚刚添加的设备，进入“**Details**”部分，并在“**Manage credentials/Device Credentials**”设置下生成 access token：

![ThingsBoard Device Credentials dialog with the access token](/img/cb33058054456e88.webp)

### MQTT broker 配置 {#mqtt-broker-configuration}

如果是本地测试，或 broker 可通过 VPN 访问，则可以使用非 SSL 的 MQTT：

```ros
/iot/mqtt/brokers/add name=tb address=x.x.x.x port=1883 username=access_token
```

Where:

- `name` 是希望为 broker 指定的名称，该名称将在后续脚本中使用。
- `address` 是 broker 的 IP 地址。
- `port` 是 broker 监听的 TCP 端口 → 非 SSL 时通常为 TCP 1883。
- `username` 由 MQTT broker 决定，本例中是 ThingsBoard 管理门户中生成的“access token”。

如果是公网访问（希望通过 broker 的公网 IP 地址访问它），**建议使用 SSL MQTT**：

```ros
/iot/mqtt/brokers/add name=tb address=x.x.x.x port=8883 username=access_token ssl=yes
```

Where:

- `name` 是希望为 broker 指定的名称，该名称将在后续脚本中使用。
- `address` 是 broker 的 IP 地址。
- `port` 是 broker 监听的 TCP 端口 → SSL 时通常为 TCP 8883。
- `username` 由 MQTT broker 决定，本例中是 ThingsBoard 管理门户中生成的“access token”。
- `ssl` 启用 SSL MQTT 通信。

### MQTT 发布 {#mqtt-publish}

可使用以下命令，通过静态消息测试 MQTT 发布：

```ros
/iot/mqtt/publish broker="tb" topic="v1/devices/me/telemetry" message="{\"test\":\"123\"}"
```

要发布 GPS 坐标，请导入下方所示的脚本：

```ros
/system/script/add dont-require-permissions=no name=mqttgps owner=admin policy="ftp,re\
    boot,read,write,policy,test,password,sniff,sensitive,romon" \
    source="    ###Configuration###\r\
    \n    #Enter pre-configured broker's name within \"\":\r\
    \n    :local broker \"tb\"\r\
    \n    #Enter the topic name within \"\", per the broker's config\
    uration:\r\
    \n    :local topic \"v1/devices/me/telemetry\"\r\
    \n\r\
    \n    ###Variables####\r\
    \n    :global lat\r\
    \n    :global lon\r\
    \n    :global alt1\r\
    \n    :global alt2\r\
    \n\r\
    \n    ###GPS####\r\
    \n    :put (\"[*] Capturing GPS coordinates...\")\r\
    \n    /system/gps/monitor once do={\r\
    \n    :set \$lat \$(\"latitude\");\r\
    \n    :set \$lon \$(\"longitude\");\r\
    \n    :set \$alt1 \$(\"altitude\")}\r\
    \n    ###remove \"meters\" from the value because JSON format wi\
    ll not understand it###\r\
    \n    :set \$alt2 [:pick \$alt1 0 [find \$alt1 \" m\"]]\r\
    \n\r\
    \n    :local message \\\r\
    \n    \"{\\\"latitude\\\":\$lat,\\\r\
    \n    \\\"longitude\\\":\$lon,\\\r\
    \n    \\\"altitude\\\":\$alt2}\"\r\
    \n\r\
    \n    ###MQTT###\r\
    \n    :if (\$lat != \"none\") do={\\\r\
    \n    :put (\"[*] Sending message to MQTT broker...\");\r\
    \n    /iot/mqtt/publish broker=\$broker topic=\$topic message=\$\
    message} else={:put (\"[*] Latitude=none, not posting anything!\
    \");:log info \"Latitude=none, not posting anything!\"}"
```

简而言之，该脚本会采集 GPS 信息，具体包括纬度、经度和海拔值。随后，它将这些值组织成一条 JSON 消息。如果脚本启动时纬度值不等于 “none”（即等于任意实际数值），则会通过 MQTT 将该 JSON 消息发送到名为“**tb**”的代理。如果无法采集 GPS 数据，则“latitude”会被识别为“none”，此时脚本只会记录未能采集到任何内容，不会执行其他操作。

这是一个非常基础的示例。你可以随意修改脚本，并按需添加自己的“if”（例如在没有 GPS 信号时发送邮件通知）和其他参数（任意其他 RouterOS 捕获的值，比如固件版本）。

使用以下命令运行脚本：

```ros
/system/script/run mqttgps 
[*] Capturing GPS coordinates...
        date-and-time: 2023-02-01 10:39:37
             latitude: 56.969862
            longitude: 24.162425
             altitude: 31.799999 m
                speed: 1.000080 km/h
  destination-bearing: none
         true-bearing: 153.089996 deg. True
     magnetic-bearing: 0.000000 deg. Mag
                valid: yes
           satellites: 6
          fix-quality: 1
  horizontal-dilution: 1.42
             data-age: 0s
[*] Sending message to MQTT broker...
```

要自动化该过程，请添加一个 [scheduler](/docs/system-information-and-utilities/scheduler)（例如每隔 30 秒运行一次脚本）：

```ros
/system/scheduler/add name=mqttgpsscheduler interval=30s on-event="/system/script/run mqttgps"
```

## 结果验证 {#result-verification}

在已创建的设备下进入“Latest telemetry”部分，确认数据已上报：

![ThingsBoard device Latest telemetry with the posted data](/img/0a8a6c973a9c90b9.webp)

## 使用地图进行数据可视化 {#data-visualization-using-maps}

ThingsBoard 支持通过[小部件](https://thingsboard.io/docs/user-guide/ui/widget-library/)创建美观的仪表板。在本例中，我们需要跟踪 LTAP 的 GPS 坐标，因此需要地图小部件。

选择纬度和经度值，然后点击“**Show on widget**”按钮：

![ThingsBoard Latest telemetry with the latitude and longitude keys selected](/img/37aa7ead6b186573.webp)

找到“**Maps**”软件包，并点击“**添加到仪表板**”：

![ThingsBoard widget bundles with the Maps bundle and the Add to dashboard button](/img/6baa63ad7eaf37e5.webp)

选择一个现有仪表板，或新建一个并按喜好命名：

![ThingsBoard Add widget to dashboard dialog for creating a new dashboard](/img/d095d56ffccb51fd.webp)

通过 scheduler 或手动运行脚本，然后检查结果：

![ThingsBoard My Maps dashboard with the route map and a device marker](/img/ccc0acdea12f403a.webp)

现在，可以将其安装到移动目标上并跟踪其位置：

![ThingsBoard My Maps dashboard with the device location tracked on the map](/img/2225362d4a81fbe9.webp)
