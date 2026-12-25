---
title: "保护路由器安全"
description: "本页为 MikroTik RouterOS 提供安全建议，包括升级 RouterOS 版本、更改默认用户名和密码、通过防火墙规则和 VPN 保护访问、禁用 MAC-Telnet 和 Neighbor Discovery 等不必要的服务，以及管理 DNS 缓存，以增强路由器安全。"
tags:
  - 'firewall'
  - 'vpn'
  - 'security'
source: https://manual.mikrotik.com/docs/7.24/getting-started/securing-your-router
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "保护您的路由器"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

以下步骤为建议，介绍如何利用已配置的[强防火墙规则](../firewall-and-quality-of-service/firewall/filter.md)进一步保护设备。

## RouterOS 版本 {#routeros-version}

首先升级 RouterOS 版本。一些较旧的版本曾存在某些弱点或漏洞，这些均已修复。请保持设备更新，以确保安全。在 WinBox 或 WebFig 中点击“Check for Updates”进行升级。建议关注我们的[安全公告博客](https://blog.mikrotik.com)，及时了解任何新的安全问题。

## 访问路由器 {#access-to-a-router}

### 访问用户名 {#access-username}

将默认用户名 **admin** 更改为自定义名称。如果他人可直接接触设备，使用唯一的用户名有助于保护对路由器的访问：

```ros
/user/add name=myname password=mypassword group=full
/user/disable admin
```

### 访问密码 {#access-password}

MikroTik 路由器需要配置密码。建议使用密码生成工具创建安全且不重复的密码。所谓安全密码，是指：

- 至少 12 个字符。
- 包含数字、符号、大写和小写字母。
- 不是字典单词或字典单词的组合。
- 请注意，密码中的引号字符需要转义。

```ros
/user/set myname password="!={Ba3N!40TуX+GvKBz?jTLIUcx/,"
```

### 保护设备访问安全 {#securing-access-to-the-device}

预配置的防火墙默认阻止 WAN（互联网侧）的连接尝试。这是有意为之：除非确定连接安全，否则请勿删除这些规则。

如果需要开放对设备的远程访问，建议使用 WireGuard 等虚拟专用网络（VPN）来保护连接。

有关 [WireGuard VPN](../virtual-private-networks/wireguard.md) 的配置指南可在此处获取。

### 管理访问的防火墙规则 {#firewall-rules-for-management-access}

应使用防火墙规则限制对公共接口上服务的访问，这些规则会完全阻止连接到达服务。以下示例仅允许来自 WAN 接口的 ICMP（ping 和 traceroute）、WinBox 和 SSH，并丢弃其他所有流量：

```ros
/ip/firewall/filter
add chain=input action=accept connection-state=established,related,untracked comment="accept established,related,untracked"
add chain=input action=drop connection-state=invalid comment="drop invalid"
add chain=input in-interface=ether1 action=accept protocol=icmp comment="accept ICMP"
add chain=input in-interface=ether1 action=accept protocol=tcp dst-port=8291 comment="allow WinBox"
add chain=input in-interface=ether1 action=accept protocol=tcp dst-port=22 comment="allow SSH"
add chain=input in-interface=ether1 action=drop comment="block everything else"
```

:::danger
如果公共接口是 PPPoE、LTE 或其他接口类型，应相应设置 `in-interface`。
:::

还可以通过 **Allowed Address** 属性，将特定用户账户限制为仅允许特定的源地址：

```ros
/user/set 0 address=192.168.88.0/24
```

### RouterOS MAC-access

RouterOS 内置了一些功能选项，可提供便捷的网络设备管理访问。不过，在生产网络中应禁用以下服务：**MAC-Telnet、MAC-WinBox** 和 **MAC-Ping**。

```ros
/tool/mac-server/set allowed-interface-list=none 
/tool/mac-server/mac-winbox/set allowed-interface-list=none 
/tool/mac-server/ping/set enabled=no
```

### 邻居发现 {#neighbor-discovery}

MikroTik Neighbor Discovery 协议用于发现和识别网络中的其他 MikroTik 路由器。要在所有接口上禁用 Neighbor Discovery，请使用以下命令：

```ros
/ip/neighbor/discovery-settings/set discover-interface-list=none
```

### 带宽服务器 {#bandwidth-server}

带宽服务器用于测试两台 MikroTik 路由器之间的吞吐量。在生产环境中请将其禁用：

```ros
/tool/bandwidth-server/set enabled=no 
```

### DNS 缓存 {#dns-cache}

DNS 缓存将已解析的 DNS 查询结果存储在路由器本地，从而提高性能，缩短客户端设备向远程服务器解析 DNS 请求所需的时间。如果路由器不需要 DNS 缓存（例如，网络中的另一台设备负责 DNS 缓存），则应禁用此功能以提高安全性：

```ros
/ip/dns/set allow-remote-requests=no
```

### 附加服务 {#additional-services}

RouterOS 包含多项可根据配置启用的服务。在生产环境中应禁用以下服务：缓存代理、SOCKS、UPnP 和 MikroTik Cloud 服务。

```ros
/ip/proxy/set enabled=no
/ip/socks/set enabled=no
/ip/upnp/set enabled=no
/ip/cloud/set ddns-enabled=auto update-time=no
```

### 管理服务端口 {#management-service-ports}

在 `/ip/service` 菜单中，禁用不使用的 RouterOS 管理服务：

```ros
/ip/service/disable telnet,ftp,www,api
```

更改默认 SSH 端口可降低遭受自动化暴力破解的风险：

```ros
/ip/service/set ssh port=2200
```

每项服务也可以限制为仅接受特定源地址，不过更推荐使用（上文的）防火墙规则实施访问控制，因为这样可完全阻止连接到达服务：

```ros
/ip/service/set winbox address=192.168.88.0/24
```

### 更安全的 SSH 访问 {#more-secure-ssh-access}

可以在路由器上启用更严格的 SSH 安全设置。这包括启用 aes-128-ctr 加密算法，以及禁用 hmac-sha1 和使用 sha1 的 group 算法。要应用这些更安全的 SSH 设置，请使用以下命令：

```ros
/ip/ssh/set strong-crypto=yes
```

## 路由器接口 {#router-interface}

### 以太网/SFP 接口 {#ethernetsfp-interfaces}

建议禁用路由器上所有未使用的接口，以减少对路由器的未授权访问：

```ros
/interface/print 
/interface/set X disabled=yes
```

其中 **X** 是未使用接口的编号。

### LCD

部分 RouterBOARD 设备配有用于显示系统信息的 LCD 模块。为了保护 LCD，请设置 PIN 码：

```ros
/lcd/pin/set pin-number=3659 hide-pin-number=yes
```

或者，也可以完全禁用 LCD：

```ros
/lcd/set enabled=no
```
