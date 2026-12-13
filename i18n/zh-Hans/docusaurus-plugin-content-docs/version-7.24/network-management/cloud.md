---
title: "Cloud"
description: 'MikroTik Cloud section provides configuration for Back To Home（远程回家）, DDNS, file sharing, and other cloud-assisted services with detailed instructions on enabling/disabling DDNS, triggering updates, and managing IP addresses for remote access.'
tags:
  - 'ddns'
  - 'ntp'
  - 'backup'
source: https://manual.mikrotik.com/docs/7.24/network-management/cloud
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T20:38:43.104Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 MikroTik Cloud 功能。使用本节可配置 Back To Home、Cloud 通信、文件共享及其他云辅助服务。

<DocCardList />

MikroTik 为已连接互联网的 RouterBOARD 设备提供多种服务。这些服务旨在减轻配置、设置、控制和维护或监控设备时的不便。下文列出了 IP/Cloud 可提供的更详细的服务列表。

## Services

:::danger
请注意，如果路由器有多个公网 IP 地址和/或多个互联网网关，与 MikroTik Cloud 服务器通信所用的确切 IP 可能并非预期！

**警告：** IP/Cloud 在 Cloud Hosted Router (CHR) 上需要付费永久许可证。

**警告：** x86 系统不支持云服务。
:::

### DDNS

DDNS 或动态 DNS 是一项定期更新 A 记录的 IPv4 地址和 AAAA 记录的 IPv6 地址的服务。当 ISP 提供会定期变化的动态 IP 地址，而您又始终需要一个可用于远程连接设备的地址时，此类服务非常有用。下文列出了与 IP/Cloud 的 DDNS 服务相关的操作详情：

- 检查出站 IP 地址变化：每 60 秒。
- 等待 MikroTik Cloud 服务器响应：15 秒。
- DDNS 记录 TTL：60 秒。
- 使用 UDP 端口 15252 向 **cloud2.mikrotik.com** 发送加密数据包。

自 RouterOS v6.43 起，如果您的设备能够通过 IPv6 访问 **cloud2.mikrotik.com**，则会为公网 IPv6 地址创建 DNS **AAAA** 记录。如果您的设备只能通过 IPv4 访问 cloud2.mikrotik.com，则只会为公网 IPv4 地址创建 DNS **A** 记录。cloud.mikrotik.com 用于 6.44 之前的旧版 RouterOS。

启用 DDNS 服务：

```ros
[admin@MikroTik] /ip/cloud/set ddns-enabled=yes
[admin@MikroTik] /ip/cloud/print
         ddns-enabled: yes
 ddns-update-interval: none
          update-time: yes
       public-address: 159.148.147.196
  public-address-ipv6: 2a02:610:7501:1000::2
             dns-name: 529c0491d41c.sn.mynetname.net
               status: updated
```

:::warning
启用该服务后，DNS 名称将永久存储在 MikroTik Cloud 服务器上，并且该 DNS 名称将解析为您的 RouterOS 实例发送到 MikroTik Cloud 服务器的最后一个 IP。
:::

禁用 DDNS 服务：

```ros
/ip/cloud/set ddns-enabled=auto
```

:::warning
在 7.17 之前，ddns-enabled 的默认值为 “no”。在 7.17 及更高版本中，如果要禁用 DDNS，请先确保禁用 [Back To Home](/docs/network-management/cloud/back-to-home) 功能（如果该功能已启用），然后再设置 “ddns-enabled=auto”

**警告：** 一旦禁用该服务，设备就会向 MikroTik 的云服务器发送命令，以删除已存储的 DNS 名称。
:::

手动触发 DNS 更新：

```ros
[admin@MikroTik] > /ip/cloud/force-update
```

:::warning
要实际使用云服务器提供的 DNS 名称连接到设备，用户必须配置路由器的防火墙，以允许从 WAN 端口进行此类访问。（默认的 MikroTik 配置不允许从 WAN 端口访问 WebFig、WinBox 等服务。）
:::

### 更新时间 {#update-time}

设备上的时间准确非常重要，否则会导致系统日志出现问题、破坏到设备的 HTTPS 连接、破坏隧道连接以及其他问题。要更新系统时钟，可以使用 [NTP](/docs/system-information-and-utilities/ntp) 或 [SNTP](/docs/system-information-and-utilities/ntp)，但这需要为 NTP Server 指定 IP 地址。在大多数情况下，仅仅为了在设备上设置正确的时间，并不需要 NTP/SNTP；为简单起见，可以使用 IP Cloud 的更新时间服务。下面是与 IP/Cloud 更新时间服务相关的操作细节：

