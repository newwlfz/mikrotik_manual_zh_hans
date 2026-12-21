---
sidebar_key: "virtual-private-networks/ipsec/troubleshooting"
sidebar_position: 6
title: "故障排除"
description: "RouterOS 中的 IPsec 故障排查：应查看哪些位置、日志消息的含义，以及如何解决隧道无法建立、隧道无流量、连接缓慢和 XFRM 问题。"
tags:
  - 'ipsec'
  - 'troubleshooting'
source: https://manual.mikrotik.com/docs/virtual-private-networks/ipsec/troubleshooting
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "故障排除"
---

## 检查位置 {#where-to-look}

按以下顺序检查隧道：

1. `/ip/ipsec/active-peers/print` - IKE 连接（阶段 1）是否为 `established`？`PH2-TOTAL` 显示阶段 2 SA 的数量。
2. `/ip/ipsec/installed-sa/print` - 两个方向是否都有 SA？标志 `S` 表示该 SA 已承载流量。
3. `/ip/ipsec/policy/print detail` - 是否为该流量存在策略？动态策略显示 `ph2-state=established`。
4. `/ip/ipsec/statistics/print` - 加密本身的错误计数。
5. `/log/print where topics~"ipsec"` - 发生了什么以及原因。

当记录 `ipsec` 主题除调试消息之外的所有消息时，日志会包含更多详细信息。完成后请删除该规则：

```ros
/system/logging/add topics=ipsec,!debug
/system/logging/remove [find topics~"ipsec"]
```

## 日志中的消息 {#messages-in-the-log}

| 消息 | 含义 |
| :-- | :-- |
| 一侧出现 `got fatal error: AUTHENTICATION_FAILED`，另一侧出现 `peer failed to authorize` | 预共享密钥不同。 |
| `no proposal chosen` | 双方的算法不匹配。对端处于 `established` 状态且 `PH2-TOTAL` 为空：比较（阶段 2 的）提议：加密、认证和 PFS 组。 |
| 没有明确消息，且对端始终未进入 `established` 状态 | 比较（阶段 1 的）配置文件：加密、哈希和 DH 组在双方必须有共同值。 |
| `can't get private key` | 该身份对应的证书在本路由器上没有私钥。检查身份是否指定了正确的证书：导入 PKCS12 文件后，客户端证书和 CA 证书可能同名。 |
| `phase1 negotiation failed due to time up` | 双方无法通信。请参阅本页中相关章节。 |
| `fatal NO-PROPOSAL-CHOSEN notify message` | 另一方无法接受提议的算法。查看另一方的日志或配置，并检查双方的算法集合是否一致。 |

### 使用 IKEv1 时没有有效提议 {#no-valid-proposal-with-ikev1}

使用 IKEv1 的交换模式时，阶段 1 不匹配的表现如下：

```ros
[admin@MikroTik] /log> print
(..)
17:12:32 ipsec,error no suitable proposal found. 
17:12:32 ipsec,error 10.5.107.112 failed to get valid proposal. 
17:12:32 ipsec,error 10.5.107.112 failed to pre-process ph1 packet (side: 1, status 1). 
17:12:32 ipsec,error 10.5.107.112 phase1 negotiation failed. 
(..)
```

启用 IPsec 调试消息日志后，日志会显示哪些设置被拒绝：

```ros
[admin@MikroTik] /log> print
(..)
17:21:08 ipsec rejected hashtype: DB(prop#1:trns#1):Peer(prop#1:trns#1) = MD5:SHA 
17:21:08 ipsec rejected enctype: DB(prop#1:trns#2):Peer(prop#1:trns#1) = 3DES-CBC:AES-CBC 
17:21:08 ipsec rejected hashtype: DB(prop#1:trns#2):Peer(prop#1:trns#1) = MD5:SHA 
17:21:08 ipsec rejected enctype: DB(prop#1:trns#1):Peer(prop#1:trns#2) = AES-CBC:3DES-CBC 
17:21:08 ipsec rejected hashtype: DB(prop#1:trns#1):Peer(prop#1:trns#2) = MD5:SHA 
17:21:08 ipsec rejected hashtype: DB(prop#1:trns#2):Peer(prop#1:trns#2) = MD5:SHA 
17:21:08 ipsec,error no suitable proposal found. 
17:21:08 ipsec,error 10.5.107.112 failed to get valid proposal. 
17:21:08 ipsec,error 10.5.107.112 failed to pre-process ph1 packet (side: 1, status 1). 
17:21:08 ipsec,error 10.5.107.112 phase1 negotiation failed. 
(..)
```

