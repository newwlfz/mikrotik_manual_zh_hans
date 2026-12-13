---
title: "DDoS Protection"
description: 'This page explains MikroTik RouterOS DDoS protection configuration, covering firewall rules for detecting and blocking various attack types like HTTP floods, SYN floods, and DNS amplification. It includes detailed configuration examples for address lists, firewall chains, and specific TCP SYN cookie settings to mitigate DoS/DDoS attacks.'
tags:
  - 'firewall'
  - 'ddos'
  - 'syn-flood'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/user-guides/ddos-protection
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:12:36.587Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

A SYN-ACK flood is an attack method that involves sending a target server spoofed SYN-ACK packets at a high rate. The server requires significant resources to process such packets out-of-order (not in accordance with the normal SYN, SYN-ACK, ACK TCP three-way handshake mechanism). It can become so busy handling the attack traffic, that it cannot handle legitimate traffic and hence the attackers achieve a DoS/DDoS condition. In RouterOS, we can configure similar rules from the previously mentioned example, but more specifically for SYN-ACK flood:

```ros
/ip/firewall/filter/add action=return chain=detect-ddos dst-limit=32,32,src-and-dst-addresses/10s protocol=tcp tcp-flags=syn,ack
```
