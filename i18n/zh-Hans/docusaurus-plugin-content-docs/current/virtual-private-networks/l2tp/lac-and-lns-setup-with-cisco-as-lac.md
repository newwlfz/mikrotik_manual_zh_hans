---
sidebar_key: "virtual-private-networks/l2tp/lac-and-lns-setup-with-cisco-as-lac"
sidebar_position: 1
title: "以 Cisco 作为 LAC 的 LAC 和 LNS 配置"
description: "本页介绍如何将 MikroTik RouterOS 设备配置为 L2TP 网络服务器（LNS），以便与充当 LAC 的 Cisco 路由器建立 VPDN 连接。文中包含在 LAC 上配置 PPPoE 客户端、在 LNS 上启用 L2TP 服务器的基础配置示例，以及适用于这两种角色的 RouterOS 命令示例。"
tags:
  - 'vpdn'
  - 'l2tp'
  - 'ppp'
source: https://manual.mikrotik.com/docs/virtual-private-networks/l2tp/lac-and-lns-setup-with-cisco-as-lac
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "以 Cisco 作为 LAC 的 LAC 和 LNS 配置"
---

LAC/LNS 设置也称为虚拟专用拨号网络（VPDN），用于将远程拨号用户通过长距离连接到专用网络。

拨号客户端通过 PPPoE 连接到 L2TP 访问集中器（LAC）。LAC 判定该会话需经由 IP 网络发往 L2TP 网络服务器（LNS），于是向 LNS 建立 L2TP 隧道，并将 PPP 帧转发给 LNS。LNS 对客户端进行认证并建立会话：

![Diagram of a client, LAC, LNS, RADIUS server and LAN linked by PPPoE, L2TP and an end-to-end PPP session](/img/fd5eb4904ada5626.svg)

RouterOS 不能用于 LAC 角色。其 PPPoE 服务器和 PPP 配置文件设置中没有任何选项可将会话转发到 LNS。因此，本页搭建一个基础网络，由 RouterOS 担任 LNS，Cisco 路由器担任 LAC。

## 配置 {#configuration}

该示例仅展示 VPDN 设置的基础内容。LAC 将用户名中包含域 `mt.lv` 的客户端转发给 LNS。

### 客户端 {#client}

本示例中的客户端是一台 RouterOS 路由器，其 `ether1` 上运行 PPPoE 客户端：

```ros
/interface/pppoe-client/add interface=ether1 user=good_worker@mt.lv \
    password=strongpass disabled=no
```

### LAC

客户端连接到 Cisco 路由器的 GigabitEthernet1 端口。LNS 的地址为 10.155.101.231，LAC 的地址为 10.155.101.216：

```text
aaa new-model
!
aaa authentication ppp default local
!
vpdn enable
vpdn aaa attribute nas-ip-address vpdn-nas
vpdn search-order domain dnis
!
vpdn-group LAC
 request-dialin
  protocol l2tp
  domain mt.lv
 initiate-to ip 10.155.101.231
 source-ip 10.155.101.216
 local name LAC
 l2tp tunnel password 0 tunnelpass
!
bba-group pppoe MAIN-BBA
 virtual-template 1
!
interface GigabitEthernet1
 pppoe enable group MAIN-BBA
!
interface Virtual-Template1
 description pppoe MAIN-BBA
 no ip address
 no peer default ip address
 ppp mtu adaptive
 ppp authentication chap
!
```

为简化示例，此配置不会在本地或通过 RADIUS 对客户端进行认证，不检查域名，也不控制二层访问。有关这些功能，请参阅 Cisco 配置指南。

### LNS

在 LNS 上启用 L2TP 服务器，并为 LAC 的地址设置 L2TP 隧道的密钥。该密钥即 LAC 配置中的 `l2tp tunnel password`：

```ros
/interface/l2tp-server/server
set enabled=yes
/ppp/l2tp-secret
add address=10.155.101.216/32 secret=tunnelpass
```

不使用此密钥的、来自 10.155.101.216 的 L2TP 客户端无法连接。

然后设置用户认证。本示例使用本地认证：一个地址池、包含地址的 `default` PPP 配置文件，以及该用户的 PPP secret：

```ros
/ip/pool
add name=pool0 ranges=192.168.99.2-192.168.99.99
/ppp/profile
set default local-address=192.168.99.1 remote-address=pool0
/ppp/secret
add name=good_worker@mt.lv password=strongpass
```

要改用 RADIUS 对用户进行认证，请参阅 [PPP AAA](../../authentication-authorization-accounting/ppp-aaa.md)。

## 在没有 LAC 的情况下测试 LNS {#test-the-lns-without-the-lac}

