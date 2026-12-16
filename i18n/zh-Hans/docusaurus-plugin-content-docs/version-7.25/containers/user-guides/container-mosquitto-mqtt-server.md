---
title: "Container - mosquitto MQTT server"
description: 'This page introduces using MikroTik RouterOS containers to run an eclipse-mosquitto MQTT server for IoT applications, detailing container setup steps including networking, environment variables, and mounts with SSL support warnings.'
tags:
  - 'mqtt'
  - 'container'
source: https://manual.mikrotik.com/docs/7.25/containers/user-guides/container-mosquitto-mqtt-server
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T02:40:14.265Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

## 简介 {#introduction}

RouterOS 引入 Container 功能后，就可以在路由器内部运行各种服务器来执行各类任务。对于希望减少网络中设备数量的人来说，这一点尤为重要。与其在单独的设备或机器上运行服务器，何不在路由器内部运行？

本指南将演示如何安装一个名为 [eclipse-mosquitto](https://mosquitto.org/) 的基础 MQTT 代理（换言之，即服务器）。MQTT 协议是非常流行的选择，尤其是在 IoT 拓扑中。它是一种开放的 OASIS 和 ISO 标准轻量级发布-订阅网络协议，用于在设备之间传输消息。典型拓扑由 MQTT 发布者（发送信息的设备）、MQTT 代理（存储数据的服务器）和 MQTT 订阅者（监听服务器上发布的数据的设备）组成。

RouterOS 支持 [MQTT 发布、订阅](/docs/internet-of-things/mqtt) 功能，现在也可以运行 MQTT broker。

我们将使用的镜像可通过 hub.docker [链接](https://hub.docker.com/_/eclipse-mosquitto) 获取。

## 摘要 {#summary}

在进行配置之前，请先研读 [Container](/docs/user-guides) 指南。请查阅 [免责声明](/docs/user-guides#disclaimer) 和 [要求](/docs/user-guides#requirements) 章节，了解所有风险和可能需要采取的必要步骤。

可通过以下[链接](https://hub.docker.com/_/eclipse-mosquitto/tags)查看支持的架构。

在本指南发布时，**eclipse-mosquitto** 镜像适用于 ARM32、ARM64 和 AMD64（CHR 和 x86）设备。在本示例中，将在 ARM32 架构设备上运行它 → [RB1100AHx4](https://mikrotik.com/product/rb1100ahx4)。

:::warning

以下将介绍一个**非常基础**且**快速**的配置。请参阅 [mosquitto 文档](https://mosquitto.org/documentation/) 页面，了解可实现的其他选项和设置。如需用于生产环境，请**务必加强安全防护**，尽可能采取一切措施：

- [防火墙](/docs/cli-reference/ip/firewall/filter)，仅允许从受信任的 IP 地址访问 Container；
- 从 mosquitto broker/服务器端提高安全性 → 使用强密码、非标准端口等；
- 使用 SSL MQTT。
:::

## Container 配置 {#container-configuration}

**子菜单：** `/container`

***注意**：* 需要 **container** 软件包。

### Container 模式 {#container-mode}

启用 Container 模式：

```ros
/system/device-mode/update container=yes
```

在 X86 上使用 Container 时，需要通过按下重置按钮确认 device-mode，或执行冷重启。

### 网络 {#networking}

为 Container 添加 veth 接口：

```ros
/interface/veth/add name=veth2 address=172.19.0.2/24 gateway=172.19.0.1
```

为 Container 创建网桥，并将 veth 添加到其中：

```ros
/interface/bridge/add name=msqt
/ip/address/add address=172.19.0.1/24 interface=msqt
/interface/bridge/port/add bridge=msqt interface=veth2
```

如需 NAT，出于测试目的转发非 SSL MQTT 的 TCP 1883（其中 192.168.88.1 是设备的 LAN IP 地址）（可选）：

```ros
/ip/firewall/nat/add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=1883 protocol=tcp to-addresses=172.19.0.2 to-ports=1883
```

### Environment variables and mounts

根据 eclipse-mosquitto docker hub，为配置文件定义挂载点。不仅挂载配置文件，还会挂载整个文件夹，因为对于 SSL MQTT，还需要将证书上传到该文件夹中：

```ros
/container/mounts/add list=msqt_config src=/mosquitto_mounted dst=/mosquitto/config
```

### 获取镜像 {#getting-image}

为简化配置，将从外部库获取镜像，但也可以通过 [.tar](/docs/user-guides#option-b-import-image-from-pc) 文件导入。

本示例使用设备自身的存储。RB1100AHx4 拥有 128 MB 磁盘空间，基本的 mosquitto 安装占用不应超过约 15 MB。

请确保已相应设置“Registry URL”，限制 RAM 使用量（如有必要），并为镜像创建目录：

```ros
/container/config/set registry-url=https://registry-1.docker.io tmpdir=pull
```

### 拉取镜像 {#pull-image}

```ros
/container/add remote-image=library/eclipse-mosquitto:latest interface=veth2 root-dir=mosquitto mountlists=msqt_config logging=yes
```

运行该命令后，RouterOS 应开始“extracting”该软件包。检查“File System”中新建的文件夹，并使用命令 `/container/print` 监控 Container 状态。

### 设置 mosquitto 配置文件 {#setting-up-mosquitto-configuration-file}

获取 **mosquitto.conf** 文件需要使用 SFTP 协议（基于 SSH 的文件传输），因此请确保 SSH [服务](/docs/system-information-and-utilities/services) 已启用。也可以使用 FTP。

打开命令终端（Windows 用户请以管理员身份打开“CMD”，Linux 用户请打开“Linux Shell or Command Terminal”），并导航到要下载配置文件的目录。例如，进入“桌面”上的“Container”文件夹：

```powershell
C:\WINDOWS\system32>cd C:\Users\Administrator\Desktop\Container

C:\Users\Administrator\Desktop\Container>
```

通过 SFTP 连接到设备的 IP 地址：

```powershell
C:\Users\Administrator\Desktop\Container>sftp admin@192.168.88.1
The authenticity of host '192.168.88.1 (192.168.88.1)' can't be established.
RSA key fingerprint is SHA256:lfxxs+xMrXlvP7hiHi9ZAEZlPi6/c5US+r6J7ljhkaA.
Are you sure you want to continue connecting (yes/no/[fingerprint])?yes
Warning: Permanently added '192.168.88.1' (RSA) to the list of known hosts.
Connected to 192.168.88.1.
sftp>
```

进入 mosquitto 配置文件所在文件夹（使用 `dir` 或 `ls` 命令查看当前所在文件夹的内容，并使用 `cd` 命令进入目标文件夹）。默认情况下，配置从“/mosquitto/config/mosquitto.conf”加载，因此请进入该目录，并使用 `get` 命令下载它：

```powershell
sftp> cd mosquitto/mosquitto/config
sftp> dir
mosquitto.conf
sftp> get mosquitto.conf
Fetching /mosquitto/mosquitto/config/mosquitto.conf to mosquitto.conf
/mosquitto/mosquitto/config/mosquitto.conf
```

使用你常用的文本编辑器（notepad 或其他编辑器）打开“**mosquitto.conf**”，然后用下面所示的两行内容直接覆盖它：

:::warning

本节将配置用于测试的基本非 SSL MQTT 环境。除非已确认已落实必需的安全措施和限制，否则非 SSL MQTT 对生产环境并不安全。

对于生产环境，如果拓扑中 MQTT 流量可能被捕获或嗅探，或 MQTT 流量经互联网（而非本地）直接路由，请使用 SSL MQTT。详情请参阅 [SSL MQTT 部分](/docs/containers/user-guides/container-mosquitto-mqtt-server#ssl-mqtt)。
:::

```text
listener 1883
allow_anonymous true
```

- 第一行 **listener 1883** 将使安装实例在指定端口上监听传入的网络连接。
- 第二行 **allow\_anonymous true** 决定是否允许未提供用户名即连接的客户端接入。

使用相同的 **mosquitto.conf** 文件名覆盖该文件。

创建自定义配置文件后，将其上传到挂载的目录/文件夹“**mosquitto\_mounted**”中。如果尚未运行 Container，则不会有“**mosquitto\_mounted**”文件夹，可以手动创建。如果已运行过（`/container/start 0`），则该文件夹应已自动创建：

```powershell
sftp> dir
mosquitto           mosquitto_mounted   pub                 pull                skins
```

在编辑后的 mosquitto.conf 文件所在目录中使用 SFTP，并通过 `put` 将其上传到挂载目录：

```powershell
C:\Users\Administrator\Desktop\Container>dir
 Directory of C:\Users\Administrator\Desktop\Container

02/03/2023  12:09 PM    <DIR>          .
02/03/2023  12:09 PM    <DIR>          ..
02/03/2023  12:09 PM            40,449 mosquitto.conf
               1 File(s)         40,449 bytes
               2 Dir(s)  76,166,430,720 bytes free

C:\Users\Administrator\Desktop\Container>sftp admin@192.168.88.1
Connected to 192.168.88.1.
sftp> dir
mosquitto           mosquitto_mounted   pub                 pull                skins
sftp> cd mosquitto_mounted
sftp> put mosquitto.conf
Uploading mosquitto.conf to /mosquitto_mounted/mosquitto.conf
mosquitto.conf                                                                        100%  162    40.5KB/s   00:00
```

重启 Container：

```ros
[admin@MikroTik] > /container/stop 0
[admin@MikroTik] > /container/start 0
```

确保等待 Container 停止（使用 `/container/print` 命令后应显示 `status=stopped`），然后再重新启动它。

### 启动 Container {#starting-the-container}

在使用 `/container/print` 确认 Container 已添加且状态已变为 `status=stopped` 后 → 即可启动它：

```ros
/container/start 0
```

If you have enabled container logging, you would see something like this in the [Logs](/docs/diagnostics-monitoring-and-troubleshooting/log)  section:

```text
 12:12:46 container,info,debug 1707214366: mosquitto version 2.0.18 starting
 12:12:46 container,info,debug 1707214366: Config loaded from /mosquitto/config/mosquitto.conf.
 12:12:46 container,info,debug 1707214366: Opening ipv4 listen socket on port 1883.
 12:12:46 container,info,debug 1707214366: Opening ipv6 listen socket on port 1883.
 12:12:46 container,info,debug 1707214366: mosquitto version 2.0.18 running
```

## MQTT publish and subscribe

**Sub-menu:** `/iot/mqtt`

***note**:* The **iot** package is required.

Add an MQTT broker:

```ros
/iot/mqtt/brokers/add name=mosquitto username=test address=172.19.0.2
```

Subscribe to the MQTT broker and the required topic:

```ros
/iot/mqtt/subscribe broker=mosquitto topic=test/topic
```

Publish a static MQTT message:

```ros
/iot/mqtt/publish broker="mosquitto" topic="test/topic" message="{\"test\":\"123\"}"
```

Check subscriptions for received messages:

```ros
/iot/mqtt/subscriptions/recv/print
 0 broker=mosquitto topic="test/topic" data="{"test":"123"}" 
   time=2023-07-12 10:01:40 
```

You can also check the container logs (if enabled), to confirm the mosquitto is operational:

```text
 12:47:28 container,info,debug 1675421248: New connection from 172.19.0.1:42240 on port 1883.
 12:47:28 container,info,debug 1675421248: New client connected from 172.19.0.1:42240 as MTD8580EC793C4 (p2, c1, k60, u'test').
 12:47:38 container,info,debug 1675421258: Client MTD8580EC793C4 disconnected.
```

## SSL MQTT

Using **non-SSL MQTT** for a production environment **is not secure**. One can easily [capture/sniff](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) the packet exchange between the broker and the publisher and, as a result, will be able to obtain user credentials and other sensitive information.

To increase security, use SSL MQTT.

The first step is to generate the certificates. In this example, we will use a simple Root CA scenario (with no device/client certificate requirement).

Use the official [mosquitto-tls user guide](https://mosquitto.org/man/mosquitto-tls-7.html) for the step-by-step.

### Server configuration

You should have generated ca.crt (Certificate Authority file), server.crt (server certificate) and server.key (server's key):

```powershell
C:\Users\Administrator\Desktop\Container>dir
 Directory of C:\Users\Administrator\Desktop\Container

07/12/2023  10:58 AM    <DIR>          .
07/12/2023  10:58 AM    <DIR>          ..
07/12/2023  10:56 AM             1,322 ca.crt
07/12/2023  10:56 AM             1,854 ca.key
07/12/2023  09:57 AM                35 mosquitto.conf
07/12/2023  10:58 AM             1,164 server.crt
07/12/2023  10:57 AM               960 server.csr
07/12/2023  10:56 AM             1,704 server.key
               6 File(s)          7,039 bytes
               2 Dir(s)  52,401,184,768 bytes free
```

Open the mounted "**mosquitto.conf**" via your preferred text editor (notepad or any other), and just overwrite it with the lines shown below:

```text
tls_version tlsv1.2
port 8883
allow_anonymous true
cafile /mosquitto/config/ca.crt
keyfile /mosquitto/config/server.key
certfile /mosquitto/config/server.crt
```

- **tls\_version** line sets minimal TLS version.
- **port 8883** will make the installation listen for incoming network connection on the specified port.
- **allow\_anonymous true** determines whether clients that connect without providing a username are allowed to connect.

:::warning

We are using a basic SSL configuration for testing purposes. **allow\_anonymous true** is not a secure setting for the production environment.

:::

- **cafile /mosquitto/config/ca.crt** line specifies a path to the CA certificate file.
- **keyfile /mosquitto/config/server.key** line specifies a path to the server key file.
- **certfile /mosquitto/config/server.crt** line specifies a path to the server certificate file.

Upload the certificate files and an updated SSL-ready mosquitto.conf file into the mounted folder "**mosquitto\_mounted**":

```powershell
C:\Users\Administrator\Desktop\Container>sftp admin@192.168.88.1
Connected to 192.168.88.1.
sftp> cd mosquitto_mounted
sftp> dir
mosquitto.conf
sftp> put ca.crt
Uploading ca.crt to /mosquitto_mounted/ca.crt
ca.crt                                                                                100% 1322   323.0KB/s   00:00
sftp> put server.crt
Uploading server.crt to /mosquitto_mounted/server.crt
server.crt                                                                            100% 1164   227.3KB/s   00:00
sftp> put server.key
Uploading server.key to /mosquitto_mounted/server.key
server.key                                                                            100% 1704   415.7KB/s   00:00
sftp> dir
ca.crt           mosquitto.conf   server.crt       server.key
sftp> put mosquitto.conf
Uploading mosquitto.conf to /mosquitto_mounted/mosquitto.conf
mosquitto.conf                                                                        100%  162    32.2KB/s   00:00
```

Restart the container:

```ros
[admin@MikroTik] > /container/stop 0
[admin@MikroTik] > /container/start 0
```

Confirm that the broker listens on port 8883 using the logs:

```text
 11:20:41 container,info,debug 1689160841: mosquitto version 2.0.15 starting
 11:20:41 container,info,debug 1689160841: Config loaded from /mosquitto/config/mosquitto.conf.
 11:20:41 container,info,debug 1689160841: Opening ipv4 listen socket on port 8883.
 11:20:41 container,info,debug 1689160841: Opening ipv6 listen socket on port 8883.
 11:20:41 container,info,debug 1689160841: mosquitto version 2.0.15 running
 11:22:24 system,info,account user admin logged in from 10.5.217.34 via local
```

### Testing the connection

Upload the CA certificate (**ca.crt**) into RouterOS, into the device's "File List":

```ros
/file/print
Columns: NAME, TYPE, SIZE, CREATION-TIME
#  NAME                TYPE             SIZE  CREATION-TIME      
0  skins               directory              1970-01-01 03:00:02
1  pub                 directory              2023-01-04 11:05:04
2  disk7               disk                   2023-07-12 09:52:07
3  mosquitto           container store        2023-07-12 09:52:09
4  mosquitto_mounted   container store        2023-07-25 16:38:37
5  pull                directory              2023-07-12 09:52:09
6  ca.crt              .crt file        1322  2023-07-12 11:28:23
```

Import the certificate:

```ros
/certificate/import file-name=ca.crt passphrase=""
```

Add MQTT broker for SSL connection:

```ros
/iot/mqtt/brokers/add name=mosquittoSSL username=test address=172.19.0.2 port=8883 ssl=yes
```

Subscribe to the MQTT broker and the required topic:

```ros
/iot/mqtt/subscribe broker=mosquittoSSL topic=test/topic
```

Publish a static MQTT message:

```ros
/iot/mqtt/publish broker="mosquittoSSL" topic="test/topic" message="{\"test\":\"123\"}"
```

Check subscriptions for received messages:

```ros
/iot/mqtt/subscriptions/recv/print
 0 broker=mosquittoSSL topic="test/topic" data="{"test":"123"}" 
   time=2023-07-12 10:20:40 
```