- 近似时间（精度为几秒，取决于 UDP 数据包延迟）。
- 在重启后以及每次 DDNS 更新时更新时间（当路由器的 WAN IP 地址发生变化或执行 force-update 命令后）。
- 通过 UDP/15252 端口向 **cloud2.mikrotik.com** 发送加密数据包。
- 根据路由器的公网 IP 地址和我们的商业数据库检测时区。

要启用时间更新服务：

```ros
[admin@MikroTik] > /ip/cloud/set update-time=yes 
```

要启用自动时区检测：

```ros
[admin@MikroTik] > /system/clock/set time-zone-autodetect=yes 
```

:::warning
如果 `/ip/cloud/update-time` 设置为 `auto`，则设备的时钟将使用 MikroTik 云服务器时间进行更新（前提是未启用 [NTP](/docs/system-information-and-utilities/ntp) 或 [SNTP](/docs/system-information-and-utilities/ntp) 客户端）。
:::

### 备份 {#backup}

你可以将设备的[备份](/docs/getting-started/configuration-management/backup)存储在 MikroTik 的 Cloud 服务器上。只要设备能够访问 MikroTik 的 Cloud 服务器，备份服务就允许你上传加密的备份文件、下载该文件，并将备份文件应用到设备。以下是与 IP/Cloud 备份服务相关的操作详情：

- 每台设备 1 个免费备份槽位。
- 允许的备份大小：15MB。
- 使用 UDP/15252 和 TCP/15252 端口将加密数据包发送至 **cloud2.mikrotik.com**。

要创建新备份并将其上传到 MikroTik 的 Cloud 服务器：

```ros
[admin@MikroTik] > /system/backup/cloud/upload-file action=create-and-upload password=test123!!!
[admin@MikroTik] > /system/backup/cloud/print 
 0 name="cloud-20180921-162649" size=13.2KiB ros-version="6.44beta9" date=2018-09-21 16:26:49 status="ok" secret-download-key="AbCdEfGhIjKlM1234567890" 
```

:::warning
`create-and-upload` 操作命令将创建新的系统备份文件，使用所提供的 password 通过 AES 加密该备份文件并上传。对于 `upload` 操作命令，password 属性不起作用，因为 `upload` 操作命令仅上传已创建的系统备份文件。
:::

要将上传的备份文件下载并保存到设备内存中：

```ros
[admin@MikroTik] > /system/backup/cloud/download-file action=download number=0
### OR
[admin@MikroTik] > /system/backup/cloud/download-file action=download secret-download-key=AbCdEfGhIjKlM1234567890
```

:::warning
**警告：** secret-download-key 是唯一标识符，可用于将加密备份下载到其他设备。由于可以通过 secret-download-key 从任意位置和任意设备下载加密备份，因此请尽量对该标识符保密。下载的备份仍使用 AES 加密；不过，请确保使用强密码！
:::

要删除已上传的备份：

```ros
/system/backup/cloud/remove-file number=0
```

要使用新的备份文件替换现有文件，请使用以下命令：

```ros
/system/backup/cloud/upload-file action=create-and-upload replace=_your_previously_created_backup_file_ password=test123!!!
```

上传现有的备份文件（此前已创建）：

```ros
[admin@MikroTik] > /system/backup/save encryption=aes-sha256 name=old_backup password=test123!!!
[admin@MikroTik] > /system/backup/cloud/upload-file action=upload src-file=old_backup.backup
[admin@MikroTik] > /system/backup/cloud/print 
 0 name="cloud-20180921-164044" size=13.2KiB ros-version="6.44beta9" date=2018-09-21 16:40:44 status="ok" secret-download-key="AbCdEfGhIjKlM1234567890"
```

:::warning
确保备份已使用 AES 加密，否则 IP/Cloud 将拒绝该备份上传。由于每台设备只有 1 个空闲备份槽位，上传新备份前需先删除现有备份。
:::

### Back to Home

有关 Back To Home（BTH）服务的更多信息，请参阅单独的[文档页面](/docs/network-management/cloud/back-to-home)。

### 文件共享 {#file-share}

有关 File Share 服务的更多信息，请参阅单独的[文档页面](/docs/network-management/cloud/file-share)。

### 中继服务 {#relay-service}

Back to home 和 File Share 均部分依赖 MikroTik 云中继服务。通过该中继服务的所有传输都经过端到端加密；中继仅用于促成连接，其设计宗旨是从不要求解密用户数据或元数据。关于各项服务如何使用中继，请参阅各自的手册。

## 属性 {#properties}

**子菜单：** `/ip/cloud`

