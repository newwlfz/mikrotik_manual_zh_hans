---
sidebar_key: "virtual-private-networks/ipsec/road-warrior-ikev2-certificates"
sidebar_position: 2
title: "使用证书的 Road warrior"
description: "使用证书在 RouterOS 中部署 IKEv2 road warrior 服务器：创建证书、配置服务器、通过 mode config 为客户端分配地址和路由，并连接 RouterOS、Windows、macOS、iOS、Android 和 Linux 客户端。"
tags:
  - 'ipsec'
  - 'ikev2'
  - 'certificates'
source: https://manual.mikrotik.com/docs/virtual-private-networks/ipsec/road-warrior-ikev2-certificates
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "使用证书的 Road warrior"
---

移动办公用户（road warrior）是指笔记本电脑、手机或小型路由器等远程设备，可以从互联网上的任何位置连接到办公室。本页介绍如何设置使用证书对客户端进行身份验证的 RouterOS IKEv2 服务器，以及如何设置 RouterOS 和其他系统的客户端。

在示例中，办公室路由器的公网地址为 203.0.113.1，其后方的网络为 10.1.202.0/24。客户端从 192.168.77.0/24 获取地址：

```mermaid
graph LR
    c1["<b>Laptop or phone</b><br />address from 192.168.77.0/24"] ---|"IKEv2 over the internet"| s["<b>Office router</b><br />public 203.0.113.1"]
    c2["<b>RouterOS client</b><br />address from 192.168.77.0/24"] ---|"IKEv2 over the internet"| s
    s --- lan["Office network<br />10.1.202.0/24"]
```

如果希望用户使用用户名和密码登录，而不是为每台设备使用证书，请参阅[使用 EAP 和 User Manager 的移动办公用户](/docs/virtual-private-networks/ipsec/road-warrior-ikev2-eap)。

## Server

### 证书 {#certificates}

服务器需要证书，每个客户端也需要证书。本例在路由器上使用其自带的证书颁发机构（CA）生成证书；也可以使用独立的 CA。[证书](/docs/authentication-authorization-accounting/certificates) 中介绍了相关命令。

服务器证书必须满足以下条件，否则部分客户端无法连接：

- 通用名称为服务器的 IP 地址或 DNS 名称。
- 主体备用名称（SAN）中包含服务器的 IP 地址或 DNS 名称。
- 密钥用途包含 `tls-server`。客户端证书包含 `tls-client`。

```ros
/certificate
add name=ca common-name=ca key-usage=key-cert-sign,crl-sign
sign ca ca-crl-host=203.0.113.1
add name=server1 common-name=203.0.113.1 \
    subject-alt-name=IP:203.0.113.1 key-usage=tls-server
sign server1 ca=ca
add name=rw-client1 common-name=rw-client1 key-usage=tls-client
sign rw-client1 ca=ca
```

### IPsec 配置 {#ipsec-configuration}

添加配置文件和提议。`pfs-group=none` 可避免与其他厂商客户端之间的兼容问题：

```ros
/ip/ipsec/profile/add name=ike2
/ip/ipsec/proposal/add name=ike2 pfs-group=none
```

为客户端地址添加地址池和 Mode Config，使每个客户端从中获取一个地址：

```ros
/ip/pool/add name=ike2-pool ranges=192.168.77.2-192.168.77.254
/ip/ipsec/mode-config/add name=ike2-conf address-pool=ike2-pool \
    address-prefix-length=32
```

添加策略组和策略模板。该模板将动态策略限制为客户端地址：

```ros
/ip/ipsec/policy/group/add name=ike2-policies
/ip/ipsec/policy/add template=yes group=ike2-policies \
    proposal=ike2 src-address=0.0.0.0/0 dst-address=192.168.77.0/24
```

添加一个监听所有 IKEv2 连接的对等体，以及一个接受所有持有 CA 签发证书的客户端的身份：

```ros
/ip/ipsec/peer/add name=ike2 exchange-mode=ike2 passive=yes \
    profile=ike2
/ip/ipsec/identity/add peer=ike2 auth-method=digital-signature \
    certificate=server1 generate-policy=port-strict \
    mode-config=ike2-conf policy-template-group=ike2-policies
```

在防火墙中，接受来自互联网的 IKE 和 ESP：规则请参阅 [IPsec 的防火墙和路由](/docs/virtual-private-networks/ipsec/firewall-and-routing)。

当客户端连接时，服务器会显示该客户端的证书名称及其获取的地址：

