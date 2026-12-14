---
title: "IPIP"
description: 'IPIP (IP-in-IP) is a tunneling protocol in RouterOS for secure point-to-point connections over IP networks, supporting IPv4 encapsulation and interoperability with other platforms. It offers basic configuration options like MTU, keepalive, and DSCP settings, with warnings about lack of encryption.'
tags:
  - 'ip'
  - 'tunnel'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/ipip
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T02:22:59.878Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

IPIP（IP-in-IP）是 RFC 2003 中定义的一种简单隧道协议，它将 IP 数据包封装在另一个 IP 首部中，以便在两个端点之间传输流量。在 RouterOS 中，可使用 IPIP 跨越中间 IP 网络在路由器之间创建点对点隧道。

IPIP 隧道接口在接口列表中表现为虚拟接口，其配置方式与其他逻辑接口类似。该协议受到多种网络平台的支持，包括 RouterOS、Linux 和 Cisco 设备，从而可在不同厂商的设备之间实现互操作。

IPIP 通常用于通过公有或私有 IP 基础设施连接远程网络，而无需直接的第二层连通性。该协议支持封装 IPv4 流量，在不需要加密的场合常被用作一种轻量级隧道机制。

IPIP 的典型用例包括：通过互联网为私有网络建立隧道、在远程站点之间建立路由链路，以及在网络设计中作为源路由的替代方案。由于 IPIP 不提供加密、身份验证或流量完整性保护，因此在需要安全传输时通常与 IPsec 配合使用。

**子菜单：** `/interface/ipip`

## 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **clamp-tcp-mss** (*yes \| no*; 默认值：**yes**) | 控制是否修改收到的 TCP SYN 数据包的 MSS 大小。启用后，如果当前 MSS 大小超过隧道接口 MTU（考虑 TCP/IP 开销），路由器将修改收到的 TCP SYN 数据包的 MSS 大小。收到的封装数据包仍包含原始 MSS，只有在解封装之后才会修改 MSS。 |
| **dont-fragment** (*inherit \| no*; 默认值：**no**) | 是否在相关数据包中包含 DF 位：<br/><em>no</em> - 需要时进行分片，<em>inherit</em> - 使用原始数据包的 Don't Fragment 标志。<br/>（未设置 Don't Fragment 时：inherit - 数据包可能被分片。） |
| **dscp** (*inherit \| integer [0-63]*; 默认值：) | 将 IPIP 报头中的 dscp 值设置为固定值，或继承从隧道流量中获取的 dscp 值。 |
| **ipsec-secret** (*string*; 默认值：) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 指定 secret 后，路由器会向 remote-address 添加使用预共享密钥的动态 ipsec 对等体，并添加使用默认值的策略（默认情况下 phase2 使用 sha1/aes128cbc）。 |
| **local-address** (*IP*; 默认值：) | 路由器上供 IPIP 隧道使用的 IP 地址。 |
| **mtu** (*integer*; 默认值：**1480**) | 三层最大传输单元。 |
| **keepalive** (*integer[/time],integer 0..4294967295*; 默认值：**10s,10**) | keepalive 参数用于设置时间间隔，即使隧道远端断开，隧道运行标志在该时间间隔内仍保持置位。如果配置的时间和重试次数失败，则清除接口运行标志。参数按以下格式书写：`KeepaliveInterval,KeepaliveRetries`，其中 KeepaliveInterval 为时间间隔，KeepaliveRetries 为重试次数。默认情况下，keepalive 设置为 10 秒和 10 次重试。要禁用，请设置 `/interface/ipip/set ipip1 keepalive=no`。 |
| **name** (*string*; 默认值：) | 接口名称。 |
| **remote-address** (*IP*; 默认值：) | IPIP 隧道远端的 IP 地址。 |

:::warning
此接口没有身份验证或“状态”。可以使用接口菜单中的 monitor 功能监控该接口的带宽使用情况。
:::

## 示例 {#example}

 Suppose we want to add an IPIP tunnel between routers R1 and R2:

![](/img/8a32f4a39173d818.webp)

At first, we need to configure IPIP interfaces and then add IP addresses to them.
  
The configuration for router **R1** is as follows:

```ros
[admin@MikroTik] /interface/ipip> add
local-address: 10.0.0.1
remote-address: 22.63.11.6
[admin@MikroTik] /interface/ipip> print
Flags: X - disabled, R - running
# NAME MTU LOCAL-ADDRESS REMOTE-ADDRESS
0 X ipip1 1480 10.0.0.1 22.63.11.6

[admin@MikroTik] /interface/ipip> en 0
[admin@MikroTik] /interface/ipip> /ip/address/add address=1.1.1.1/24 interface=ipip1
```

The configuration of the **R2** is shown below:

```ros
[admin@MikroTik] /interface/ipip> add local-address=22.63.11.6 remote-address=10.
0.0.1
[admin@MikroTik] /interface/ipip> print
Flags: X - disabled, R - running
# NAME MTU LOCAL-ADDRESS REMOTE-ADDRESS
0 X ipip1 1480 22.63.11.6 10.0.0.1

[admin@MikroTik] /interface/ipip> enable 0
[admin@MikroTik] /interface/ipip> /ip/address/add address=1.1.1.2/24 interface=ipip1
```

Now both routers can ping each other:

```ros
[admin@MikroTik] /interface/ipip> /ping 1.1.1.2
1.1.1.2 64 byte ping: ttl=64 time=24 ms
1.1.1.2 64 byte ping: ttl=64 time=19 ms
1.1.1.2 64 byte ping: ttl=64 time=20 ms
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 19/21.0/24 ms
[admin@MikroTik] /interface/ipip>
```
