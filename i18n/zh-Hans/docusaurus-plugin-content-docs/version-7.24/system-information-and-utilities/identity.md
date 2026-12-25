---
title: "身份"
description: "本页介绍在 MikroTik RouterOS 中配置 System Identity，该设置用于为网络通信以及 DHCP 等服务设定唯一标识符。文中说明如何通过 CLI 或 SNMP 设置该标识，并提醒标识长度上限为 64 个字符。"
tags:
  - 'system-identity'
  - 'snmp'
  - 'configuration'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/identity
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "标识"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

设置 System Identity 可为系统提供一个唯一的标识名称，用于系统在网络中向其他路由器标识自身时，以及在访问 DHCP、Neighbour Discovery 和默认无线 SSID 等服务时使用。默认的 System Identity 为 'MikroTik'。

:::warning
System Identity 的最大字符长度为 64
:::

## 配置 {#configuration}

在 RouterOS 中设置 system identity：

```ros
[admin@MikroTik] > /system/identity/set name=New_Identity 
[admin@New_Identity] >
```

当前 System Identity 始终显示在已登录账户名之后，也可通过 print 命令查看：

```ros
[admin@New_Identity] /system/identity>print
name: New_Identity
[admin@New_Identity] /system/identity>

```

### SNMP

还可以通过 SNMP set 命令更改路由器的 system identity：

```ros
snmpset -c public -v 1 192.168.0.0 1.3.6.1.2.1.1.5.0 s New_Identity
```

*snmpset* - 基于 Linux 的 SNMP 应用程序，用于发送 SNMP SET 请求，以设置网络实体上的信息；

- *public* - 路由器的 community 名称；
- *192.168.0.0* - 路由器的 IP 地址；
- *1.3.6.1.2.1.1.5.0* - 路由器标识的 SNMP 值；