```ros
[admin@Office1] > /ip/ipsec/active-peers/print
Flags: R - RESPONDER
Columns: ID, STATE, UPTIME, PH2-TOTAL, REMOTE-ADDRESS, DYNAMIC-ADDRESS
#   ID             STATE        UPTIME  P  REMOTE-ADDRESS  DYNAMIC-ADDRESS
0 R CN=rw-client1  established  2m16s   1  203.0.113.2     192.168.77.254 
```

### 为单个客户端设置不同参数 {#different-settings-for-one-client}

一个身份可以匹配一个客户端，并为其提供其他设置。此示例为证书为 `rw-client1` 的客户端分配固定地址，并授予其对一个网络的访问权限。为该地址添加模式配置和策略模板：

```ros
/ip/ipsec/mode-config/add name=usr-a address=192.168.66.2 \
    address-prefix-length=32 split-include=10.1.202.0/24 \
    system-dns=no
/ip/ipsec/policy/add template=yes group=ike2-policies \
    proposal=ike2 src-address=0.0.0.0/0 dst-address=192.168.66.0/24
```

添加与证书匹配的身份：

```ros
/ip/ipsec/identity/add peer=ike2 auth-method=digital-signature \
    certificate=server1 generate-policy=port-strict \
    match-by=certificate remote-certificate=rw-client1 \
    mode-config=usr-a policy-template-group=ike2-policies
```

:::warning
如果客户端发送的 ID（ID\_i）与其证书不匹配，服务器将找不到对应的身份。请参阅 [identity 参考](/docs/cli-reference/ip/ipsec/identity)中的 `remote-id`。
:::

### 拆分隧道和 DNS {#split-tunnel-and-dns}

默认情况下，客户端通过隧道发送其全部流量。使用拆分隧道时，客户端仅通过隧道发送发往办公网络的流量，其余流量直接发送到互联网。在 mode config 的 `split-include` 中设置办公网络：

```ros
/ip/ipsec/mode-config/set [find name=ike2-conf] \
    split-include=10.1.202.0/24
```

服务器还会向客户端发送 DNS 服务器。使用 `system-dns=yes`（默认值）时，这些是路由器的 DNS 服务器。要发送其他 DNS 服务器：

```ros
/ip/ipsec/mode-config/set [find name=ike2-conf] system-dns=no \
    static-dns=10.1.202.1
```

拆分隧道并非安全措施：客户端在 phase 2 中仍可请求其他网络。不要将策略模板缩小为拆分出的网络，因为这会破坏某些厂商客户端的正常使用。请使用防火墙限制访问：

```ros
/ip/firewall/filter/add chain=forward action=drop \
    src-address=192.168.77.0/24 dst-address=!10.1.202.0/24 \
    place-before=[find comment="defconf: accept in ipsec policy"]
```

该规则必须位于默认配置中接受来自 IPsec 策略的全部流量的规则之前，否则它永远不会匹配。对于拥有自己地址的客户端（例如单个客户端示例中的 192.168.66.2），添加一条使用该地址的同类规则。若要仅允许一台服务器，请在 `dst-address` 中使用其地址，例如 `dst-address=!10.1.202.10`。

### 导出客户端证书 {#export-the-client-certificates}

大多数客户端使用 PKCS12 文件，该文件包含证书及其私钥：

```ros
/certificate/export-certificate rw-client1 type=pkcs12 \
    export-passphrase=Example-p12-pass-1 file-name=rw-client1
```

文件 `rw-client1.p12` 现在位于路由器的 [files](/docs/system-information-and-utilities/files) 中。PKCS12 文件还包含 CA 证书，但某些系统不会从中安装它。请为这些系统单独导出 CA 证书：

```ros
/certificate/export-certificate ca file-name=ca
```

对于不接受 PKCS12 的软件，请以 PEM 格式导出客户端证书。这会写入一个 `.crt` 文件和一个 `.key` 文件：

```ros
/certificate/export-certificate rw-client1 \
    export-passphrase=Example-p12-pass-1 file-name=rw-client1
```

以安全的方式将文件发送给客户端：这些文件包含客户端的私钥。

### 客户端的已知限制 {#known-limits-of-clients}

