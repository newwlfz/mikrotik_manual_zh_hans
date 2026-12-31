---
sidebar_key: "internet-of-things/mqtt/kaa-iot-setup"
sidebar_position: 1
title: "Kaa IoT 设置"
description: "本页介绍面向 MikroTik RouterOS 的 Kaa IoT 配置，涵盖对 MQTT 和 HTTP 协议的支持、通过脚本进行系统资源监控，以及 Kaa IoT 门户的配置步骤（包括创建应用和设备、管理端点令牌）。此外还概述了 RouterOS 的前置条件，例如可访问互联网，以及使用 MQTT 时可选安装 iot 包。"
tags:
  - 'mqtt'
  - 'http'
  - 'scripting'
source: https://manual.mikrotik.com/docs/internet-of-things/mqtt/kaa-iot-setup
captured_at: '2026-12-31T10:10:58.990Z'
translated_at: "2026-12-31T10:52:11.952Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
sidebar_label: "Kaa IoT 设置"
---

[MQTT](/docs/internet-of-things/mqtt/docs/internet-of-things/mqtt) 和 [HTTP](../../system-information-and-utilities/fetch.md) 是用于传输各类数据的最流行协议之一。这两种协议在不同 IoT 部署中均被广泛使用，并且都受 [RouterOS](../../getting-started/software-specifications.md) 支持。

你可能会问：是什么类型的数据？几乎任何数据……RouterOS 的[脚本](../../developer-guides/scripting.md)是非常强大的工具，借助[调度](../../system-information-and-utilities/scheduler.md)可以帮助你实现设备自动化。

例如，你可以使用命令 `/system/resource/print` 查看系统资源信息：

```ros
/system/resource/print
                   uptime: 4d1h37m55s
                  version: 7.14.3 (stable)
               build-time: 2024-04-17 12:47:58
         factory-software: 6.45.9
              free-memory: 926.0MiB
             total-memory: 1024.0MiB
                      cpu: ARM
                cpu-count: 4
            cpu-frequency: 533MHz
                 cpu-load: 0%
           free-hdd-space: 88.5MiB
          total-hdd-space: 128.0MiB
  write-sect-since-reboot: 1107
         write-sect-total: 1447413
               bad-blocks: 0%
        architecture-name: arm
               board-name: RB1100AHx4
                 platform: MikroTik
```

该命令会显示 CPU 使用率、RAM 内存占用率、设备运行时间及固件版本等有用信息。另一条命令会输出 [GPS](../../mobile-networking/gps.md) 坐标（如果设备内置 GPS 芯片），依此类推……

本质上，这意味着任何能够“打印输出”到 RouterOS [终端](../../management-tools/console.md)的内容，都可以通过脚本组织成 JSON 格式的消息，并按配置的时间间隔发送出去。本指南稍后将展示一个更详细的示例。

