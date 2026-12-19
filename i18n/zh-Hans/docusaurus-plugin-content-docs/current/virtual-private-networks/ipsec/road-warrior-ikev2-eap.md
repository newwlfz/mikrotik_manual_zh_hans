---
sidebar_key: "virtual-private-networks/ipsec/road-warrior-ikev2-eap"
sidebar_position: 3
title: "使用 EAP 和 User Manager 的移动办公（Road warrior）"
description: "RouterOS 中的 IKEv2 road warrior 服务器，采用 EAP-MSCHAPv2：用户使用用户名和密码登录，密码由 User Manager 或其他 RADIUS 服务器校验；服务器使用 Let''s Encrypt 证书，并配置静态地址和计费。"
tags:
  - 'ipsec'
  - 'ikev2'
  - 'eap'
source: https://manual.mikrotik.com/docs/virtual-private-networks/ipsec/road-warrior-ikev2-eap
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:11:35.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "使用 EAP 和 User Manager 的移动办公（Road warrior）"
---

使用 EAP 时，IKEv2 服务器的用户通过用户名和密码登录。路由器将身份验证交给 RADIUS 服务器处理。本页使用同一台路由器上的 [User Manager](/docs/authentication-authorization-accounting/user-manager)，即 RouterOS 的 RADIUS 服务器。用户无需在计算机和手机上安装客户端证书，其内置的 IKEv2 客户端即可工作。

```mermaid
graph LR
    c["<b>Laptop or phone</b><br />user1, built-in IKEv2 client<br />address from 192.168.77.0/24"] ---|"IKEv2 with EAP over the internet"| s["<b>Office router</b><br />DNS name, Let's Encrypt certificate<br />User Manager on the same router"]
    s --- net["Office network and the internet"]
```

## 准备工作 {#what-you-need}

1. 路由器公网地址的 DNS 名称。[IP Cloud](/docs/network-management/cloud) 可提供该名称。
2. 路由器的 TCP 端口 80 可从互联网访问，用于证书。如果路由器位于 NAT 之后，请转发该端口。
3. 路由器上的 `user-manager` 包。

## 获取证书 {#get-a-certificate}

EAP-MSCHAPv2 需要 TLS 握手，因此服务器需要客户端能够检查的证书。大多数系统无需在客户端进行任何设置即可检查 Let's Encrypt 证书。使用 [`/certificate/add-acme`](/docs/cli-reference/certificate/add-acme) 为路由器的 DNS 名称获取证书：[证书](/docs/authentication-authorization-accounting/certificates) 介绍了该命令。证书颁发机构通过路由器的 TCP 端口 80 检查该名称，因此在证书签发和续订期间，该端口必须对互联网开放，并且该端口是 `www` 服务的端口：不要在该端口上向互联网开放管理访问。

随后，证书会存在于证书存储中：

```ros
/certificate/print detail where name~"letsencrypt"
```

## 配置 User Manager {#set-up-user-manager}

让路由器自身向 User Manager 发送 RADIUS 请求，使用证书启用 User Manager，并添加用户。请使用路由器上的证书名称：

```ros
/user-manager/router/add name=local address=127.0.0.1 \
    shared-secret=Radius-Secret-2
/user-manager/set enabled=yes \
    certificate="letsencrypt_2021-04-09T07:10:55Z"
/user-manager/user/add name=user1 password=Example-pass-1
```

使用相同的共享密钥添加用于 IPsec 的 RADIUS 客户端：

```ros
/radius/add address=127.0.0.1 secret=Radius-Secret-2 service=ipsec
```

## 配置 IKEv2 服务器 {#set-up-the-ikev2-server}

配置文件、提议、池、模式配置、策略模板和对等体与使用证书时相同：