- Windows 会忽略 `split-include` 的网络，并请求到 0.0.0.0/0 的策略。建立 SA 后，Windows 会请求 DHCP 选项 249，RouterOS 则使用 `split-include` 中的网络进行应答。
- macOS 和 iOS 仅接受第一个 `split-include` 网络。
- 仅当 `split-include` 为 0.0.0.0/0 时，macOS 和 iOS 才会使用 `system-dns` 和 `static-dns` 中的 DNS 服务器。
- 某些客户端可以在阶段 2 中使用另一个 PFS 组。在提议中使用 `pfs-group=none` 以避免出现问题。

## RouterOS 客户端 {#routeros-client}

将 PKCS12 文件复制到客户端路由器并导入：

```ros
/certificate/import file-name=rw-client1.p12 name=rw-client1 \
    passphrase=Example-p12-pass-1
```

导入操作会添加两个同名证书：客户端证书（标志 `K`，其中包含私钥）和 CA 证书。为 CA 指定另一个名称，否则身份可能会选错，连接会失败，并在日志中显示 `can't get private key`：

```ros
/certificate/set [find common-name=ca] name=ca
```

为此连接添加独立的配置文件、提议、策略组和模板，使其不依赖路由器的其他 IPsec 配置：

```ros
/ip/ipsec/profile/add name=ike2-rw
/ip/ipsec/proposal/add name=ike2-rw pfs-group=none
/ip/ipsec/policy/group/add name=ike2-rw
/ip/ipsec/policy/add template=yes group=ike2-rw proposal=ike2-rw
```

添加 mode config，向服务器请求设置、peer 和 identity：

```ros
/ip/ipsec/mode-config/add name=ike2-rw responder=no
/ip/ipsec/peer/add name=office address=203.0.113.1/32 \
    exchange-mode=ike2 profile=ike2-rw
/ip/ipsec/identity/add peer=office auth-method=digital-signature \
    certificate=rw-client1 generate-policy=port-strict \
    mode-config=ike2-rw policy-template-group=ike2-rw
```

当 peer 处于 `established` 状态时，客户端即已连接：

```ros
[admin@Office2] > /ip/ipsec/active-peers/print
Columns: ID, STATE, UPTIME, PH2-TOTAL, REMOTE-ADDRESS
# ID           STATE        UPTIME  PH2-TOTAL  REMOTE-ADDRESS
0 203.0.113.1  established  2m16s           1  203.0.113.1   
```

客户端获得来自服务器的地址，以及从该地址到服务器发送的每个网络的动态策略：

```ros
[admin@Office2] > /ip/ipsec/policy/print detail
Flags: T - TEMPLATE; D - DYNAMIC, A - ACTIVE; * - DEFAULT
0  T * group=default src-address=::/0 dst-address=::/0 protocol=all
       proposal=default template=yes
 
1  T   group=ike2-rw src-address=::/0 dst-address=::/0 protocol=all
       proposal=ike2-rw template=yes
 
2   D  peer=office tunnel=yes group=ike2-rw src-address=192.168.77.254/32
       src-port=any dst-address=10.1.202.0/24 dst-port=any protocol=all
       action=encrypt level=unique ipsec-protocols=esp
       sa-src-address=203.0.113.2 sa-dst-address=203.0.113.1 proposal=ike2-rw
       ph2-count=1 ph2-state=established
```

### 让客户端后方的网络使用隧道 {#let-the-network-behind-the-client-use-the-tunnel}

动态策略仅匹配来自服务器所分配地址（本例中为 192.168.77.254）的数据包。客户端路由器后方网络中的设备使用其他地址，因此其数据包不会匹配。服务器分配的地址可能发生变化，所以静态 source NAT 规则无法解决问题。

```mermaid
graph LR
    lan2["Branch network<br />10.1.101.0/24"] --- c["<b>Office2 (client)</b><br />public 203.0.113.2<br />192.168.77.254 from the server<br />source NAT 10.1.101.0/24 to 192.168.77.254"]
    c ---|"IPsec tunnel"| s["<b>Office1 (server)</b><br />public 203.0.113.1"]
    s --- lan1["Office network<br />10.1.202.0/24"]
```

RouterOS 可以动态添加 source NAT 规则。将本地网络加入地址列表，并在 mode config 中指定该列表的名称：

```ros
/ip/firewall/address-list/add address=10.1.101.0/24 list=local
/ip/ipsec/mode-config/set [find name=ike2-rw] src-address-list=local
```

重新建立隧道时，动态规则会将来自该列表的数据包的源地址改为服务器分配的地址，并应用于隧道的每个网络：

