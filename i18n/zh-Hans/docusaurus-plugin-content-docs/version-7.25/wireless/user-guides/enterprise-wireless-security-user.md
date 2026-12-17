---
title: "使用 User Manager v5 的企业无线安全"
description: "本指南介绍如何将 MikroTik RouterOS User Manager v5 配置为企业无线网络的认证服务器，内容涵盖安装、为 PEAP 和 EAP-TLS 等安全 EAP 方法生成 TLS 证书，以及通过基于证书的认证设置接入点。"
tags:
  - 'user-authentication'
  - 'tls-certificates'
  - 'eap'
source: https://manual.mikrotik.com/docs/7.25/wireless/user-guides/enterprise-wireless-security-user
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "使用 User Manager v5 的企业无线安全"
translated_at: "2026-12-17T10:51:50.529Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

User Manager 版本 5（适用于 RouterOS v7）支持通过可扩展认证协议（EAP）进行用户认证。

本指南说明将 User Manager v5 配置为 MikroTik 无线接入点的认证服务器所需的步骤，并向用户提供 PEAP 和 EAP-TLS 认证方法。

本指南假设有一台运行 User Manager 的独立设备，网络地址为 10.0.0.10，并有 2 个接入点：一个位于 10.0.0.11，另一个位于 10.0.0.12。

## 安装 User Manager {#installing-user-manager}

