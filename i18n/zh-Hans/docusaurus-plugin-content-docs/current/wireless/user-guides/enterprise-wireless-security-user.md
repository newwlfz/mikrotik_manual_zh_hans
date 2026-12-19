---
sidebar_key: "wireless/user-guides/enterprise-wireless-security-user"
sidebar_position: 1
title: "使用 User Manager 实现企业无线安全"
description: "将 User Manager 用作采用 PEAP 和 EAP-TLS 的独立接入点的 RADIUS 服务器：服务器和客户端的证书、User Manager 组和用户、一个使用 wireless 软件包的接入点和一个使用 wifi-qcom 软件包的接入点，以及客户端设备的注意事项。"
tags:
  - 'user-authentication'
  - 'tls-certificates'
  - 'eap'
source: https://manual.mikrotik.com/docs/wireless/user-guides/enterprise-wireless-security-user
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:11:40.428Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "使用 User Manager 实现企业无线安全"
---

User Manager 使用可扩展认证协议（EAP）对用户进行认证。本指南将 User Manager 配置为独立 MikroTik 接入点的认证服务器，并为用户提供 PEAP 和 EAP-TLS 方法。一个接入点运行 `wireless` 软件包，另一个运行 `wifi-qcom` 软件包。

对于由 CAPsMAN 管理的接入点以及 MAC 地址认证，请参阅 [User Manager 的企业级 Wi-Fi 和 MAC 认证](/docs/wireless/wifi/configuring-enterprise-and-mac-authentication)。该指南还介绍如何在客户端和 User Manager 中检查认证。

本指南使用一台在 `192.168.99.10` 上运行 User Manager 的路由器，以及两个接入点：ap1（`192.168.99.11`）和 ap2（`192.168.99.12`）。

## 安装 User Manager {#install-user-manager}