```ros
[admin@Office2] > /ip/firewall/nat/print
Flags: D - DYNAMIC
0 D ;;; ipsec mode-config
    chain=srcnat action=src-nat to-addresses=192.168.77.254
    dst-address=10.1.202.0/24 src-address-list=local dst-address-list=!local
 
1   chain=srcnat action=masquerade out-interface=ether2
```

:::warning
服务器分配的地址不得位于客户端的本地网络内。
:::

## Windows 客户端 {#windows-client}

在 Windows 计算机上打开 PKCS12 文件，按步骤安装证书。选择 **Local Machine** 存储区。

![The Windows certificate import wizard with the Local Machine store selected](/img/7f0720a59f02c365.webp)

在 **Network and Internet** 设置中，打开 **VPN** 并添加连接：为其命名、填写服务器地址，并将 VPN 类型选择为 **IKEv2**。然后在 **Network and Sharing Center** 中打开该连接的属性，在 **Security** 选项卡中选择 **Use machine certificates**。

![The Security tab of the VPN connection with Use machine certificates selected](/img/d60e9d2292526217.webp)

Windows 10 与以下 Phase 1（profiles）和 Phase 2（proposals）提议集兼容：

| Phase 1 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | DH Group |
| SHA1 | 3DES | modp1024 |
| SHA256 | 3DES | modp1024 |
| SHA1 | AES-128-CBC | modp1024 |
| SHA256 | AES-128-CBC | modp1024 |
| SHA1 | AES-192-CBC | modp1024 |
| SHA256 | AES-192-CBC | modp1024 |
| SHA1 | AES-256-CBC | modp1024 |
| SHA256 | AES-256-CBC | modp1024 |
| SHA1 | AES-128-GCM | modp1024 |
| SHA256 | AES-128-GCM | modp1024 |
| SHA1 | AES-256-GCM | modp1024 |
| SHA256 | AES-256-GCM | modp1024 |

| 阶段 2 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | PFS Group |
| SHA1 | AES-256-CBC | none |
| SHA1 | AES-128-CBC | none |
| SHA1 | 3DES | none |
| SHA1 | DES | none |
| SHA1 | none | none |

## macOS client

在 Mac 上打开 PKCS12 文件，并将证书安装到 **System** 钥匙串中。CA 证书是自签名的，因此需要手动将其标记为可信：在“钥匙串访问”应用程序中，在 **System** 下找到该证书，并将其设置为 **Always Trust**。

![The CA certificate in Keychain Access set to Always Trust](/img/ae8f9610163925e0.webp)

在 **System Preferences** 中打开 **Network**，然后使用 **+** 按钮添加配置：接口 **VPN**，VPN 类型 **IKEv2**。**Remote ID** 必须为服务器证书的通用名称或主题备用名称。**Local ID** 可以留空。在 **Authentication Settings** 中选择 **None**，并选择客户端证书。

![The macOS VPN settings with the server address, the remote ID and the client certificate](/img/98ab138f5ea6d75a.webp)

macOS 兼容以下 Phase 1（profiles）和 Phase 2（proposals）提案集：

| Phase 1 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | DH Group |
| SHA256 | AES-256-CBC | modp2048 |
| SHA256 | AES-256-CBC | ecp256 |
| SHA256 | AES-256-CBC | modp1536 |
| SHA1 | AES-128-CBC | modp1024 |
| SHA1 | 3DES | modp1024 |

| 阶段 2 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | PFS Group |
| SHA256 | AES-256-CBC | none |
| SHA1 | AES-128-CBC | none |
| SHA1 | 3DES | none |

## iOS client

iOS 无法从 PKCS12 文件安装 CA 证书，因此需要将 CA 证书以单独的 PEM 文件发送到设备。在设备上打开这两个文件并安装证书。然后在 **Settings**、**General**、**About**、**Certificate Trust Settings** 中将 CA 证书标记为受信任。在 **Settings**、**General**、**Profiles** 中检查两个证书是否均显示为已验证。

![The installed certificates on iOS shown as verified](/img/b5ea33be6cc87db1.webp)

在 **Settings**、**General**、**VPN** 中添加配置。**Remote ID** 必须是服务器证书的通用名称或主题备用名称。**Local ID** 可以留空。

![The iOS VPN configuration with the server, the remote ID and the certificate](/img/a0ba071bd82f918b.webp)

iOS 兼容以下 Phase 1（配置文件）和 Phase 2（提案）提案集：

