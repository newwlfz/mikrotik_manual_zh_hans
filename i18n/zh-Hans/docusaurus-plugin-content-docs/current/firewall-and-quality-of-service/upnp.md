---
sidebar_key: "firewall-and-quality-of-service/upnp"
sidebar_position: 7
title: "UPnP"
description: "Universal Plug and Play (UPnP) 在 RouterOS 中：Internet Gateway Device 服务，允许 LAN 应用请求端口映射。路由器为请求的端口创建动态目标 NAT 规则。本文介绍启用该服务、标记外部接口和内部接口，以及安全影响。"
tags:
  - 'upnp'
  - 'nat'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/upnp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "memory"
---

Universal Plug and Play (UPnP) 允许本地网络中的应用程序向路由器请求端口映射。客户端请求映射时，RouterOS 会创建动态目标 NAT 规则，将请求的外部端口转发到该客户端。接受传入连接的应用程序，例如游戏、对等网络客户端以及语音或视频通话，无需手动进行端口转发即可在 NAT 后工作。

RouterOS 实现了 IPv4 的 UPnP Internet Gateway Device (IGD) 规范。客户端通过 SSDP 发现路由器，并通过 WANIPConnection 服务请求映射。UPnP 服务默认禁用。RouterOS 还支持 [NAT-PMP](/docs/firewall-and-quality-of-service/nat-pmp)，这是一种在 Apple 设备上常见的类似协议。

UPnP 仅处理目标 NAT 一侧。外部接口仍需要常规的 source-NAT (masquerade) 规则，以确保回复流量能够到达客户端。

## 安全注意事项 {#security-considerations}

任意能够访问内部接口上 UPnP 服务的客户端都可以无需身份验证地创建端口映射，且不限于其自身地址：映射所用的内部地址可以是任意地址，甚至可以来自与该内部接口不同的子网。仅在信任的客户端所属的接口上启用 UPnP。

:::warning
仅在网络需要时将 `allow-disable-external-interface` 设置为 `yes`：此时任意本地客户端都可以无需身份验证地禁用路由器的外部接口，其端口映射也将被删除。
:::

如 [保护您的路由器](/docs/getting-started/securing-your-router) 中所述，不使用时请保持 UPnP 服务禁用。

## 配置示例 {#configuration-example}

![Network diagram: the router connects to the Internet on ether1 (10.0.0.1/24) and to a LAN switch on ether2 (192.168.88.1/24); two computers, PC1 (192.168.88.10/24) and PC2 (192.168.88.11/24), are on the 192.168.88.0/24 LAN](/img/a8f12d6db929635a.webp)

启用该服务，并将面向 Internet 的接口标记为 external，将面向客户端的接口标记为 internal：

```ros
/ip/upnp/set enabled=yes
/ip/upnp/interfaces/add interface=ether1 type=external
/ip/upnp/interfaces/add interface=ether2 type=internal
```

当 LAN 上的客户端（例如 IP 为 192.168.88.10 的 PC1）请求 TCP 和 UDP 端口 55000 的映射时，路由器创建动态目标 NAT 规则：

```ros
[admin@MikroTik] /ip/firewall/nat> print where dynamic
Flags: D - DYNAMIC
0 D ;;; upnp 192.168.88.10: ApplicationX
    chain=dstnat action=dst-nat to-addresses=192.168.88.10 to-ports=55000
    protocol=tcp dst-address=10.0.0.1 in-interface=ether1 dst-port=55000

1 D ;;; upnp 192.168.88.10: ApplicationX
    chain=dstnat action=dst-nat to-addresses=192.168.88.10 to-ports=55000
    protocol=udp dst-address=10.0.0.1 in-interface=ether1 dst-port=55000
```

规则注释记录请求映射的客户端地址及其发送的描述。规则将保留，直至客户端删除该映射或 UPnP 服务重新配置。客户端也可以请求映射到不同于其自身地址的内部地址；此时 `to-addresses` 保存该地址。

如果外部接口有多个地址，请在接口条目中设置 `forced-ip`，指定用于映射并报告给客户端的地址。

:::warning
在使用 VLAN 的配置中，将 VLAN 接口本身指定为内部接口：客户端流量（包括 UPnP 发现）通过该接口到达。
:::

## 技术细节 {#technical-details}

### 发现和服务端口 {#discovery-and-service-ports}

该服务从每个内部接口向多播组 `239.255.255.250` 的 UDP 端口 1900 发送 SSDP 通告，客户端也向该地址发送发现请求。设备描述通过 `http://<internal interface address>:2828/gateway.xml` 提供，客户端通过相同的 TCP 端口 2828 控制路由器。控制服务仅监听内部接口的地址。

两个端口在服务启用期间均会显示为 `/ip/service` 中的动态条目。

### 端口映射 {#port-mappings}

- 每个映射都会为每种协议创建一条动态 `dstnat` 规则。客户端通过 `AddPortMapping` 操作请求映射，并通过 `DeletePortMapping` 删除映射。
- 仅支持永久映射：带有有限租期时长的请求将被拒绝，并返回错误 `725 OnlyPermanentLeasesSupported`。
- 使用 `NewEnabled=0` 请求的映射将以禁用状态创建规则。
- 更改 `/ip/upnp` 中的任何设置或接口列表都会重启该服务并删除所有动态端口映射；客户端必须重新请求其映射。
- 默认情况下，该服务在客户端枚举映射时，会将一条未激活的占位映射作为第一条条目返回，以避免客户端应用在无映射时出现异常行为。使用 `show-dummy-rule=no` 禁用此功能。
- 每个外部接口都通告为独立的 WAN 连接设备，因此多个外部接口可同时提供映射服务。

所有属性请参阅 CLI reference 中的 [`/ip/upnp`](/docs/firewall-and-quality-of-service/upnp) 和 [`/ip/upnp/interfaces`](/docs/cli-reference/ip/upnp/interfaces)。
