---
title: "IGMP Proxy"
description: "RouterOS 中的 IGMP Proxy 功能通过转发 IGMP 帧来实现组播路由，在某些拓扑下可作为 PIM-SM 的更简单替代方案。它支持基本的组播转发，资源占用极低，但不支持复杂的路由配置和环路检测。"
tags:
  - 'igmp'
  - 'multicast'
  - 'routing'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/multicast/igmp-proxy
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "memory"
---

Internet Group Management Protocol（IGMP）Proxy 可实现组播路由。它转发 IGMP 帧，通常用于无需 PIM 等更高级协议的场景。

## IGMP Proxy 功能 {#igmp-proxy-features}

- 实现组播路由的最简单方式。
- 可用于因某种原因不适合使用 PIM-SM 的拓扑。
- 占用的资源略少于 PIM-SM。
- 配置简便。

另一方面，IGMP Proxy 不太适合复杂的组播路由配置。与基于 PIM 的解决方案相比，IGMP Proxy 不支持多个上游接口，也不会检测或规避路由环路。

默认情况下，IGMP proxy 上游接口会发送 IGMPv3 成员报告，并根据收到的查询检测上游设备（例如组播路由器）使用的 IGMP 版本。如果收到 IGMPv1/v2 查询，上游端口将回退到较低的 IGMP 版本。当 IGMPv1/v2 查询器存在计时器（400s）到期后，它将转换回 IGMPv3。IGMP proxy 的下游接口仅发送 IGMPv2 查询。

:::warning
RouterOS v7 在主 **system** 软件包中提供 IGMP proxy 配置。较旧的 RouterOS 版本需要安装额外的 **multicast** 软件包才能使用 IGMP proxy。更多详细信息，请参阅[软件包](/docs/getting-started/installation-and-upgrade/packages)。
:::

## 示例 {#examples}

---

要将来自 ether2 接口的所有组播数据转发到下游的 bridge 接口（订阅者连接在该接口上），请使用下面的配置。两个接口都应配置 IP 地址。

```ros
/routing/igmp-proxy/interface
add interface=ether2 upstream=yes
add interface=bridge1

[admin@MikroTik] /routing/igmp-proxy/interface/print
Columns: INTERFACE, UPSTREAM, THRESHOLD, ROBUSTNESS, QUERY-INTERVAL, 
         QUERY-RESPONSE-INTERVAL, LAST-MEMBER-QUERY-INTERVAL
#   INTERFACE  UPSTREAM  THRESHOLD  ROBUSTNESS  QUERY-INTERVAL  QU  LA
0   ether2     yes               1                                    
1   bridge1     no               1           2  2m5s           10s  1s
```

如果组播发送方地址所在的 IP 子网无法从本地路由器直接访问，那么你可能还需要在上游接口上配置 `alternative-subnets`：

```ros
/routing/igmp-proxy/interface
set [find upstream=yes] alternative-subnets=192.168.50.0/24,192.168.60.0/24
```
