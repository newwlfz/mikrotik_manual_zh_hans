---
sidebar_key: "containers/user-guides/container-mosquitto-mqtt-server"
sidebar_position: 6
title: "Container - mosquitto MQTT 服务器"
description: "本页介绍如何使用 MikroTik RouterOS Container 运行面向 IoT 应用的 eclipse-mosquitto MQTT 服务器，并详细说明 Container 的设置步骤，包括网络配置、环境变量和挂载，以及有关 SSL 支持的警告。"
tags:
  - 'mqtt'
  - 'container'
source: https://manual.mikrotik.com/docs/containers/user-guides/container-mosquitto-mqtt-server
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "Container - mosquitto MQTT 服务器"
---

## 简介 {#introduction}

借助 Container，RouterOS 可以运行原本需要网络中单独设备或机器才能运行的服务器。

本指南说明如何在 Container 中运行 [eclipse-mosquitto](https://mosquitto.org/) MQTT 代理。MQTT 是一种轻量级的发布-订阅协议，属于 OASIS 和 ISO 标准，广泛用于 IoT 网络。典型设置包括发布者（发送消息的设备）、代理（接收消息并将其转发的服务器）和订阅者（接收其所订阅主题消息的设备）。

RouterOS 本身即可通过 MQTT 进行[发布和订阅](../../internet-of-things/mqtt.md)；借助 Container，路由器还能运行代理。本指南利用这一点从路由器测试代理。

镜像为 [Docker Hub 上的 eclipse-mosquitto](https://hub.docker.com/_/eclipse-mosquitto)。查看其[标签](https://hub.docker.com/_/eclipse-mosquitto/tags)，了解其支持的架构。

## 摘要 {#summary}

请先阅读 [Container](../../containers.md) 指南，尤其是[免责声明](../../containers.md#disclaimer)和[要求](../../containers.md#requirements)：必须安装 `container` 软件包，并在 device-mode 中启用容器。

本示例使用路由器自身的存储空间。mosquitto 镜像很小，因此具有 128 MB 存储空间的设备（例如 [RB1100AHx4](https://mikrotik.com/product/rb1100ahx4)）足以容纳它。

:::warning

本指南展示的是**非常基础**的配置。其他选项和设置请参阅 [mosquitto 文档](https://mosquitto.org/documentation/)。在生产环境中使用代理之前，请**加固其安全性**：

- 使用[防火墙](../../cli-reference/ip/firewall/filter.md)，仅允许受信任地址访问容器。
- 为代理配置强密码，并禁用匿名访问。
- 如 SSL MQTT 章节所示，使用基于 TLS 的 MQTT。
:::

## Container 配置 {#container-configuration}

### 网络 {#networking}

为 Container 添加 veth 接口：

```routeros
/interface/veth/add name=veth2 address=172.19.0.2/24 gateway=172.19.0.1
```

为 Container 创建网桥，并将 veth 接口添加到该网桥中：

```routeros
/interface/bridge/add name=msqt
/ip/address/add address=172.19.0.1/24 interface=msqt
/interface/bridge/port/add bridge=msqt interface=veth2
```

可选：如需通过路由器的 LAN 地址（本示例中为 192.168.88.1）经非 TLS 端口 1883 访问 broker，请将该端口转发到 Container：

```routeros
/ip/firewall/nat/add action=dst-nat chain=dstnat \
    dst-address=192.168.88.1 dst-port=1883 protocol=tcp \
    to-addresses=172.19.0.2 to-ports=1883
```

### Mount

broker 从 `/mosquitto/config/mosquitto.conf` 读取其配置。请挂载整个文件夹，而不仅是该文件，这样之后还可以将 TLS 证书放入其中：

```routeros
/container/mounts/add list=msqt_config src=/mosquitto_mounted \
    dst=/mosquitto/config
```

### Image

本示例从 Docker Hub 下载镜像（见 [Registry](../../containers.md#registry)）；也可以从 [.tar](../../containers.md#option-b-import-image-from-pc) 文件导入。设置下载镜像的解压目录：

```routeros
/container/config/set tmpdir=pull
```

添加 Container：

```routeros
/container/add remote-image=library/eclipse-mosquitto:latest \
    interface=veth2 root-dir=mosquitto mountlists=msqt_config \
    logging=yes name=mosquitto
```

RouterOS 下载并解压镜像。使用 `/container/print` 检查进度；解压完成后，Container 状态为 `stopped`。

### 启动 Container {#start-the-container}

```routeros
/container/start [find where name=mosquitto]
```

首次启动时，RouterOS 会创建 `mosquitto_mounted` 文件夹，并将镜像默认的 `mosquitto.conf` 复制到其中。启用 Container 日志后，[日志](../../diagnostics-monitoring-and-troubleshooting/log.md) 会显示 broker 的启动信息（`/log/print where topics~"container"`，部分行已省略）：

```text
 2026-11-23 14:49:51 container,info,debug mosquitto: 1795445391: mosquitto version 2.1.4 starting
 2026-11-23 14:49:51 container,info,debug mosquitto: 1795445391: Config loaded from /mosquitto/config/mosquitto.conf.
 2026-11-23 14:49:51 container,info,debug mosquitto: 1795445391: Opening ipv4 listen socket on port 1883.
 2026-11-23 14:49:51 container,info,debug mosquitto: 1795445391: Opening ipv6 listen socket on port 1883.
 2026-11-23 14:49:51 container,info,debug mosquitto: 1795445391: Opening http api listen socket on port 9883.
 2026-11-23 14:49:51 container,info,debug mosquitto: 1795445391: Using http_dir /usr/share/mosquitto/dashboard/
 2026-11-23 14:49:51 container,info,debug mosquitto: 1795445391: mosquitto version 2.1.4 running
```

该默认文件由镜像提供。若要控制 broker 监听的内容，请按下面的示例将其替换为自己的文件。

### Mosquitto 配置文件 {#mosquitto-configuration-file}

配置文件位于挂载文件夹 `mosquitto_mounted/mosquitto.conf` 中。使用 SFTP 或 FTP 将其下载（必须启用 SSH 或 FTP [服务](../../system-information-and-utilities/services.md)），编辑后再上传回去。

:::warning

本节配置一个不带 TLS 的基本 MQTT 设置，用于测试。除非采取其他限制措施，否则不带 TLS 的 MQTT 在生产环境中并不安全：任何能够捕获流量的人都可以读取消息和凭据。如果 MQTT 流量可能被捕获或经由互联网路由，请按 SSL MQTT 一节所示使用 TLS。
:::

对于基本测试设置，请将 `mosquitto.conf` 的内容替换为以下两行：

```text
listener 1883
allow_anonymous true
```

- `listener 1883`：broker 在端口 1883 上监听连接。
- `allow_anonymous true`：允许不带用户名进行连接的客户端。

将文件上传到挂载的文件夹，例如，从编辑该文件所在的文件夹通过 SFTP 上传：

```shell
sftp admin@192.168.88.1
sftp> cd mosquitto_mounted
sftp> put mosquitto.conf
sftp> exit
```

重启 Container 以加载新配置：

```routeros
/container/restart [find where name=mosquitto]
```

:::note

使用 `/container/set` 更改正在运行的 Container 的任何设置（即使只是其名称或注释）也会重启该 Container。
:::

## MQTT 发布和订阅 {#mqtt-publish-and-subscribe}

要测试路由器上的代理，请使用 RouterOS 的 [MQTT](../../internet-of-things/mqtt.md) 客户端。它需要 `iot` 软件包。

添加代理：

```routeros
/iot/mqtt/brokers/add name=mosquitto username=test address=172.19.0.2
```

订阅主题：

```routeros
/iot/mqtt/subscribe broker=mosquitto topic=test/topic
```

向该主题发布消息：

```routeros
/iot/mqtt/publish broker="mosquitto" topic="test/topic" \
    message="{\"test\":\"123\"}"
```

检查接收到的消息：

```routeros
/iot/mqtt/subscriptions/recv/print
```

```text
0  broker=mosquitto topic="test/topic" data="{"test":"123"}"
   time=2026-11-23 14:54:29
```

Container 日志显示路由器的连接：

```text
 2026-11-23 14:54:26 container,info,debug mosquitto: 1795445666: New connection from 172.19.0.1:50554 on port 1883.
 2026-11-23 14:54:26 container,info,debug mosquitto: 1795445666: New client connected from 172.19.0.1:50554 as MT (p4, c1, k60, u'test').
```

## SSL MQTT

在生产环境中使用不带 TLS 的 MQTT **不安全**：任何能够[捕获](../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)代理与其客户端之间流量的人都能读取凭据和消息。

第一步是创建证书。本示例使用简单的根 CA 设置，不使用客户端证书。请按照官方 [mosquitto-tls 指南](https://mosquitto.org/man/mosquitto-tls-7.html) 创建：

- `ca.crt` - 证书颁发机构（CA）的证书；
- `server.crt` - 由 CA 签名的代理证书；
- `server.key` - 代理的私钥。

### 服务器配置 {#server-configuration}

将 `mosquitto.conf` 的内容替换为以下行：

```text
listener 8883
tls_version tlsv1.2
allow_anonymous true
cafile /mosquitto/config/ca.crt
keyfile /mosquitto/config/server.key
certfile /mosquitto/config/server.crt
```

- `listener 8883` - 代理在端口 8883 上监听连接。`listener` 行必须位于适用于它的 TLS 选项之前；否则代理不会启动，并记录 `Error: The 'tls_version' option requires a listener to be defined first.`
- `tls_version tlsv1.2` - 最低 TLS 版本。
- `allow_anonymous true` - 允许未使用用户名的客户端连接。
- `cafile`、`keyfile`、`certfile` - CA 证书、服务器密钥和服务器证书的路径，以 Container 视角下的挂载文件夹为准。

:::warning

这是用于测试的基本 TLS 配置。`allow_anonymous true` 在生产环境中不是安全设置。
:::

将证书文件和新 `mosquitto.conf` 上传到挂载文件夹：

```shell
sftp admin@192.168.88.1
sftp> cd mosquitto_mounted
sftp> put ca.crt
sftp> put server.crt
sftp> put server.key
sftp> put mosquitto.conf
sftp> exit
```

重启 Container：

```routeros
/container/restart [find where name=mosquitto]
```

日志确认代理正在监听端口 8883：

```text
 2026-11-23 14:51:58 container,info,debug mosquitto: 1795445518: Config loaded from /mosquitto/config/mosquitto.conf.
 2026-11-23 14:51:58 container,info,debug mosquitto: 1795445518: Opening ipv4 listen socket on port 8883.
 2026-11-23 14:51:58 container,info,debug mosquitto: 1795445518: Opening ipv6 listen socket on port 8883.
 2026-11-23 14:51:59 container,info,debug mosquitto: 1795445518: mosquitto version 2.1.4 running
```

### 测试 TLS 连接 {#test-the-tls-connection}

路由器必须信任签发代理证书的 CA。将 `ca.crt` 上传到路由器的文件列表（例如通过 SFTP 在根目录中执行 `put ca.crt`），然后导入：

```routeros
/certificate/import file-name=ca.crt passphrase=""
```

为 TLS 连接添加代理：

```routeros
/iot/mqtt/brokers/add name=mosquittoSSL username=test \
    address=172.19.0.2 port=8883 ssl=yes
```

订阅主题：

```routeros
/iot/mqtt/subscribe broker=mosquittoSSL topic=test/topic
```

发布消息：

```routeros
/iot/mqtt/publish broker="mosquittoSSL" topic="test/topic" \
    message="{\"test\":\"456\"}"
```

检查接收到的消息：

```routeros
/iot/mqtt/subscriptions/recv/print
```

```text
0  broker=mosquittoSSL topic="test/topic" data="{"test":"456"}"
   time=2026-11-23 14:52:31
```

Container 日志显示 TLS 会话：

```text
 2026-11-23 14:52:28 container,info,debug mosquitto: 1795445548: Client MT negotiated TLSv1.2 cipher ECDHE-RSA-AES256-GCM-SHA384
```

如果路由器不信任该 CA，连接将失败，路由器会记录日志：

```text
 2026-11-23 14:52:20 mqtt,error ssl failure [ssl: no trusted CA certificate found]
```

本指南使用的命令请参阅 [`/container`](../../cli-reference/container.md)、[`/container/mounts`](../../cli-reference/container/mounts.md) 和 [`/container/config`](../../cli-reference/container/config.md)。