```ros
/ip/ipsec/profile/add name=ike2
/ip/ipsec/proposal/add name=ike2 pfs-group=none
/ip/pool/add name=ike2-pool ranges=192.168.77.2-192.168.77.254
/ip/ipsec/mode-config/add name=ike2-conf address-pool=ike2-pool \
    address-prefix-length=32
/ip/ipsec/policy/group/add name=ike2-policies
/ip/ipsec/policy/add template=yes group=ike2-policies \
    proposal=ike2 src-address=0.0.0.0/0 dst-address=192.168.77.0/24
/ip/ipsec/peer/add name=ike2 exchange-mode=ike2 passive=yes \
    profile=ike2
```

身份使用 `auth-method=eap-radius` 和服务器的证书：

```ros
/ip/ipsec/identity/add peer=ike2 auth-method=eap-radius \
    certificate="letsencrypt_2021-04-09T07:10:55Z" \
    generate-policy=port-strict mode-config=ike2-conf \
    policy-template-group=ike2-policies
```

在防火墙中，允许来自互联网的 IKE 和 ESP 流量：规则请参阅 [IPsec 的防火墙和路由](/docs/virtual-private-networks/ipsec/firewall-and-routing)。

用户连接后，服务器会显示用户名和客户端地址。在以下输出中，用户为 `tst`：

```ros
[admin@Office1] > /ip/ipsec/active-peers/print
Flags: R - RESPONDER
Columns: ID, STATE, UPTIME, PH2-TOTAL, REMOTE-ADDRESS, DYNAMIC-ADDRESS
#   ID   STATE        UPTIME  PH2-TOTAL  REMOTE-ADDRESS  DYNAMIC-ADDRESS
0 R tst  established  5s              1  203.0.113.2     192.168.77.253 
```

有关拆分隧道和 DNS 服务器，请参阅[使用证书的 Road warrior](/docs/virtual-private-networks/ipsec/road-warrior-ikev2-certificates)：mode config 设置相同。

## 连接 RouterOS 客户端 {#connect-a-routeros-client}

RouterOS 路由器也可以作为客户端。它需要将签署服务器证书的 CA 作为受信任[证书](/docs/authentication-authorization-accounting/certificates)；在本示例中，客户端上的 CA 证书名称为 `ca`。配置文件、提议、策略组、模板、mode config 和对等端与使用证书的客户端相同；身份中包含用户名和密码：

```ros
/ip/ipsec/identity/add peer=office auth-method=eap \
    eap-methods=eap-mschapv2 username=user1 \
    password=Example-pass-1 certificate=ca \
    generate-policy=port-strict mode-config=ike2-rw \
    policy-template-group=ike2-rw
```

客户端登录成功时，日志中会显示 `EAP authorized` 和 `peer authorized`。

## 为用户分配固定地址 {#give-a-user-a-fixed-address}

RADIUS 属性 Framed-IP-Address 可为用户分配固定地址：

```ros
/user-manager/user/set [find name=user1] shared-users=1 \
    attributes=Framed-IP-Address:192.168.77.100
```

:::warning
请将该固定地址从其他用户的地址池中移除，并为该用户保留 `shared-users=1`：两个会话不能使用同一地址。
:::

## 发送计费 {#send-accounting}

路由器默认会为 IPsec 用户发送 RADIUS 计费信息。如需在会话保持开启期间也记录流量，请为更新设置间隔。会话较多时，使用较长的间隔以节省 CPU：

```ros
/ip/ipsec/settings/set interim-update=1m
```

## 阅读更多 {#read-more}

- [IPsec](/docs/virtual-private-networks/ipsec)：IKE 的工作原理、菜单和算法
- [使用证书的 Road warrior](/docs/virtual-private-networks/ipsec/road-warrior-ikev2-certificates)：拆分隧道、DNS、其他系统的客户端
- [User Manager](/docs/authentication-authorization-accounting/user-manager)
- [RADIUS](/docs/authentication-authorization-accounting/radius)
- [故障排除](/docs/virtual-private-networks/ipsec/troubleshooting)