在连接 LAC 之前，可以使用 RouterOS L2TP 客户端代替 LAC 来测试 LNS 配置。在地址为 LAC 地址 10.155.101.216 的 RouterOS 路由器上运行以下命令。客户端使用隧道密钥作为 LNS 的地址，并使用拨号客户端的用户名和密码：

```ros
/ppp/l2tp-secret/add address=10.155.101.231/32 secret=tunnelpass
/interface/l2tp-client/add connect-to=10.155.101.231 \
    user=good_worker@mt.lv password=strongpass disabled=no
```

## 状态检查 {#status-check}

在 LNS 上，已连接的客户端会列为 L2TP 服务器接口和活动 PPP 连接。以下输出来自使用 RouterOS L2TP 客户端进行的测试：

```ros
[admin@MikroTik] > /interface/l2tp-server/print
Flags: D - DYNAMIC; R - RUNNING
Columns: NAME, USER, MTU, CLIENT-ADDRESS, UPTIME
#    NAME                      USER                MTU  CLIENT-ADDRESS  UPTIME
0 DR <l2tp-good_worker@mt.lv>  good_worker@mt.lv  1450  10.155.101.216  17s

[admin@MikroTik] > /ppp/active/print
Columns: NAME, SERVICE, CALLER-ID, ADDRESS, UPTIME
# NAME               SERVICE  CALLER-ID       ADDRESS        UPTIME
0 good_worker@mt.lv  l2tp     10.155.101.216  192.168.99.99  17s
```

`CLIENT-ADDRESS` 和 `CALLER-ID` 显示 L2TP 隧道的来源地址，`ADDRESS` 显示用户从地址池中获取的地址。

通过 Cisco LAC 建立会话时使用的相同命令，采用较旧的打印格式（LNS 是一台名为 `CHR_v6_bgp` 的 CHR）：

```text
[admin@CHR_v6_bgp] /interface/l2tp-server> print
Flags: X - disabled, D - dynamic, R - running
# NAME USER MTU CLIENT-ADDRESS UPTIME ENCODING
0 DR <l2tp-... good_worker@mt.lv 1450 10.155.101.216 6h13m49s

[admin@CHR_v6_bgp] /ppp/active> print
Flags: R - radius
# NAME SERVICE CALLER-ID ADDRESS UPTIME ENCODING
0 good_worker@mt.lv l2tp 10.155.101.216 192.168.99.2 6h15m57s
```

在 LAC 上，`show vpdn` 列出活动的客户端会话以及 LAC 与 LNS 之间的 L2TP 隧道：

```text
csrLAC#show vpdn

L2TP Tunnel and Session Information Total tunnels 1 sessions 1

LocTunID RemTunID Remote Name State Remote Address Sessn L2TP Class/
Count VPDN Group
26090 11 CHR_v6_bgp est 10.155.101.231 1 LAC

LocID RemID TunID Username, Intf/ State Last Chg Uniq ID
Vcid, Circuit
18521 16 26090 good_worker@mt.lv, Gi1 est 06:17:07 571
```

## 会话建立 {#session-establishment}

客户端会话通过 LAC 按以下步骤进行身份验证和建立：

![Sequence diagram of PPPoE call, LCP, CHAP, L2TP setup and IPCP between the LAC and LNS](/img/2926b26e48134203.svg)

1. 客户端发起 PPPoE 呼叫。
2. LAC 与客户端开始 LCP 协商。
3. 协商 CHAP 时，LAC 发送 CHAP 质询。
4. 客户端发送 CHAP 响应。
5. LAC 根据收到的域名检查该会话是否发往 LNS。检查可在本地进行，也可通过 RADIUS 服务器进行。LAC 也可在此处对客户端进行认证，然后再转发会话。
6. LAC 建立 L2TP 隧道。
7. LNS 检查是否允许 LAC 打开隧道，并执行认证。隧道建立完成，可转发 VPDN 会话。
8. LAC 将其与客户端协商的 LCP 选项、用户名和密码转发给 LNS。
9. LNS 在本地或通过 RADIUS 对客户端进行认证，并发送 CHAP Success 或 CHAP Failure 消息。
10. 运行 IP 控制协议（IPCP）阶段，安装地址和路由。此时会话已建立。

## 相关页面 {#related-pages}

- [L2TP](../l2tp.md)
- [PPP AAA](../../authentication-authorization-accounting/ppp-aaa.md)
- CLI reference: [`/interface/l2tp-server`](../../cli-reference/interface/l2tp-server.md), [`/ppp/l2tp-secret`](../../cli-reference/ppp/l2tp-secret.md), [`/ppp/active`](../../cli-reference/ppp/active.md)
