---
title: "E-mail"
description: 'The E-mail tool in RouterOS enables sending emails directly from the device using SMTP with plain authentication or TLS encryption, supporting scheduled backups and customizable email content. It allows configuration of SMTP servers, authentication details, encryption settings, and attachment handling through the `/tool/e-mail` submenu.'
tags:
  - 'email'
  - 'smtp'
  - 'tls'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/e-mail
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T22:07:17.937Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

E-mail 工具是 RouterOS 内置的实用工具，可让路由器直接从设备发送电子邮件。它可以按计划自动将配置备份和导出文件发送给网络管理员。

E-mail 工具支持 plain 认证和 TLS 加密，不支持其他认证或加密方式。

## 属性 {#properties}

**子菜单：** `/tool/e-mail`

该子菜单用于设置将要使用的 SMTP 服务器。

| 属性 | 说明 |
| :-- | :-- |
| **address**（*IP/IPv6 address*；默认值：**0.0.0.0**） | SMTP 服务器的 IP 地址。 |
| **certificate-verification**（*yes* \| *yes-without-crl* \| *no*；默认值：**no**） | 启用基于本地证书存储的信任链验证。*yes-without-crl* 会验证证书，但不执行 CRL 检查（证书吊销列表）。 |
| **from**（*string*；默认值：**\<>**） | 将作为发件人显示的名称或电子邮件地址。 |
| **password**（*string*；默认值：**""**） *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于向 SMTP 服务器进行身份验证的密码。 |
| **port**（*integer[0..65535]*；默认值：**25**） | SMTP 服务器的端口。 |
| **tls**（*no\|yes\|starttls*；默认值：**no**） | 是否使用 TLS 加密：<ul><li>yes - 发送 STARTTLS，若服务器不支持 TLS 则断开会话</li><li>no - 不发送 STARTTLS</li><li>starttls - 发送 STARTTLS，若服务器响应 TLS 不可用则继续以非 TLS 方式连接</li></ul> |
| **user**（*string*；默认值：**""**） | 用于向 SMTP 服务器进行身份验证的用户名。 |
| **vrf**（*VRF name*；默认值：**main**） | 设置服务建立出站连接所使用的 VRF。 |

:::warning
**注意：** 所有服务器配置（若已指定）均可被 send 命令覆盖。
:::

---

## 发送电子邮件 {#sending-email}

**子菜单：** `/tool/e-mail`

Send 命令包含以下参数：

| 属性 | 说明 |
| :-- | :-- |
| **body** (*string*; Default: ) | 电子邮件消息的实际正文 |
| **cc** (*string*; Default: ) | 向列出的收件人发送副本。允许多个地址，使用“,”分隔各个条目 |
| **certificate-verification**(*yes* \| *yes-without-crl* \| *no*; Default: **no**) | 启用基于本地证书存储的信任链验证。*yes-without-crl* 会验证证书，但不执行 CRL 检查（证书吊销列表）。 |
| **file** (*File[,File]*; Default: ) | 要附加到邮件的文件名列表，以逗号分隔。 |
| **from** (*string*; Default: ) | 显示为发件人的名称或电子邮件地址。如果未指定，则使用服务器配置中的值。 |
| **password** (*string*; Default: ) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于向 SMTP 服务器进行身份验证的密码。如果未指定，则使用服务器配置中的值。 |
| **port** (*integer[0..65535]*; Default: ) | SMTP 服务器的端口。如果未指定，则使用服务器配置中的值。 |
| **server** (*IP/IPv6 address*; Default: ) | SMTP 服务器的 IP 或 IPv6 地址。如果未指定，则使用服务器配置中的值。 |
| **tls** (*yes\|no\|starttls*; Default: **no**) | 是否使用 TLS 加密：<ul><li>yes - 发送 STARTTLS，如果服务器不支持 TLS，则断开会话</li><li>no - 不发送 STARTTLS</li><li>starttls - 发送 STARTTLS，如果服务器响应表示不支持 TLS，则在无 TLS 的情况下继续</li></ul> |
| **subject** (*string*; Default: ) | 消息的主题。 |
| **to** (*string*; Default: ) | 目标电子邮件地址。仅允许单个地址。 |
| **user** (*string*; Default: ) | 用于向 SMTP 服务器进行身份验证的用户名。如果未指定，则使用服务器配置中的值。 |

---

## Basic examples

**This example will show how to send an email with configuration export every 24 hours.**

1. Configure SMTP server.

```ros
[admin@MikroTik] /tool/e-mail> set server=10.1.1.1 port=25 from="router@mydomain.com"
```

1. Add a new script named "export-send":

```ros
/export file=export 
/tool/e-mail/send to="config@mydomain.com" subject="$[/system/identity/get name] export" \ 
body="$[/system/clock/get date] configuration file" file=export.rsc
```

1. Add scheduler to run our script.

```ros
/system/scheduler/add on-event="export-send" start-time=00:00:00 interval=24h
```

**Send e-mail to a server using TLS/SSL encryption.**

:::info
Google Mail does not allow third-party devices to authenticate using a standard Gmail password. An App password must be generated and used instead.

To generate an App password, navigate to **Security > How you sign in to Google**, enable 2-Step Verification, then generate an App password. Use the generated value in the `set password=mypassword` setting shown below.
:::

1. Configure the client to connect to the correct server.

```ros
/tool/e-mail 
set address=smtp.gmail.com
set port=587
set tls=yes 
set from=myuser@gmail.com 
set user=myuser 
set password=mypassword
```

1. Send an e-mail using the send command.

```ros
/tool/e-mail/send to=myuser@anotherdomain.com subject="email test" body="email test" 
```
