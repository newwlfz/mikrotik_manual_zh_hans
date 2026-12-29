---
sidebar_key: "getting-started/securing-your-router"
sidebar_position: 3
title: "保护路由器安全"
description: "本页为 MikroTik RouterOS 提供安全建议，包括升级 RouterOS 版本、更改默认用户名和密码、通过防火墙规则和 VPN 保护访问、禁用 MAC-Telnet 和 Neighbor Discovery 等不必要的服务，以及管理 DNS 缓存，以增强路由器安全。"
tags:
  - 'firewall'
  - 'vpn'
  - 'security'
source: https://manual.mikrotik.com/docs/getting-started/securing-your-router
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "保护路由器安全"
---

以下步骤为建议，介绍如何利用已配置的[强防火墙规则](../firewall-and-quality-of-service/firewall/filter.md)进一步保护设备。

## RouterOS 版本 {#routeros-version}

请先升级 RouterOS 版本。部分旧版本存在已修复的弱点或漏洞。请保持设备为最新版本，以确保安全。如需升级，请在 WinBox 或 WebFig 中选择 **Check for Updates**。建议关注我们的[安全公告博客](https://blog.mikrotik.com)，及时了解新的安全问题。

## 访问用户名 {#access-username}

新路由器的内置 `full` 组中有一个用户 **admin**。路由器会保留至少一个具有 `full` 权限的已启用用户，因此请先创建自己的账户：

```ros
/user/add name=myname group=full password="!={Ba3N!40TyX+GvKBz?jTLIUcx/,"
```

以 `myname` 登录并确认登录正常。然后删除 `admin`，使最常见的用户名不再成为登录目标：

```ros
/user/remove [find name=admin]
```

RouterOS 会拒绝删除 `full` 组中最后一个已启用用户，并提示 `the user is last one with full access permissions`。

## 访问密码 {#access-password}

MikroTik 路由器需要配置密码。使用密码生成工具创建安全且不重复的密码。安全密码应满足以下要求：

- 至少 12 个字符。
- 包含数字、符号、大写字母和小写字母。
- 不是字典词或字典词的组合。
- 在带引号的密码中，使用反斜杠转义 `"`、`\` 和 `$`，写法为（`\$`）。未转义的 `$` 表示变量名的开始：路由器用变量值替换该字符及其后的名称，该值通常为空，因此密码会在无提示的情况下变短。

在路由器上强制实施长度和字符类别要求，使弱密码被拒绝：

```ros
/user/settings/set minimum-password-length=12 minimum-categories=3
```

## 用户账户和组 {#user-accounts-and-groups}

为每位管理员创建单独账户，不要共用一个账户，并为每个账户分配仅含所需策略的自定义组。内置的 `read` 组可以重启路由器并查看敏感配置，因此不适合作为监控账户。使用基于密钥的登录时，导入每位管理员的公钥 SSH key。为用户分配密钥后，该用户的 SSH 密码登录将被禁用。详情请参阅 [用户](../authentication-authorization-accounting/user.md)。

## 保护对设备的访问 {#securing-access-to-the-device}

MikroTik 家用和办公路由器的预配置防火墙会阻止来自 WAN（面向互联网）接口的所有管理访问。**这是有意为之——除非你完全理解其后果，否则不要删除这些规则。**

请先检查防火墙。未使用默认配置安装的路由器（例如 CHR、x86，或使用 Netinstall 安装且无默认配置的设备）完全没有防火墙，其管理服务会在所有接口上监听。运行 `/ip/firewall/filter/print`。列表为空表示没有任何规则过滤 input 流量，此时你需要 [构建 IPv4 防火墙](../firewall-and-quality-of-service/firewall/filter.md#build-an-ipv4-firewall) 中的完整 input 链。

:::danger[不要将管理服务暴露到互联网]
向互联网开放管理接口的网络设备会持续遭到扫描和自动化攻击。将 WinBox、SSH 或其他管理服务直接暴露到互联网可能导致：

- **暴力破解攻击**登录凭据。
- 利用未打补丁的 RouterOS 版本中的**已知漏洞**。
- **设备被完全攻陷** — 攻击者可以拦截流量、重定向 DNS、安装恶意软件，或将路由器用作代理进行进一步攻击。

如果需要远程访问设备，**请使用 VPN**，例如 [WireGuard](../virtual-private-networks/wireguard.md)，以创建加密隧道。这样管理流量将完全不经过公共互联网。
:::

### 从互联网远程访问（高级） {#remote-access-from-the-internet-advanced}

不要将 WinBox、WebFig 或 SSH 开放到互联网。仅暴露一个需认证服务的端口，例如 WireGuard，并通过其隧道管理路由器。WireGuard 只响应拥有已配置密钥的对端，因此开放的 UDP 端口对其他所有来源都保持沉默。密钥和对端配置参见 [RoadWarrior WireGuard tunnel](../virtual-private-networks/wireguard.md#roadwarrior-wireguard-tunnel)。

:::note
本页中的规则仅为示例。它们在 UDP 端口 13231 上开放 WireGuard。请将协议和端口替换为所要暴露服务的协议和端口。
:::

在默认配置的路由器上，来自 LAN 之外的所有流量已被丢弃。在该规则之前添加一条接受规则：

```ros
/ip/firewall/filter
add chain=input action=accept \
    in-interface-list=WAN protocol=udp dst-port=13231 \
    comment="allow WireGuard" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

使用 IPv6 时，请在 `/ipv6/firewall/filter` 中添加相同的规则，并将其放在 input 规则 `defconf: drop everything else not coming from LAN` 之前。IPv4 规则不会过滤 IPv6 流量：

```ros
/ipv6/firewall/filter
add chain=input action=accept \
    in-interface-list=WAN protocol=udp dst-port=13231 \
    comment="allow WireGuard" \
    place-before=[find chain=input comment="defconf: drop everything else not coming from LAN"]
```

没有默认配置的路由器完全没有 input 规则。此时完整链需要包含服务接受规则以及其前后的丢弃规则：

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
    in-interface=ether1 protocol=udp dst-port=13231 \
    comment="allow WireGuard"
add chain=input action=drop \
    in-interface=ether1 \
    comment="block everything else"
```

隧道建立后，通过隧道地址连接 WinBox 或 SSH。管理服务在 WAN 接口上保持关闭。要仅允许通过隧道进行管理，请在 input 链中接受隧道子网：

```ros
/ip/firewall/filter
add chain=input action=accept \
    in-interface=wireguard1 protocol=tcp dst-port=22,8291 \
    comment="management over WireGuard" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

:::warning
如果公网接口为 PPPoE、LTE 或其他接口类型，应相应设置 `in-interface`。如果选择了错误的接口，可能会失去对设备的访问。

在远程连接上更改防火墙规则或服务地址之前，使用 <kbd>Control</kbd>+<kbd>X</kbd> 启用安全模式。如果连接断开，路由器在检测到会话消失后会还原更改。这可能需要约 15 分钟，因此在重置路由器前请等待。参见 [安全模式下安全操作](./configuration-management.md#work-safely-with-safe-mode)。
:::

:::danger[需要额外加固]
如果开放远程访问，**必须**同时：

- 对私钥保密，并为每台设备分配独立的密钥对。
- 移除不再使用的对等方。
- 尽可能将访问限制为特定源地址。
- 将 RouterOS 更新到最新稳定版。
- 监控日志，留意异常的 WireGuard 对等方和登录失败。
:::

还可以通过 **Allowed Address** 属性，将特定用户账户限制为仅允许特定的源地址：

```ros
/user/set [find name=myname] address=192.168.88.0/24
```

该列表接受 IPv4 和 IPv6 前缀。仅含 IPv4 前缀的列表会拒绝所有 IPv6 客户端，因此请添加管理员网络使用的 IPv6 前缀，例如 `address=192.168.88.0/24,2001:db8:88::/64`。

## RouterOS MAC-access

RouterOS 内置了一些功能选项，可提供便捷的网络设备管理访问。IP 防火墙无法阻止它们，因为它们工作在 IP 层之下。在生产网络中禁用 **MAC-Telnet、MAC-WinBox** 和 **MAC-Ping**：

```ros
/tool/mac-server/set allowed-interface-list=none
/tool/mac-server/mac-winbox/set allowed-interface-list=none
/tool/mac-server/ping/set enabled=no
```

若没有默认配置，这些服务会在所有接口上接受连接。采用默认配置的设备会将 MAC Telnet 和 MAC WinBox 限制在 `LAN` 接口列表中。MAC ping 没有接口列表，只有交换机。

## 邻居发现 {#neighbor-discovery}

MikroTik Neighbor Discovery 协议用于发现并识别网络中的其他 MikroTik 路由器。该协议向网段内的每台设备通告路由器身份、MAC 地址和软件版本。要禁用所有接口上的 Neighbor Discovery，请使用以下命令：

```ros
/ip/neighbor/discovery-settings/set discover-interface-list=none
```

若要将发现限制在 LAN 内，请将该列表设置为你的 LAN 接口列表，而不是 `none`。

## 带宽服务器 {#bandwidth-server}

带宽服务器用于测试两台 MikroTik 路由器之间的吞吐量。在生产环境中请将其禁用：

```ros
/tool/bandwidth-server/set enabled=no
```

## DNS 缓存 {#dns-cache}

DNS 缓存将解析后的 DNS 查询结果存储在路由器本地，从而提高性能，缩短客户端设备向远程服务器解析 DNS 请求所需的时间。

当路由器充当网络的 DNS 服务器时（例如家庭和办公室路由器的[默认配置](./configuration-management/default-configurations.md)），请保留 `allow-remote-requests=yes`，以便本地设备可以使用它。默认防火墙会丢弃来自互联网的 DNS 查询。如果使用自定义防火墙规则，也要丢弃这些查询。详情请参阅[将路由器用作网络的 DNS 服务器](../network-management/dns.md#use-the-router-as-the-dns-server-for-your-network)。

如果路由器不需要应答来自其他设备的 DNS 查询（例如网络中的另一台设备负责处理 DNS），请关闭远程请求。此时路由器仅为自己解析名称，即使防火墙规则允许，也无法应答来自互联网的 DNS 查询：

```ros
/ip/dns/set allow-remote-requests=no
```

通过 HTTPS 将路由器自身的查询发送到受信任的上游服务器，使查询在离开路由器时已加密，在通往互联网的路径上无法被读取或篡改：

```ros
/ip/dns/set use-doh-server=https://cloudflare-dns.com/dns-query verify-doh-cert=yes
```

路由器会通过其当前的 `servers` 查询 DoH 服务器名称，因此请在列表中至少保留一个可用的服务器。详情请参阅 [DNS over HTTPS](../network-management/dns.md#dns-over-https)。

## 附加服务 {#additional-services}

SMB 服务器为 `auto`，只要 `/ip/smb/shares` 中存在共享就会启动，因此除非需要提供文件服务，否则请将其关闭：

```ros
/ip/smb/set enabled=no
```

The router registers a MikroTik cloud DNS name only while Back To Home（远程回家） is enabled. Stop it from also setting its clock from the cloud:

```ros
/ip/cloud/set update-time=no
```

TFTP 服务器提供 `/ip/tftp` 中的条目。除非需要，否则请保持列表为空。

某些路由器的默认配置会自动共享磁盘和媒体。如果存在这些菜单，除非需要，否则请将其关闭：

```ros
/disk/settings/set auto-smb-sharing=no auto-media-sharing=no auto-media-interface=none
/ip/media/print
```

## 管理服务端口 {#management-service-ports}

`/ip/service/print` 列出各项服务及其端口。禁用所有不使用的服务，包括明文 Web 和 API 端口：

```ros
/ip/service/disable telnet,ftp,www,api
```

:::warning
`www` 服务是浏览器中的 WebFig。如果使用 WebFig 管理路由器，请先设置 `www-ssl` 或使用 WinBox 连接，然后再禁用 `www`。
:::

如果没有任何内容使用 API，也禁用 `api-ssl`：

```ros
/ip/service/disable api-ssl
```

对于 Web 访问和 API，仅使用 TLS 变体 `www-ssl`（443）和 `api-ssl`（8729）。切勿在它们旁边启用 `www`（80）或 `api`（8728），否则相同的登录信息也会以未加密方式传输。默认情况下，`www-ssl` 禁用，`api-ssl` 启用，且两者都没有证书，因此浏览器无法连接，且连接无法证明路由器身份。创建或导入证书，参见 [启用 HTTPS](../management-tools/webfig.md#enable-https)。使用 `certificate=` 设置它，启用服务，并仅允许 TLS 1.2 及更高版本：

```ros
/ip/service/set www-ssl certificate=mycert tls-version=min-1.2 disabled=no
```

仅在使用 API 时，对 `api-ssl` 执行相同操作：

```ros
/ip/service/set api-ssl certificate=mycert tls-version=min-1.2 disabled=no
```

更改默认 SSH 端口对扫描器几乎没有作用，因为它们会尝试所有端口。防火墙规则才是关键的控制手段。

每项服务也可以限制为仅接受特定源地址，不过更推荐使用（上文的）防火墙规则实施访问控制，因为这样可完全阻止连接到达服务：

```ros
/ip/service/set winbox available-from=192.168.88.0/24
```

`available-from` 接受 IPv4 和 IPv6 前缀。来自其他地址的客户端仍可建立 TCP 连接，随后路由器会将其关闭，因此该端口仍然可见。

## 更安全的 SSH 访问 {#more-secure-ssh-access}

SSH 服务器使用 ed25519 主机密钥，并且默认还提供 128 位、CBC 和 3DES 加密算法、SHA-1 和 MD5 MAC、SHA-1 密钥交换、`none` 加密算法以及 `ssh-rsa` 主机密钥签名。以下命令会移除所有这些算法，仅提供带有 `rsa-sha2-512` 和 `rsa-sha2-256` 签名的 RSA 主机密钥，并将 Diffie-Hellman 组从 1024 位增大到 2048 位：

```ros
/ip/ssh/set strong-crypto=yes
```

不支持更强算法的旧版 SSH 客户端随后将无法连接。对于不依赖客户端的访问控制，请先导入公钥（如[使用公钥登录](../management-tools/ssh.md#log-in-with-a-public-key)所述），然后关闭密码登录：

```ros
/ip/ssh/set password-authentication=no
```

## 路由器接口 {#router-interface}

### 以太网/SFP 接口 {#ethernetsfp-interfaces}

建议禁用路由器上所有未使用的接口，以减少对路由器的未授权访问：

```ros
/interface/print
/interface/set [find name=ether5] disabled=yes
```

将 `ether5` 替换为未使用接口的名称。

### LCD

部分 RouterBOARD 设备配有用于显示系统信息的 LCD 模块。为了保护 LCD，请设置 PIN 码：

```ros
/lcd/pin/set pin-number=3659 hide-pin-number=yes
```

或者，也可以完全禁用 LCD：

```ros
/lcd/set enabled=no
```
