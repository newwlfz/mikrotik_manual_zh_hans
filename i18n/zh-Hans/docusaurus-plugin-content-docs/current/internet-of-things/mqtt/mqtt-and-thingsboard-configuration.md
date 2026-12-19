---
sidebar_key: "internet-of-things/mqtt/mqtt-and-thingsboard-configuration"
sidebar_position: 2
title: "MQTT and ThingsBoard configuration"
description: 'This page guides MikroTik RouterOS users through configuring MQTT data publishing to ThingsBoard, covering device setup, authentication scenarios (access tokens, basic credentials, SSL/TLS), and certificate management for secure communication.'
tags:
  - 'mqtt'
  - 'thingsboard'
  - 'ssl'
source: https://manual.mikrotik.com/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## 简介 {#introduction}

可用于监控 MQTT 发布者所发送信息的众多云服务之一是 [Thingsboard](https://thingsboard.io/)。本文将演示如何配置 Thingsboard 和 RouterOS，以使用 MQTT 协议发布数据。在本场景中，RouterOS 将充当网关，把来自 RouterBoard 的数据发布到 Thingsboard 服务器。在本场景中，Thingsboard 将充当 MQTT broker（即服务器，数据将发布到此）。

在开始配置之前，请先执行以下任一操作：

- a) 在 Thingsboard 系统中创建账户。可在 [ThingsBoard Cloud 注册页面](https://thingsboard.cloud/signup) 完成。这样即可在有限的/测试期限内免费使用 ThingsBoard 云解决方案。
- b) 按照[指南](https://thingsboard.io/docs/user-guide/install/installation-options/)设置自己的服务器。社区版可免费安装和使用。

:::warning
请考虑使用 **SSL MQTT（TCP 端口 8883 和证书）**，而不要使用非 SSL MQTT（TCP 端口 1883）。如果使用非 SSL MQTT，客户端（MQTT 发布者）与服务器（MQTT broker）之间的通信很容易被嗅探/抓包，从而导致认证数据（如 client-ids、用户名和密码）泄露。
:::

## Thingsboard 配置 {#thingsboard-configuration}

:::info
本指南演示本地实例/服务器安装配置，但同样的原则也适用于云端方案。
:::

通过浏览器访问登录页并登录。进入“**Devices**”菜单。

点击添加按钮“+”和“Add new device”创建新设备：

![ThingsBoard Devices page with the add button](/img/c5f98d9f4917b259.webp)

输入设备名称，然后单击“Add”：

![ThingsBoard Add new device dialog](/img/3c519af589b57557.webp)

默认情况下，新创建设备会选用访问令牌认证。

### Access token scenario

You can change the token by clicking on the created device and entering the "**Manage Credentials**" settings (in the "**Details**" section):

![ThingsBoard Device Credentials dialog with the access token](/img/24761f96b4bfa335.webp)

This token will be used as a "username" for the MQTT publisher (in RouterOS settings).

For more information, see the [ThingsBoard MQTT API reference](https://thingsboard.io/docs/reference/mqtt-api/).

### MQTT Basic scenario

You can change the credentials type in the "**Device Credentials**" section for the specific device:

![ThingsBoard Device Credentials dialog with the MQTT Basic type](/img/37f2d21a3498da9f.webp)

MQTT Basic scenario allows you to specify the Client ID, Username, and Password for the MQTT authentication.

For more information, see the [ThingsBoard MQTT user guide](https://thingsboard.io/docs/user-guide/basic-mqtt/).

### One-way SSL communication scenario

:::warning
Recommended scenario to use!

**Important:** This type of authentication requires you to use a server certificate for SSL communication. A server certificate must be generated and uploaded to the ThingsBoard instance.

To generate a server certificate, use [this guide](https://thingsboard.io/docs/user-guide/mqtt-over-ssl/) as a reference → generate the certificate (for example, using the OPENSSL tool), install/upload it into the correct folder, and enable MQTT SSL in the ThingsBoard configuration file.
:::

The configuration will be the same as shown in the **Access token** and **MQTT Basic scenarios** shown above. So choose either one.

The only difference, in this case, is the communication between the device and the server (you will only have to slightly change the MQTT broker configuration in RouterOS settings which will be shown later on).

**When using this scenario, the communication is going to be encrypted (using SSL)**.

### X.509 (two-way SSL communication) scenario

:::info
This type of authentication requires you to use a server certificate and a client certificate for SSL communication. A server certificate must be generated and uploaded to the ThingsBoard instance.

To generate a server certificate, use [this guide](https://thingsboard.io/docs/user-guide/mqtt-over-ssl/) as a reference → generate the certificate (for example, using OPENSSL tool), install/upload it into the correct folder, and enable MQTT SSL in the ThingsBoard configuration file.

To generate a client certificate, use [this guide](https://thingsboard.io/docs/user-guide/certificates/) as a reference.
:::

You can change the credentials type in the "**Device Credentials**" section for the specific device:

![ThingsBoard Device Credentials dialog with the X.509 type](/img/c4806e3946f1968c.webp)

X.509 scenario uses a client certificate for authentication.

Once the certificate is generated (for example, using OpenSSL), copy the RSA public key into the field and click on the "Save" button.

## RouterOS configuration

***note**: In order to configure MQTT, make sure that the **iot** [package](/docs/getting-started/installation-and-upgrade/packages) is installed beforehand.*

### MQTT Broker

#### Access token scenario

Add an MQTT broker as shown below:

```ros
/iot/mqtt/brokers/add name=tb address=x.x.x.x port=1883 username=access_token
```

- Change the `address` to the actual IP/domain address of your ThingsBoard server.
- Change the `username` to the access token that you've used in the ThingsBoard settings.

#### MQTT Basic scenario

Add an MQTT broker as shown below:

```ros
/iot/mqtt/brokers/add name=tb address=x.x.x.x client-id=clientid password=password username=username
```

- Change `address` to the actual IP/domain address of your ThingsBoard server;
- Change the `username`, `password` and `client-id` to the actual values that you've used in the ThingsBoard settings.

#### One-way SSL communication scenario

:::warning
Recommended scenario to use!
:::

In this scenario, RouterOS needs to have a server certificate imported into its system.

Drag and drop the server certificate that was installed into ThingsBoard, into the router's "File List" menu:

![WinBox File List with the uploaded server certificate file](/img/ad8d2ba814a621e2.webp)

Import server certificate:

```ros
/certificate/import file-name=mqttserver.pem passphrase=""
```

When using **SSL one-way communication** and an **access token scenario**, add an MQTT broker as shown below:

```ros
/iot/mqtt/brokers/add name=tb address=x.x.x.x port=8883 username=access_token ssl=yes
```

- Change the `address` to the actual IP/domain address of your ThingsBoard server.
- Change the `username` to the access token that you've used in the ThingsBoard settings.
- Make sure to use `port=8883` (the MQTT SSL port that the server is listening on).
- Make sure to enable `ssl=yes`.

When using **SSL one-way communication** and an **MQTT Basic scenario**, add an MQTT broker as shown below:

```ros
/iot/mqtt/brokers/add name=tb address=x.x.x.x port=8883 client-id=clientid password=password username=username ssl=yes
```

- Change the `address` to the actual IP/domain address of your ThingsBoard server.
- Change the `username`, `password` and `client-id` to the actual values that you've used in the ThingsBoard settings.
- Make sure to use `port=8883` (the MQTT SSL port that the server is listening on).
- Make sure to enable `ssl=yes`.

#### X.509 (two-way SSL communication) scenario

Drag-and-drop the certificates into the router's "Files/File List" menu →  *server certificate, client certificate, and its private key.*

Import certificates one by one:

```ros
/certificate/import file-name=mqttserver.pem passphrase=""
/certificate/import file-name=cert.pem passphrase=""
/certificate/import file-name=key.pem passphrase=""
```

Add an MQTT broker as shown below:

```ros
/iot/mqtt/brokers/add name=tb address=x.x.x.x port=8883 certificate=cert.pem_0 ssl=yes
```

- Change the `address` to the actual IP/domain address of your ThingsBoard server.
- Change the `certificate` selected to the actual client certificate name that you've imported.
- Make sure to use `port=8883` (the MQTT SSL port that the server is listening on).
- Make sure to enable `ssl=yes`.

### MQTT Publish

a) A quick MQTT publish test with a static value:

```ros
/iot/mqtt/publish broker="tb" topic="v1/devices/me/telemetry" message="{\"cpu\":\"7\"}"
```

b) In order to publish relevant data from RouterOS to Thingsboard, you can use the script shown below as a reference. The script collects the data from the RouterOS device (model name, serial number, RouterOS version, current CPU, used memory, free memory, and uptime) and publishes the message (the data) to the broker in the JSON format:

```ros
# Required packages: iot
################################ Configuration ################################  
# Name of an existing MQTT broker that should be used for publishing  
:local broker "tb"
# MQTT topic where the message should be published  
:local topic "v1/devices/me/telemetry"
#################################### System ###################################  
:put ("[\*] Gathering system info...")  
:local cpuLoad [/system/resource/get cpu-load]  
:local freeMemory [/system/resource/get free-memory]  
:local usedMemory ([/system/resource/get total-memory] - $freeMemory)  
:local rosVersion [/system/package/get value-name=version \  
[/system/package/find where name ~ "^routeros"]]  
:local model [/system/routerboard/get value-name=model]  
:local serialNumber [/system/routerboard/get value-name=serial-number]  
:local upTime [/system/resource/get uptime]
#################################### MQTT #####################################  
:local message \  
"{\"model\":\"$model\",\  
\"sn\":\"$serialNumber\",\  
\"ros\":\"$rosVersion\",\  
\"cpu\":$cpuLoad,\  
\"umem\":$usedMemory,\  
\"fmem\":$freeMemory,\  
\"uptime\":\"$upTime\"}"
:log info "$message";  
:put ("[\*] Total message size: $[:len $message] bytes")  
:put ("[\*] Sending message to MQTT broker...")  
/iot/mqtt/publish broker=$broker topic=$topic message=$message  
:put ("[\*] Done")
```

2 script lines should be taken into account.

```ros
:local broker "tb"
```

line, where you should specify the broker's name within the quotation marks "".

```ros
:local topic "v1/devices/me/telemetry"
```

line, where you should specify the correct topic within the quotation marks "" (check Thingsboard's [documentation](https://thingsboard.io/docs/reference/mqtt-api/) for the exact topic that needs to be used).

The rest of the script configuration depends on the overall requirements.

Copy and paste the above script into a notepad, and copy it again. Navigate to System>Scripts menu, add a new script there, and paste the script that is shown above. Name it, for example, script1.

To run the script, you can use the command line:

```ros
/system/script/run script1
```

## Verification

You can check the received/published data for the device under the "Latest telemetry" section:

![ThingsBoard device Latest telemetry tab with the published data](/img/d496ec481ae7566f.webp)