User Manager v5 可在 [RouterOS v7 最新版本](https://mikrotik.com/download) 的“Extra packages”压缩包中找到。

下载适用于相应 CPU 架构的压缩包，解压后将 User Manager 软件包上传到路由器并重启路由器。

## 生成 TLS 证书 {#generating-tls-certificates}

使用安全的 EAP 方法时，客户端设备（请求方）会在向认证服务器发送自身凭据之前验证认证服务器的身份。  
为此，认证服务器需要 TLS 证书。

该证书应：

1. 有效，并由客户端设备信任的证书颁发机构签名。
2. 在 Common Name (CN) 和 Subject Alt Name 字段中包含完全限定域名。
3. 具有 Extended Key Usage 属性，表明其已获授权用于认证 TLS 服务器。
4. Validity period 不得超过 825 天。

EAP-TLS 方法要求客户端设备具有 TLS 证书（而不是密码）。

要被 User Manager 视为有效，客户端证书必须：

1. 由运行 User Manager 的设备所信任的权威机构签发，并且证书有效。
2. 在 Subject Alt Name (SAN) 字段中包含用户名。为保持向后兼容，也可以将其添加到 CN 字段中。详情请参阅：[https://datatracker.ietf.org/doc/html/rfc5216#section-5.2](https://datatracker.ietf.org/doc/html/rfc5216#section-5.2)

最后，WPA3 企业级规范还包含一种额外的安全模式，可提供 192 位加密安全性。

该模式要求使用 EAP-TLS，且证书需满足以下条件：

1. 使用 P-384 椭圆曲线密钥，或长度至少为 3072 位的 RSA 密钥。
2. 使用 SHA384 作为摘要（哈希）算法。

为简洁起见（同时也为了展示 RouterOS 的更多功能），本指南将演示如何在运行 User Manager 的设备上生成所有证书；但在大型企业环境中，认证服务器和客户端设备会各自在本地生成私钥和证书签名请求，然后将 CSR 上传到证书颁发机构进行签名。

**在运行 User Manager 的设备上执行的命令：**

```ros
# Generating a Certificate Authority
/certificate
add name=radius-ca common-name="RADIUS CA" key-size=secp384r1 digest-algorithm=sha384 days-valid=1825 key-usage=key-cert-sign,crl-sign
sign radius-ca ca-crl-host=radius.mikrotik.test
# Generating a server certificate for User Manager
add name=userman-cert common-name=radius.mikrotik.test subject-alt-name=DNS:radius.mikrotik.test key-size=secp384r1 digest-algorithm=sha384 days-valid=800 key-usage=tls-server
sign userman-cert ca=radius-ca
# Generating a client certificate
add name=maija-client-cert common-name=maija@mikrotik.test subject-alt-name=email:maija@mikrotik.test key-usage=tls-client days-valid=800 key-size=secp384r1 digest-algorithm=sha384
sign maija-client-cert ca=radius-ca
# Exporting the public key of the CA as well as the generated client private key and certificate for distribution to client devices
export-certificate radius-ca file-name=radius-ca
# A passphrase is needed for the export to include the private key
export-certificate maija-client-cert type=pkcs12 export-passphrase="true zebra capacitor ziptie"
```

## 配置 User Manager {#configuring-user-manager}

**在运行 User Manager 的设备上执行的命令：**

```ros
# Enabling User Manager and specifying, which certificate to use
/user-manager
set enabled=yes certificate=userman-cert
# Enabling CRL checking to avoid accepting revoked user certificates
/certificate/settings
set crl-download=yes crl-use=yes
# Adding access points
/user-manager/router
add name=ap1 address=10.0.0.11 shared-secret="Use a secure password generator for this"
add name=ap2 address=10.0.0.12 shared-secret="Use a secure password generator for this too"
# Limiting allowed authentication methods
/user-manager/user/group
set [find where name=default] outer-auths=eap-tls,eap-peap
add name=certificate-authenticated outer-auths=eap-tls
# Adding users
/user-manager/user
add name=maija@mikrotik.test group=certificate-authenticated
add name=paija@mikrotik.test group=default password="right mule accumulator nail"
```

:::info
使用 CAPsMAN 控制器配置 AP 时，可以按下方所示的完全相同配置来预配 CAP。只需为 CAP 预配 SSID + wpa2-eap/wpa3-eap 认证类型。  
使用 CAPsMAN 时，应由 CAPsMAN 作为 `/radius` 客户端（而不是下方独立设置示例中所示的 AP）。
:::

## 配置接入点 {#configuring-access-points}

### 运行常规 wireless 软件包的 AP {#ap-running-regular-wireless-package}

**在 ap1 上执行的命令：**

```ros
# Configuring radius client
/radius
add address=10.0.0.10 secret="Use a secure password generator for this" service=wireless timeout=1s
/radius/incoming
set accept=yes
# Adding a security profile and applying it to wireless interfaces
/interface/wireless/security-profile
add name=radius mode=dynamic-keys authentication-types=wpa2-eap
/interface/wireless
set [find] security-profile=radius
```

### 运行 wifi-qcom 软件包的 AP {#ap-running-wifi-qcom-package}

**在 ap2 上执行的命令：**

```ros
# Configuring radius client
/radius
add address=10.0.0.10 secret="Use a secure password generator for this too" service=wireless timeout=1s
/radius/incoming
set accept=yes
# Configuring enabled authentication types. Can also be done via a security profile, but note that interface properties, if specified, override profile properties
/interface/wifi/set [find] security.authentication-types=wpa2-eap,wpa3-eap
```

wifi-qcom AP 也可以配置为使用安全性更高的 wpa3-eap-192 模式，但请注意，这要求所有客户端设备都支持 GCMP-256 加密算法并使用 EAP-TLS 认证。

## 客户端设备配置说明 {#notes-on-client-device-configuration}

### Windows

在 Windows 中手动安装 CA 时，务必将其显式放入 'Trusted Root Certification Authorities' 证书存储区。它不会自动放入该存储区。

### Android

使用 EAP 认证连接网络时，Android 设备会要求用户指定 'domain'。该字段指的是 RADIUS 服务器 TLS 证书中所含主机名的预期域（在本示例中为 'mikrotik.test'）。

默认情况下，Android 设备使用内置的根 CA 列表验证 RADIUS 服务器的证书。使用自有 CA 时，需在相应的下拉菜单中选择该 CA。

### iOS

Apple iOS 似乎并不会真正信任手动导入的 CA 来认证 RADIUS 服务器。除非该 CA 是通过 Apple 专有的 'Configurator' 工具或经批准的第三方 MDM 工具导入的，否则服务器证书会被标记为 'Not Trusted'。
