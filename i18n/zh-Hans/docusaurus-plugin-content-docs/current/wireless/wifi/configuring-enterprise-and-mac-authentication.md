---
sidebar_key: "wireless/wifi/configuring-enterprise-and-mac-authentication"
sidebar_position: 3
title: "企业 Wi-Fi 和 MAC 认证（使用 User Manager）"
description: "让 Wi-Fi 用户使用各自的用户名和密码（WPA2/WPA3-Enterprise）登录，并允许没有登录凭据的设备通过 MAC 地址接入；在 CAPsMAN 路由器上使用 User Manager：证书、User Manager 用户和设备、RADIUS 客户端、员工 SSID 以及采用自定义用户名格式进行 MAC 认证的 IoT SSID，以及如何检查会话和被拒绝的登录。"
tags:
  - 'wifi'
  - 'capsman'
  - 'eap'
  - 'radius'
  - 'user-manager'
source: https://manual.mikrotik.com/docs/wireless/wifi/configuring-enterprise-and-mac-authentication
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "企业 Wi-Fi 和 MAC 认证（使用 User Manager）"
---

**Packages:** `wifi-qcom`, `wifi-qcom-ac`, `user-manager`

使用一个共享的 Wi-Fi 密码时，离职员工仍然知道该密码。使用 WPA2/WPA3-Enterprise 时，每个人使用自己的用户名和密码登录，由 User Manager 进行验证。无法以此方式登录的设备（例如打印机和传感器）则使用密码连接到单独的 SSID，且只有 MAC 地址在列表中的设备才被允许接入。

本文介绍如何在 CAPsMAN 网络上同时配置这两种方式，并将 CAPsMAN 路由器上的 [User Manager](/docs/authentication-authorization-accounting/user-manager) 作为 RADIUS 服务器：

- `Staff` SSID，使用 WPA2/WPA3-Enterprise，用户为 `mario` 和 `normie`；
- `IoT` SSID，使用密码和 MAC 地址认证。

## 开始之前 {#before-you-begin}

- 接入点是 CAPsMAN 路由器的 CAP，设置方法如[在接入点之间引导客户端](/docs/wireless/wifi/configuring-steering)中所述。本指南使用该指南中的信道配置文件 `ch-5g` 和 `ch-2g` 以及引导配置文件 `steer-office`，并替换其中的配置规则。
- CAPsMAN 路由器的地址为 `192.168.99.1`，且已安装 `user-manager` 软件包。

当接入点为 CAP 时，CAPsMAN 路由器会为所有接入点发送 RADIUS 请求。接入点无需进行 RADIUS 配置，User Manager 只需将 CAPsMAN 路由器作为其客户端。

## 创建证书 {#create-the-certificates}

User Manager 会在客户端登录时向其显示服务器证书。在 CAPsMAN 路由器上，创建证书颁发机构以及由该机构签名的服务器证书：

```ros
/certificate
add name=office-ca common-name=office-ca days-valid=3650 \
    key-usage=key-cert-sign,crl-sign
sign office-ca
add name=radius common-name=radius.office.lan \
    subject-alt-name=DNS:radius.office.lan days-valid=825 \
    key-usage=digital-signature,key-encipherment,tls-server
sign radius ca=office-ca
export-certificate office-ca file-name=office-ca
```

最后一行将 `office-ca` 的证书（不含其私钥）保存为文件 `office-ca.crt`。客户端使用该证书来验证自己连接的是你的服务器。

## 配置 User Manager {#set-up-user-manager}

启用 User Manager 并使用服务器证书，然后将 CAPsMAN 路由器添加为其客户端。创建两个组：人员仅使用 PEAP 登录，设备仅使用 MAC 地址检查。添加用户和设备。设备是以其 MAC 地址命名的用户，采用接入点发送的格式（见下一节），且没有密码；为每台设备添加一行。然后，将 Wi-Fi 路由器的 RADIUS 客户端指向 User Manager：

```ros
/user-manager
set enabled=yes certificate=radius
/user-manager/router
add name=capsman address=192.168.99.1 shared-secret=change-this-secret
/user-manager/user/group
add name=staff outer-auths=eap-peap inner-auths=peap-mschap2
add name=devices outer-auths=pap
/user-manager/user
add name=mario password=Mario-Pass-1 group=staff
add name=normie password=Normie-Pass-1 group=staff
add name=48a98ae02ca8 group=devices comment="IoT sensor"
/radius
add service=wireless address=192.168.99.1 src-address=192.168.99.1 \
    secret=change-this-secret
```

## 配置 SSID {#configure-the-ssids}

首先，在每个接入点上，也将 datapath 添加到虚拟接口，以便 `IoT` 客户端能够访问 LAN：

```ros
/interface/wifi/cap
set slaves-datapath=capdp
```

在 CAPsMAN 路由器上，创建两个 SSID 的安全配置文件，以及一个用于设置请求中 MAC 地址格式的 AAA 配置文件。访问列表会在 `IoT` SSID 的每个客户端连接之前将其发送到 RADIUS。配置规则会将 `Staff` 配置到每个射频上，并将 `IoT` 作为虚拟接口配置在其旁。新规则会替换引导指南中的规则，因此其中的 `Office` SSID 将被移除，其客户端必须加入 `Staff`。最后一行将规则应用到已连接的接入点。

