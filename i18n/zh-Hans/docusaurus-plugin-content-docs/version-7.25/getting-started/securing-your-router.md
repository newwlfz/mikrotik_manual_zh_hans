---
title: "保护路由器安全"
description: "本页为 MikroTik RouterOS 提供安全建议，包括升级 RouterOS 版本、更改默认用户名和密码、通过防火墙规则和 VPN 保护访问、禁用 MAC-Telnet 和 Neighbor Discovery 等不必要的服务，以及管理 DNS 缓存，以增强路由器安全。"
tags:
  - 'firewall'
  - 'vpn'
  - 'security'
source: https://manual.mikrotik.com/docs/7.25/getting-started/securing-your-router
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "保护您的路由器"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

以下步骤为建议：说明在已配置[严格防火墙规则](../firewall-and-quality-of-service/firewall/filter.md)的基础上如何进一步保护设备。

## RouterOS 版本 {#routeros-version}

请先升级 RouterOS 版本。部分旧版本存在已修复的弱点或漏洞。请保持设备为最新版本，以确保安全。如需升级，请在 WinBox 或 WebFig 中选择 **Check for Updates**。建议关注我们的[安全公告博客](https://blog.mikrotik.com)，及时了解新的安全问题。

## 访问用户名 {#access-username}

将默认用户名 **admin** 更改为自定义名称。如果他人可直接接触设备，使用唯一的用户名有助于保护对路由器的访问：

```ros
/user/add name=myname password=mypassword group=full
/user/disable admin
```

## 访问密码 {#access-password}

MikroTik 路由器需要配置密码。使用密码生成工具创建安全且不重复的密码。安全密码应满足以下要求：

- 至少 12 个字符。
- 包含数字、符号、大写字母和小写字母。
- 不是字典词或字典词的组合。
- 在带引号的密码中，使用反斜杠转义 `"`、`\` 和 `$`，写法为（`\$`）。未转义的 `$` 表示变量名的开始：路由器用变量值替换该字符及其后的名称，该值通常为空，因此密码会在无提示的情况下变短。

```ros
/user/set myname password="!={Ba3N!40TyX+GvKBz?jTLIUcx/,"
```

## 用户账户和组 {#user-accounts-and-groups}

为每位管理员创建一个账户，而不是共用一个 `admin` 账户，并为每个账户分配一个仅包含所需策略的自定义组 — 内置的 `read` 组可以重启路由器并查看敏感配置。若要使用密钥登录，请导入每位管理员的 SSH 公钥；为用户分配密钥后，该用户的 SSH 密码登录将禁用。详情请参阅 [用户](../authentication-authorization-accounting/user.md)。

## 保护对设备的访问 {#securing-access-to-the-device}

默认情况下，预配置的防火墙会阻止 WAN（面向互联网）接口的所有管理访问。**这是有意设置的 — 除非完全了解后果，否则不要删除这些规则。**

:::danger[不要将管理服务暴露到互联网]
向互联网开放管理接口的网络设备会持续遭到扫描和自动化攻击。将 WinBox、SSH 或其他管理服务直接暴露到互联网可能导致：

- **暴力破解攻击**登录凭据。
- 利用未打补丁的 RouterOS 版本中的**已知漏洞**。
- **设备被完全攻陷** — 攻击者可以拦截流量、重定向 DNS、安装恶意软件，或将路由器用作代理进行进一步攻击。

如果需要远程访问设备，**请使用 VPN**，例如 [WireGuard](../virtual-private-networks/wireguard.md)，以创建加密隧道。这样管理流量将完全不经过公共互联网。
:::

### 从 WAN 开放管理访问（高级） {#opening-management-access-from-wan-advanced}

下面的防火墙规则适用于必须通过 WAN 直接访问管理服务的场景，例如由 ISP 管理的基础设施或没有 VPN 网关的站点。**除非有特定的面向互联网的直接管理需求，否则不要应用这些规则。**

这些规则仅允许从 WAN 接口访问 ICMP（Ping 和 Traceroute）、WinBox 和 SSH，并丢弃其他所有流量：

```ros
/ip/firewall/filter
add chain=input action=accept \
    connection-state=established,related,untracked \
    comment="accept established,related,untracked"
add chain=input action=drop \
    connection-state=invalid \
    comment="drop invalid"
add chain=input action=accept \
    in-interface=ether1 protocol=icmp \
    comment="accept ICMP"
add chain=input action=accept \
    in-interface=ether1 protocol=tcp dst-port=8291 \
    comment="allow WinBox"
add chain=input action=accept \
    in-interface=ether1 protocol=tcp dst-port=22 \
    comment="allow SSH"
add chain=input action=drop \
    in-interface=ether1 \
    comment="block everything else"
```

这些规则是未使用默认配置的路由器的完整 input 链。在使用默认配置的路由器上，`add` 会将它们追加到丢弃 LAN 外部所有输入的规则之后，WAN 连接无法到达这些规则。在这种情况下，仅在该规则之前添加所需服务的 accept 规则：

```ros
/ip/firewall/filter
add chain=input action=accept \
    in-interface-list=WAN protocol=tcp dst-port=8291 \
    comment="allow WinBox" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept \
    in-interface-list=WAN protocol=tcp dst-port=22 \
    comment="allow SSH" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

:::warning
如果公共接口是 PPPoE、LTE 或其他接口类型，应相应设置 `in-interface`。如果选择了错误的接口，可能无法访问该设备。
:::

:::danger[需要额外安全加固]
如果从 WAN 开放管理访问，还**必须**：

- 使用强密码，并确保每个密码唯一（请参阅 [访问密码](#access-password)）。
- 如有可能，将访问限制为特定的源地址。
- 限制同一地址重复发起的 SSH 连接，具体方法请参阅 [SSH 暴力破解防护](../firewall-and-quality-of-service/user-guides/bruteforce-prevention.md)。
- 将 RouterOS 更新至最新稳定版本。
- 监视日志，检查未经授权的连接尝试。
:::

还可以通过 **Allowed Address** 属性，将特定用户账户限制为仅允许特定的源地址：

```ros
/user/set 0 address=192.168.88.0/24
```

## RouterOS MAC-access

RouterOS 内置了一些功能选项，可提供便捷的网络设备管理访问。不过，在生产网络中应禁用以下服务：**MAC-Telnet、MAC-WinBox** 和 **MAC-Ping**。

```ros
/tool/mac-server/set allowed-interface-list=none
/tool/mac-server/mac-winbox/set allowed-interface-list=none
/tool/mac-server/ping/set enabled=no
```

## 邻居发现 {#neighbor-discovery}

MikroTik Neighbor Discovery 协议用于发现和识别网络中的其他 MikroTik 路由器。要在所有接口上禁用 Neighbor Discovery，请使用以下命令：

```ros
/ip/neighbor/discovery-settings/set discover-interface-list=none
```

## 带宽服务器 {#bandwidth-server}

带宽服务器用于测试两台 MikroTik 路由器之间的吞吐量。在生产环境中请将其禁用：

```ros
/tool/bandwidth-server/set enabled=no
```

## DNS 缓存 {#dns-cache}

DNS 缓存通过将解析后的 DNS 查询结果本地存储在路由器上，提高性能，并缩短客户端设备向远程服务器解析 DNS 请求所需的时间。如果路由器无需响应来自其他设备的 DNS 查询，例如网络中的另一台设备负责处理 DNS，则关闭远程请求。此时，路由器仅为自身解析名称，即使防火墙规则允许来自互联网的 DNS 查询通过，也无法响应这些查询：

```ros
/ip/dns/set allow-remote-requests=no
```

## 附加服务 {#additional-services}

RouterOS 包含多项可根据配置启用的服务。在生产环境中应禁用以下服务：缓存代理、SOCKS、UPnP 和 MikroTik Cloud 服务。

```ros
/ip/proxy/set enabled=no
/ip/socks/set enabled=no
/ip/upnp/set enabled=no
/ip/cloud/set ddns-enabled=auto update-time=no
```

`ddns-enabled=auto` 为默认设置，此时路由器仅在启用 Back To Home（远程回家） 时向 MikroTik 云注册 DNS 名称。`update-time=no` 可阻止路由器从云端设置时钟。

## 管理服务端口 {#management-service-ports}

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
/ip/service/set winbox available-from=192.168.88.0/24
```

## 更安全的 SSH 访问 {#more-secure-ssh-access}

可在路由器上启用更严格的 SSH 安全设置。使用 `strong-crypto=yes` 后，SSH 服务器不再提供安全性较弱的算法：128-bit、CBC、3DES 和 `none` 加密、SHA-1 和 MD5 MAC，以及使用 SHA-1 的密钥交换。使用以下命令应用这些更安全的 SSH 设置：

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
