---
title: "检测互联网"
description: "Detect Internet 是一款 RouterOS 工具，用于将受监控的接口归类为 Internet、WAN、LAN 和 unknown 等状态，并针对 DHCP Client 的安装以及基于链路状态和云可达性的状态转换给出警告。"
tags:
  - 'detnet'
  - 'detect-internet'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/detect-internet
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "检测互联网"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

Detect Internet 是一个工具，会将受监控的接口归类为以下状态：**Internet**、**WAN**、**LAN**、**unknown**、**slave** 和 **no-link**。

:::warning
注意，Detect Internet 可能会安装 DHCP 客户端、默认路由、DNS 服务器，并影响其他功能。
请谨慎使用；启用该服务后，请检查它如何干扰你的其他配置。
:::

### State

该子菜单显示由 *detect-interface-list* 参数定义的所有受监控接口的状态：

```ros
/interface/detect-internet/state/print
```

### LAN

所有二层接口初始都处于该状态。

### WAN

任何 L3 隧道和 LTE 接口最初都会处于该状态。二层接口在满足以下条件时可以获取该状态：

- 接口在主路由表中具有指向 8.8.8.8 的活动路由。
- 接口可以获取地址（已创建动态 DHCP Client），或已从 DHCP 获取地址（如果 DHCP Server 也在 DHCP Server 接口上运行 Detect Internet，则不适用）。

:::warning
仅当链路状态发生变化时，WAN 接口才会回退到 LAN 状态。LAN 接口在 1 小时后锁定为 LAN，之后仅在链路状态发生变化时才会改变。
:::

### Internet

*WAN* 接口如果能够使用 UDP 协议端口 30000 访问 cloud.mikrotik.com，则可以获得该状态。每 2 分钟检查一次可达性。默认情况下，如果 4 分钟内无法访问云端，状态将回退到 **WAN**。

## 配置 {#configuration}

**子菜单：**`/interface/detect-internet`

| 属性 | 说明 |
| :-- | :-- |
| **detect-interface-list**（interface list；默认值：**none**） | 该列表中的所有接口都将由 Detect Internet 监控 |
| **internet-interface-list**（interface list；默认值：**none**） | 状态为 Internet 的接口将动态添加到该列表 |
| **lan-interface-list**（interface list；默认值：**none**） | 状态为 Lan 的接口将动态添加到该列表 |
| **wan-interface-list**（interface list；默认值：**none**） | 状态为 Wan 的接口将动态添加到该列表 |
| **request-interval**（time；默认值：**2m**） | 检查接口状态的时间间隔 |

```ros
[admin@MikroTik] > /interface/detect-internet/print 
detect-interface-list: none
lan-interface-list: none
wan-interface-list: none
internet-interface-list: none
[admin@MikroTik] > /interface/detect-internet/set internet-interface-list=all wan-interface-list=all lan-interface-list=all detect-interface-list=all 
[admin@MikroTik] > /interface/detect-internet/state/print 
Columns: NAME, STATE, STATE-CHANGE-TIME, CLOUD-RTT
# NAME STATE STATE-CHANGE-TIME CLO
0 ether1 internet 2020-12-22 13:46:18 5ms
```