`user-manager` 软件包位于[下载页面](https://mikrotik.com/download)的“Extra packages”压缩包中。下载与路由器 CPU 架构对应的压缩包，解压后将 `user-manager` 软件包上传到路由器并重启。

## 生成 TLS 证书 {#generate-tls-certificates}

使用安全的 EAP 方法时，客户端设备（申请者）在发送自身凭据之前会先验证认证服务器的身份。为此，认证服务器需要 TLS 证书。

服务器证书必须：

1. 有效，并由客户端设备信任的证书颁发机构签名。
2. 在 Common Name（CN）和 Subject Alt Name 字段中包含完全限定域名。
3. 具有允许 TLS 服务器身份验证的 Extended Key Usage 属性。
4. 有效期不超过 825 天。

使用 EAP-TLS 方法时，客户端设备使用 TLS 证书而非密码。User Manager 接受满足以下条件的客户端证书：

1. 有效，并由 User Manager 路由器信任的证书颁发机构签名。
2. 在 Subject Alt Name（SAN）字段中包含用户名。为保持向后兼容，也可以将其添加到 CN 字段。请参阅 [RFC 5216, section 5.2](https://datatracker.ietf.org/doc/html/rfc5216#section-5.2)。

WPA3 企业级规范还包含一种具有 192 位加密安全性的模式。该模式要求 EAP-TLS 使用满足以下条件的证书：

1. 使用 P-384 椭圆曲线密钥或至少 3072 位的 RSA 密钥。
2. 使用 SHA384 作为摘要（哈希）算法。

为保持本指南简短，所有证书均在 User Manager 路由器上生成。在大型网络中，认证服务器和客户端设备自行生成私钥和证书签名请求，并由证书颁发机构对这些请求进行签名。

在 User Manager 路由器上：

```ros
# Generate a certificate authority
/certificate
add name=radius-ca common-name="RADIUS CA" key-size=secp384r1 \
    digest-algorithm=sha384 days-valid=1825 \
    key-usage=key-cert-sign,crl-sign
sign radius-ca ca-crl-host=radius.example.net
# Generate the server certificate for User Manager
add name=userman-cert common-name=radius.example.net \
    subject-alt-name=DNS:radius.example.net key-size=secp384r1 \
    digest-algorithm=sha384 days-valid=800 key-usage=tls-server
sign userman-cert ca=radius-ca
# Generate a client certificate
add name=mario-client-cert common-name=mario@example.net \
    subject-alt-name=email:mario@example.net key-usage=tls-client \
    days-valid=800 key-size=secp384r1 digest-algorithm=sha384
sign mario-client-cert ca=radius-ca
# Export the CA certificate, and the client certificate with its
# private key, for the client devices
export-certificate radius-ca file-name=radius-ca
# The export includes the private key only with a passphrase
export-certificate mario-client-cert type=pkcs12 \
    export-passphrase="true zebra capacitor ziptie"
```

检查证书。`radius-ca` 带有标志 `A`（颁发机构）和 `T`（受信任），两张已签名证书带有标志 `I`（已签发），且三张证书均带有标志 `K`（私钥）：

```ros
/certificate/print where name~"radius-ca|userman|mario"
```

```text
Flags: K - PRIVATE-KEY; L - CRL; A - AUTHORITY; I - ISSUED; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#       NAME               TRU  COMMON-NAME         SUBJECT-ALT-NAME
2 KLA T radius-ca          all  RADIUS CA
3 K  I  userman-cert       all  radius.example.net  DNS:radius.example.net
4 K  I  mario-client-cert  all  mario@example.net   email:mario@example.net
```

导出会创建文件 `radius-ca.crt` 和 `cert_export_mario-client-cert.p12`。将其复制到客户端设备，例如通过 [Files](/docs/system-information-and-utilities/files)。

## 配置 User Manager {#configure-user-manager}

在 User Manager 路由器上：

```ros
# Enable User Manager with the server certificate
/user-manager
set enabled=yes certificate=userman-cert
# Check the CRL, so that revoked user certificates are not accepted
/certificate/settings
set crl-download=yes crl-use=yes
# Add the access points
/user-manager/router
add name=ap1 address=192.168.99.11 \
    shared-secret="Use a secure password generator for this"
add name=ap2 address=192.168.99.12 \
    shared-secret="Use a secure password generator for this too"
# Limit the authentication methods
/user-manager/user/group
set [find where name=default] outer-auths=eap-tls,eap-peap
add name=certificate-authenticated outer-auths=eap-tls
# Add the users
/user-manager/user
add name=mario@example.net group=certificate-authenticated
add name=normie@example.net group=default \
    password="right mule accumulator nail"
```

`mario@example.net` 使用客户端证书（EAP-TLS）登录，`normie@example.net` 使用密码（PEAP）登录。

:::info
使用 CAPsMAN 时，为 CAP 配置 SSID 以及 `wpa2-eap` 或 `wpa3-eap` 认证类型，如下方接入点所示。此时由 CAPsMAN 而非每个接入点作为 RADIUS 客户端（`/radius`）。
:::

## 配置接入点 {#configure-the-access-points}

### 使用 wireless 软件包的接入点 {#access-point-with-the-wireless-package}

On ap1:

```ros
# Configure the RADIUS client
/radius
add address=192.168.99.10 service=wireless timeout=1s \
    secret="Use a secure password generator for this"
/radius/incoming
set accept=yes
# Add a security profile and use it on the wireless interfaces
/interface/wireless/security-profiles
add name=radius mode=dynamic-keys authentication-types=wpa2-eap
/interface/wireless
set [find] security-profile=radius
```

安全配置文件的默认 `eap-methods` 为 `passthrough`：接入点将 EAP 认证转发到 User Manager。有关其他设置，请参阅[安全配置文件](/docs/wireless/abgn/wireless-interface#security-profiles)。`set [find]` 会将配置文件应用到接入点的每个无线接口；如果其中某些接口必须保留其他配置文件，请改为指定接口名称。`/radius/incoming accept=yes` 允许 User Manager 向接入点发送断开连接和授权更改请求。检查接入点接口是否使用该配置文件：

```ros
/interface/wireless/print proplist=name,ssid,security-profile
```

```text
0  name="wlan1" ssid="Office" security-profile=radius

1  name="wlan2" ssid="Office" security-profile=radius
```

### 使用 wifi-qcom 软件包的接入点 {#access-point-with-the-wifi-qcom-package}

On ap2:

```ros
# Configure the RADIUS client
/radius
add address=192.168.99.10 service=wireless timeout=1s \
    secret="Use a secure password generator for this too"
/radius/incoming
set accept=yes
# Set the authentication types. A security profile can set them too,
# but the interface properties override the profile properties
/interface/wifi
set [find] security.authentication-types=wpa2-eap,wpa3-eap
```

`wifi-qcom` 接入点还可使用 `wpa3-eap-192` 模式，该模式提供 192 位安全性。此时所有客户端设备都需要 GCMP-256 加密算法和 EAP-TLS 认证。

## 客户端设备配置说明 {#notes-on-client-device-configuration}

### Windows

在 Windows 中手动安装 CA 时，请将其放入“受信任的根证书颁发机构”证书存储中。Windows 不会自动将其放入该存储中。

### Android

使用 EAP 身份验证连接到网络时，Android 设备会要求输入“域”。这是 RADIUS 服务器的 TLS 证书中主机名所对应的预期域（本指南中为 `example.net`）。

默认情况下，Android 设备会使用内置的根 CA 列表验证 RADIUS 服务器的证书。要使用自己的 CA，请在 CA 证书菜单中选择它。

### iOS

Apple iOS 似乎不信任手动导入的用于 RADIUS 服务器身份验证的 CA。服务器证书会显示为“不受信任”，除非该 CA 是使用 Apple Configurator 实用工具或经批准的 MDM 工具导入的。