换言之，你可以将 MikroTik 中的数据发送到你选择的任意 MQTT 或 HTTP 服务器。[Kaa IoT](https://www.kaaiot.com/) 就是这样一个服务器。

[Why Kaa IoT?](https://www.kaaiot.com/advantages/platform)

## Kaa IoT 配置 {#kaa-iot-configuration}

请务必查看 [KAA：连接你的第一个设备](https://www.kaaiot.com/docs/tutorials/getting-started/connecting-your-first-device)。

登录门户后，要开始操作，请按照[操作手册](https://www.kaaiot.com/docs/tutorials/getting-started/connecting-your-first-device)中的步骤进行：

a) 在“**Home>Device management>Applications**”下，单击“**Add application**”按钮创建应用，为其命名，然后单击“**Create**”：

![Kaa IoT Applications page with the Add application button highlighted](/img/bac400b8d4d8d195.webp)

b) 在“**Home>Device management>Devices**”下，单击“**Add device**”按钮创建设备，为其命名，然后单击“**Create**”：

![Kaa IoT Add new device dialog with the endpoint token field](/img/9497b03be79a6946.webp)

输入你自己的“Endpoint token”，或让系统自动生成一个。请务必“保存”它（因为之后你将无法再次访问）。

接下来只需使用 MQTT 或 HTTP 将路由器连接到服务器，发布一些数据，并自定义第一个仪表板，以便更轻松地将其可视化。

## RouterOS 配置 {#routeros-configuration}

首先，设备应能访问互联网。请参阅[首次配置](../../getting-started/first-time-configuration.md)指南。

互联网连接正常后，如果计划使用 [MQTT](/docs/internet-of-things/mqtt/docs/internet-of-things/mqtt) 协议，请确保已安装 **iot** 软件包。可从[下载页面](https://mikrotik.com/download)的“Extra packages”文件中下载（请选择设备对应的架构）。解压“Extra packages”文件，并将 **iot** 软件包上传到“[文件](../../system-information-and-utilities/files.md)”（之后重启设备）。如果只打算使用 [HTTP 提交](../../system-information-and-utilities/fetch.md)，则无需安装 iot 软件包。

在继续之前，请先阅读 Kaa IoT 的 [MQTT](https://www.kaaiot.com/docs/device-connectivity/mqtt-device-api) 和 [HTTP](https://www.kaaiot.com/docs/device-connectivity/http-device-api) 设备 API 指南。

### 使用 HTTP 发布数据 {#using-http-to-post-the-data}

要发布基本的 JSON 消息：

```bash
{"test":"data"}
```

只需运行以下命令：

```ros
/tool/fetch url="https://next.kaaiot.com/kpc/kp1/<app-version>/epmx/<token>/update/keys" http-method=post  http-header-field="Content-Type: application/json" http-data="{\"test\":\"data\"}" output=user mode=https check-certificate=yes
```

其中，请将 `<app-version>`（可在“**Home>Device management>Devices>Specific device**”选项卡中查看）和 `<token>`（在平台上创建设备后生成）替换为各自对应的值。

应能看到“**Home>Device management>Devices>Specific device>Overview**”选项卡下出现了新的“Metadata”值，或在“**Home>Device management>Devices>Specific device>Data logs**”选项卡下查看日志。

要收集 `/system/resource/print` 信息并上报，可以使用脚本。将下方脚本的内容复制并粘贴到命令行：

```ros
/system/script
add dont-require-permissions=no name=systeminfo owner=admin policy=\
    ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon source="#####################\
    ############### System ###################################\r\
    \n:put (\"[*] Gathering system info...\")\r\
    \n:local cpuLoad [/system/resource/get cpu-load];\r\
    \n:local freeMemory [/system/resource/get free-memory];\r\
    \n:local usedMemory ([/system/resource/get total-memory] - \$freeMemory);\r\
    \n:local rosVersion [/system/package/get value-name=version \\\r\
    \n[/system/package/find where name ~ \"^routeros\"]];\r\
    \n:local model [/system/routerboard/get value-name=model];\r\
    \n:local serialNumber [/system/routerboard/get value-name=serial-number];\r\
    \n:local upTime [/system/resource/get uptime];\r\
    \n\r\
    \n#################################### message #####################################\r\
    \n:local message \\\r\
    \n\"{\\\"model\\\":\\\"\$model\\\",\\\r\
    \n\\\"sn\\\":\\\"\$serialNumber\\\",\\\r\
    \n\\\"ros\\\":\\\"\$rosVersion\\\",\\\r\
    \n\\\"cpu\\\":\\\"\$cpuLoad\\\",\\\r\
    \n\\\"umem\\\":\\\"\$usedMemory\\\",\\\r\
    \n\\\"fmem\\\":\\\"\$freeMemory\\\",\\\r\
    \n\\\"uptime\\\":\\\"\$upTime\\\"}\"\r\
    \n\r\
    \n:log info \"\$message\";\r\
    \n:put (\"[*] Total message size: \$[:len \$message] bytes\")\r\
    \n:put (\"[*] Sending message...\")\r\
    \n/tool/fetch url=\"https://next.kaaiot.com/kpc/kp1/<app-version>/epmx/<token>/up\
    date/keys\" http-method=post  http-header-field=\"Content-Type: application/json\" http-data=\
    \"\$message\" output=user mode=https check-certificate=yes\r\
    \n:put (\"[*] Done\")"
```

修改 URL 中的 `<app-version>` 和 `<token>` 值。然后，使用以下命令运行脚本：

```ros
/system/script/run systeminfo
```

JSON 消息将如下所示：

```bash
{
  "model": "RB924iR-2nD-BT5&BG77",
  "sn": "XXXXXXX",
  "ros": "7.99",
  "cpu": "7",
  "umem": "45113344",
  "fmem": "21995520",
  "uptime": "4d22:16:08"
}
```

### 使用 MQTT 发布数据 {#using-mqtt-to-post-the-data}

要使用单向 SSL MQTT 场景，请点击“**Get root certificate**”按钮，从“**Home>Device management>Credentials**”中获取根证书。Kaa 在[使用 TLS 证书对客户端进行身份验证](https://www.kaaiot.com/docs/tutorials/getting-started/authenticating-client-with-tls-certificate)中对此进行了说明。

将 ca.pem 证书文件上传到 RouterOS，并使用以下方式导入：

```ros
/certificate/import file-name=ca.pem passphrase=""
```

添加新的 MQTT 消息代理：

```ros
/iot/mqtt/brokers
add address=mqtt.next.kaaiot.com name=kaaiot port=8883 ssl=yes
```

连接到该代理，并使用“print”命令检查连接是否仍在进行（应显示 **connected=yes**）：

```ros
/iot/mqtt/connect broker=kaaiot

/iot/mqtt/brokers/print
0 name="kaaiot" address="mqtt.next.kaaiot.com" port=8883 ssl=yes auto-connect=no keep-alive=60 parallel-scripts-limit=off connected=yes

```

要发布基本的 JSON 消息：

```bash
{"test":"data"}
```

只需运行以下命令：

```ros
/iot/mqtt/publish broker=kaaiot message="{\"test\":\"data\"}" topic="kp1/<app-version>/epmx/<token>/update/keys/88"
```

其中，请将 `<app-version>`（可在“**Home>Device management>Devices>Specific device**”选项卡中查看）和 `<token>`（在平台上创建设备后生成）替换为各自对应的值。

应当能看到“**Home>Device management>Devices>Specific device>Overview**”选项卡下出现了新的“Metadata”值，也可以到“**Home>Device management>Devices>Specific device>Data logs**”选项卡下查看日志。

要收集 `/system/resource/print` 信息并上报，可以使用脚本。将下方脚本的内容复制并粘贴到命令行：

```ros
/system/script
add dont-require-permissions=no name=systeminfo owner=admin policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon source="#####\
    ############################### System ###################################\r\
    \n:put (\"[*] Gathering system info...\")\r\
    \n:local cpuLoad [/system/resource/get cpu-load];\r\
    \n:local freeMemory [/system/resource/get free-memory];\r\
    \n:local usedMemory ([/system/resource/get total-memory] - \$freeMemory);\r\
    \n:local rosVersion [/system/package/get value-name=version \\\r\
    \n[/system/package/find where name ~ \"^routeros\"]];\r\
    \n:local model [/system/routerboard/get value-name=model];\r\
    \n:local serialNumber [/system/routerboard/get value-name=serial-number];\r\
    \n:local upTime [/system/resource/get uptime];\r\
    \n\r\
    \n#################################### message #####################################\r\
    \n:local message \\\r\
    \n\"{\\\"model\\\":\\\"\$model\\\",\\\r\
    \n\\\"sn\\\":\\\"\$serialNumber\\\",\\\r\
    \n\\\"ros\\\":\\\"\$rosVersion\\\",\\\r\
    \n\\\"cpu\\\":\\\"\$cpuLoad\\\",\\\r\
    \n\\\"umem\\\":\\\"\$usedMemory\\\",\\\r\
    \n\\\"fmem\\\":\\\"\$freeMemory\\\",\\\r\
    \n\\\"uptime\\\":\\\"\$upTime\\\"}\"\r\
    \n\r\
    \n:log info \"\$message\";\r\
    \n:put (\"[*] Total message size: \$[:len \$message] bytes\")\r\
    \n:put (\"[*] Sending message...\")\r\
    \n/iot/mqtt/publish broker=kaaiot message=\$message topic=\"kp1/<app-version>/epmx/<token>/update/keys/88\"\r\
    \n:put (\"[*] Done\")"
```

更改主题的 `<app-version>` 和 `<token>` 值。然后，使用以下命令运行脚本：

```ros
/system/script/run systeminfo
```

JSON 消息将如下所示：

```bash
{
  "model": "RB924iR-2nD-BT5&BG77",
  "sn": "XXXXXXX",
  "ros": "7.99",
  "cpu": "7",
  "umem": "45113344",
  "fmem": "21995520",
  "uptime": "4d22:16:08"
}
```

## 使用仪表板进行数据可视化 {#data-visualization-using-dashboards}

要可视化先前发布的数据，请前往“**Home>Solutions>Your\_Solution>Dashboards>Your\_Dashboard**”并点击“**Add widget**”：

![Kaa IoT Add widget dialog with the widget types](/img/b7fb7d39b26494dc.webp)

选择一种小部件类型（此处我们使用“**Device management**”），以及一个预设小部件（此处我们使用“**Endpoint metadata**”）。

点击小组件上的“**Edit**”，并在“**Data source>Endpoint ID**”下选择“Endpoint ID”。在此处可以进一步自定义仪表板：

![Kaa IoT Home dashboard with an Endpoint metadata widget](/img/cdb90037e971b282.webp)

因此，你可以创建自己的脚本，改为收集对你重要的信息，然后只需应用 [scheduler](../../system-information-and-utilities/scheduler.md) 来按你选择的间隔运行脚本。也许你想从 [LTAP](https://mikrotik.com/product/ltap#fndtn-specifications) 收集 GPS 坐标，并使用“map”小组件将其可视化？这完全由你决定！