| Property | Description |
| :-- | :-- |
| **ddns-enabled** (*yes \| auto*; Default: **auto**) | If set to <code>yes</code>, then the device will send an encrypted message to MikroTik's Cloud server. The server will then decrypt the message and verify that the sender is an authentic MikroTik device. If all is OK, then MikroTik's Cloud server will create a DDNS record for this device and send a response to the device. Every minute the IP/Cloud service on the router will check if the WAN IP address matches the one sent to MikroTik's Cloud server and will send an encrypted update to the cloud server if the IP address changes. <br/> If set to auto, ddns will only be enabled if <a href="/docs/network-management/cloud/back-to-home">Back To Home</a> is enabled. <br/><br/><strong>Important:</strong> Prior to the 7.17 versions, the default value was "no". <br/><br/> |
| **ddns-update-interval** (*time, minimum 60 seconds*; Default: **none**) | If set, DDNS will attempt to connect to IP Cloud servers at the set interval. If set to **none**, it will continue to internally check IP address update and connect to IP Cloud servers as needed. Useful if the IP address used is not on the router itself and thus cannot be checked as a value internal to the router. |
| **update-time** (*yes \| no*; Default: **yes**) | If set to `yes`, then the router clock will be set to the time, provided by the cloud server **IF** there is no  [NTP](/docs/system-information-and-utilities/ntp)  or  [SNTP](/docs/system-information-and-utilities/ntp)  client enabled. If set to `no`, then IP/Cloud service will never update the device's clock. If update-time is set to `yes`, clock will be updated even when ddns-enabled is set to auto. |
| **public-address** (*read-only: address*) | Shows the device's IPv4 address that was sent to the cloud server. This field is visible only after at least one IP Cloud request was successfully completed. |
| **public-address-ipv6** (*read-only: address*) | Shows the device's IPv6 address that was sent to the cloud server. This field is visible only after at least one IP Cloud request was successfully completed. |
| **warning** (*read-only: string*) | Shows a warning message if the IP address sent by the device differs from the IP address in the UDP packet header as visible by MikroTik's Cloud server. Typically this happens if the device is behind NAT. Example: "DDNS server received a request from IP `123.123.123.123` but your local IP was `192.168.88.23`; DDNS service might not work" |
| **dns-name** (*read-only: name*) | Shows the DNS name assigned to the device. The name consists of a 12-character serial number appended by *.sn.mynetname.net*. This field is visible only after at least one ddns-request is successfully completed. |
| **status** (*read-only: string*) | Contains a text string that describes the current dns-service state. The messages are self-explanatory:<ul><li><strong>updating...</strong></li><li><strong>updated</strong></li><li><strong>Error: no Internet connection</strong></li><li><strong>Error: request timed out</strong></li><li><strong>Error: REJECTED. Contact MikroTik support</strong></li><li><strong>Error: internal error</strong> - should not happen. One possible cause is if the router runs out of memory</li></ul> |

### Advanced

**Sub-menu:** `/ip/cloud/advanced`

| Property | Description |
| :-- | :-- |
| **use-local-address** (*yes \| no*; Default: **no**) | By default, the DNS name will be assigned to the detected public address (from the UDP packet header). If you wish to send your "local" or "internal" IP address, then set this to `yes`. |

### Cloud backup

**Sub-menu:** `/system/backup/cloud`

Below you can find commands and properties that are relevant to the specific command, other properties will not have any effect:

- download-file

| Property | Description |
| :-- | :-- |
| **action** (*download*) | Downloads an uploaded backup file from MikroTik's Cloud server. |
| **number** (*integer*) | Specifies the backup slot on MikroTik's Cloud server. The free backup slot is always going to be in the `0th` slot. |
| **secret-download-key** (*string*) | Unique identifier that can be used to download your uploaded backup file. When downloading the uploaded backup file, you do not have to be using the same device, from which the backup was uploaded. Useful when deploying a backup on a new device. |

- remove-file

| Property | Description |
| :-- | :-- |
| **number** (*integer*) | Deletes the backup file in the specified backup slot. The free backup slot is always going to be in the `0th` slot. |

- upload-file

| Property | Description |
| :-- | :-- |
| **action** (*create-and-upload*) | Uploads a backup file to MikroTik's Cloud server.<ul><li><code>create-and-upload</code> - creates a new backup file with the specified password and uploads it</li><li><code>upload</code> - uploads a created system's backup file.</li></ul> |
| **name** (*string*) | Specifies the backup's name that will show up in the uploaded backups list. This is **NOT** the source backup's name, this name is only used for visual representation. |
| **src-file** (*file*) | Backup's file name to upload that was created using `/system/backup`. This property only has an effect when the action is set to `upload`. |
| **password** (*string*) | Creates, encrypts and uploads a backup file with the specified password. This property only has an effect when the action is set to `create-and-upload`. |
