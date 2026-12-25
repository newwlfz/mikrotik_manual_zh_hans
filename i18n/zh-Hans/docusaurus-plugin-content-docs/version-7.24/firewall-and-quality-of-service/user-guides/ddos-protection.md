---
title: "DDoS 防护"
description: "本页说明 MikroTik RouterOS 的 DDoS 防护配置，涵盖用于检测和阻断 HTTP 洪水、SYN 洪水、DNS 放大等各种攻击类型的防火墙规则。文中还给出了地址列表、防火墙链以及特定 TCP SYN cookie 设置的详细配置示例，以缓解 DoS/DDoS 攻击。"
tags:
  - 'firewall'
  - 'ddos'
  - 'syn-flood'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/user-guides/ddos-protection
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "DDoS 防护"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

拒绝服务（DoS）或分布式拒绝服务（DDoS）攻击是一种恶意尝试，旨在通过海量互联网流量压垮目标或其周边基础设施，从而扰乱目标服务器、服务或网络的正常流量。DDoS 攻击有多种类型，例如 HTTP 洪水攻击、SYN 洪水攻击、DNS 放大攻击等。

![](/img/d7c46fdda6459931.jpg)

## DDoS 防护 {#protection-against-ddos}

### 配置行 {#configuration-lines}

:::warning
这些规则仅是对防火墙的改进，请勿忘记妥善保护设备。
:::

```ros
/ip/firewall/address-list
add list=ddos-attackers
add list=ddos-targets
/ip/firewall/filter
add chain=forward connection-state=new action=jump jump-target=detect-ddos
add action=return chain=detect-ddos dst-limit=32,32,src-and-dst-addresses/10s
add action=add-dst-to-address-list address-list=ddos-targets address-list-timeout=10m chain=detect-ddos
add action=add-src-to-address-list address-list=ddos-attackers address-list-timeout=10m chain=detect-ddos
/ip/firewall/raw
add action=drop chain=prerouting dst-address-list=ddos-targets src-address-list=ddos-attackers
```

### 配置说明 {#configuration-explained}

首先，将每个新连接发送到特定的防火墙链，在该链中检测 DDoS：

```ros
/ip/firewall/filter/add chain=forward connection-state=new action=jump jump-target=detect-ddos
```

在新建的链中，添加以下带有“dst-limit”参数的规则。该参数的格式如下：**dst-limit=****count[/time],burst,mode[/expire]**。将基于目的地址和源地址流匹配 32 个数据包，突发为 32 个数据包，每 10 秒更新一次。该规则将持续生效，直至超过指定速率。

```ros
/ip/firewall/filter/add chain=detect-ddos dst-limit=32,32,src-and-dst-addresses/10s action=return
```

到目前为止，所有合法流量都应经过“action=return”，但在发生 DoS/DDoS 时，“dst-limit”缓冲区将被填满，规则将无法“捕获”任何新流量。接下来是处理该攻击的后续规则。首先创建攻击者和受害者列表，随后将其丢弃：

```ros
/ip/firewall/address-list/add list=ddos-attackers
/ip/firewall/address-list/add list=ddos-targets
/ip/firewall/raw/add chain=prerouting action=drop src-address-list=ddos-attackers dst-address-list=ddos-targets
```

在防火墙过滤规则部分，我们将把攻击者加入 "DDoS-attackers" 列表，把受害目标加入 "ddos-targets" 列表：

```ros
/ip/firewall/filter
add action=add-dst-to-address-list address-list=ddos-targets address-list-timeout=10m chain=detect-ddos
add action=add-src-to-address-list address-list=ddos-attackers address-list-timeout=10m chain=detect-ddos
```

## SYN 攻击 {#syn-attack}

### SYN Flood

SYN 泛洪是一种 DoS 攻击形式，攻击者向目标系统连续发送 SYN 请求，试图耗尽服务器资源，使系统无法响应合法流量。幸运的是，RouterOS 针对此类攻击提供了专门功能：

```ros
/ip/settings/set tcp-syncookies=yes
```

该功能的工作原理是回送包含少量密码学哈希的 SYN-ACK 数据包，响应客户端会将该哈希作为其 ACK 数据包的一部分回显。如果内核在回复数据包中看不到此“cookie”，就会认为该连接是伪造的并将其丢弃。

### SYN-ACK Flood

SYN-ACK 泛洪是一种攻击方法，它会以高速率向目标服务器发送伪造的 SYN-ACK 数据包。服务器需要大量资源来处理这些乱序的数据包（不符合正常的 SYN、SYN-ACK、ACK TCP 三次握手机制）。服务器可能因忙于处理攻击流量而无法处理合法流量，从而使攻击者达成 DoS/DDoS 状态。在 RouterOS 中，可以从前面提到的示例配置类似的规则，但更具体地针对 SYN-ACK 泛洪：

```ros
/ip/firewall/filter/add action=return chain=detect-ddos dst-limit=32,32,src-and-dst-addresses/10s protocol=tcp tcp-flags=syn,ack
```
