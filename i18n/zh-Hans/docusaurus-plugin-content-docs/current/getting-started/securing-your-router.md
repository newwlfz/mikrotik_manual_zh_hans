---
sidebar_key: "getting-started/securing-your-router"
sidebar_position: 3
title: "Securing your router"
description: 'This page provides security recommendations for MikroTik RouterOS, including upgrading RouterOS versions, changing default usernames and passwords, securing access with firewall rules and VPNs, disabling unnecessary services like MAC-Telnet and Neighbor Discovery, and managing DNS caching to enhance router security.'
tags:
  - 'firewall'
  - 'vpn'
  - 'security'
source: https://manual.mikrotik.com/docs/getting-started/securing-your-router
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

以下步骤为建议，介绍如何利用已配置的[强防火墙规则](/docs/firewall-and-quality-of-service/firewall/filter)进一步保护设备。

## RouterOS Version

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

为每位管理员创建单独账户，不要共用一个账户，并为每个账户分配仅含所需策略的自定义组。内置的 `read` 组可以重启路由器并查看敏感配置，因此不适合作为监控账户。使用基于密钥的登录时，导入每位管理员的公钥 SSH key。为用户分配密钥后，该用户的 SSH 密码登录将被禁用。详情请参阅 [User](/docs/authentication-authorization-accounting/user)。

## 保护对设备的访问 {#securing-access-to-the-device}

MikroTik 家用和办公路由器的预配置防火墙会阻止来自 WAN（面向互联网）接口的所有管理访问。**这是有意为之——除非你完全理解其后果，否则不要删除这些规则。**