| Phase 1 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | DH Group |
| SHA256 | AES-256-CBC | modp2048 |
| SHA256 | AES-256-CBC | ecp256 |
| SHA256 | AES-256-CBC | modp1536 |
| SHA1 | AES-128-CBC | modp1024 |
| SHA1 | 3DES | modp1024 |

| 阶段 2 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | PFS Group |
| SHA256 | AES-256-CBC | none |
| SHA1 | AES-128-CBC | none |
| SHA1 | 3DES | none |

:::warning
通过 Wi-Fi 连接到 VPN 的 iOS 设备可能会进入休眠并与网络断开连接。
:::

## Android 客户端（strongSwan） {#android-client-strongswan}

使用 Google Play 商店中的 strongSwan 应用。将 PKCS12 文件复制到设备。在 strongSwan 中添加 VPN 配置文件，输入服务器地址，并将 VPN 类型选择为 **IKEv2 Certificate**。对于用户证书，点击 **Install** 并选择 PKCS12 文件。保存配置文件，然后点击它以连接。

![The strongSwan VPN profile on Android with the server address and the certificate](/img/f1154362a91b750c.webp)

勾选“Show advanced settings”复选框，即可在 strongSwan 中指定自定义加密设置。StrongSwan 默认兼容以下 Phase 1（profiles）和 Phase 2（proposals）提议集：

| Phase 1 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | DH Group |
| SHA\* | AES-\*-CBC | modp2048 |
| SHA\* | AES-\*-CBC | ecp256 |
| SHA\* | AES-\*-CBC | ecp384 |
| SHA\* | AES-\*-CBC | ecp521 |
| SHA\* | AES-\*-CBC | modp3072 |
| SHA\* | AES-\*-CBC | modp4096 |
| SHA\* | AES-\*-CBC | modp6144 |
| SHA\* | AES-\*-CBC | modp8192 |
| SHA\* | AES-\*-GCM | modp2048 |
| SHA\* | AES-\*-GCM | ecp256 |
| SHA\* | AES-\*-GCM | ecp384 |
| SHA\* | AES-\*-GCM | ecp521 |
| SHA\* | AES-\*-GCM | modp3072 |
| SHA\* | AES-\*-GCM | modp4096 |
| SHA\* | AES-\*-GCM | modp6144 |
| SHA\* | AES-\*-GCM | modp8192 |

| Phase 2 |  |  |
| :-- | :-- | :-- |
| Hash Algorithm | Encryption Algorithm | PFS Group |
| none | AES-256-GCM | none |
| none | AES-128-GCM | none |
| SHA256 | AES-256-CBC | none |
| SHA512 | AES-256-CBC | none |
| SHA1 | AES-256-CBC | none |
| SHA256 | AES-192-CBC | none |
| SHA512 | AES-192-CBC | none |
| SHA1 | AES-192-CBC | none |
| SHA256 | AES-128-CBC | none |
| SHA512 | AES-128-CBC | none |
| SHA1 | AES-128-CBC | none |

## Linux 客户端（strongSwan） {#linux-client-strongswan}

将 PKCS12 文件复制到目录 `/etc/ipsec.d/private`。

将该文件的密码短语添加到 `/etc/ipsec.secrets`。在此行中，`strongSwan_client.p12` 为文件名：

```bash
: P12 strongSwan_client.p12 "Example-p12-pass-1"
```

向 `/etc/ipsec.conf` 添加一个连接：

```bash
conn "ikev2"
keyexchange=ikev2
ike=aes128-sha1-modp2048
esp=aes128-sha1
leftsourceip=%modeconfig
leftcert=strongSwan_client.p12
leftfirewall=yes
right=203.0.113.1
rightid="CN=203.0.113.1"
rightsubnet=0.0.0.0/0
auto=add
```

重启 IPsec 服务并启动该连接：

```bash
ipsec restart
ipsec up ikev2
```

RouterOS 不支持 IKEv2 重新认证（RFC 4478）。如果 strongSwan 显示 `initiator did not reauthenticate as requested`，请在 strongSwan 中禁用重新认证。

## 阅读更多 {#read-more}

- [IPsec](/docs/virtual-private-networks/ipsec)：IKE 的工作原理、菜单和算法
- [使用 EAP 和 User Manager 的 Road warrior](/docs/virtual-private-networks/ipsec/road-warrior-ikev2-eap)
- [证书](/docs/authentication-authorization-accounting/certificates)
- [故障排查](/docs/virtual-private-networks/ipsec/troubleshooting)
