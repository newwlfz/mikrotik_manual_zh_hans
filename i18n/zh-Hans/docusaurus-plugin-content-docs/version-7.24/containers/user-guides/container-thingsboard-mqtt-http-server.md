---
title: "Container - ThingsBoard MQTT/HTTP 服务器"
description: "本页介绍 MikroTik RouterOS 中的 Container 功能，用户可直接在路由器上运行 ThingsBoard MQTT/HTTP IoT 平台等服务器。文中说明如何配置 Container 模式、网络接口（veth 与网桥）、出站流量的 NAT 规则以及存储需求。本指南强调 RAM 与磁盘空间的注意事项，并给出使用 ThingsBoard 进行部署的示例。"
tags:
  - 'container'
  - 'thingsboard'
  - 'mqtt'
source: https://manual.mikrotik.com/docs/7.24/containers/user-guides/container-thingsboard-mqtt-http-server
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T05:45:38.120Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "Container - ThingsBoard MQTT/HTTP 服务器"
---

RouterOS 引入 Container 功能后，就可以在路由器内部运行各种服务器来执行各类任务。对于希望减少网络中设备数量的人来说，这一点尤为重要。与其在单独的设备或机器上运行服务器，何不在路由器内部运行？

许多用户需要一台能够收集数据、存储数据并以易于理解的方式显示数据的服务器。这时，像 [ThingsBoard](https://thingsboard.io/) 这样的平台便可派上用场。

它主要定位为 IoT 平台，你可以在[链接](https://thingsboard.io/iot-use-cases/)中找到其展示的各种用例。

从 RouterOS 用户的角度来看，最吸引人的一点是，它可以用作 MQTT 服务器（MQTT broker）或 HTTP 服务器；这意味着，你可以使用 [MQTT 发布](/docs/internet-of-things/mqtt) 或 [HTTP POST](/docs/system-information-and-utilities/fetch) 来提交数据。ThingsBoard MQTT API 指南见[此处](https://thingsboard.io/docs/reference/mqtt-api/)，HTTP API 见[此处](https://thingsboard.io/docs/reference/http-api/)。

简而言之，你可以利用[脚本](/docs/developer-guides/scripting)来收集 RouterOS 统计数据（例如运行时间、GPS 坐标、数据包统计，以及几乎任何你打印到终端的内容），然后将这些信息存入变量，并据此构建一条 JSON 消息。之后，你可以通过[调度器](/docs/system-information-and-utilities/scheduler)（在你需要时会运行此脚本）使用 MQTT 或 HTTP post 将该消息发送到 ThingsBoard。你可以在[本指南](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration)中找到实现此操作的基本脚本示例。

ThingsBoard 将借助[小部件](https://thingsboard.io/docs/user-guide/ui/widget-library/)存储并显示数据，你可以使用这些小部件来搭建仪表板，以图表、表格、地图和其他方式可视化数据。

例如，下面提到的 2 个 ThingsBoard 实例选项可用，且每个选项使用不同的数据库：

- [thingsboard/tb-postgres](https://hub.docker.com/r/thingsboard/tb-postgres/)
- [thingsboard/tb-cassandra](https://hub.docker.com/r/thingsboard/tb-cassandra/)

你可以在 ThingsBoard/docker 文档中找到更多信息。

本示例将展示 **tb-postgres**：一个带有 PostgreSQL 数据库的 ThingsBoard 单实例，用于测试。

本指南将展示一种“内存型”队列服务，但在生产环境中，请考虑使用其他服务类型。更多信息请参阅[此处](https://thingsboard.io/docs/user-guide/install/docker/)。

## 摘要 {#summary}

**子菜单：** `/container`

***注意**:* 需要 **container** 软件包。

低于 v7.8 的 RouterOS 版本无法运行此场景。

请务必先研读 [container](/docs/user-guides) 指南，然后再继续配置。请务必查看[免责声明](/docs/user-guides#disclaimer)和[要求](/docs/user-guides#requirements)章节，了解所有风险以及可能需要执行的必要步骤。

本示例将在 [Cloud Hosted Router, CHR](/docs/getting-started/routeros-licensing/chr) 上运行它。

在本指南发布时，**thingsboard/tb-postgres** 镜像**仅**可用于 linux/**arm64** 和 linux/**amd64** 操作系统/架构。这意味着你无法在采用 arm32-bit 架构的 RouterOS 设备上运行此场景。

有几个参数需要注意：

- 你需要明白，它是一个**服务器**，因此需要为其中存储的数据和镜像本身预留额外空间。实测 8 GB 磁盘空间已经足够，但是！对于实际应用，你可能需要考虑增加更多空间，尤其是计划运行更多 Container 时。请记住 → 最好留有余量。
- 与磁盘空间一样，RAM 内存也很重要。根据 ThingsBoard 文档，将单个 ThingsBoard 实例与 PostgreSQL 数据库配合使用时，建议至少分配 1GB RAM，并保持最低负载（每秒几条消息）。建议使用 2-4GB RAM。换句话说，如果你想在 RouterBoard 设备上运行它，请理解，在 RAM 小于 1 GB 的设备上可能无法做到这一点。因此 → 请考虑选用 RAM 内存更充裕的设备。

前往[提示与技巧](/docs/user-guides#tips-and-tricks)部分，了解如何限制 RAM。

## 配置 {#configuration}

### Container 模式 {#container-mode}

启用 Container 模式：

```ros
/system/device-mode/update container=yes
```

在 X86 上使用 Container 时，需要通过按下复位按钮或执行冷重启来确认 device-mode。

### 网络 {#networking}

为 Container 添加 veth 接口

```ros
/interface/veth/add name=veth1 address=172.18.0.2/24 gateway=172.18.0.1
```

为 Container 创建网桥，为其分配 IP 网络，并将 veth 添加到网桥

```ros
/interface/bridge/add name=dockertb
/ip/address/add address=172.18.0.1/24 interface=dockertb
/interface/bridge/port/add bridge=dockertb interface=veth1
```

为出站流量设置 NAT

```ros
/ip/firewall/nat/add chain=srcnat action=masquerade src-address=172.18.0.0/24
```

转发 TCP 9090 用于 HTTP 管理（根据 ThingsBoard 文档，这是默认 HTTP 端口）

:::warning

建议仅在本地测试或通过 VPN 访问时使用 HTTP 访问（此时你可确认本地网络是安全的）。

如果你要从互联网（公网/WAN）访问 Container 的 WEB 管理，请改用 **HTTPS**。
:::

```ros
/ip/firewall/nat/add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=9090 protocol=tcp to-addresses=172.18.0.2 to-ports=9090
```

在上文 DNAT（dst-nat）规则所示的 `dst-address` 字段中，我们使用的是设备的本地 IP 地址。首先，**使用本地 IP**（本地访问）来**完成全部配置**，并**确认一切正常工作**。

:::info

在完成本指南所示的其余步骤并验证 ThingsBoard 管理门户可在本地正常工作之后 → **进一步加强配置的安全性**：

- (a) 确保已更改或删除所有默认的 ThingsBoard 用户凭据，并已设置强密码（请参阅 ThingsBoard 文档）；
- (b) **启用 HTTPS**（相关步骤将在本指南后文说明）；
- (c) 最好将 HTTPS 端口改为非标准端口（请参阅 ThingsBoard 文档）。

只有在你提升了安全性之后，才可以考虑启用来自 WAN 的远程访问（即在 `dst-address` 字段中使用你的公网 IP 地址，而不是上例中的本地 IP）。此外，为进一步提高安全性，可使用 `src-address` 或 `src-address-list` 参数，在其中填入你信任的公网源 IP 地址（一份已知/可信地址列表，例如属于你的分支机构，你也希望从那里访问服务器）。请理解，安全责任完全由你承担。如果门一直开着，就可能被人利用。搭建此类场景时，你需要具备网络知识并了解其中的风险。
:::

为非 SSL 的 MQTT 转发 TCP 1883（依据 ThingsBoard 文档，这是默认使用的 MQTT 端口）

:::warning
建议仅在本地测试或通过 VPN 通信时使用非 SSL MQTT（TCP 1883）通信（此时需确认本地网络安全可靠）。
>
在实际应用中，当需要从互联网（公网）访问时，请考虑使用 **SSL MQTT（TCP 端口 8883）**，而不是非 SSL MQTT（TCP 端口 1883）。如果使用非 SSL MQTT，客户端（MQTT publisher）与服务器（MQTT broker）之间的通信很容易被嗅探/抓包，这将危及认证数据（例如 client-ids、用户名和密码）。
:::

```ros
/ip/firewall/nat/add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=1883 protocol=tcp to-addresses=172.18.0.2 to-ports=1883
```

与 HTTP 访问相同，在上文所示的 DNAT（dst-nat）规则中，`dst-address` 字段使用设备的本地 IP 地址。首先，**使用本地 IP**（本地访问）**来** **完成所有设置** **并** **确认一切正常工作**。

:::info
完成本指南中其余步骤，并确认 ThingsBoard 的非 SSL MQTT 通信在本地可正常工作后 →  **进一步加固设置**：
>
- (a) 考虑从 ThingsBoard 安装中移除模板设备；
- (b) **启用 SSL MQTT**（具体步骤将在本指南后续说明）；
- (c) 建议将 MQTT 端口改为非标准端口（参阅 ThingsBoard 文档）。
>
启用 SSL MQTT 后，你可以考虑从 WAN 开放 TCP 8883（这是默认的 SSL MQTT 端口）（在 `dst-address` 字段中使用公网 IP 地址而不是本地 IP，并将 `dst-port` 和 `to-ports` 从 1883 改为 8883）。此外，为进一步提高安全性，可使用 `src-address` 或 `src-address-list` 参数，在其中设置可信的公网 IP 地址列表。这样，只有已配置的可信 IP 才能与 ThingsBoard broker 建立 MQTT 连接。
:::

### Environment variables and mounts

请查阅 [docker-thingsboard](https://hub.docker.com/r/thingsboard/tb-postgres) 文档，了解需要添加的确切挂载和变量。

#### Environment variables

```ros
/container/envs/add list=tb_envs key=TB_QUEUE_TYPE value="in-memory"
```

#### Mounts

```ros
/container/mounts/add list=mytb-data src=tb/mytb-data dst=/data
/container/mounts/add list=mytb-logs src=tb/mytb-logs dst=/var/log/thingsboard
```

### 获取镜像 {#getting-image}

为简化配置，将从外部库获取镜像，但您也可以通过 [.tar](/docs/user-guides#option-b-import-image-from-pc) 文件导入。

请确保已相应设置“Registry URL”、限制 RAM 使用量（如有必要），并为镜像创建目录。

```ros
/container/config/set registry-url=https://registry-1.docker.io tmpdir=pull ram-high=2048.0MiB
```

拉取镜像：

```ros
/container/add remote-image=thingsboard/tb-postgres:latest interface=veth1 root-dir=ThingsBoard mountlists=mytb-data,mytb-logs envlists=tb_envs logging=yes
```

运行该命令后，RouterOS 应开始“extracting”该软件包。检查“File System”中新建的文件夹，并使用命令 `/container/print` 监控 Container 状态。

### 启动 Container {#starting-the-container}

确认已添加 Container，并且在使用 `/container/print` 后状态已变为 `status=stopped`，即可启动它：

```ros
/container/start 0
```

等待几分钟，直至 Container 完全加载。

## 验证 {#verification}

### 管理访问 {#management-access}

启动并安装 Container 后，使用任意浏览器访问 → [http://192.168.88.1:9090](http://192.168.88.1:9090)（其中 IP 地址为 DNAT 规则中使用的地址）：

![](/img/12a1fc50b164a5ac.webp)

By default, credentials are (Username/Password):

- **System Administrator**: sysadmin@thingsboard.org / sysadmin
- **Tenant Administrator**: tenant@thingsboard.org / tenant

登录提示应能确认服务器正在运行。

### MQTT 测试 {#mqtt-test}

使用 **tenant** 账号登录并创建一个新设备。进入“**Devices**”菜单，点击“**+**”（Add Device）按钮，然后选择“**Add new device**”选项：

![](/img/a0ac782ef9f067db.webp)

 Name it, however you like, and click on "**Add**":

![](/img/2b65a6517ea2dacf.webp)

Check your device access token by clicking on the device you've just created and selecting the "**Manage credentials**" setting (copy the access token generated or type in your own →  "YOUR\_TOKEN"):

![](/img/467d0a4699b4dba5.webp)

完成这些步骤后，转到 RouterOS 设置（返回 CHR 设置），并创建一个新的 [MQTT 代理](/docs/internet-of-things/mqtt)（**确保已安装 IoT 软件包**，否则将看不到此菜单）：

```ros
/iot/mqtt/brokers/add name=tb address=172.18.0.2 port=1883 username=YOUR_TOKEN
```

以 JSON 格式发布一条静态测试 MQTT 消息：

```ros
/iot/mqtt/publish broker="tb" topic="v1/devices/me/telemetry" message="{\"test\":\"123\"}"
```

确认消息已发布：

![](/img/d80bd832e0a7483f.webp)

## Enabling HTTPS and SSL MQTT

默认使用 HTTP 和 MQTT 协议。如前面“网络”部分所述，使用非 SSL 的 HTTP 和非 SSL 的 MQTT 并不十分安全（除非在配有配置良好的防火墙/受限访问的高度受保护网络中使用），并且**建议启用 HTTPS** 和 **SSL MQTT**。

详情请参阅 ThingsBoard 文档 → [HTTP over SSL](https://thingsboard.io/docs/user-guide/ssl/http-over-ssl/) 和 [MQTT over SSL](https://thingsboard.io/docs/user-guide/mqtt-over-ssl/) 指南。

首先，没有证书就没有 SSL，因此需要生成（或购买）证书。

简而言之，本节将演示如何生成用于 HTTPS 和 SSL MQTT 的自签名证书。随后，你需要将这些证书上传到 ThingsBoard 安装目录中的正确文件夹，并相应修改 ThingsBoard 配置文件。

本指南将使用 RouterOS 生成这两种[证书](/docs/authentication-authorization-accounting/certificates)（也可使用 OpenSSL 或其他所需工具）。

### 创建证书 {#create-certificates}

为 HTTPS 创建证书：

```ros
/certificate/add name=TBhttps common-name=172.18.0.2
/certificate/sign TBhttps
```

为 MQTT 创建证书：

```ros
/certificate/add name=TBmqtt common-name=172.18.0.2
/certificate/sign TBmqtt
```

使用 `/certificate/print` 命令确认已添加：

```ros
[admin@MikroTik] > /certificate/print
Flags: K - PRIVATE-KEY; A - AUTHORITY; T - TRUSTED
Columns: NAME, COMMON-NAME, FINGERPRINT
#     NAME     COMMON-NAME  FINGERPRINT                                                     
0 KAT TBhttps  172.18.0.2   863f4547c74ce3ec70c3e82172502711517b52bbc055d18c24ba4aafec46152c
1 KAT TBmqtt   172.18.0.2   ebf3ff5d03ed4cc73546e058da9bc414cdaf24ce45da29b203348045fbbd21ae
```

以 PKCS12 格式导出证书，并为其设置密码/口令：

```ros
/certificate/export-certificate file-name=keystore export-passphrase=thingsboard_cert_password type=pkcs12 numbers=0
/certificate/export-certificate file-name=mqttserver export-passphrase=thingsboard_mqttcert_password type=pkcs12 numbers=1
```

使用你自己的 `export-passphrase` 并牢记它。

上述命令的输出将生成证书文件 **keystore.p12** 和 **mqttserver.p12**，可从“[File List](/docs/system-information-and-utilities/files)”菜单下载：

```ros
[admin@MikroTik] > /file/print 
Columns: NAME, TYPE, SIZE, CREATION-TIME
 #  NAME                 TYPE             SIZE       CREATION-TIME       
 0  tb/mytb-data         container store             2023-01-19 13:43:16
 1  container-log.0.txt  .txt file        2240.5KiB  2023-01-27 15:37:41
 2  skins                directory                   2023-01-18 15:12:22
 3  tb/mytb-logs         container store             2023-01-27 12:24:30
 4  pull                 directory                   2023-01-19 13:41:01
 5  pub                  directory                   2023-01-18 16:15:29
 6  tb                   directory                   2023-01-23 15:46:39
 7  tb/data              container store             2023-01-18 16:50:08
 8  tb/logs              container store             2023-01-18 16:50:08
 9  mqttserver.p12       .p12 file        2438       2023-01-27 15:36:26
10  keystore.p12         .p12 file        2448       2023-01-27 15:08:07
11  ThingsBoard          container store             2023-01-19 13:40:50
```

将这两个文件从路由器下载到 PC 上的任意目录。例如，本示例已将它们下载到 `C:\Users\Admin\Desktop\ThingsBoard` 文件夹中。

### 下载 ThingsBoard 的配置文件 {#download-the-thingsboards-configuration-file}

打开命令行终端（Windows 用户请以管理员身份运行“CMD”，Linux 用户请打开“Linux Shell or Command Terminal”），并切换到证书所在的目录：

```powershell
C:\Windows\System32>cd c:\Users\Admin\Desktop\ThingsBoard
C:\Users\Admin\Desktop\ThingsBoard>dir
Directory of C:\Users\Admin\Desktop\ThingsBoard

27.01.2023  15:36    <DIR>          .
27.01.2023  15:36    <DIR>          ..
27.01.2023  15:09             2 448 keystore.p12
27.01.2023  15:36             2 434 mqttserver.p12
               2 File(s)          4 882 bytes
               2 Dir(s)  51 380 154 368 bytes free
```

在此目录下，需要通过 SFTP 连接到路由器的 IP（SFTP 允许使用 SSH 协议传输文件，因此请事先确认 [SSH 服务](/docs/system-information-and-utilities/services) 已启用）：

```powershell
c:\Users\Admin\Desktop\ThingsBoard>sftp admin@192.168.88.1
The authenticity of host '192.168.88.1 (192.168.88.1)' can't be established.
RSA key fingerprint is SHA256:/WmmZErqWL51SOlS4EaGvSQ0i4HPnSIHCEjnc8AmP2c.
Are you sure you want to continue connecting (yes/no/[fingerprint])?yes
admin@192.168.88.1's password:
Connected to 192.168.88.1.
sftp>
```

在 Container 运行期间，进入 ThingsBoard 配置文件所在文件夹（使用 `dir` 或 `ls` 命令查看当前文件夹的内容，使用 `cd` 命令进入所需的文件夹）。默认情况下，该文件夹中应包含“**thingsboard.yml**”配置文件。在本示例中，该文件位于：

```powershell
sftp> cd ThingsBoard/usr/share/thingsboard/conf

sftp> dir

banner.txt          i18n                logback.xml         templates           thingsboard.conf    thingsboard.yml     
```

使用 `get` 命令下载“**thingsboard.yml**”配置。该命令会将默认的 ThingsBoard 配置文件下载到本机（即启动 SFTP 时所在的目录）：

```powershell
sftp> get thingsboard.yml
Fetching /ThingsBoard/usr/share/thingsboard/conf/thingsboard.yml to thingsboard.yml
/ThingsBoard/usr/share/thingsboard/conf/thingsboard.yml                               100%   67KB   2.0MB/s   00:00
sftp> quit

c:\Users\Admin\Desktop\ThingsBoard>dir
 Directory of c:\Users\Admin\Desktop\ThingsBoard

30.01.2023  10:59    <DIR>          .
30.01.2023  10:59    <DIR>          ..
27.01.2023  15:09             2 448 keystore.p12
27.01.2023  15:36             2 434 mqttserver.p12
30.01.2023  10:59            68 846 thingsboard.yml
               3 File(s)         73 728 bytes
               2 Dir(s)  50 901 626 880 bytes free
```

### 修改 ThingsBoard 的设置 {#alter-the-thingsboards-settings}

使用常用的文本编辑器（notepad 或其他编辑器）打开“**thingsboard.yml**”，并修改若干行。可以备份该文件并以其他名称保存，以便在配置错误时保留一份默认设置的副本。

#### HTTPS 相关设置 {#https-related-settings}

1. 启用 SSL → 将“SSL\_ENABLED:**false**”改为“SSL\_ENABLED:**true**”。
2. 更改凭据类型 → 将“SSL\_CREDENTIALS\_TYPE:**PEM**”改为“SSL\_CREDENTIALS\_TYPE:**KEYSTORE**”。
3. 更改路径 → 将“SSL\_KEY\_STORE:**classpath:keystore/keystore.p12**”改为“SSL\_KEY\_STORE:**keystore.p12**”（可选）。
4. 禁用密钥别名设置 → 将其注释掉 → 只需在 `key_alias: "${SSL_KEY_ALIAS:tomcat}"` 行前加上“**#**”符号。
5. 输入你在 RouterOS 中使用的证书密码 → 将“SSL\_KEY\_STORE\_PASSWORD:**thingsboard**”改为“SSL\_KEY\_STORE\_PASSWORD:**thingsboard\_cert\_password**”，并将“SSL\_KEY\_PASSWORD:**thingsboard**”改为“SSL\_KEY\_PASSWORD:**thingsboard\_cert\_password**”。

```js
  ssl:
    # Enable/disable SSL support
    enabled: "${SSL_ENABLED:true}"
    # Server SSL credentials
    credentials:
      # Server credentials type (PEM - pem certificate file; KEYSTORE - java keystore)
      type: "${SSL_CREDENTIALS_TYPE:KEYSTORE}"
      # Keystore server credentials
      keystore:
        # Type of the key store (JKS or PKCS12)
        type: "${SSL_KEY_STORE_TYPE:PKCS12}"
        # Path to the key store that holds the SSL certificate
        store_file: "${SSL_KEY_STORE:keystore.p12}"
        # Password used to access the key store
        store_password: "${SSL_KEY_STORE_PASSWORD:thingsboard_cert_password}"
        # Key alias
        #key_alias: "${SSL_KEY_ALIAS:tomcat}"
        # Password used to access the key
        key_password: "${SSL_KEY_PASSWORD:thingsboard_cert_password}"
```

#### MQTT 相关设置 {#mqtt-related-settings}

1. 启用 SSL → 将“MQTT\_SSL\_ENABLED:**false**”改为“MQTT\_SSL\_ENABLED:**true**”；
2. 更改凭据类型 → 将“MQTT\_SSL\_CREDENTIALS\_TYPE:**PEM**”改为“MQTT\_SSL\_CREDENTIALS\_TYPE:**KEYSTORE**”；
3. 更改密钥类型 → 将“MQTT\_SSL\_KEY\_STORE\_TYPE:**JKS**”改为“MQTT\_SSL\_KEY\_STORE\_TYPE:**PKCS12**”；
4. 更改路径（扩展名）→ 将“MQTT\_SSL\_KEY\_STORE:mqttserver**.jks**”改为“MQTT\_SSL\_KEY\_STORE:mqttserver**.p12**”。
5. 禁用密钥别名设置 → 将其注释掉 → 只需在 `key_alias: "${MQTT_SSL_KEY_ALIAS:}"` 行前添加“**#**”符号；
6. 输入你在 RouterOS 中使用的证书密码 → 将“MQTT\_SSL\_KEY\_STORE\_PASSWORD:**server\_ks\_password**”改为“MQTT\_SSL\_KEY\_STORE\_PASSWORD:**thingsboard\_mqttcert\_password**”，并将“MQTT\_SSL\_KEY\_PASSWORD:**server\_key\_password**”改为“MQTT\_SSL\_KEY\_PASSWORD:**thingsboard\_mqttcert\_password**”。

```js
    ssl:
      # Enable/disable SSL support
      enabled: "${MQTT_SSL_ENABLED:true}"
      # Server SSL credentials
      credentials:
        # Server credentials type (PEM - pem certificate file; KEYSTORE - java keystore)
        type: "${MQTT_SSL_CREDENTIALS_TYPE:KEYSTORE}"
        # Keystore server credentials
        keystore:
          # Type of the key store (JKS or PKCS12)
          type: "${MQTT_SSL_KEY_STORE_TYPE:PKCS12}"
          # Path to the key store that holds the SSL certificate
          store_file: "${MQTT_SSL_KEY_STORE:mqttserver.p12}"
          # Password used to access the key store
          store_password: "${MQTT_SSL_KEY_STORE_PASSWORD:thingsboard_mqttcert_password}"
          # Optional alias of the private key; If not set, the platform will load the first private key from the keystore;
          #key_alias: "${MQTT_SSL_KEY_ALIAS:}"
          # Optional password to access the private key. If not set, the platform will attempt to load the private keys that are not protected with the password;
          key_password: "${MQTT_SSL_KEY_PASSWORD:thingsboard_mqttcert_password}"
```

:::info
其余设置保留默认值。除非你明确知道这样做的后果，否则不要删除或更改上方示例中未显示的行。
:::

Apply the changes to the "**thingsboard.yml**" file (re-save it after editing).

### 上传修改后的 ThingsBoard 配置文件 {#upload-altered-thingsboard-configuration-file}

剩下的就是用修改后的文件覆盖当前配置文件，并上传两个证书。

请再次确认终端指向正确的文件夹（3 个文件所在位置 → 两个证书和修改后的“thingsboard.yml”文件），然后从该文件夹通过 SFTP 进入 Container 的配置文件目录：

```powershell
c:\Users\Admin\Desktop\ThingsBoard>dir
 Directory of c:\Users\Admin\Desktop\ThingsBoard

30.01.2023  10:59    <DIR>          .
30.01.2023  10:59    <DIR>          ..
27.01.2023  15:09             2 448 keystore.p12
27.01.2023  15:36             2 434 mqttserver.p12
30.01.2023  10:59            68 846 thingsboard.yml
               3 File(s)         73 728 bytes
               2 Dir(s)  50 901 626 880 bytes free
c:\Users\Admin\Desktop\ThingsBoard>sftp admin@192.168.88.1
admin@192.168.88.1's password:
Connected to 192.168.88.1.
sftp> cd ThingsBoard/usr/share/thingsboard/conf
sftp> dir
banner.txt          i18n                logback.xml         templates           thingsboard.conf    thingsboard.yml     
```

使用 `put` 命令上传这些文件：

```powershell
sftp> put thingsboard.yml
Uploading thingsboard.yml to /ThingsBoard/usr/share/thingsboard/conf/thingsboard.yml
thingsboard.yml                                                                       100%   67KB   2.2MB/s   00:00
sftp> put keystore.p12
Uploading keystore.p12 to /ThingsBoard/usr/share/thingsboard/conf/keystore.p12
keystore.p12                                                                          100% 2448     1.2MB/s   00:00
sftp> put mqttserver.p12
Uploading mqttserver.p12 to /ThingsBoard/usr/share/thingsboard/conf/mqttserver.p12
mqttserver.p12                                                                        100% 2434   608.5KB/s   00:00
sftp> dir
banner.txt          i18n                keystore.p12        logback.xml         mqttserver.p12      templates           
thingsboard.conf    thingsboard.yml
```

重启 Container：

```ros
[admin@MikroTik] > /container/stop 0
[admin@MikroTik] > /container/start 0
```

确保在再次启动 Container 之前，等待其停止（使用 `/container/print` 命令后应显示 `status=stopped`）。

### 确认 HTTPS 访问 {#confirm-https-access}

现在应能访问 [https://your\_IP:9090](https://192.168.88.1)（其中 IP 地址为 DNAT 规则中使用的地址）：

![](/img/c12800e16c69a30a.webp)

:::info
由于使用的是自签名证书，而该证书并非由受信任的证书颁发机构签发，可能会出现提示连接不安全的错误；但你可以在浏览器中查看证书（确认是同一证书），接受风险并继续。
:::

### 确认 SSL MQTT 连接 {#confirm-ssl-mqtt-connection}

:::info
**别忘了修改“Networking”部分所示的端口转发规则**，将 **`dst-port`** 和 **`to-ports`** 从 1883（标准非 SSL MQTT 端口）**改为 8883**（**SSL MQTT 端口**）。
:::

本示例将测试[单向 SSL 通信访问令牌场景](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration#one-way-ssl-communication-scenario)。

#### 使用运行 Container 的设备进行测试 {#testing-with-the-device-that-is-running-the-container}

:::info
MQTT 证书应已安装到设备系统中（因为该证书由设备自身生成）。
:::

添加 MQTT 代理：

```ros
/iot/mqtt/brokers/add name=tbssl address=172.18.0.2 port=8883 username=YOUR_TOKEN ssl=yes
```

以 JSON 格式发布一条静态测试 MQTT 消息：

```ros
/iot/mqtt/publish broker="tbssl" topic="v1/devices/me/telemetry" message="{\"test\":\"123\"}"
```

确认 MQTT 代理已收到：

![](/img/950e2b020d062eb0.webp)

#### 使用另一台设备测试 {#testing-with-another-device}

当你有两台 RouterOS 设备时，一台运行 Container（在本示例中，就是生成证书的同一台设备），另一台是你希望用来测试 MQTT 连接的设备（例如 [LTAP](https://mikrotik.com/product/ltap) 或任何其他已安装 IoT 软件包的 RouterOS 设备）→ 你需要将证书导入第二台设备。

将导出的证书（**mqttserver.p12**）拖放到设备的“File List”中：

```ros
[admin@LTAP] > /file/print
Columns: NAME, TYPE, SIZE, CREATION-TIME
#  NAME            TYPE       SIZE  CREATION-TIME       
0  mqttserver.p12  .p12 file  2438  2023-01-30 13:28:11
1  flash           disk             2021-07-06 14:51:53
2  flash/pub       directory        2021-07-06 14:51:53
3  flash/skins     directory        1970-01-01 02:00:07
[admin@LTAP] > 
```

导入证书：

```ros
[admin@LTAP] > /certificate/import file-name=mqttserver.p12 passphrase=thingsboard_mqttcert_password
```

添加 MQTT broker，其地址为 ThingsBoard-container 路由器上 TCP 8883 端口转发规则所使用的 IP 地址 `dst-address`：

```ros
/iot/mqtt/brokers/add name=tbssl address=192.168.88.1 port=8883 username=YOUR_TOKEN ssl=yes
```

以 JSON 格式发布一条静态测试 MQTT 消息：

```ros
/iot/mqtt/publish broker="tbssl" topic="v1/devices/me/telemetry" message="{\"test\":\"123\"}"
```

并确认代理已收到 → 在 ThingsBoard 的“Latest Telemetry”部分中查看。