在此示例中，对端要求使用 SHA1 作为哈希算法，但本地路由器配置的是 MD5。在每一对值中，冒号（:）之前的值是本地设置，之后的值是对端的设置。

## 隧道无法建立 {#the-tunnel-does-not-come-up}

### “阶段 1 协商超时失败” {#phase1-negotiation-failed-due-to-time-up}

双方无法交换 IKE 数据包。可能原因：

- 对端地址错误。
- 防火墙丢弃 UDP 端口 500 或 4500：请参阅 [IPsec 的防火墙和路由](/docs/virtual-private-networks/ipsec/firewall-and-routing)。
- 双方之间的 NAT 无法正确传递 IKE 数据包。
- 对端的 `local-address` 与数据包发出所经的链路不匹配：请参阅 [IPsec 的防火墙和路由](/docs/virtual-private-networks/ipsec/firewall-and-routing)。

### 如何使用 IKEv2 {#how-to-use-ikev2}

在双方的对端中设置 `exchange-mode=ike2`。

### strongSwan：“发起方未按请求重新认证” {#strongswan-initiator-did-not-reauthenticate-as-requested}

RouterOS 不支持 IKEv2 重新认证（RFC 4478）。请在 strongSwan 中禁用重新认证。

## 隧道已建立，但流量无法通过 {#the-tunnel-is-up-but-traffic-does-not-pass}

### 完全没有流量 {#no-traffic-at-all}

检查 NAT 不会在 IPsec 看到数据包之前对其进行更改。如果存在 masquerade 规则且没有 bypass 规则，对端状态为 `established`，但数据包与策略不匹配：请参阅 [Site-to-site tunnel](/docs/virtual-private-networks/ipsec/site-to-site)。

从路由器本身进行测试时，请从本地网络的地址（`src-address`）执行 Ping。从路由器的公网地址执行 Ping 不会匹配两个本地网络之间的策略。

### 仅单向 Ping 通 {#ping-works-in-one-direction-only}

防火墙仅在一个方向上接受新连接。请检查过滤规则，或接受进出隧道的所有流量（`ipsec-policy=in,ipsec` 和 `ipsec-policy=out,ipsec`）。

### 数据包丢失或连接非常缓慢，而抓包工具或 Torch 会让问题消失 {#packets-are-lost-or-connections-are-very-slow-and-the-packet-sniffer-or-torch-makes-the-problem-go-away}

FastTrack 或 FastPath 会在数据包加密之前对其进行处理，因此它们不会经过 IPsec 策略。将隧道的流量排除在 FastTrack 之外：参见[站点到站点隧道](/docs/virtual-private-networks/ipsec/site-to-site)。

### 仅接受加密流量 {#only-encrypted-traffic-must-be-accepted}

参见[IPsec 的防火墙和路由](/docs/virtual-private-networks/ipsec/firewall-and-routing)。

## XFRM 接口 {#xfrm-interfaces}

### XFRM 接口无法启动 {#the-xfrm-interface-does-not-come-up}

标志 `R` 仅在使用该接口的 SA 建立后才会出现。如果 SA 已建立但接口仍处于 down 状态，请重新创建接口或重启路由器。在接口运行之前，接口上的 IP 地址显示为无效。

### XFRM 策略停留在 no-phase2 状态 {#the-xfrm-policy-stays-in-no-phase2}

检查策略组是否已绑定到 XFRM 接口，身份在 `policy-template-group` 中是否使用相同的组，以及流量是否通过 XFRM 接口路由。如果使用默认策略组，请检查该组中没有其他策略接管这些流量。

### OSPF over XFRM 停留在 ExStart 状态 {#ospf-over-xfrm-stays-in-exstart}

两台路由器的 XFRM 接口必须具有相同的 MTU。在两台路由器上使用 `/interface/print detail` 检查 `actual-mtu`，如果值不同，请重新设置 `mtu`。值不同时，OSPF 数据库描述交换无法完成。

## 阅读更多 {#read-more}

- [IPsec](/docs/virtual-private-networks/ipsec)：IKE 的工作原理、菜单和算法
- [站点到站点隧道](/docs/virtual-private-networks/ipsec/site-to-site)
- [IPsec 的防火墙与路由](/docs/virtual-private-networks/ipsec/firewall-and-routing)
- [使用 XFRM 的基于路由的 IPsec](/docs/virtual-private-networks/ipsec/route-based-ipsec-xfrm)
