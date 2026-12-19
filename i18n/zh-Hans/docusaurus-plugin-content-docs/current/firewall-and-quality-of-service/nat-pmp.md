---
sidebar_key: "firewall-and-quality-of-service/nat-pmp"
sidebar_position: 6
title: "NAT-PMP"
description: "NAT-PMP 使 LAN 客户端能够获取路由器的外部 IPv4 地址并请求端口映射，从而应用无需手动进行端口转发，即可在 NAT 后接收传入连接。本文介绍如何启用 RouterOS NAT-PMP 服务，并分配外部接口与内部接口。"
tags:
  - 'nat-pmp'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/nat-pmp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:45:58.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "memory"
---

NAT Port Mapping Protocol（NAT-PMP，[RFC 6886](https://www.rfc-editor.org/rfc/rfc6886)）允许局域网中的应用程序获取路由器的外部 IPv4 地址并请求端口映射，从而使接受传入连接的应用程序（例如游戏、对等客户端以及语音或视频通话）无需手动进行端口转发即可在 NAT 后正常工作。NAT-PMP 常见于 Apple 设备。RouterOS 还支持 [UPnP](/docs/firewall-and-quality-of-service/upnp)，这是一种用途相同的替代协议。

客户端通过 UDP 端口 5351 向路由器发送请求，每个映射的有效期有限，由客户端续期。有效期到期后，映射将被删除。NAT-PMP 服务默认禁用。

映射仅适用于发出请求的地址：客户端无法为其他设备创建映射，因此仅将受信任的网络设为内部接口。该协议没有身份验证。

## 配置示例 {#configuration-example}

![Network diagram: the router connects to the Internet on ether1 (10.0.0.1/24) and to a LAN switch on ether2 (192.168.88.1/24); two computers, PC1 (192.168.88.10/24) and PC2 (192.168.88.11/24), are on the 192.168.88.0/24 LAN](/img/a8f12d6db929635a.webp)

前提条件：LAN 已通过外部接口进行伪装，例如：

```ros
/ip/firewall/nat/add action=masquerade chain=srcnat out-interface=ether1
```

启用该服务，并将面向 Internet 的接口标记为 external，将面向客户端的接口标记为 internal：

```ros
/ip/nat-pmp/set enabled=yes
/ip/nat-pmp/interfaces/add interface=ether1 type=external
/ip/nat-pmp/interfaces/add interface=ether2 type=internal
```

内部接口上的客户端现在可以请求其外部地址和端口映射。只能分配一个外部接口；添加第二个接口将被拒绝，并返回 `failure: only one external interface can be added to the list`。如果外部接口有多个地址，请在接口条目上设置 `forced-ip`，以选择要向客户端报告的地址。

:::warning
在配有 VLAN 的环境中，将 VLAN 接口本身指定为内部接口：客户端流量通过该接口到达。
:::

## 技术细节 {#technical-details}

### 服务端口和公告 {#service-ports-and-announcements}

该服务在内部接口的 UDP 端口 5351 上监听客户端请求。服务启用时，在 `/ip/service` 中显示为动态 `natpmp` 条目。客户端自行选择请求的源端口。

路由器外部地址发生变化时，路由器从每个内部接口通过 UDP 端口 5350 向 `224.0.0.1` 多播无请求的外部地址公告，详见 RFC 6886。需要接收这些公告的客户端监听 UDP 端口 5350。

### 映射生命周期 {#mapping-lifetime}

根据 RFC 6886：客户端请求以秒为单位的生存期所对应的映射（推荐值为两小时），网关可以授予更短的生存期，客户端在映射有效期过半时续订该映射。生存期已到期的映射将自动删除，发送生存期为 0 的请求将立即删除客户端的映射。

所有属性请参阅 CLI 参考中的 [`/ip/nat-pmp`](/docs/firewall-and-quality-of-service/nat-pmp) 和 [`/ip/nat-pmp/interfaces`](/docs/cli-reference/ip/nat-pmp/interfaces)。
