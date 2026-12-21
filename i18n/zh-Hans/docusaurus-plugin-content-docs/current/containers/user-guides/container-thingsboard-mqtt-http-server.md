---
sidebar_key: "containers/user-guides/container-thingsboard-mqtt-http-server"
sidebar_position: 9
title: "Container - ThingsBoard MQTT/HTTP 服务器"
description: "在 RouterOS Container 中运行 ThingsBoard IoT 平台，通过 MQTT 从 RouterOS 向其发送数据，并使用在路由器上生成的证书启用 HTTPS 和基于 TLS 的 MQTT。"
tags:
  - 'container'
  - 'thingsboard'
  - 'mqtt'
source: https://manual.mikrotik.com/docs/containers/user-guides/container-thingsboard-mqtt-http-server
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "Container - ThingsBoard MQTT/HTTP 服务器"
---

## 简介 {#introduction}

借助 Container，RouterOS 可以运行原本需要网络中单独设备或机器才能运行的服务器。

许多用户需要一个能够收集数据、存储数据并以易于理解的方式展示数据的服务器。[ThingsBoard](https://thingsboard.io/) 就是这样一个平台。它定位为 IoT 平台，请参阅其[使用案例](https://thingsboard.io/iot-use-cases/)。

对于 RouterOS，ThingsBoard 用作 MQTT broker 和 HTTP 服务器：RouterOS 可以通过 [MQTT 发布](/docs/internet-of-things/mqtt)或 [HTTP POST](/docs/system-information-and-utilities/fetch)向它发送数据。请参阅 ThingsBoard 的 [MQTT API](https://thingsboard.io/docs/reference/mqtt-api/)和 [HTTP API](https://thingsboard.io/docs/reference/http-api/)。

借助[脚本](/docs/developer-guides/scripting)，可以收集 RouterOS 统计信息（运行时间、GPS 坐标、数据包计数器以及几乎任何可在终端中打印的内容），据此构建 JSON 消息，并从[调度器](/docs/system-information-and-utilities/scheduler)将其发送到 ThingsBoard。示例脚本请参阅 [MQTT 和 ThingsBoard 配置](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration)。ThingsBoard 存储数据，并通过[小部件](https://thingsboard.io/docs/user-guide/ui/widget-library/)在仪表板中展示：图表、表格、地图等。

ThingsBoard 提供搭配不同数据库的单实例镜像，例如：

- [thingsboard/tb-postgres](https://hub.docker.com/r/thingsboard/tb-postgres/) - 使用 PostgreSQL。
- [thingsboard/tb-cassandra](https://hub.docker.com/r/thingsboard/tb-cassandra/) - 使用 Cassandra。

本指南使用 **tb-postgres**，即带有 PostgreSQL 数据库的 ThingsBoard 单实例，并使用 `in-memory` 队列。该配置用于测试；生产环境请参阅 [ThingsBoard Docker 安装指南](https://thingsboard.io/docs/user-guide/install/docker/) 中的队列选项。

## 摘要 {#summary}

首先阅读 [Container](/docs/containers) 指南，尤其是[免责声明](/docs/containers#disclaimer)和[要求](/docs/containers#requirements)：必须安装 `container` 软件包，并在 device-mode 中启用 Container。MQTT 测试需要 `iot` 软件包。

tb-postgres 镜像仅适用于 ARM64 和 AMD64（CHR 和 x86）；请查看其 [tags](https://hub.docker.com/r/thingsboard/tb-postgres/tags) 获取当前列表。

ThingsBoard 是一个需要比大多数 Container 更多资源的服务器：

- **磁盘** - 该镜像下载约需 1 GB，解压后约 1.1 GB，并且数据库会随存储的数据增长。本示例使用外部磁盘 `disk1`；请规划预留空间，尤其是在运行更多 Container 时。
- **内存** - ThingsBoard 文档建议，单个实例配合 PostgreSQL 且负载较轻（每秒几条消息）时至少需要 1 GB 内存，负载更高时需要 2-4 GB。仅 ThingsBoard 本身在无负载时即占用约 750 MB；在具有 1 GB 内存的路由器上，留给 RouterOS 和其他服务的内存很少，因此请使用内存更大的设备。有关如何限制 Container 使用的内存，请参阅[内存](/docs/containers#memory)。

## 配置 {#configuration}

### 网络 {#networking}

为 Container 添加 veth 接口：

```routeros
/interface/veth/add name=veth5 address=172.22.0.2/24 gateway=172.22.0.1
```

为 Container 创建网桥，为其分配地址，并将 veth 接口添加到其中：

```routeros
/interface/bridge/add name=thingsboard
/ip/address/add address=172.22.0.1/24 interface=thingsboard
/interface/bridge/port/add bridge=thingsboard interface=veth5
```

为 Container 的出站流量添加 NAT：

```routeros
/ip/firewall/nat/add chain=srcnat action=masquerade src-address=172.22.0.0/24
```

路由器 LAN 中的设备可通过 `172.22.0.2` 访问 Container。若要改用路由器的 LAN 地址（本例中为 `192.168.88.1`），请将 ThingsBoard 端口转发到 Container：TCP 9090 用于 Web 界面，TCP 1883 用于 MQTT。

```routeros
/ip/firewall/nat/add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=9090 \
    protocol=tcp to-addresses=172.22.0.2 to-ports=9090
/ip/firewall/nat/add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=1883 \
    protocol=tcp to-addresses=172.22.0.2 to-ports=1883
```

:::warning

明文 HTTP（端口 9090）和未启用 TLS 的 MQTT（端口 1883）会以未加密方式发送密码、访问令牌和数据：任何能够捕获流量的人都可以读取这些内容。仅在本地网络或通过 VPN 测试时使用它们。

先使用本地地址完成全部设置并确认其正常工作。在允许从互联网访问之前：

- 更改 ThingsBoard 默认用户的密码，或删除这些用户（请参阅 ThingsBoard 文档），并删除演示设备。
- 启用 HTTPS 和基于 TLS 的 MQTT（请参阅 [HTTPS 和基于 TLS 的 MQTT](/docs/containers/user-guides/container-thingsboard-mqtt-http-server#https-and-mqtt-over-tls)）。
- 在 dst-nat 规则中，在 `dst-address` 中使用公网地址，使用 TLS 端口，并使用 `src-address` 或 `src-address-list` 仅允许受信任的地址，例如分支机构。

你负责服务器的安全。不执行这些步骤而向互联网开放端口，会让任何人都能尝试使用它。
:::

### Environment variables and mounts

请参阅 [tb-postgres](https://hub.docker.com/r/thingsboard/tb-postgres) 文档，了解该镜像使用的挂载和变量。

设置队列类型：

```routeros
/container/envs/add list=tb_envs key=TB_QUEUE_TYPE value="in-memory"
```

为数据（包括数据库）和日志挂载文件夹：

```routeros
/container/mounts/add list=mytb-data src=disk1/tb/mytb-data dst=/data
/container/mounts/add list=mytb-logs src=disk1/tb/mytb-logs dst=/var/log/thingsboard
```

### Image

本示例从 Docker Hub 下载镜像（见 [Registry](/docs/containers#registry)）；也可以从 [.tar](/docs/containers#option-b-import-image-from-pc) 文件导入。设置下载镜像的解压目录：

```routeros
/container/config/set tmpdir=disk1/pull
```

添加 Container：

```routeros
/container/add remote-image=thingsboard/tb-postgres:latest interface=veth5 \
    root-dir=disk1/thingsboard mountlists=mytb-data,mytb-logs envlists=tb_envs \
    logging=yes name=thingsboard
```

RouterOS 下载并解压镜像。使用 `/container/print` 检查进度；解压完成后，Container 状态为 `stopped`。

### 启动 Container {#start-the-container}

```routeros
/container/start [find where name=thingsboard]
```

首次启动时，ThingsBoard 会创建数据库并加载系统数据，这需要数分钟，在较慢设备上耗时更长。后续启动会更快。当日志显示服务器已启动时，Web 界面会响应（`/log/print where topics~"container"`）：

```text
2026-11-24 11:37:09 container,info,debug thingsboard: 2026-11-24 11:37:09,177 [main] INFO  o.t.s.ThingsboardServerApplication - Started ThingsboardServerApplication in 38.581 seconds (process running for 40.201)
```

## 验证 {#verification}

### 管理访问 {#management-access}

在浏览器中打开 Web 界面：从 LAN 通过 `http://172.22.0.2:9090` 访问，或通过 dst-nat 规则通过 `http://192.168.88.1:9090` 访问：

![ThingsBoard login page with the Username (email) and Password fields and the Login button](/img/12a1fc50b164a5ac.webp)

默认用户（用户名 / 密码）如下：

- **System Administrator**: `sysadmin@thingsboard.org` / `sysadmin`
- **Tenant Administrator**: `tenant@thingsboard.org` / `tenant`

如果该服务器不仅用于测试，请先更改这些密码。

### MQTT 测试 {#mqtt-test}

以租户管理员身份登录并创建设备。在 **Devices** 菜单中，选择 **+**（Add device），然后选择 **Add new device**：

![ThingsBoard Devices list with the + menu open, offering Add new device and Import device](/img/a0ac782ef9f067db.webp)

截图中列表已经包含以前测试的设备。全新安装时，列表中只有演示设备。

为其命名并选择 **Add**：

![ThingsBoard Add new device dialog with the device name](/img/2b65a6517ea2dacf.webp)

选择新设备并打开 **Manage credentials**。复制访问令牌，或输入你自己的令牌；本示例使用 `YOUR_TOKEN`：

![ThingsBoard device credentials dialog with the access token](/img/467d0a4699b4dba5.webp)

在路由器上，将 ThingsBoard 添加为 [MQTT broker](/docs/internet-of-things/mqtt)，并将访问令牌作为用户名：

```routeros
/iot/mqtt/brokers/add name=tb address=172.22.0.2 port=1883 username=YOUR_TOKEN
```

以 JSON 格式发布测试消息：

```routeros
/iot/mqtt/publish broker="tb" topic="v1/devices/me/telemetry" message="{\"test\":\"123\"}"
```

设备的 **Latest telemetry** 标签页会显示该值：

![ThingsBoard device CHR, Latest telemetry tab with the key test and the value 123](/img/d80bd832e0a7483f.webp)

## 基于 TLS 的 HTTPS 和 MQTT {#https-and-mqtt-over-tls}

默认情况下，ThingsBoard 使用不带 TLS 的 HTTP 和 MQTT。如 [Networking](/docs/containers/user-guides/container-thingsboard-mqtt-http-server#networking) 中所述，这仅在受保护的网络中才是安全的，因此请启用基于 TLS 的 HTTPS 和 MQTT。有关所有选项，请参阅 ThingsBoard 指南 [HTTP over SSL](https://thingsboard.io/docs/user-guide/ssl/http-over-ssl/) 和 [MQTT over SSL](https://thingsboard.io/docs/user-guide/mqtt-over-ssl/)。

TLS 需要证书。本示例在路由器上创建自签名[证书](/docs/authentication-authorization-accounting/certificates)；也可以使用由证书颁发机构签发的证书，或使用 OpenSSL 或其他工具创建的证书。ThingsBoard 从 PEM 文件读取证书及其密钥，本示例通过挂载和环境变量将这些文件传递给 Container。这些设置保存在 Container 配置中，因此更新镜像后仍会保留。

### 创建证书 {#create-the-certificate}

为客户端用于连接的地址创建证书：路由器的 LAN 地址和 Container 地址。一张证书同时用于 HTTPS 和 MQTT：

```routeros
/certificate/add name=thingsboard common-name=thingsboard \
    subject-alt-name=IP:192.168.88.1,IP:172.22.0.2 days-valid=3650
/certificate/sign thingsboard
```

创建用于存放文件的文件夹，并将证书及其密钥导出到该文件夹。RouterOS 仅在指定密码短语时导出私钥：

```routeros
/file/add name=disk1/tb/ssl type=directory
/certificate/export-certificate thingsboard type=pem \
    export-passphrase="Example-key-pass-1" file-name=disk1/tb/ssl/thingsboard
```

这会创建 `disk1/tb/ssl/thingsboard.crt` 和 `disk1/tb/ssl/thingsboard.key`。请使用自己的口令。

ThingsBoard 无法读取 RouterOS 导出的加密密钥，即使设置了 `SSL_PEM_KEY_PASSWORD` 也不行；Java 也无法将 RouterOS 导出的 PKCS#12 文件作为密钥库读取。请改为在 PC 上使用 OpenSSL 移除口令。使用 SFTP 下载 `thingsboard.key`（必须启用 SSH [服务](/docs/system-information-and-utilities/services)），然后运行以下命令并输入口令：

```shell
openssl pkey -in thingsboard.key -out thingsboard-key.pem
```

将 `thingsboard-key.pem` 上传到 `disk1/tb/ssl`：

```shell
sftp admin@192.168.88.1
sftp> put thingsboard-key.pem disk1/tb/ssl/thingsboard-key.pem
sftp> exit
```

`thingsboard-key.pem` 中的密钥未加密：任何能读取路由器文件的人都可以复制它。请将路由器文件的访问权限限制为仅管理员可用。

### 配置 ThingsBoard {#configure-thingsboard}

在 Container 中挂载文件夹：

```routeros
/container/mounts/add list=mytb-ssl src=disk1/tb/ssl dst=/ssl
```

将 TLS 设置添加到 Container 的环境变量中：

```routeros
/container/envs/add list=tb_envs key=SSL_ENABLED value="true"
/container/envs/add list=tb_envs key=SSL_PEM_CERT value="/ssl/thingsboard.crt"
/container/envs/add list=tb_envs key=SSL_PEM_KEY value="/ssl/thingsboard-key.pem"
/container/envs/add list=tb_envs key=MQTT_SSL_ENABLED value="true"
/container/envs/add list=tb_envs key=MQTT_SSL_PEM_CERT value="/ssl/thingsboard.crt"
/container/envs/add list=tb_envs key=MQTT_SSL_PEM_KEY value="/ssl/thingsboard-key.pem"
```

- `SSL_*` - 为 Web 接口启用 HTTPS，使用同一端口 9090。
- `MQTT_SSL_*` - 在端口 8883 上通过 TLS 使用 MQTT。端口 1883 上的无 TLS MQTT 仍可用；要将其关闭，请参阅 ThingsBoard 文档中的 `MQTT_ENABLED`。

停止 Container，添加挂载项，然后重新启动 Container：

```routeros
/container/stop [find where name=thingsboard]
/container/set [find where name=thingsboard] mountlists=mytb-data,mytb-logs,mytb-ssl
/container/start [find where name=thingsboard]
```

如果 ThingsBoard 无法加载证书或密钥，Container 将停止运行，日志会显示原因，例如 `Unable to load private key`。

### 确认 HTTPS 访问 {#confirm-https-access}

在浏览器中打开 `https://192.168.88.1:9090`（即 dst-nat 规则中的地址）。将打开与[管理访问](/docs/containers/user-guides/container-thingsboard-mqtt-http-server#management-access)中相同的登录页面，但此时通过 HTTPS 访问。

:::info

该证书为自签名证书，并非由受信任的机构签发，因此浏览器会警告连接不安全。在浏览器中查看证书，确认它是你生成的证书，然后接受风险并继续。
:::

### 确认 MQTT over TLS {#confirm-mqtt-over-tls}

MQTT over TLS 使用端口 8883。要在路由器的 LAN 地址上使用它，请将[网络配置](/docs/containers/user-guides/container-thingsboard-mqtt-http-server#networking)中 MQTT 转发规则的 `dst-port` 和 `to-ports` 从 1883 改为 8883。

本示例测试[使用访问令牌的单向 SSL 通信](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration#one-way-ssl-communication-scenario)。

#### 在运行 Container 的路由器上 {#from-the-router-that-runs-the-container}

生成该证书的路由器已信任此证书。添加使用 TLS 的代理：

```routeros
/iot/mqtt/brokers/add name=tbssl address=172.22.0.2 port=8883 username=YOUR_TOKEN ssl=yes
```

发布测试消息：

```routeros
/iot/mqtt/publish broker="tbssl" topic="v1/devices/me/telemetry" message="{\"test\":\"123\"}"
```

设备的 **Latest telemetry** 选项卡会显示带有新更新时间的值，与 [MQTT test](/docs/containers/user-guides/container-thingsboard-mqtt-http-server#mqtt-test) 中的一致。

#### 从另一台设备 {#from-another-device}

另一台 RouterOS 设备（例如安装了 `iot` 软件包的 [LtAP](https://mikrotik.com/product/ltap)）必须先信任该证书，然后才能连接。否则连接会失败，该设备的日志会显示 `ssl failure [ssl: no trusted CA certificate found]`。

在运行 Container 的路由器上，导出不含私钥的证书（无密码短语）：

```routeros
/certificate/export-certificate thingsboard type=pem file-name=thingsboard-cert
```

将 `thingsboard-cert.crt` 复制到另一台设备（例如，在 WinBox 的 **Files** 中拖放该文件），然后在那里导入：

```routeros
/certificate/import file-name=thingsboard-cert.crt passphrase=""
```

不要将密钥复制到其他设备：客户端只需要证书。

使用 8883 转发规则中路由器的地址添加代理，并发布一条测试消息：

```routeros
/iot/mqtt/brokers/add name=tbssl address=192.168.88.1 port=8883 username=YOUR_TOKEN ssl=yes
/iot/mqtt/publish broker="tbssl" topic="v1/devices/me/telemetry" message="{\"test\":\"123\"}"
```

该值会显示在 ThingsBoard 中设备的 **Latest telemetry** 选项卡中。

本指南中使用的命令，请参阅 [`/container`](/docs/cli-reference/container)、[`/container/config`](/docs/cli-reference/container/config)、[`/container/mounts`](/docs/cli-reference/container/mounts)、[`/container/envs`](/docs/cli-reference/container/envs)、[`/certificate`](/docs/cli-reference/certificate)、[`/iot/mqtt/brokers`](/docs/cli-reference/iot/mqtt/brokers) 和 [`/iot/mqtt/publish`](/docs/cli-reference/iot/mqtt/publish)。