请先检查防火墙。未使用默认配置安装的路由器（例如 CHR、x86，或使用 Netinstall 安装且无默认配置的设备）完全没有防火墙，其管理服务会在所有接口上监听。运行 `/ip/firewall/filter/print`。列表为空表示没有任何规则过滤 input 流量，此时你需要 [构建 IPv4 防火墙](/docs/firewall-and-quality-of-service/firewall/filter#build-an-ipv4-firewall) 中的完整 input 链。

:::danger[不要将管理服务暴露到互联网]
向互联网开放管理接口的网络设备会持续遭到扫描和自动化攻击。将 WinBox、SSH 或其他管理服务直接暴露到互联网可能导致：

- **暴力破解攻击**登录凭据。
- 利用未打补丁的 RouterOS 版本中的**已知漏洞**。
- **设备被完全攻陷** — 攻击者可以拦截流量、重定向 DNS、安装恶意软件，或将路由器用作代理进行进一步攻击。

如果需要远程访问设备，**请使用 VPN**，例如 [WireGuard](/docs/virtual-private-networks/wireguard)，以创建加密隧道。这样管理流量将完全不经过公共互联网。
:::

### 从互联网远程访问（高级） {#remote-access-from-the-internet-advanced}

不要将 WinBox、WebFig 或 SSH 开放到互联网。仅暴露一个需认证服务的端口，例如 WireGuard，并通过其隧道管理路由器。WireGuard 只响应拥有已配置密钥的对端，因此开放的 UDP 端口对其他所有来源都保持沉默。密钥和对端配置参见 [RoadWarrior WireGuard tunnel](/docs/virtual-private-networks/wireguard#roadwarrior-wireguard-tunnel)。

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
如果公网接口是 PPPoE、LTE 或其他接口类型，应相应地设置 `in-interface`。如果选错接口，可能会失去对设备的访问权限。

在通过远程连接更改防火墙规则或服务地址之前，请使用 <kbd>Control</kbd>+<kbd>X</kbd> 启用 Safe Mode。如果连接中断，路由器会还原这些更改。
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

The list takes IPv4 and IPv6 prefixes. A list with only IPv4 prefixes refuses all IPv6 clients, so add the IPv6 prefix your administrator network uses, for example `address=192.168.88.0/24,2001:db8:88::/64`.

## RouterOS MAC-access

RouterOS includes built-in feature options that provide convenient management access to network devices. The IP firewall does not stop them, because they work below IP. Disable **MAC-Telnet, MAC-WinBox,** and **MAC-Ping** in production networks:

```ros
/tool/mac-server/set allowed-interface-list=none
/tool/mac-server/mac-winbox/set allowed-interface-list=none
/tool/mac-server/ping/set enabled=no
```

Without the default configuration, these services accept connections on all interfaces. A device with the default configuration limits MAC Telnet and MAC WinBox to the `LAN` interface list. MAC ping has no interface list, only the switch.

## Neighbor Discovery

The MikroTik Neighbor Discovery protocol is used to discover and identify other MikroTik routers on the network. It advertises the router identity, MAC address and software version to every device on the segment. To disable Neighbor Discovery on all interfaces, use the following command:

```ros
/ip/neighbor/discovery-settings/set discover-interface-list=none
```

To keep discovery on the LAN only, set the list to your LAN interface list instead of `none`.

## Bandwidth server

The bandwidth server is used to test throughput between two MikroTik routers. Disable it in the production environment:

```ros
/tool/bandwidth-server/set enabled=no
```

## DNS Cache

DNS cache improves performance by storing resolved DNS query results locally on the router, reducing the time needed to resolve DNS requests from client devices to remote servers.

When the router is the DNS server for your network, as in the [default configurations](/docs/getting-started/configuration-management/default-configurations) of home and office routers, keep `allow-remote-requests=yes` so that local devices can use it. The default firewall drops DNS queries from the internet. If you use your own firewall rules, drop these queries as well. See [Use the router as the DNS server for your network](/docs/network-management/dns#use-the-router-as-the-dns-server-for-your-network).

If the router does not need to answer DNS queries from other devices—for example, if another device on your network handles DNS—turn off remote requests. The router then resolves names only for itself, and it cannot answer DNS queries from the internet even if a firewall rule lets them through:

```ros
/ip/dns/set allow-remote-requests=no
```

Send the router's own queries to a trusted upstream server over HTTPS, so the queries leave the router encrypted and cannot be read or altered on the path to the internet:

```ros
/ip/dns/set use-doh-server=https://cloudflare-dns.com/dns-query verify-doh-cert=yes
```

The router looks up the DoH server name through its current `servers`, so leave at least one working server in the list. Details are in [DNS over HTTPS](/docs/network-management/dns#dns-over-https).

## Additional Services

The SMB server is `auto` and starts as soon as a share exists in `/ip/smb/shares`, so turn it off unless you serve files:

```ros
/ip/smb/set enabled=no
```

The router registers a MikroTik cloud DNS name only while Back To Home（远程回家） is enabled. Stop it from also setting its clock from the cloud:

```ros
/ip/cloud/set update-time=no
```

The TFTP server serves the entries in `/ip/tftp`. Keep the list empty unless you need it.

The default configuration of some routers shares disks and media automatically. Where these menus exist, turn it off unless you need it:

```ros
/disk/settings/set auto-smb-sharing=no auto-media-sharing=no auto-media-interface=none
/ip/media/print
```

## Management service ports

`/ip/service/print` lists the services and their ports. Disable everything you do not use, including the plain-text web and API ports:

```ros
/ip/service/disable telnet,ftp,www,api
```

For web access and the API, use only the TLS variants `www-ssl` (443) and `api-ssl` (8729). Never enable `www` (80) or `api` (8728) next to them, otherwise the same login also travels unencrypted. The TLS variants are disabled and have no certificate, so browsers cannot connect, and the connection does not prove the router identity. Import a certificate, set it with `certificate=`, enable the service, and allow only TLS 1.2 and later:

```ros
/ip/service/set www-ssl certificate=mycert tls-version=min-1.2 disabled=no
/ip/service/set api-ssl certificate=mycert tls-version=min-1.2 disabled=no
```

Changing the default SSH port offers little against scanners, which try every port. Firewall rules are the control that matters.

Each service can also be restricted to specific source addresses, although enforcing access control with firewall rules (above) is preferred, as it prevents the connection from reaching the service at all:

```ros
/ip/service/set winbox available-from=192.168.88.0/24
```

`available-from` accepts IPv4 and IPv6 prefixes. A client from another address can still open the TCP connection and the router closes it, so the port stays visible.

## More Secure SSH Access

The SSH server uses an ed25519 host key and, by default, also offers 128-bit, CBC and 3DES ciphers, the SHA-1 and MD5 MACs, SHA-1 key exchanges, the `none` cipher and the `ssh-rsa` host key signature. The following command removes all of them, offers RSA host keys only with the `rsa-sha2-512` and `rsa-sha2-256` signatures, and grows the Diffie-Hellman group from 1024 to 2048 bits:

```ros
/ip/ssh/set strong-crypto=yes
```

Older SSH clients that do not offer the stronger algorithms then fail to connect. For access control that does not depend on the client, import your public key first, as described in [Log in with a public key](/docs/management-tools/ssh#log-in-with-a-public-key), and then turn off password logins:

```ros
/ip/ssh/set password-authentication=no
```

## Router interface

### Ethernet/SFP interfaces

It is good practice to disable all unused interfaces on your router to decrease unauthorized access to your router:

```ros
/interface/print
/interface/set [find name=ether5] disabled=yes
```

Replace `ether5` with the name of the unused interface.

### LCD

Some RouterBOARD devices include an LCD module for displaying system information. To secure the LCD, set a PIN code:

```ros
/lcd/pin/set pin-number=3659 hide-pin-number=yes
```

Alternatively, you can disable the LCD entirely:

```ros
/lcd/set enabled=no
```
