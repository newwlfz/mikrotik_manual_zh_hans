---
title: "NAT-PMP"
description: "NAT-PMP 是一种协议，通过动态 NAT 规则将内部 IPv4 地址映射到外部地址，从而实现透明的点对点连接；客户端和服务器侧分别使用 UDP 端口 5350 和 5351。"
tags:
  - 'nat-pmp'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/nat-pmp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T07:42:56.286Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

NAT 端口映射协议（NAT-PMP）是一种协议，用于实现个人计算机以及具备网络功能的智能设备或电器的透明点对点网络连接。

该协议通过获取 NAT 网关的外部 IPv4 地址来运作，由此允许客户端创建动态 NAT 规则，将其外部 IPv4 地址和端口告知可能希望与其通信的对等方。

NAT-PMP 在客户端使用 UDP 端口号 5350，在服务器端使用 5351。

PMP 有两种接口类型：**internal**（本地客户端所连接的接口）和 **external**（连接 Internet 的接口）。路由器上只能有一个活动的、带有“public”IP 地址的外部接口。

:::warning
路由器只能有一个处于活动状态且带有“公网”IP 地址的 **外部** 接口。NAT-PMP **内部** 接口可为任意子网创建 NAT 映射，而不仅限于该内部接口上存在的子网，因此在设置 **内部** 接口时必须谨慎。
:::

有关 NAT PMP 的更多详情，请参阅 [**RFC 6886**](https://www.rfc-editor.org/rfc/rfc6886)

可从 `/ip/nat-pmp` 菜单访问 NAT-PMP 配置。

## 配置示例 {#configuration-example}

![](/img/a8f12d6db929635a.webp)

假设我们已经完成上图所示的基础家庭网络配置。

在启用 PMP-NAT 之前，我们需要先对出站的 LAN 数据包执行 masquerade。

```ros
/ip/firewall/nat
add action=masquerade chain=srcnat out-interface=ether1
```

现在我们可以启用 PMP，并添加内部接口和外部接口：

```ros
/ip/nat-pmp/set enable=yes
/ip/nat-pmp/interfaces> add interface=ether1 type=external disabled=no
/ip/nat-pmp/interfaces> add interface=ether2 type=internal disabled=no

```

当来自内部接口侧的客户端发送 PMP 请求时，路由器上会创建动态 NAT 规则：

```text
[admin@MikroTik] > ip firewall nat print 
Flags: X - disabled, I - invalid, D - dynamic 

0 chain=srcnat action=masquerade out-interface=ether1

1 D ;;; nat-pmp 192.168.88.10: ApplicationX
chain=dstnat action=dst-nat to-addresses=192.168.88.10 to-ports=55000 protocol=tcp 
dst-address=10.0.0.1 in-interface=ether1 dst-port=55000

2 D ;;; nat-pmp 192.168.88.10: ApplicationX
chain=dstnat action=dst-nat to-addresses=192.168.88.10 to-ports=55000 protocol=udp 
dst-address=10.0.0.1 in-interface=ether1 dst-port=55000

```

## 属性 {#properties}

### 常规属性 {#general-properties}

在 `/ip/nat-pmp` 菜单中配置。

| 属性 | 说明 |
| :-- | :-- |
| **enabled** (*yes \| no*) | 启用 NAT-PMP 服务 |

### NAT PMP 接口 {#nat-pmp-interfaces}

可从 `/ip/nat-pmp/interfaces` 菜单中配置。

| 属性 | 说明 |
| :-- | :-- |
| **interface** (*string*; Default: ) | PMP 运行的接口名称 |
| **type** (*external \| internal*) | PMP 接口类型：<ul><li><span className="ros-background-accent-green-bolder"><code>external</code></span> - 分配了全局 IP 地址的接口</li><li><span className="ros-background-accent-green-bolder"><code>internal</code></span> - 客户端所连接的路由器本地接口</li></ul> |
| **forced-ip** (*Ip*; Default: ) | 当外部接口有多个可用 IP 时，可指定使用哪个公网 IP。 |

:::warning
在涉及 VLAN 的较复杂环境中，如果 VLAN 接口属于 LAN，为使 PMP 正常工作，应将 VLAN 接口本身指定为内部接口。
:::
