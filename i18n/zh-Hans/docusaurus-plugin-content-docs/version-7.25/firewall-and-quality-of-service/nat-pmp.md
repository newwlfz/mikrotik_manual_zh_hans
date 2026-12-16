---
title: "NAT-PMP"
description: 'NAT-PMP lets LAN clients learn the router''s external IPv4 address and request port mappings, so applications accept incoming connections behind NAT without manual port forwarding. Covers enabling the RouterOS NAT-PMP service and assigning external and internal interfaces.'
tags:
  - 'nat-pmp'
source: https://manual.mikrotik.com/docs/7.25/firewall-and-quality-of-service/nat-pmp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T04:34:40.398Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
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

Per RFC 6886: a client requests a mapping with a lifetime in seconds (the recommended value is two hours), the gateway can grant a shorter lifetime, and the client renews the mapping halfway to its expiry. A mapping with an expired lifetime is removed automatically, and sending a request with a lifetime of 0 removes the client's mapping immediately.

For all properties, see [`/ip/nat-pmp`](/docs/cli-reference/ip/nat-pmp) and [`/ip/nat-pmp/interfaces`](/hardware/interfaces) in the CLI reference.