```ros
/interface/wifi/security
add name=sec-staff authentication-types=wpa2-eap,wpa3-eap ft=yes
add name=sec-iot authentication-types=wpa2-psk,wpa3-psk \
    passphrase="change-this-passphrase"
/interface/wifi/aaa
add name=aaa-iot username-format=aaaaaaaaaaaa
/interface/wifi/configuration
add name=cfg-staff-5g ssid=Staff country=Latvia security=sec-staff \
    channel=ch-5g
add name=cfg-staff-2g ssid=Staff country=Latvia security=sec-staff \
    channel=ch-2g
add name=cfg-iot ssid=IoT country=Latvia security=sec-iot aaa=aaa-iot
/interface/wifi/access-list
add ssid-regexp="^IoT\$" action=query-radius
/interface/wifi/provisioning
remove [find]
add action=create-dynamic-enabled supported-bands=5ghz-ax \
    master-configuration=cfg-staff-5g slave-configurations=cfg-iot \
    name-format=%I-5g slave-name-format=%m-iot
add action=create-dynamic-enabled supported-bands=5ghz-ac \
    master-configuration=cfg-staff-5g slave-configurations=cfg-iot \
    name-format=%I-5g slave-name-format=%m-iot
add action=create-dynamic-enabled supported-bands=2ghz-ax \
    master-configuration=cfg-staff-2g slave-configurations=cfg-iot \
    name-format=%I-2g slave-name-format=%m-iot
add action=create-dynamic-enabled supported-bands=2ghz-n \
    master-configuration=cfg-staff-2g slave-configurations=cfg-iot \
    name-format=%I-2g slave-name-format=%m-iot
/interface/wifi/capsman/remote-cap
provision [find]
```

各设置的作用：

- `wpa2-eap,wpa3-eap` 使 `Staff` 成为企业级 SSID。客户端使用用户名和密码登录，由 User Manager 进行验证。
- `username-format=aaaaaaaaaaaa` 将客户端的 MAC 地址以 12 位小写十六进制数字的形式发送，例如 `48a98ae02ca8`。默认格式为 `AA:AA:AA:AA:AA:AA`。User Manager 中的设备用户必须使用相同的格式。
- `action=query-radius` 就 `IoT` 的每个客户端向 RADIUS 发起查询。MAC 地址不在 User Manager 中的客户端即使口令正确也无法连接。手机和笔记本电脑通常会为每个网络使用私有 MAC 地址；列表中的设备必须使用其自身的地址。
- `slave-name-format=%m-iot` 以同一射频上 `Staff` 接口的名称为基础命名 `IoT` 接口，例如 `ap-meeting-5g-iot`。
- `IoT` 客户端与 `Staff` 客户端位于同一 LAN 中。要将它们放入各自的网络，请使用 VLAN，方法参见 [使用 CAPsMAN 的办公室 Wi-Fi](/docs/wireless/wifi/capsman/office-network)。
- `Staff` 没有引导配置文件。接入点不会为使用 EAP 的 SSID 构建邻居组；参见 [引导 CLI 参考](/docs/cli-reference/interface/wifi/steering)。

`username-format` 的格式字符在 [AAA CLI 参考](/docs/cli-reference/interface/wifi/aaa)中说明。

## 连接客户端 {#connect-a-client}

将 `office-ca.crt` 从路由器的文件中复制到客户端，并将其安装为 Wi-Fi 的证书颁发机构。然后选择 `Staff`，输入用户名和密码。设备询问时，选择使用 MSCHAPv2 的 PEAP、CA 证书 `office-ca` 和域 `radius.office.lan`。没有该 CA 证书的设备会显示由 `office-ca` 签发的服务器证书 `radius.office.lan`，并询问是否信任它。Windows、Android 和 iOS 的说明见[使用 User Manager 的企业无线安全](/docs/wireless/user-guides/enterprise-wireless-security-user)。

## 检查是否正常工作 {#check-that-it-works}

注册表显示每个客户端及其 SSID 和所连接的接口，也就是接入点：

```ros
/interface/wifi/registration-table/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL
#   INTERFACE          SSID   MAC-ADDRESS        UPTIME  LAST-AC  SIGNAL
0 A ap-reception-5g    Staff  F2:EB:8E:EB:A2:53  45s     0ms      -68   
1 A ap-meeting-5g-iot  IoT    48:A9:8A:E0:2C:A8  23s     15s20ms  -35
```

User Manager 显示用户的活动会话。`nas-port-id` 是用户所连接的接口，也就是接入点；`calling-station-id` 是注册表中客户端的 MAC 地址。通过 MAC 地址连接的设备没有会话：

```ros
/user-manager/session/print where active
```

```text
Flags: A - ACTIVE
0  A user=normie acct-session-id="82000030" nas-port-type=wireless-802.11
     nas-port-id="ap-reception-5g" nas-ip-address=192.168.99.1
     nas-identifier="CCR2116" calling-station-id="F2-EB-8E-EB-A2-53"
     status=start started=2026-11-26 13:42:42 uptime=0s download=0 upload=0
     last-accounting-packet=2026-11-26 13:42:42
```

要查看被拒绝的登录，记录 User Manager 消息并打印拒绝记录。在此输出中，一位用户使用错误密码登录：

```ros
/system/logging/add topics=manager
/log/print where topics~"manager" and message~"reject"
```

```text
 2026-11-26 13:43:41 manager,debug EAP rejected for user: <normie> 
 2026-11-26 13:43:49 manager,debug EAP rejected for user: <normie>
```

随后日志会保存每个 RADIUS 请求和应答。完成后删除日志规则：

```ros
/system/logging/remove [find topics=manager]
```

RADIUS 客户端的计数器显示已接受和已拒绝的登录数量。`0` 是 `/radius` 中 RADIUS 客户端条目的编号。一次 PEAP 登录需要多个请求，`challenges` 统计它们之间的应答数：

```ros
/radius/monitor 0 once
```

```text
               pending: 0   
              requests: 71  
               accepts: 5   
               rejects: 6   
            challenges: 56  
  accounting-responses: 4   
         other-replies: 0   
               resends: 0   
              timeouts: 0   
           bad-replies: 0   
      last-request-rtt: 10ms
```
